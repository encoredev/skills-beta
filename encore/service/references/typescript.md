# TypeScript services

## Install the SDK

Pin `@encore.dev/sdk` to the CLI's version. The SDK loads the native runtime that ships with the CLI, so a mismatch fails at startup:

```bash
encore version                        # e.g. 2.0.0-beta.18
bun add @encore.dev/sdk@2.0.0-beta.18 # or npm/pnpm/yarn, matching the service's lockfile
```

`encore service new` pins it for you. `@opentelemetry/api` is a peer dependency, needed for tracing. On a fresh checkout `encore run` and `encore test` install a service's packages when none are installed (with `build.install` if set), so tests also pass in Encore Cloud's build.

Import the SDK as an ES module. Encore finds resources and what each service uses from `import`s of `@encore.dev/sdk`; through `require()` they get no access and fail at runtime (warning ENC0046). A CommonJS file must become `.mjs` or `"type": "module"`.

## Starting the process

TypeScript has no single startup convention, so the manifest names one:

```jsonc
"entry": "src/server.ts"                              // runs `node src/server.ts` (or bun with "runtime": "bun"); also what the deploy build bundles
"dev": { "script": "start" }                          // a package.json script, through the lockfile's package manager
"dev": { "cmd": ["bun", "run", "index.ts"] }          // a command as given (what the templates use)
"dev": { "cmd": ["node", "dist/main.js"], "before": "npx tsc -p ." }  // `before` runs to completion first, each start
```

`runtime` (`"node"`, the default, or `"bun"`) is top level: it's what runs `entry` locally and what the release image runs. Use the runtime the service already uses. A service with neither `entry` nor `dev` gets a stub that serves nothing (or, with `"type": "encore-api"`, the entry Encore generates).

## Server

Keep the framework (Express, Hono, Fastify, Next.js, `Bun.serve`). Listen on `ENCORE_LISTEN_ADDR`, wrap the listener with `instrumentHTTP` so incoming trace and Request Context reach handlers (and service calls they make), and drain on shutdown:

```typescript
import express from "express";
import { createServer } from "node:http";
import { onShutdown } from "@encore.dev/sdk/shutdown";
import { instrumentHTTP } from "@encore.dev/sdk/tracing/node";

const app = express();
// ... routes ...

const addr = process.env.ENCORE_LISTEN_ADDR ?? "127.0.0.1:3000";
const i = addr.lastIndexOf(":");
const server = createServer(instrumentHTTP(app));
server.listen(Number(addr.slice(i + 1)), addr.slice(0, i));

onShutdown(() => new Promise<void>((resolve) => server.close(() => resolve())));
```

- Fastify: `Fastify({ serverFactory: (handler) => createServer(instrumentHTTP(handler)) })`.
- Fetch handlers (Hono, `Bun.serve`): `instrumentHTTP` from `@encore.dev/sdk/tracing` wraps `(request) => Response`:

```typescript
import { instrumentHTTP } from "@encore.dev/sdk/tracing";

const addr = process.env.ENCORE_LISTEN_ADDR ?? "127.0.0.1:3000";
const i = addr.lastIndexOf(":");
Bun.serve({ hostname: addr.slice(0, i), port: Number(addr.slice(i + 1)), fetch: instrumentHTTP(app.fetch) });
```

On `SIGTERM`/`SIGINT`, Encore stops taking Pub/Sub messages, waits for in-flight handlers, `onShutdown` callbacks and holds, closes its resources, flushes telemetry and exits with `process.exitCode` (0 unless set) within the deadline, 1 after it. A second Ctrl-C stops waiting. Pub/Sub subscriptions start when declared, so there's no start call.

```typescript
import * as shutdown from "@encore.dev/sdk/shutdown";

shutdown.onShutdown(() => app.close()); // gets { signal, deadline }; NestJS: use this, not enableShutdownHooks()
async function processJob(job: Job) {
  using _ = shutdown.hold();          // cleanup waits until released
  await handle(job);
}
shutdown.waitUntil(flushQueue());     // a hold for a promise
shutdown.signal;                      // AbortSignal, aborts when shutdown begins
```

An app with its own signal listener and no holds is still waited for, until it exits or re-raises the signal. Connections in the app's own `pg`/Drizzle pools stay open until it closes them.

## Calling other services

```typescript
import { client } from "@encore.dev/sdk/services";

const orders = client("orders");                     // string literal, called directly, inside a service

const res = await orders.fetch("/orders/123");       // the path the target serves, prefix included
if (!res.ok) throw new Error(`orders: ${res.status}`);
```

