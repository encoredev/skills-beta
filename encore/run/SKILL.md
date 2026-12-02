---
name: encore-beta-run
description: Run an Encore v2 (beta) app locally and verify changes. Covers `encore check` for one-shot end-to-end checks, daemon sessions (`encore run`, `run new`, `run attach`, `run list`, `run stop`), the app port and its URLs per service and gateway, `encore status`, `encore exec`, logs, traces, metrics, the dev dashboard, and fixing services that fail to start or return 404/502.
when_to_use: >-
  User is in an Encore v2 app and wants to run, start or try it, call a route, check that a change works, see logs, traces or metrics, open the dashboard, restart or stop the app, run a script against it, or fix startup errors, 404s or 502s. Trigger phrases: "run the app", "encore run", "encore check", "encore status", "does it work", "call the endpoint", "localhost:4000", "dev dashboard", "logs", "restart", "stop the app", "encore run new", "encore run stop", "encore exec", "seed script", "502", "404 from gateway", "service failed to start". SKIP for automated tests (`encore-beta-testing`) and deploys (`encore-beta-deploy`).
---

# Running an Encore v2 app locally

Commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`). Run them from the app root or any directory below it.

If the `encore` MCP server's tools are available in your session (`call`, `status`, `logs`, `traces_list`, ...), prefer them: they start what they need and return structured results (see `encore-beta-mcp`). The CLI below covers the same ground.

The daemon keeps a **session** open per app checkout. Services start on their first request, idle services stop after about 15 minutes, and an idle session closes after about 30. `encore run` attaches to the session, keeps the selected services up, and rebuilds on source changes.

## 1. Verify with `encore check` (preferred from a shell)

Boots a fresh instance on free ports, runs requests against the app's gateway, shuts down, and always exits:

```bash
encore check                                             # does it start?
encore check 'curl /users -sS; curl /users/1 -i'
encore check 'curl /nope --no-fail -w "%{http_code}\n"'  # expect an error status
encore check <<'EOF'                                     # one request per line, '#' comments
curl /users -X POST -d '{"name":"ada"}' -sS
curl /users -sS
EOF
```

- **The app needs a gateway** (`encore.gateway.json`), and paths are relative to it, so only exposed routes answer; others get `404`. Without any gateway, `check` waits for readiness and times out after `--timeout` (60s). See `encore-beta-create-app` for adding one.
- **A status of 400 or above fails the command** (curl `--fail-with-body`, exit 22, body still shown). Pass `--no-fail` where an error is the expected result. `-i` shows status and headers.
- The path comes right after `curl` (`curl /users -sS`, not `curl -sS /users`), and arguments are split like a shell's: quote JSON bodies in single quotes inside the spec, or their double quotes are stripped. Stdin (a heredoc or `< spec.txt`) avoids nesting quotes.
- Every service has to start: one that fails to build or install fails the whole check.
- Exit 0: the app started and every command exited 0. Exit 1: read each result between `=== [i/N] ... ===` and `--- exit: N ---` on stdout; build errors and service logs are on stderr.
- A successful exit doesn't prove the response is right: check bodies and side effects too.
- The instance is fresh, but **its data isn't**: it uses the checkout's local databases, so rows from earlier runs and checks are still there. Don't assert on IDs or counts; create unique data per check.

## 2. Keep it running

`encore run` takes over the terminal (a TUI). From an agent, run it in the background with plain output, then read the addresses from `encore status`:

```bash
encore run --ui plain > /tmp/encore-run.log 2>&1 &     # or --json for NDJSON
encore status                                           # app port, gateways, services, problems, MCP URL
encore status --json
```

### URLs

One **app port** (`127.0.0.1:4000` by default) serves every service, gateway and frontend by name:

| URL | Reaches |
|---|---|
| `http://<name>.localhost:4000/<path>` | the gateway or service `<name>`, path as sent |
| `http://localhost:4000/<name>/<path>` | the same, where `*.localhost` doesn't resolve (older Safari, server-side code on older macOS, other machines) |
| `http://localhost:4000/` | an index of everything, with URLs and state |

