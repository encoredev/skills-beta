---
name: encore-beta-mcp
description: Connect an AI coding tool (Claude Code, Codex, Cursor, VS Code, Zed) to the Encore v2 (beta) daemon's local MCP server over Streamable HTTP, and use its tools to inspect and drive local apps: sessions, calling routes, traces, logs, metrics, Postgres, ClickHouse, Pub/Sub, buckets, Redis, cron jobs, secrets, config, policies, CORS, tests, one-off system tests and bug reports. Also points to the Encore Cloud MCP server for deployed environments.
when_to_use: >-
  User wants their AI tool to talk to Encore v2 through MCP, asks for the Encore MCP URL, an MCP setup from v1 (`encore mcp run --app=...` or `encore mcp start`) doesn't work with the beta, or the CLI printed a hint to configure the `encore` MCP server. Trigger phrases: "MCP", "Encore MCP", "connect Claude Code to Encore", "Codex MCP", "Cursor MCP", "encore mcp list", "127.0.0.1:9400/mcp", "Encore Cloud MCP". SKIP for v1 (`encore mcp start`/`run` over stdio or SSE).
---

# The Encore v2 local MCP server

Commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`).

In v2, the Encore daemon itself serves MCP over **Streamable HTTP** at `/mcp` on its dashboard address, `http://127.0.0.1:9400/mcp` by default. There is **no `encore mcp run`/`start`** (those were v1's stdio and SSE bridges). One endpoint serves every app on the machine; each tool takes an `app` argument, the absolute path of the app's directory or any directory in it. Apps don't need to be running first: tools open a session and start what they need.

## Find the URL

```bash
encore status          # last line:  mcp  http://127.0.0.1:9400/mcp
```

It moves only if the daemon was started with `ENCORE_DEVDASH_LISTEN_ADDR` (for example next to a v1 daemon, see `encore-beta-install`), so read it from `encore status` (`mcp_url` in `--json`) when in doubt.

## Connect

The endpoint only accepts loopback connections and needs no auth, so the config is just the URL. `encore run`, `test` and `check` print the setup command themselves when run from Claude Code or Codex.

```bash
claude mcp add --transport http --scope user encore http://127.0.0.1:9400/mcp   # Claude Code
codex mcp add encore --url http://127.0.0.1:9400/mcp                            # Codex
```

Cursor (`.cursor/mcp.json`) and other tools that take a URL:

```json
{ "mcpServers": { "encore": { "url": "http://127.0.0.1:9400/mcp" } } }
```

VS Code (`.vscode/mcp.json`):

```json
{ "servers": { "encore": { "type": "http", "url": "http://127.0.0.1:9400/mcp" } } }
```

Start a new agent session after adding it. The daemon must be running: any `encore` command starts it. `encore llm-rules init` doesn't write MCP configuration.

```bash
encore mcp list        # MCP clients seen on this machine, their workspace, first and last seen
```

## Tools (2.0.0-beta.18)

| Area | Tools |
|---|---|
| App and sessions | `app_new` (a local app in a new directory, as `encore app new`), `app_init` (an existing directory), `worktree_resolve` (a worktree of this app to its directory and namespace), `status`, `metadata`, `services_list`, `rebuild`, `sessions_list`, `sessions_open` (start services or frontends eagerly), `sessions_stop`, `services_stop` |
| Requests | `call` (request to a service or gateway; returns the response, logs, downstream calls), `propagation` (calls that lost trace or Request Context) |
| Tests and jobs | `test`, `job`, `validate` / `validation_get` / `validation_recording` (one-off system tests, with browser recordings) |
| Telemetry | `logs`, `traces_list`, `traces_get`, `metrics_list`, `metrics_get`, `attributes_list`, `attributes_get` |
| Postgres | `postgres_query`, `postgres_execute`, `postgres_migrations`, `postgres_migrate`, `postgres_reset` |
| ClickHouse | `clickhouse_query`, `clickhouse_execute`, `clickhouse_tables`, `clickhouse_migrations`, `clickhouse_migrate`, `clickhouse_reset`, `clickhouse_queries` |
| Pub/Sub | `pubsub_publish`, `pubsub_queues`, `pubsub_history`, `pubsub_message`, `pubsub_pause`, `pubsub_resume`, `pubsub_discard`, `pubsub_release` |
| Object storage | `objects_buckets`, `objects_list`, `objects_search`, `objects_read`, `objects_write`, `objects_delete` |
| Redis | `redis_keys`, `redis_get`, `redis_delete` |
| Cron | `cron_list`, `cron_trigger`, `cron_set` (turn scheduled local runs on or off for this checkout) |
| Secrets, config, env | `secrets_list` (with a form for the developer to fill in), `secrets_set`, `config_list`, `config_show`, `config_schema`, `config_set`, `config_validate`, `config_ask`, `env_set`, `env_ask` |
| Policies and CORS | `policy_check`, `policy_list`, `policy_eval`, `cors_check` |
| Services | `service_templates`, `service_create`, `gen_clients` (regenerate typed clients for selected services) |
| Namespaces | `namespace_list`, `namespace_fork`, `namespace_empty`, `namespace_delete` |
| Build and Cloud | `build_release` (`dist`, `oci` or `docker` artifacts into `dist/`, metadata in `dist/metadata`; docker images stay local unless `push` is true), `build_infra_config` (self-host configs from that metadata, to `dist/infra/<image>.json`), `cloud_app_link` (link this checkout to an existing Encore Cloud app by slug or ID, with your local login; adds a missing deploy remote) |
| Encore itself | `bug_report` (file a bug or friction report with the Encore team, never with private code or data), `bug_reports` |

Use `config_ask`, `env_ask` or `secrets_list`'s form when a value has to come from the developer, rather than inventing one. Use MCP only if the tools are actually available in the session; otherwise the CLI covers the same ground (`encore-beta-run`).

## Deployed environments: the Encore Cloud MCP server

For traces, deploy status and infrastructure of environments on Encore Cloud, connect the separate Cloud MCP server (OAuth in the browser on first use, or an API key from the dashboard as a Bearer header):

```bash
claude mcp add --transport http encore-cloud https://api.encore.cloud/mcp
```
