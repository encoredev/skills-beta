# Encore Skills (Beta): agent instructions

This repository holds agent skills for **Encore v2**, in beta. Skills live in `encore/<topic>/SKILL.md`, with per-language API references in `encore/<topic>/references/{typescript,python,go,rust}.md`. `plugins/encore-skills-beta/skills` is a symlink to `encore/`.

## Writing and editing skills

- **One skill per topic, not per language.** Put what's true in every language in `SKILL.md`, and language APIs in `references/<lang>.md`. Every topic `SKILL.md` tells the agent to read the reference for the service's `lang`.
- Skill names are `encore-beta-<topic>`, so they can be installed beside the stable `encoredev/skills`.
- Frontmatter: `name`, `description` (what it covers), `when_to_use` (triggers, trigger phrases, and a SKIP line).
- Commands are written `encore ...`. The beta CLI is installed as `encore-beta`, so every skill says to use `encore-beta` unless `encore version` reports 2.x.
- Verify every API and flag against the CLI (`encore-beta <cmd> --help`) and the SDK source in `encoredev/v2-encore` before writing it down. The beta docs lag the CLI in places (see below).
- Keep references compact and code-first. When a language lacks a feature, say so in one line.
- When adding or removing a skill, update `.claude-plugin/marketplace.json`, `README.md` and the table below.
- Style: no em dashes, and don't use the word "shape".

## Known places the beta docs disagree with the CLI

| Docs say | CLI/SDK actually |
|---|---|
| Python: `encore.app` | `encore.app.json` (v2 refuses `encore.app`) |
| Python: `.secrets.local.toml` | `secrets.user.toml` (no leading dot), with `[shared]` and `[<service>]` tables |
| TS: config env types `ephemeral` | Config overlays use `local`, `test`, `development`, `preview`, `production` (app metadata still reports `ephemeral`) |
| `encore db ...` | `encore postgres ... --database <database>` (`encore db` no longer exists) |
| Python: `encore app new --template python` | No `--template` on `app new`; use `encore service new --template ...` |
| Python: uvicorn + `encore.start()` | Templates use `encore.run(app, threads=N)`, which also starts subscriptions and handles shutdown |
| Python: numeric/timestamps come back as `str`, no `datetime` params | `Decimal`, `datetime`, `date`, `time`, both ways |
| `docs/*/primitives`, `docs/*/develop`: `encore.service.ts`, `encore.dev/*` imports | Still v1 content. Use `docs/*/runtime/*.mdx` (generated from the SDKs) and `*_llm_instructions.txt` |
| `docs/*/runtime`, SDK source on `v2` HEAD | Can be ahead of the latest release; check the installed package when they disagree |
| TS: `currentRequest()` | Not in `@encore.dev/sdk` |
| Template READMEs: `localhost:4000/web/todos` | The app port strips the component name: a service with prefix `/web` is at `localhost:4000/web/web/todos` |

## Known CLI issues the skills work around (2.0.0-beta.18)

The skills describe the latest beta only. When an issue is fixed, delete its workaround from the skills and from this list.

