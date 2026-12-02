---
name: encore-beta-code-review
description: Review Encore v2 (beta) code in TypeScript, Python, Go or Rust for the mistakes that break static discovery, permissions, startup or correctness. A checklist covering resource declarations, handles, manifests, gateways and exposure, listening, subscriptions, service calls, SQL, secrets and leftover v1 or pre-beta.17 APIs.
when_to_use: >-
  User is reviewing a PR or auditing code in an Encore v2 app, or a change parses or deploys but misbehaves. Also use as a self-check before declaring Encore v2 work done. Trigger phrases: "review", "audit", "PR", "before merge", "anti-patterns", "best practices", "check my Encore code". SKIP for v1 apps.
---

# Reviewing Encore v2 code

Run `encore debug meta --format json` (as `encore-beta` unless `encore version` reports 2.x) to see what the parser found, `encore policy check` if the app declares policies, and `encore check` for behavior (a status of 400 or above fails a request unless `--no-fail`). Then go through the list. Language details are in each topic skill's `references/<lang>.md`.

## Discovery (parse errors or missing resources)

- [ ] Every resource (database, topic, subscription, bucket, Redis, ClickHouse, cron job, secret, config, metric) is declared at **module/package scope**, never inside a function, class, conditional or loop.
- [ ] Names and options are **literals**. Computed subscription options are silently ignored.
- [ ] Resources aren't aliased (`other = db`), stored-method (`q = db.query`), returned or passed to functions. Helpers get a **handle/reference** (`db.read()`, `bucket.ref<Uploader>()`, `sessions.write()`, `metric.ref()`).
- [ ] Redis commands are called on their group in one expression (`cache.string.get(...)`).
- [ ] Resources from another service are bound by name (`Topic.named(...)`), not imported from that service's internals.
- [ ] Declarations live in modules the service imports at startup (subscriptions especially). An API framework service's generated entry imports only `index.ts` and modules that declare endpoints.
- [ ] Service clients and URL lookups (`client("x")`, `services.NewClient("x")`, `gateways.url("api")`) take a string literal and are called directly (ENC0038).
- [ ] TS subscription callbacks are properties (`decode: (d) => ...`), not method shorthand.
- [ ] Python `Secret[str]("X")`/`Config[T]("x")` carry the type argument on the constructor.

## Manifests and startup

