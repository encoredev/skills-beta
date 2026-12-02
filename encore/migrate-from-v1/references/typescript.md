# Encore.ts v1 to v2

Install `@encore.dev/sdk` at the CLI's version and remove `encore.dev`. With Encore's API framework, also install `@encore.dev/framework` at the same version (see `encore-beta-api`).

## API mapping

| v1 (`encore.dev/...`) | v2 (`@encore.dev/sdk/...`) |
|---|---|
| `api()`, `api.raw()` | Same, from `@encore.dev/framework` (Encore's API framework), or your framework's routes with an `api.specs` entry |
| `expose: true` | An `api.expose` rule in `encore.service.json` naming the gateway (`expose: true` fails with ENC0028) |
| `api.streamIn()`, `streamOut()`, `streamInOut()` | Same, from `@encore.dev/framework`, with v1's protocol. A `streamIn` handler now needs the client to mark its last message (a WebSocket can't be half-closed) |
| `api.static()` | A raw catch-all endpoint that serves the files (see `encore-beta-api`) |
| `APIError`, `ErrCode`, `Query<T>`, `Header<T>`, validation types | Same, from `@encore.dev/framework`; otherwise your framework's errors and Zod |
| `authHandler`, `Gateway`, `getAuthData` | Middleware on endpoints tagged for auth (see `encore-beta-api`), gateway Middleware with a Request Context field, or your framework's |
| `middleware()` | Same, from `@encore.dev/framework`, or your framework's |
| `storage/sqldb`: `SQLDatabase` | `storage/postgres`: `Database` |
| `storage/objects`: `Bucket` | `storage/objects`: `Bucket` (same API; `download` resolves with `revision`/`size`, then `bytes()`) |
| `pubsub`: `Topic`, `Subscription` | `pubsub`: `Topic`, `OrderedTopic`, `Subscription` |
| `storage/cache`: `CacheCluster`, keyspaces | `storage/redis`: `Database` with Redis command groups |
| `cron`: `CronJob` with `endpoint` | `cron`: `CronJob` with `path` |
| `config`: `secret()` (app-wide) | `config`: `secret()` (per service by default; `{ scope: "shared" }` or `"global"` for app-wide) |
| (none) | `config`: `config()`, with the same `scope` option |
| `metrics`: `Counter`, `CounterGroup`, `Gauge`, `GaugeGroup` | The same plus `UpDownCounter`, `Histogram`; `scope` option |
| `log` | `log` |
| `appMeta()` from `encore.dev` | `appMeta()` from `@encore.dev/sdk`; gateway URLs from `url("api")` in `gateways` |
| `currentRequest()` from `encore.dev` | `currentRequest()` from `@encore.dev/framework` for an API call; Pub/Sub handlers read their message |
| `~encore/clients` | A generated client: `"clients": ["users"]`, then `users.api.get(id)` from `./encore_gen/clients/index.js` |
| `encore gen client` (browser) | Frontends get a generated Gateway Client (`@encore.dev/frontend`) of what a gateway exposes, API framework endpoints and streams included |

## Changes per API

Databases:

```typescript
// v1
import { SQLDatabase } from "encore.dev/storage/sqldb";
const db = new SQLDatabase("users", { migrations: "./migrations" });
// v2
import { Database } from "@encore.dev/sdk/storage/postgres";
const db = new Database("users", { migrations: "./migrations" });
```

Query methods are the same. `exec` returns `{ rowsAffected: bigint }`; transactions roll back on dispose unless you `commit()` (use `await using`); pass `db.read()`/`db.write()` to helpers; `SQLDatabase.named` becomes `Database.named`; errors are `DatabaseError` with `ErrorCode`.

Pub/Sub handlers get a message wrapper:

```typescript
// v1
handler: async (event) => { await notify(event.orderId); }
// v2
handler: async (message) => { await notify(message.data.orderId); }
```

`orderingAttribute` becomes `OrderedTopic`, with the key passed to `publish`.

Caching: no clusters, keyspaces or eviction policies; build keys yourself.

```typescript
// v1
const cluster = new CacheCluster("sessions", { evictionPolicy: "allkeys-lru" });
const sessions = new StringKeyspace<{ id: string }>(cluster, { keyPattern: "session/:id", defaultExpiry: expireIn(3600 * 1000) });
await sessions.set({ id }, token);
// v2
import { Database } from "@encore.dev/sdk/storage/redis";
const sessions = new Database("sessions");
await sessions.string.setEx(`session/${id}`, token, 3600);
```

Cron:

```typescript
// v1
const _ = new CronJob("cleanup", { every: "1h", endpoint: cleanup });
// v2: and serve POST /internal/cleanup in the framework (keep it out of expose rules)
export const cleanup = new CronJob("cleanup", { every: "1h", path: "/internal/cleanup" });
```

