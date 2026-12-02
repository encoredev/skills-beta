---
name: encore-beta-cron
description: Schedule recurring work in an Encore v2 (beta) app with cron jobs, in TypeScript, Python, Go or Rust. A job is a scheduled POST to a path on the declaring service. Covers `every` intervals, cron expressions, serving the route, keeping it off the gateway, idempotency headers, running jobs on schedule locally, and `encore cron trigger`.
when_to_use: >-
  User is in an Encore v2 app and wants something to run on a schedule: hourly, daily, nightly, every N minutes, at a time in UTC, a cleanup or aggregation job. Also use when a cron job doesn't run locally or should be run by hand. Trigger phrases: "cron", "schedule", "every hour", "daily at", "nightly", "periodic", "recurring", "batch job", "CronJob", "cron.Job", "encore cron trigger", "runIn local". SKIP for v1 apps (`endpoint:` in the CronJob).
---

# Cron jobs in Encore v2

CLI commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`).

A cron job is a scheduled HTTP request. When it's due, Encore sends a `POST` for the job's `path` to the service that declares it. You serve that path with your framework like any other route. v1 took an `endpoint`; v2 takes a `path`.

**Read `references/<lang>.md`** for the service's language (`typescript`, `python`, `go`, `rust`).

## Rules for every language

- Declare at module/package scope inside the service that serves the path. Name and every option are literals. Names are unique: lowercase letters, digits, `-` and `_`, starting with a letter. Keep the name if you move the declaration.
- `path` starts with `/` and is the full path the service receives (with an `http` spec at `/api`, the job's path is `/api/...`). The declaration's fields are readable but not writable, so register the route from the job's own path where the language allows it.
- Exactly one of:
  - `every`: a duration (`"10m"`, `"6h"`). Runs are laid out from midnight UTC, so the interval must divide 24 hours evenly, in whole minutes, at most 24h (`"7h"` and `"50m"` are rejected).
  - `schedule`: a five-field cron expression in UTC (`"0 4 * * *"`). No `@daily` shorthands.
- **Make the handler idempotent.** A run can be retried. Each request carries `x-encore-cron-execution`, an ID that stays the same across retries of one run, and `x-encore-cron-trigger` (`scheduled` or `manual`). Gateways strip both from outside requests, so only Encore sends them.
- **Keep the route off the gateway.** Encore calls the service directly, so the route needn't be exposed. Expose only the paths clients need (`/api/...`), not a catch-all `/{*rest}` over the whole service, or a client can trigger the job.
- Keep runs short. For long work, publish to a Pub/Sub topic from the job and do the work in a subscription, which gets retries.
- `tags` (string literals) classify a job for policies.

## Running locally

Deployed environments always run jobs on schedule. Locally, **a job runs on schedule only while a session is open (`encore run`, or one the MCP server opened) and only if its declaration opts in** with run-in-local (`runIn: { local: true }`, see the reference). Jobs never run on schedule under `encore test`.

```bash
encore cron trigger cleanup-expired-sessions   # run it now, with the platform's headers; prints the response
encore cron trigger cleanup-expired-sessions --execution-id <id>   # reuse an ID to simulate a retry
```

`trigger` starts the service if needed, rebuilds stale services first (`--no-rebuild` to skip), and fails on a non-2xx answer. You can also `POST` to the service directly: `http://localhost:<app-port>/<service>/<path>` (the app port is 4000 by default; `encore status` shows it).

An agent connected to the local MCP server has `cron_list`, `cron_trigger`, and `cron_set`, which turns local scheduling on or off for this checkout whatever the declaration says (`"declared"` clears the override). In unit tests, call the handler or request the route with the framework's test client.

Deployed runs show in the Encore Cloud dashboard.
