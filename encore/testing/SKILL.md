---
name: encore-beta-testing
description: Write and run tests for an Encore v2 (beta) app, in TypeScript, Python, Go or Rust. Covers `encore test` and running the language's own runner directly, per-test isolated databases, buckets, Redis and topics, fixtures, checking published Pub/Sub messages and delivering them, per-test secret and config overrides, mocking other services, system tests against the whole app (`encore.systest.json`, recorded browsers), the MCP `validate` tool, JUnit and coverage reports, and `encore exec` for scripts.
when_to_use: >-
  User is in an Encore v2 app and wants to add, fix or run tests, test an endpoint or a database query, seed test data, mock a call to another service, test a Pub/Sub handler, write an end-to-end or browser test across services, collect test reports or coverage in CI, or understand why tests fail or time out under `vitest`, `jest`, `bun test`, `pytest`, `go test` or `cargo test`. Trigger phrases: "test", "encore test", "vitest", "jest", "pytest", "go test", "cargo test", "integration test", "system test", "end-to-end", "e2e", "encore.systest.json", "Playwright", "fixture", "isolated database", "mock", "deliver", "published", "coverage", "JUnit". SKIP for one-off checks of a running app (`encore-beta-run`, `encore check`).
---

# Testing in Encore v2

CLI commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`).

**Read `references/<lang>.md`** for the service's language (`typescript`, `python`, `go`, `rust`).

## Two kinds of test

- **Service tests** live in a service and run as that service, alone. Other services don't run, and nothing handles what a test publishes until the test delivers it.
- **System tests** live in a directory with an `encore.systest.json` and run against the whole app in a test session: services start on demand, subscriptions run, and a test can call any service and use any resource (bind it with `named(...)`). See below.

## Running

```bash
encore test                                 # every service's and system suite's `test` strategy
encore test -s users                        # service-set expression: 'users | billing', 'lang(ts)', 'kind(suite)'
encore test --concurrency 1
encore test -- vitest run users.test.ts     # a command of your own instead of the strategies
encore test --report-dir out --coverage     # JUnit per service + one merged coverage.lcov (not with your own command)
```

The default strategy per language: TypeScript runs the `test` script in `package.json` (a service without one is skipped); Python runs `pytest` through the lockfile's package manager; Go runs `go test ./...`; Rust runs `cargo test`. Override in `encore.service.json`, with optional hooks:

```json
"test": { "cmd": ["vitest", "run"], "before": "docker compose up -d", "after": "echo done" }
```

TypeScript also takes `{ "script": "test:unit" }` and Go `{ "packages": ["./internal/..."] }`. There is no `type` key in a service's `test` any more (`"type": "script"` is refused).

**The runner works on its own too** (`npx vitest`, `pytest`, `cargo test`, your editor's test button): the SDK finds the app, starts the daemon with the `encore` on `PATH`, and gets the same infrastructure. `ENCORE_TEST=0` turns this off; `ENCORE_TEST=1` turns it on for a runner Encore doesn't recognize. **With the beta installed as `encore-beta` and v1 as `encore`, a direct run finds v1** and fails ("the Encore runtime in the Encore installation ... is v1.x, but this @encore.dev/sdk was built for v2..."). Use `encore test`, or put a directory first on `PATH` with an `encore` symlink to `encore-beta`. Go service tests run through `encore test`.

## Isolation: per test

- **Every test** starts from freshly provisioned resources: a migrated database with only the rows migrations insert, empty buckets and Redis databases, its own topics. Nothing one test writes is seen by another, so tests run in any order and in parallel without cleanup.
- Resources are provisioned on a test's first use and released when it ends. **Using a resource outside a test** (module top level, `beforeAll`, a session-scoped pytest fixture, `TestMain`) **throws**, because no test would see the writes. Seed in `beforeEach` or with a fixture.
- **Fixtures** save a starting state: a setup function runs once per test run (across files and processes), and each test that loads the fixture gets its own copy. Fixtures can extend each other and are cached across runs while the source is unchanged (ones that touch Redis are rebuilt each run).
- Concurrent tests in one process need to be told apart where the runner can't (TS `scoped()`, Go `encoretest.Begin(t)`, Rust's thread/runtime association, Python `with testing.current():` on threads you start).
- The first test in a process waits for provisioning; under load that can pass a 5-second default timeout. Raise the runner's timeout rather than retrying.

## Secrets, config, other services, Pub/Sub, cron

- **Secrets** come from the committed `secrets.test.toml` at the app root (fake values), then your gitignored `secrets.test.user.toml`. **Config** uses `<name>.test.config.toml` over the base, never `*.user.config.*`. Override for one test with `setSecret`/`setConfig` (`set_secret`/`set_config`, `SetSecret`/`SetConfig`); not in system tests.
- **Other services don't run.** Their clients resolve, but calls answer `501` with `"service calls are not available under encore test: ... Mock the client for \"orders\""`. Mock the call, or test the flow as a system test.
- **Pub/Sub:** publishing records the message. Read them with `published(topic)` and run a subscription's handler on them with `deliver(subscription)`, which applies its filter and decoding and returns how many it handled; messages the handler publishes back are delivered in the same call. A failing message stays pending for the next `deliver` with a higher delivery attempt. No retries, ack deadlines or dead letters.
- **Cron:** not scheduled in tests. Call the handler, or request its route in a system test.

## System tests

```
systest/
  encore.systest.json      {} is enough
  package.json / go.mod / pyproject.toml / Cargo.toml
  checkout.test.ts