`fetch` from `@encore.dev/sdk/services` does the same for full URLs and can be handed to any library that takes a `fetch`; `baseUrl("orders")` gives the URL alone (no trailing slash).

Generated clients, for a target with an `openapi`, `graphql` or `grpc` spec, or an `encore-api` service (its client is named `api`), listed in the caller's `"clients": ["orders"]`:

```typescript
import { orders } from "./encore_gen/clients/index.js";
import { CallError, unlessNotFound } from "@encore.dev/sdk/services";

const order = await orders.openapi.getOrder("123");             // function per operationId
const maybe = await unlessNotFound(orders.openapi.getOrder("x")); // undefined on not_found
try { await orders.openapi.deleteOrder("x"); }
catch (err) { if (err instanceof CallError && err.code === "not_found") { /* ... */ } else throw err; }

await orders.openapi.getOrder("123", { timeout: 2_000, headers: { "x-tenant": "a" } });
const slow = new orders.openapi.Client({ timeout: 10_000 });     // shared defaults; baseUrl for mocks
```

gRPC clients need `@bufbuild/protobuf`, `@connectrpc/connect` and `@connectrpc/connect-node`; messages are generated in `encore_gen/protos/`. An uncaught `CallError` in an API framework handler answers 500 `internal`: translate codes you mean to pass on.

## Gateway Middleware

A service with `"gateway": {}` and an `entry` serves only its Middleware:

```typescript
import * as gateway from "@encore.dev/sdk/gateway";
import { ErrCode, match } from "@encore.dev/sdk/gateway";
import { currentUser } from "../lib/auth";   // a reqctx field

class Auth implements gateway.Middleware {
  match = match.pathPrefix("/api");          // optional; every request by default
  async onRequest(req: gateway.Request) {
    const user = await verify(req.header("authorization"), req.signal);
    if (!user) return gateway.reject(ErrCode.Unauthenticated, "invalid token");
    req.set(currentUser, user);               // Request Context, readable downstream with currentUser.get()
  }
}

await gateway.serve(new Auth());
```

Other hooks: `onRequestBody`, `onResponse`, `onResponseBody`, `onComplete`; `gateway.respond(...)` answers with any response. Middleware only see public requests routed by that gateway.

## Metadata

```typescript
import { appMeta } from "@encore.dev/sdk";
import { url } from "@encore.dev/sdk/gateways";

appMeta().environment.type;        // "production" | "development" | "ephemeral" | "test"
appMeta().environment.cloud;       // "aws" | "gcp" | "azure" | "encore" | "local"
url("api");                        // the gateway's base URL, no trailing slash; throws if it has none here
```

`appMeta().gateways["api"]?.url` and `.origins` give the same without throwing. `url` from `@encore.dev/sdk/frontends` does the same for frontends.

## Deploy builds

The default build bundles from `entry` with Rolldown and copies the packages it can't bundle into `node_modules`. It keeps `@encore.dev/sdk`, `@encore.dev/framework`, `bun`, `@prisma/client` and packages with native addons (such as `sharp`) out of the bundle by itself. `build` takes:

```json
"build": {
  "bundle": { "external": ["pino"], "inline": ["some-package"] },
  "hoist": ["@acme/web"],
  "install": ["bun", "install", "--frozen-lockfile"],
  "before": "bun run generate",
  "docker": { "base_image": "node:26-slim" }
}
```

- `bundle.external`: imported but not bundled; the package is copied in. Use it for a package that reads files beside its code or loads modules by computed names (`__dirname is not defined`, `Cannot find module` when bundled).
- `bundle.inline`: bundle a package detected as unbundleable that works bundled. Not one that's `external`, nor `@encore.dev/sdk`, `@encore.dev/framework` or `bun`.
- `hoist`: copied into the build's `node_modules` even though no code imports it.
- `install`: the install command (default: the lockfile's package manager), or `false` when packages are already installed.
- `before`/`after`: shell commands around the build. `encore run` and `encore test` run neither.
- `script` or `cmd` replace the bundle (a `package.json` build script, or any command writing to `ENCORE_OUTPUT_DIR`); then set the top-level `start` command the image runs.
- `runtime` is top level, not in `build`. Set `"runtime": "bun"` to deploy on Bun.
- **Files next to the code aren't deployed** (a built SPA in `dist/`, templates, fonts). One way in: make the folder a workspace package (give it a `package.json`, add it to the root `workspaces` and dependencies), `hoist` it, and find it at runtime with `dirname(createRequire(import.meta.url).resolve("@acme/web/package.json"))`. Check the result with `encore build dist --services <name>`.
