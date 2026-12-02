---
name: encore-beta-service
description: Add or configure a service in an Encore v2 (beta) app with `encore.service.json`, in TypeScript, Python, Go or Rust. Covers the process keys (`entry`/`package`/`module`/`bin`, `dev`, `build`, `start`, `test`, `workers`), `api.specs` and `api.expose`, gateways (`encore.gateway.json`) and CORS, local URLs, listening on `ENCORE_LISTEN_ADDR`, startup and graceful shutdown, calling other services, and generated clients.
when_to_use: >-
  User is working in an Encore v2 app (has `encore.app.json`, `encore.service.json`, `@encore.dev/sdk`, `encore-dev`, `sdk.encore.dev/v2` or the `encore` Rust crate) and wants to add a service, wire an existing Express/Hono/Fastify/Next.js/FastAPI/Django/Flask/net/http/Axum server into Encore, make routes public, add a gateway, call another service, add a worker, or fix a service that won't start or isn't reachable. Trigger phrases: "add a service", "encore.service.json", "expose", "api.expose", "encore.gateway.json", "gateway", "CORS", "ENCORE_LISTEN_ADDR", "call another service", "clients", "generated client", "gateway returns 404", "worker", "encore.run", "encore.Run". SKIP for v1 apps (`encore.app` + `encore.service.ts`, or Go `//encore:api` packages with no `encore.service.json`): use the stable Encore skills.
---

# Encore v2 services