```

`encore.systest.json` keys, all optional: `name` (default: the directory's), `lang` (default: the nearest project file's), `test`, `clients` (services to generate clients for; default all), `gateways` (gateway clients; default all), `start` (services started before tests; others start on first call), `data` (`"per-test"`, the default, or `"shared"` to test what the app does outside any request, such as a Worker's loop). Unlike a service's, a suite's `test` still takes a `type`: `{ "type": "custom", "cmd": ["npx", "vitest", "run"] }` (a bare `cmd` fails with ENC0064).

- Each test's data is isolated as in service tests, and every request and message the test causes carries its test ID, so services work on that test's copy.
- Wait for asynchronous work with `settled()` instead of `deliver()`. `telemetry()` returns what the test caused (requests, queries, publishes, deliveries, errors, `shape()` for snapshotting the flow); a failed test prints that tree.
- Reach a gateway or frontend with a custom client via `url(name)` and `headers()`. The URL has a path (`http://127.0.0.1:52886/api`): append to it, don't resolve `/path` against it.
- `browser()` starts a headless Chromium (the `browser/chromium` component, downloaded on first use) for Playwright, Puppeteer, chromedp or chromiumoxide; pages reach the app under the test's data and are recorded (`record: "failed" | "all" | "off"`, or `ENCORE_TEST_RECORD`).
- Run with `encore test` (`-s 'kind(suite)'` for suites only) or the runner inside the suite directory. Traces: `encore trace list --test`.

**One-off checks without files:** the `encore` MCP server's `validate` tool runs a temporary system test file (`code`, `lang`, `data`, TS `runner`) against the app and returns each test's result, trace ID and browser recordings, without touching the project. `validation_get` polls longer runs.

## Reports

`--report-dir DIR` writes `DIR/manifest.json`, `DIR/<service>/junit.xml` and, with `--coverage`, a merged `DIR/coverage.lcov`. Go and Python report through Encore's runners; a TypeScript test script must write them where `ENCORE_TEST_REPORT_DIR` says (`ENCORE_TEST_COVERAGE=1` when coverage is wanted); Rust and custom commands don't report yet. The manifest says when a service wrote nothing. Encore Cloud runs tests this way during a deploy.

## Scripts against local infrastructure

`encore exec` runs a command against the app's local run (opening it if needed): it shares the run's databases, buckets, Pub/Sub and Redis, and can call services, which start on demand. For seeds, one-off scripts and REPLs:

```bash
encore exec node scripts/seed.ts
encore exec -- uv run python manage.py migrate
```