- A standalone v1 `encore` daemon holding 127.0.0.1:9400 keeps the v2 dev dashboard from starting. Workaround: `ENCORE_DEVDASH_LISTEN_ADDR`.
- Running a test runner directly (not through `encore test`) finds the `encore` on PATH; with v1 installed as `encore` and the beta as `encore-beta`, it fails with a runtime version mismatch. Workaround in `testing`.
- `encore check` on an app with no gateway waits silently until its timeout.
- Expose rules: `{*rest}` doesn't match the bare prefix, so `/x` and `/x/{*rest}` are both needed.
- `@encore.dev/framework`: calling an endpoint directly (tests) skips request validation and middleware.
- Go API framework: `go mod tidy` misses the generated `main`'s import; run `go get framework.encore.dev/v2/api`.
- Broken templates: `python-fastapi`, `python-flask` and `python-django` import the removed `encore.logs.ConsoleHandler` (use `StructuredLogHandler`); `rust-axum` calls the removed `encore::log::init()`; `typescript-signup-events` runs `JSON.parse` on already decoded message data. Templates also add no gateway or expose rules. Noted in `create-app` and `run`.
- `encore.systest.json`'s `test` needs `{"type":"custom","cmd":[...]}`; a bare `cmd` fails with ENC0064, unlike a service's `test`.
- TS `Database` with `migrations: "../migrations"` (outside the declaring file's directory) fails with a misleading "ENC0002 expected object literal".
- Local object storage matches `uploadIfMatch`/`removeIfMatch` on the version, so pass a revision the SDK returned.
- Encore Cloud provisions no Redis replicas yet; `read()` handles read the primary (writes are still refused).
- Rust: a resource declared inside an inline `mod { use ...; static X = Topic::new(..) }` block whose type is only imported inside that block is silently dropped from discovery. Workaround in the Rust service reference. (Not re-tested since beta.7.)

## Skills

| Skill | Trigger keywords |
|-------|------------------|
| `encore-beta-getting-started` | try Encore v2, beta, get started, hello world |
| `encore-beta-install` | install, encore-beta, brew, command not found, version mismatch, encore version upgrade, encore component, PostGIS, offline |
| `encore-beta-login` | log in, auth key, ENCORE_AUTH_KEY, whoami, CI, secrets.cloud |
| `encore-beta-create-app` | encore app new, app init, --attach, service new, template, gateway, llm-rules |
| `encore-beta-service` | encore.service.json, api.expose, encore.gateway.json, gateway, CORS, clients, client(), ENCORE_LISTEN_ADDR, encore.Run, encore.run, workers |
| `encore-beta-api` | Encore's API framework, @encore.dev/framework, framework.encore.dev, //encore:api (Go), encore-api, api(), APIError, middleware, ENC0028, keep v1 endpoints |
| `encore-beta-run` | encore run, run new/attach/list/stop, encore check, encore exec, localhost:4000, status, logs, traces, metrics, 404, 502 |
| `encore-beta-mcp` | MCP, connect Claude Code/Cursor/Codex, encore mcp list, Encore Cloud MCP |
| `encore-beta-deploy` | deploy, encore cloud link, encore deploy, git push encore, redeploy, rollout, environments, build docker, OCI, infracfg |
| `encore-beta-migrate-from-v1` | v1 to v2, encore.service.ts, ~encore/clients, encore migrate |
| `encore-beta-code-review` | review, audit, PR, anti-patterns |
| `encore-beta-database` | Postgres, migration, query, transaction, ORM, DatabaseError, unique violation, PostGIS, encore postgres |
| `encore-beta-clickhouse` | ClickHouse, analytics, events table, OLAP, MergeTree, bulk insert, async_insert, time series, encore clickhouse |
| `encore-beta-pubsub` | topic, subscription, publish, publishBatch, filter, event, ordered, dead letter |
| `encore-beta-bucket` | bucket, upload, S3, signed URL, public URL, lifecycle, storage class, retention, If-Match |
| `encore-beta-redis` | Redis, cache, TTL, rate limit, leaderboard, pipeline, Lua script, lock |
| `encore-beta-cron` | cron, schedule, daily, hourly, periodic, encore cron trigger, run locally |
| `encore-beta-secrets` | secret, API key, encore secret set, secrets.user.toml, secrets.test.toml, ${secret:}, external vault |
| `encore-beta-config` | config, feature flag, per environment, encore config set, .env, environment variable, config_ask |
| `encore-beta-observability` | logging, metrics, tracing, OpenTelemetry, instrumentHTTP, tracing.Middleware, encore metrics, redact |
| `encore-beta-testing` | encore test, vitest, pytest, go test, cargo test, isolation, system test, e2e, encore.systest.json, Playwright, fixture, coverage, JUnit |
