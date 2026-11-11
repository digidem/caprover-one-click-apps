# LibreChat one-click app — architecture

English architecture overview of the LibreChat one-click app (branch `librechat`, template `public/v4/apps/librechat.yml`, captainVersion 4). Updated 2026-11-11. Companion docs: [librechat-integrations.md](librechat-integrations.md) (integrations guide) and [production-runbook.md](production-runbook.md).

## 1. Overview

One install gives you the LibreChat chat UI with its **own MongoDB container**, plus an optional Postgres MCP sidecar. MCP integrations (Postgres, Windmill, Superset) are optional: leave the field empty and that integration is simply absent. LibreChat's own data never touches the shared PostgreSQL; the only shared-Postgres path is the optional, read-only pg-mcp sidecar.

![Data flow](diagrams/librechat-data-flow.png)

```mermaid
flowchart LR
  browser["User — browser"]

  subgraph cap["CapRover — one-click app <app>"]
    api["<app> — librechat-api<br/>librechat/librechat-api (pinned)<br/>boot: env validation → librechat.yaml → GC skills → node server"]
    mongo[("<app>-mongodb<br/>mongo (pinned)<br/>chats · users · encrypted API keys<br/>volume <app>-mongo-data")]
    pgmcp["<app>-pg-mcp — optional sidecar<br/>crystaldba/postgres-mcp:0.3.0<br/>--access-mode=restricted · SSE<br/>sleeps unless DATABASE_URI is set"]
  end

  subgraph mcp["Optional MCP integrations"]
    sup["superset-mcp (live in production)<br/>Superset pinned 6.1.0 · Bearer JWT<br/>one process per identity (MCP_DEV_USERNAME)"]
    wm["Windmill ≥ 1.484.0<br/>dedicated workspace librechat-agent"]
    pg[("Shared PostgreSQL<br/>SELECT-only role")]
  end

  browser -->|"HTTPS"| api
  api -->|"mongoose / MONGO_URI"| mongo
  api -.->|"PG_MCP_ENABLED=1"| pgmcp
  pgmcp -.->|"read-only queries"| pg
  api -.->|"https:// (or srv-captain-- internal)"| sup
  api -.->|"https:// (or srv-captain-- internal)"| wm
```

Editable source: [diagrams/librechat-data-flow.mmd](diagrams/librechat-data-flow.mmd).

## 2. Services

| Service | Image | Role |
|---|---|---|
| `<app>` | `docker.io/librechat/librechat-api:$$cap_librechat_version` | Chat UI + API server; runs the embedded boot script, then `node server/index.js` |
| `<app>-mongodb` | `mongo:$$cap_mongo_version` | LibreChat's own datastore (`MONGO_URI=mongodb://librechat:…@srv-captain--<app>-mongodb:27017/LibreChat?authSource=admin`); data on volume `<app>-mongo-data` |
| `<app>-pg-mcp` | `crystaldba/postgres-mcp:0.3.0` | Optional Postgres MCP: `--access-mode=restricted --transport=sse`; without `DATABASE_URI` it logs `pg-mcp-disabled` and sleeps (`tail -f /dev/null`) |

Operational notes (template instructions, spec, integrations guide and runbook): the host CPU needs AVX (required by Mongo 8); ~1.5 GB per container was applied in the tested setup; back up with `mongodump` inside the mongo container plus volume tars before every upgrade.

## 3. Boot flow

The api service command embeds `scripts/librechat-boot.sh` **byte-equal** (asserted by `scripts/test_librechat_config.sh`):

1. Validate every resolved env value (regexes mirror the template's `validRegex`; mismatch = fail before any write).
2. Render `librechat.yaml` → `CONFIG_FILE` (`/app/librechat.yaml`) from validated values; template `$$cap_*` placeholders never appear inside the script.
3. Seed Guardian Connector skills and starter prompts when `GC_SKILLS_ENABLED=1` (idempotent, tracked in Mongo; `--max-old-space-size=192` for the seed process). The seed step always runs at boot: with the switch off it unpublishes previously seeded content.
4. `exec node server/index.js`.

`CREDS_KEY`/`CREDS_IV` encrypt stored user API keys: without the original pair, a restored install cannot read them.

## 4. Data flows

- **User data**: browser → `<app>` over HTTPS → MongoDB (chats, users, encrypted API keys). Nothing here reaches shared PostgreSQL.
- **Postgres MCP (optional)**: set `DATABASE_URI` on `<app>-pg-mcp` with a **SELECT-only role DSN**, redeploy, then set `PG_MCP_ENABLED=1` on the api app and redeploy (order matters). To turn off: `PG_MCP_ENABLED=0`, redeploy api, clear `DATABASE_URI`, redeploy the sidecar. Without `DATABASE_URI` the sidecar idles; when enabled, connections come from this single read-only sidecar during active model queries (the repo makes no claim about postgres-mcp's internal pool behavior).
- **Superset MCP (primary integration)**: api → `$$cap_superset_mcp_url` (Bearer JWT); Superset pinned exactly 6.1.0; `MCP_DEV_USERNAME` fixes the acting user, so **one MCP process per identity**. Ownership is the real boundary in 6.1.0; the agent gets a custom FAB role, not Admin.
- **Windmill**: api → `WINDMILL_MCP_URL` (e.g. `http://srv-captain--windmill:8000/api/mcp/w/librechat-agent/mcp`); Windmill ≥ 1.484.0 with a dedicated `librechat-agent` workspace.

## 5. Security

- Every MCP URL must be `https://` (or `http://srv-captain--<name>` for apps on the same CapRover) — the app refuses anything else at startup.
- Env values are validated before any file write; the boot script runs under `set -eu`.
- Postgres access is meant to be a SELECT-only role; pg-mcp itself runs with `--access-mode=restricted`.
- Superset: RBAC per tool (permission matrix in the integrations guide); the token alone does not make the agent read-only — the role must not hold `can_execute_sql_query` on SQLLab beyond what is intended.
- Secrets (`CREDS_KEY`, `CREDS_IV`, JWT secrets, Mongo password) live in app env vars, generated at install; store them with backups.

## 6. Deployment status and distribution

- Status (2026-11-11): built and tested locally against the pinned image `librechat/librechat-api:v0.8.8`; **not deployed to production**. The Superset MCP endpoint (`https://superset-mcp.javari.guardianconnector.net/mcp`) **is live** and answers 401 correctly to missing/wrong/expired tokens.
- The one-click registry is served by the operator's nginx (167.172.33.4), not this repo's gh-pages; it does not currently list librechat.
- CI: `.github/workflows/librechat-test.yml` asserts template/script/config consistency.

## 7. PostgreSQL stress

Default install: **zero connections** to the shared PostgreSQL (own MongoDB only). With pg-mcp enabled: on-demand connections from a single sidecar, read-only, only during active model queries. The runbook makes no claim about throughput or pool sizing (no load test was run). The real host cost is the MongoDB container (AVX CPU, RAM, disk), not Postgres connections.

## 8. References

- Template: `public/v4/apps/librechat.yml` (captainVersion 4)
- Boot script (canonical source): `scripts/librechat-boot.sh`; sync tool (keeps the embed byte-equal) `scripts/sync_librechat_boot.js`
- Tests: `scripts/test_librechat_config.sh`, `scripts/test_librechat_config.js`, `scripts/test_librechat_gc.js`, `.github/workflows/librechat-test.yml`
- Spec: `specs/librechat-mcp.md`, `specs/librechat-superset.md`
- Guides: `docs/librechat-integrations.md`, `docs/production-runbook.md`