- A **gateway** answers only exposed routes. A **service** URL reaches all its endpoints, exposed or not (handy for internal and cron routes).
- Gateways have no ports of their own. Frontends also keep a fallback port of their own (`4001`, ...).
- The port is kept per checkout: `--port`/`--listen` (or the `run.listen` setting) pick it when a session opens; if 4000 is taken, the run says so and uses another. Always read `encore status`.
- The app port has no authentication. Keep it on loopback (the default).

### Sessions

```bash
encore run --services 'users | billing'   # keep only these up; others start on demand (also lang(ts), all())
encore run new                            # full restart: replace the session (DB data kept, in-memory Pub/Sub and caches cleared)
encore run attach                         # attach to the open session (or `shop#pr-123`, `s-4f2a9c`)
encore run list                           # every open session in the daemon
encore run stop                           # stop the session, its services, emulators and Postgres (data kept)
```

Quitting `encore run` (Ctrl-C) only detaches; the session stays open. `--watch=false` turns off rebuilds (changed services then show as stale). `--redact` redacts sensitive values in local traces, as deployed environments do.

### Scripts against the running app

```bash
encore exec node scripts/seed.ts     # or bun, python, go run, ...
```

The command runs with the app's runtime config: it can call services (started on demand) and shares the session's databases, buckets, Pub/Sub and Redis.

## 3. Look at what happened

```bash
encore logs                                  # latest session; the app needn't be running
encore logs --errors --svc orders --since 10m
encore logs req/4f2a91c0                     # one entry, by its printed ID or a trace ID prefix
encore trace list
encore trace get <trace-id>
encore metrics list
encore metrics get orders.requests_total --since 5m
encore cron trigger <job>                    # run a cron job now, as the platform does
encore dashboard                             # local dev dashboard: traces, logs, architecture, infra
encore debug meta --format json              # what the parser found: services, APIs, resources
encore explain ENC0020                       # explain an error code
```

## Fixing common failures

| Symptom | Cause and fix |
|---|---|
| `404` from a gateway | No `api.expose` rule routes that path on that gateway (templates expose nothing), or the path is outside the service's `prefix`. Routes keep their prefix: `"prefix": "/notes"` serves `/notes/...`. Try the service's own URL to tell routing from handler problems. |
| `encore check` times out waiting for readiness | The app has no gateway, or a service never starts listening. Add `encore.gateway.json`; check stderr. |
| `502` | The service didn't start or isn't listening where Encore expects. Check stderr / `encore logs`. Bind to `ENCORE_LISTEN_ADDR`, never a fixed port. |
| `failed to spawn uv/bun/go/cargo` | Toolchain not installed (see `encore-beta-install`). |
| Go: `no required module provides package sdk.encore.dev/v2/...` | `go get sdk.encore.dev/v2@<CLI version> && go mod tidy` in the service directory (see `encore-beta-install`). |
| Python template: `cannot import name 'ConsoleHandler'` | Use `StructuredLogHandler` from `encore.logs` (see `encore-beta-create-app`). |
| SDK version error at startup | The SDK pin is newer than the CLI: upgrade Encore (older pins are moved to the CLI's version automatically). |
| Component download fails | Offline or blocked: `encore component add` while online, or a mirror (see `encore-beta-install`). |
| No dashboard or MCP on 127.0.0.1:9400 | A standalone v1 `encore` daemon holds the port (see `encore-beta-install`). |
| Parse error naming a resource or manifest key | A declaration isn't at module scope, has a non-literal name/option, or `encore.service.json` uses a removed key (`run`, `expose: true`, `dependencies`): `encore explain <code>`, then `encore-beta-service` / `encore-beta-code-review`. |
| Pub/Sub handler never runs | Missing start call for the language, or its module isn't imported (see `encore-beta-pubsub`). |
| Secret empty | Set it with `encore secret set` (see `encore-beta-secrets`). |
| Migration failed / dirty | See `encore-beta-database`. |
| Changes not picked up | `encore run new`. |

## Isolation

Each git worktree (or jj workspace) gets its own session and infra namespace, a copy-on-write fork of the `default` namespace's data, so parallel branches or agents don't share data. `encore namespace list|fork|empty|delete` and `encore worktree list` manage and show them.