Secrets: v1 secrets were app-wide, so the closest match is a shared one.

```typescript
// v1
const stripeKey = secret("StripeKey");
// v2
const stripeKey = secret("StripeKey", { scope: "shared" }); // one value for every service that reads it
```

Values go in `secrets.user.toml` under `[shared]` locally, and `encore secret set StripeKey` for environments.

## Exposure

```jsonc
// v1: api({ expose: true, method: "GET", path: "/users/:id" }, ...)
// v2 users/encore.service.json, with gateway/encore.gateway.json = { "name": "api" }
{
  "name": "users",
  "lang": "typescript",
  "type": "encore-api",
  "api": { "expose": [{ "gateway": "api", "path": "/users/{id}" }] }
}
```

Expose rules use `{id}` and a final `{*rest}`, which doesn't match the bare prefix. List each exposed route, or cover a prefix with `"/users"` plus `"/users/{*rest}"` when everything under it is public.

## Porting an endpoint (Express)

```typescript
// v1
export const get = api(
  { expose: true, method: "GET", path: "/users/:id" },
  async ({ id }: { id: number }): Promise<User> => {
    const user = await db.queryRow<User>`SELECT * FROM users WHERE id = ${id}`;
    if (!user) throw APIError.notFound("user not found");
    return user;
  },
);

// v2: service "users" with "api": { "specs": [{ "type": "http", "prefix": "/users" }],
//   "expose": [{ "gateway": "api", "path": "/users/{id}" }] }
app.get("/users/:id", async (req, res) => {
  const id = Number(req.params.id);
  if (!Number.isInteger(id)) return res.status(400).json({ error: "invalid id" });
  const user = await db.queryRow<User>`SELECT * FROM users WHERE id = ${id}`;
  if (!user) return res.status(404).json({ error: "user not found" });
  res.json(user);
});
```

## Replacing `~encore/clients`

```typescript
// v1
import { users } from "~encore/clients";
const user = await users.get({ id });
// v2: "clients": ["users"] in the caller's encore.service.json
import { users } from "./encore_gen/clients/index.js";
const user = await users.api.get(id);
```

- Arguments are positional: path parameters, then the body, then an options object with query and header parameters. v1's single object of every field doesn't compile, so each call site changes.
- Errors arrive as `CallError` (`@encore.dev/sdk/services`) with the endpoint's code, where v1 threw `APIError`. Translate it before rethrowing, or the caller answers 500.
- Raw endpoints have no client function: call them with `client("users").fetch(...)` from `@encore.dev/sdk/services`.
- Stream clients need the `ws` package under Node.

## Pitfalls seen porting a real app

- **Resources passed to helpers:** `helper(db)` fails (ENC0034). Pass `db.read()` or `db.write()` and type the parameter as `Queryable` from `@encore.dev/sdk/storage/postgres`.
- **Config is read inside a service:** calling a config from shared code fails (ENC0035), even a global one. Keep the declaration shared and read it in each service.
- **Importing another service's topic:** bind it by name instead, `Topic.named<Event>("events")`, and import only its types (`import type`).
- **`appMeta().apiBaseUrl`** becomes `url("api")` from `@encore.dev/sdk/gateways` (or `appMeta().gateways["api"]?.url`). A public domain that differs from the gateway's URL belongs in config.
- **`bodyLimit` on raw endpoints** is enforced as the body arrives, as in v1, but the error differs: v1 code that caught "length limit exceeded" while reading can drop that, since Encore answers the 400 itself.
- **`auth: false`** fails with ENC0045 ("`auth` is the legacy framework's"): delete it. Replace `auth: true` with a tag such as `tags: ["auth"]` for the auth middleware (see `encore-beta-api`).
- **Test files are parsed too:** a test that passes a database to a helper (`count(db, ...)`) fails the whole app with ENC0034, like app code. Pass `db.read()`.
- **CORS:** v1's `global_cors` has no effect in v2 (warning ENC0047). Move it to the `cors` of `gateway/encore.gateway.json` (see `encore-beta-service`); its snake_case keys (`allow_origins_with_credentials`) carry over, but `{"unsafe": "*"}` and `"*"` with credentials are refused: list the origins.
- **Tests that called other services** through `~encore/clients` get 501s: mock them, or serve those endpoints in-process in tests (see `encore-beta-testing`). Direct calls skip request validation, so a v1 test expecting `invalid_argument` from a validation type now gets through to the handler.
- **Many `~encore/clients` call sites:** the generated client changes each call from `users.get({ id, limit })` to `users.api.get(id, { limit })`. Update them with the compiler's errors as the checklist; the names match the endpoints.
- **The UI's v1-generated client** (`encore gen client`) keeps working against API framework services, since paths and error JSON are unchanged.