CLI commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`).

In Encore v2, each service is an ordinary server in the framework of your choice; Encore starts it, routes to it, provisions what it declares, and deploys it. Keep the app's existing framework, routes and conventions. TypeScript and Go services can instead use Encore's own API framework (`"type": "encore-api"`, see `encore-beta-api`), where Encore generates the server from `api()` declarations, as in v1.

After reading this, **read `references/<lang>.md`** for the service's language (`typescript`, `python`, `go`, `rust`: the `lang` field in its manifest). It covers installing the SDK at the right version, the process keys, startup, shutdown and service calls in that language.

## The manifests

- `encore.app.json` at the app root (HuJSON: comments and trailing commas allowed). Keys include `id` (written by `encore cloud link`), `api.protos` (shared proto import roots) and policies (`encore policy`). Everything else is per service or gateway. v2 refuses a v1 `encore.app` file.
- `encore.service.json` (strict JSON) in each service directory. Every file under that directory belongs to the service. Services can't nest.
- `encore.gateway.json` declares a gateway (below). `encore.frontend.json` declares a static frontend.

```json
{
  "name": "users",
  "lang": "typescript",
  "description": "Signs users up and manages their profiles.",
  "entry": "src/server.ts",
  "api": {
    "specs": [{ "type": "http", "prefix": "/users" }],
    "expose": [{ "gateway": "api", "path": "/users/{*rest}" }]
  },
  "clients": ["billing"]
}
```

| Key | Notes |
|---|---|
| `name` | Lowercase DNS label: letters, digits and `-`, starting with a letter (`user-events`). Unique across services, gateways and frontends. `all` and `shared` are reserved. |
| `lang` | `typescript`, `python`, `go` or `rust`. Decides every default below. |
| `type` | `"encore-api"` for a service written with Encore's API framework (TS and Go, `encore-beta-api`). Absent otherwise. |
| target | The code the process runs: `entry` (TS file), `package` (Go main package), `module` (Python, run as `python -m`), `bin` (Rust binary). Omitted: the language default. |
| `args` | Extra arguments for the process. |
| `dev` | How `encore run` starts it, when the default doesn't fit: `{"cmd": [...]}`, TS also `{"script": "dev"}`. Takes `before`/`after` hooks (shell command strings). |
| `build` | Deploy build: the language's build unless `cmd` (TS also `script`) replaces it. `before`/`after` hooks, `docker.base_image`, TS bundle options. |
| `start` | The command a release image starts with. Needed when `build` is a `cmd` or `script`. |
| `test` | How `encore test` runs its tests: the language's runner unless `cmd` (TS also `script`; Go `packages`). Hooks too. |
| `api` | `{ "specs": [...], "expose": [...] }`, or `false` for a service with no main process (workers only). |
| `clients` | Services it calls through generated clients. |
| `workers` | Long-running processes that serve no requests (below). |
| `frontend` | Marks a service hosting a web frontend (Next.js, Remix). `{ "gateways": ["api"] }` lists the gateways it calls. |
| `gateway` | Marks a service hosting a gateway with Middleware (below). |
| `tags`, `runtime` (TS: `node`/`bun`) | |

Old keys are refused with a message saying what replaced them: `run` is `dev` (and `"run": "none"` is `"api": false`), `dependencies` is `clients`, `docker` is `build.docker.base_image` plus `start`, an `api` array is `api.specs`, and `expose` on a spec is an `api.expose` rule.

Each service is its own process and package, with its own dependencies and lockfile. Services in one app can use different languages and share infrastructure such as Pub/Sub topics.

## Listening

Encore passes the address in `ENCORE_LISTEN_ADDR` as `host:port`. **Bind to it; never hardcode a port.** Falling back to a fixed address when it's unset keeps the service runnable outside Encore. Go's `encore.Run` and Python's `encore.run` do this for you.

## `api.specs`: what the service serves

```json
"specs": [
  { "type": "http", "prefix": "/webhooks", "methods": ["POST"] },
  { "type": "http", "prefix": "/", "name": "web" },
  { "type": "openapi", "spec": "openapi.yaml" },
  { "type": "graphql", "schema": "schema.graphql" },
  { "type": "grpc", "protos": "proto" }
]
```

- `http`: everything at or below `prefix`, **forwarded with the prefix included**. A service with `"prefix": "/notes"` serves routes like `/notes/123`, not `/123`. `name` defaults to the prefix's last segment; set it for `/` or a segment with `-` or `.` (an identifier: `[A-Za-z_][A-Za-z0-9_]*`).
- `openapi` (every operation needs an `operationId`), `graphql` (mounted at `/graphql` unless `path`), `grpc` (optional `services` list): Encore learns the endpoints, names them in traces, and generates clients.
- `"sensitive": true` (on `http` and `graphql`) keeps headers and bodies out of traces.
- A spec exposes nothing by itself.

## `api.expose`: routes on a gateway

**Endpoints are private unless an expose rule routes them.** Each rule names its `gateway` and one of:

```json
"expose": [
  { "gateway": "api", "path": "/users/{id}" },
  { "gateway": "api", "path": "/web/{*rest}" },
  { "gateway": "api", "src": "/api/posts/{id}", "dst": "/posts/{id}" },
  { "gateway": "api", "grpc": ["shop.v1.ProductService", "shop.v1.OrderService.Get"] }
]
```

- `path`: requests matching the template go to the service at the same path. `{name}` is one segment, a final `{*rest}` the remainder, which **doesn't match the bare prefix**: expose a `/web` prefix with both `"/web"` and `"/web/{*rest}"`, and `/` with `"/{*rest}"`.
- `src`/`dst`: a rewrite; `dst` only uses parameters `src` binds.
- `grpc`: fully qualified services or methods from the service's protos.
- Every method is routed. Two services on the same path of one gateway conflict (ENC0029).
- **Exposure is routing, not authorization.** Other services and the local app port reach unexposed endpoints too. Authenticate in handlers (or gateway Middleware), and keep cron and internal routes out of public rules.

## Gateways

There is **no default gateway**: nothing is reachable from outside until one is declared. A stock gateway is a strict-JSON file in a directory of its own, e.g. `gateway/encore.gateway.json`:

```json
{
  "name": "api",
  "cors": {
    "allow_origins_with_credentials": ["https://app.example.com"],
    "local": { "allow_origins_with_credentials": ["http://localhost:5173"] }
  }
}
```

- A gateway owns its directory: it may share a service's directory, but not sit in a parent or subdirectory of one (ENC0020). With a service at the app root, put the gateway in its own subdirectory, never the root.
- `"default": true` is refused: every expose rule names its gateway (`expose: true` and a bare Go `expose` fail with ENC0028).
- A gateway's own `expose` list takes the same rules, naming `service` instead of `gateway`.
- CORS keys are snake_case (kebab-case fails with ENC0025). Without `cors`, any origin may call without credentials and none with them; `encore run` also allows loopback and the run's own interface. `allow_origins_with_credentials` refuses `"*"` and `{"unsafe": "*"}` (single-`*` patterns like `https://*.example.com` work). `allow_origins_without_credentials` (omit for any origin), `allow_headers`, `expose_headers`, `local` (origins for `encore run` only, plus `allow_private_network_access`), or `"cors": false` to let the service answer CORS itself. Frontends that list the gateway in their `gateways` get their origins allowed with credentials.
- v1's `global_cors` in `encore.app.json` has no effect (ENC0047).