- [ ] `encore.app.json` (not `encore.app`) at the root; each service has a strict-JSON `encore.service.json` with `name` (lowercase, `-` allowed, not `all`/`shared`) and `lang`.
- [ ] No pre-beta.17 keys: `run` (now `dev`), `dependencies` (now `clients`), `docker` (now `build.docker.base_image` + `start`), an `api` array (now `api.specs`), `expose` on a spec (now `api.expose` rules), `"default": true` on a gateway. The parser refuses each.
- [ ] Process keys match the real start command: `entry`/`package`/`module`/`bin`, or `dev.cmd`/`dev.script`. A `build.cmd` or `build.script` has a `start`.
- [ ] The server binds to `ENCORE_LISTEN_ADDR`, with no hardcoded port.
- [ ] Routes include the service's `prefix`.
- [ ] SDK versions pinned to the CLI version (`@encore.dev/sdk`, `@encore.dev/framework`, `encore-dev`, `sdk.encore.dev/v2`, `framework.encore.dev/v2`).
- [ ] TS imports `@encore.dev/sdk` with `import`, never `require()` (ENC0046: the resources it declares or uses aren't found or granted).
- [ ] Incoming trace and Request Context are extracted: TS `instrumentHTTP` around the listener, Go `encore.Run`/`encore.Serve` or `tracing.Middleware`, Python `encore.run` or `encore.server.asgi.Middleware`.
- [ ] Subscriptions are started: Python `encore.run(app)` or `await encore.start()`, Go `encore.Run`/`Serve` or `encore.Start()`, Rust `#[encore::pubsub::register]` + `encore::initialize()`.
- [ ] Graceful shutdown kept: TS `onShutdown` drains the server (NestJS: `onShutdown(() => app.close())`, not `enableShutdownHooks()`), long work holds shutdown with `hold()`; Go uses `encore.Run`/`Serve` or registers `shutdown.OnShutdown(srv.Shutdown)`; Rust awaits `shutdown::signal()` and exits with `drained().await.code()`; no forking after `import encore`.
- [ ] Go API framework services `go get framework.encore.dev/v2/api` (a generated `main` imports it, `go mod tidy` doesn't see that).

## Gateways, exposure and security

- [ ] The app declares a gateway (`encore.gateway.json` in a directory of its own, not above or inside a service's) if anything is meant to be public. Without one nothing is reachable from outside, and `encore check` hangs.
- [ ] `api.expose` rules (or Go `expose=<gateway>`) cover only routes meant to be public. A `{*rest}` rule on a whole prefix publishes everything under it, including cron and internal routes.
- [ ] Exposure isn't treated as authorization: unexposed endpoints are reachable by every service and by the local app port. Handlers that need auth check it (framework middleware or gateway Middleware).
- [ ] Service calls use the SDK client (`client(...)`, `services.NewClient`, `encore.services.<adapter>.client`, `encore::services::client`), not plain `fetch`/`http.Get` to a URL, so trace and Request Context propagate.
- [ ] Untrusted input is validated (Zod, Pydantic, ...); type annotations alone don't validate. Pub/Sub payloads validated with a decoder where it matters.
- [ ] No secret values in code, config files, logs or a committed `secrets.user.toml`. `secrets.test.toml` holds placeholders only.
- [ ] Sensitive endpoints marked `"sensitive": true` on their spec (in the API framework, `sensitive: true` / `sensitive`), including private ones that receive cookies or tokens.
- [ ] CORS matches what the frontend needs: credentialed requests from another origin need `allow_origins_with_credentials` on the gateway (snake_case keys), or the frontend listing the gateway in its `gateways`.
- [ ] Raw endpoints (API framework `api.raw`) set a `bodyLimit` that fits what they take (2 MiB by default).

## Correctness

- [ ] SQL is parameterized (tagged templates / `$1` params). `raw` variants interpolate only trusted identifiers.
- [ ] TS transactions call `commit()` explicitly; `await using` rolls back otherwise.
- [ ] Python cursors are consumed once; early exits use `async with`.
- [ ] Migrations are new files, never edits to applied ones, and are compatible with the previous release.
- [ ] Pub/Sub handlers read `message.data` and are **idempotent**. Publishes are awaited / errors checked.
- [ ] Cron handlers are idempotent, `POST`, and their path matches the job literally.
- [ ] A generated client's `CallError` is translated, not returned as is (it becomes a 500 `internal`).
- [ ] Calls to an `encore-api` service go through its generated client (`users.api...`, `usersapi`), not hand-written `fetch` wrappers left from beta.17. Stream clients are closed when done (Go `defer s.Close()`), and a `streamIn` client marks its last message, since a WebSocket can't be half-closed.
- [ ] Stream handlers return when done (returning closes the stream) and don't leak streams kept for broadcasting.
- [ ] Redis cache entries have TTLs; nothing irreplaceable lives in a non-persistent database.
- [ ] Logs use constant messages with fields, log errors with the error object, and never include credentials.
- [ ] Metric labels are low-cardinality.
- [ ] Generated files (`encore_gen/`, `.encore/`) aren't edited or committed.

## Leftover v1 APIs

- [ ] No `encore.dev/...` imports in TypeScript (v2 is `@encore.dev/sdk/...`), no `authHandler`, `~encore/clients`, `encore.service.ts`, `SQLDatabase`, `CacheCluster`, `CronJob({ endpoint })`, `sharedSecret()`/`globalSecret()` (now `secret("X", { scope: "shared" })`), `.secrets.local.cue`. `api(...)`, `APIError`, `Query<>` and `middleware()` are fine from `@encore.dev/framework` (not the old `@encore.dev/api`) in a service with `"type": "encore-api"`, and nowhere else; `expose: true` on `api()` is refused (ENC0028).
- [ ] Go `//encore:api` only on exported methods in `"type": "encore-api"` services, with `expose=<gateway>`; no `//encore:service`, `//encore:authhandler`, `//encore:middleware`, `public`/`auth` options, `encore.dev` imports, the unversioned `sdk.encore.dev`/`api.encore.dev` modules, or `beta/errs` (errors are `framework.encore.dev/v2/errs`).