**Gateway with code.** A service with a `"gateway": {}` section (same options as `encore.gateway.json` minus `name`) hosts a gateway named after it, and serves Middleware (TS, Python, Go, Rust SDKs) that authenticate public requests and set Request Context fields. Services route through it with `{"gateway": "<that service>", ...}` rules. See the reference.

Services read gateway URLs with `url("api")` from the SDK's `gateways` module (`appMeta()` also lists them). A public domain that differs from the gateway's URL belongs in config (`encore-beta-config`).

## Local URLs

`encore run` serves the whole app on one port (4000 by default; `encore status` shows it), by component name:

- `http://localhost:4000/<name>/<path>` or `http://<name>.localhost:4000/<path>`. The `/<name>` segment is stripped: a service with prefix `/web` serving `/web/todos` is at `localhost:4000/web/web/todos` (or `web.localhost:4000/web/todos`).
- A gateway answers only exposed routes; a service answers all its endpoints. `/` lists every component.
- The app port has no authentication. Keep it on loopback (the default).

## Workers

Long-running processes that belong to a service and serve no requests (queue consumers, schedulers):

```json
"workers": {
  "indexer": { "entry": "worker.ts", "instances": "one", "shutdown_timeout": "30s" }
}
```

Each takes the main process's keys (its target, `args`, `dev`, `start`) plus `description`, `instances` (`"any"` or `"one"`, never two at once) and `shutdown_timeout`. A service with only workers sets `"api": false`.

## Declaring infrastructure (all languages)

Encore finds resources by parsing source, so:

- Declare them at module/package scope, with literal names and options, in a module the service imports at startup.
- Resources belong to the service whose directory holds the declaration. Encore grants each service only the access its code uses.
- Use a resource by calling methods on its declared variable (or an import of it). Don't alias it, store its methods or pass it to a function; pass a handle such as `db.read()` or a typed reference instead.
- To use a resource another service declares, possibly in another language, bind it by name (`Topic.named(...)`, `Database.named(...)` and equivalents) rather than importing that service's code.

## Calling other services

Use the SDK's service client, not a plain HTTP client: it resolves the base URL per environment, reaches unexposed endpoints, and propagates the trace and Request Context (never to external hosts). TS `client("orders").fetch(...)`, Python `encore.services.httpx.client("orders")`, Go `services.NewClient("orders")`, Rust `encore::services::client("orders")`. The name is a string literal, passed directly (ENC0038).

List a target in the caller's `"clients": ["orders"]` to get typed clients in the caller's `encore_gen/clients/` (one module per API entry: `orders.openapi.getOrder(...)`). `encore run` keeps them current; `encore gen clients` regenerates. Failed calls raise the SDK's `CallError`. Clients exist for `openapi`, `graphql` and `grpc` specs, and for `encore-api` services (named `api`: `users.api.get(1)`, Go package `usersapi`, streams included in TypeScript and Go; see `encore-beta-api`). Under `encore test` calls to other services answer 501: mock them. Don't edit `encore_gen/` or `.encore/`.

## Adding a service

Prefer a template; it writes the manifest, pins the SDK and installs dependencies:

```bash
encore service new --ui plain                          # list templates (non-interactive)
encore service new api --template typescript-fastify --ui plain
```

Templates create no gateway and no expose rules: add both to make routes public. See `encore-beta-create-app` for the template list. By hand, write `encore.service.json`, add the SDK at the CLI's version, and bind to `ENCORE_LISTEN_ADDR`.

## Inspect

```bash
encore service list
encore status                       # what's running, where, and what's wrong
encore debug meta --format json     # every service, API and resource the parser found
encore explain ENC0028              # what an error code means
```

Then verify with `encore check` (see `encore-beta-run`). It needs a gateway: in an app without one it times out waiting for the app to become ready.
