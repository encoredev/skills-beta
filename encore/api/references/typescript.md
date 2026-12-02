# Encore's API framework in TypeScript

Package: `@encore.dev/framework` (v1 and early betas called it `@encore.dev/api`), with `@encore.dev/sdk` and `@opentelemetry/api` as peers. Pin both Encore packages to the CLI's version:

```bash
bun add @encore.dev/framework@2.0.0-beta.18 @encore.dev/sdk@2.0.0-beta.18 @opentelemetry/api
```

Encore generates the service's entry (`node_modules/.encore/<service>/entry.ts`) and runs it with Bun under `encore run`. The deployed image runs the bundle on Node unless `"runtime": "bun"` (see `encore-beta-service`). The entry imports the service's `index.ts` and **only the modules that declare endpoints**. A subscription or cron job declared in a module nothing imports never starts: declare it in an endpoint module or a module one imports.

## Endpoints

```typescript
import { api, APIError, type Header, type Query, type Min, type Max } from "@encore.dev/framework";

interface ListParams {
  id: number & Min<1>;                          // the path's :id
  limit?: Query<number> & Min<1> & Max<100>;
  locale?: Header<"Accept-Language">;
}

export const get = api(
  { method: "GET", path: "/users/:id", tags: ["auth"] },
  async (p: ListParams): Promise<User> => {
    const user = await find(p.id);
    if (!user) throw APIError.notFound("no such user");
    return user;
  },
);

export const prune = api({ method: "POST", path: "/users/prune" }, async (): Promise<void> => { /* ... */ });
```

```json
"api": { "expose": [{ "gateway": "api", "path": "/users/{id}" }] }
```

- Every endpoint is private until an `api.expose` rule in `encore.service.json` routes it (`prune` above stays internal). `expose: true` is refused (ENC0028): there's no default gateway.
- Options must be literals: `method` (one, a list or `"*"`; by default POST with a request, GET and POST without, every method for a raw endpoint), `path` (`:id` or `{id}`, last segment `{*rest}` or `*rest`; by default `/<service>.<endpoint>`), `tags`, `sensitive` (kept out of traces), `bodyLimit` (bytes, 2 MiB by default, `null` for none). A method the route doesn't take answers 404; HEAD falls back to GET.
- Request fields that aren't path, `Query`, `Header` or `Cookie` come from the JSON body; for GET, HEAD and DELETE they're query parameters. A request that doesn't decode or validate answers 400 `invalid_argument` naming the field (`the path parameter "id": must be at least 1`); body members the request type doesn't declare are dropped, not refused. `Date` fields arrive as `Date`s. Validation types: `Min`, `Max`, `MinLen`, `MaxLen`, `IsEmail`, `IsURL`, `StartsWith`, `EndsWith`, `MatchesRegexp`.
- Response fields typed `Header<>`, `Cookie<>` or `HttpStatus` become headers, cookies and the status. A handler returning nothing answers 200 with no body. A thrown `APIError` answers with its code's status and `{ code, message, details }` (`.withDetails({...})`); any other error, a `CallError` from a service call included, answers 500 `internal`, logged and not sent.

## Raw endpoints

```typescript
import { api, currentRequest } from "@encore.dev/framework";

export const upload = api.raw(
  { tags: ["auth"], method: "PUT", path: "/files/:id" },
  async (req, resp) => {
    const meta = currentRequest();
    const id = meta?.pathParams.id;
    // ... read req, write resp
    resp.end();
  },
);
```

- **Raw endpoints' bodies are limited as they arrive:** past `bodyLimit` (2 MiB by default), Encore answers 400 `invalid_argument` itself, and the handler's read of the body then fails. A handler that answers its own errors should check `resp.headersSent` first.
- The handler must return `void`/`Promise<void>`: write `resp.end(); return;`, not `return resp.end()`, or it doesn't type-check.
- `currentRequest()` from `@encore.dev/framework` describes the API call (`pathParams`, `headers`, `api.tags`, `middlewareData`). `@encore.dev/sdk` has no `currentRequest()`; Pub/Sub handlers get the details on their message.

## Streams

```typescript
import { api, type Query } from "@encore.dev/framework";

interface Handshake { room: string; name: Query<string> }   // a GET request: path, Query, Header, Cookie
interface Post { text: string }
interface Said { from: string; text: string }

export const chat = api.streamInOut<Handshake, Post, Said>(
  { path: "/chat/:room", tags: ["auth"] },
  async (handshake, stream) => {
    for await (const msg of stream) {                         // ends when the client disconnects
      await stream.send({ from: handshake.name, text: msg.text });
    }
  },
);

export const feed = api.streamOut<Said>({ path: "/feed" }, async (stream) => { /* stream.send(...) */ });

export const sum = api.streamIn<{ n?: number; done?: boolean }, { total: number }>({ path: "/sum" }, async (stream) => {
  let total = 0;
  for await (const msg of stream) {
    if (msg.done) break;                                       // a WebSocket can't be closed one way: the client says it's done
    total += msg.n ?? 0;
  }
  return { total };                                            // sent as the last message
});
```

- A `streamIn` client can't close its side and still read the response, so end the messages with one that says so (`done` above).
- `streamIn<A, B>` with a one-parameter handler is messages and response; with `(handshake, stream)` it's handshake and messages. Annotate the handler's parameters when it takes two.
- Stream options are `path`, `tags`, `sensitive`: no `method` or `bodyLimit`.
- `stream.recv()` rejects once the stream is closed; `send` may be called from outside the handler while it runs (to broadcast, keep the streams in a set and remove them when the handler returns). `stream.close()` closes it as returning does.
- Expose the path like any route: `{"gateway": "api", "path": "/chat/{room}"}`.

## Serving files or a single-page app

There's no `api.static`. Serve files from a raw catch-all, plus `/`, which the wildcard doesn't match. Other services' more specific routes still win.

```typescript
export const assets = api.raw({ method: ["GET", "HEAD"], path: "/{*path}" }, serveFile);
export const home = api.raw({ method: ["GET", "HEAD"], path: "/" }, serveFile);
```

Expose both: `{"gateway": "api", "path": "/{*rest}"}` and `{"gateway": "api", "path": "/"}`. `serveFile` maps the URL to a file under the build folder (guard against `..`), sets the content type, and answers `index.html` with 200 for app routes. The deploy build bundles code only, so files next to the service aren't deployed: see "Deploy builds" in `encore-beta-service`'s TypeScript reference.

## Middleware and auth

There's no auth handler. Tag endpoints and authenticate in middleware, which the service's `index.ts` installs:

```typescript
// lib/auth.ts, shared by the services
import { APIError, currentRequest, middleware } from "@encore.dev/framework";

export interface AuthData { userID: string }

export function authMiddleware(identify: (headers: Record<string, string | string[]>) => Promise<AuthData | null>) {
  return middleware(async (req, next) => {
    const tags = req.requestMeta.api.tags;
    const required = tags.includes("auth");
    if (!required && !tags.includes("optional-auth")) return next(req);
    const data = await identify(req.requestMeta.headers).catch((err) => { if (required) throw err; return null; });
    if (!data && required) throw APIError.unauthenticated("not signed in");
    if (data) req.data.auth = data;          // read back via currentRequest().middlewareData
    return next(req);
  });
}

export const getAuthData = () => (currentRequest()?.middlewareData?.auth as AuthData | undefined) ?? null;
```

```typescript
// users/index.ts
import { Service } from "@encore.dev/framework";
import { authMiddleware } from "../lib/auth";
export default new Service({ middlewares: [authMiddleware(identify)] });
```

- `middleware({ target: { expose, isRaw, isStream, tags } }, fn)` limits which endpoints it runs for (`expose: true` matches endpoints a gateway routes). On a stream, `req.stream` is the stream; the connection is upgraded when the handler is called or middleware uses the stream, so what middleware throws before that is an HTTP response. A middleware can answer by throwing `APIError` or returning `new HandlerResponse(payload)`; after `next()` it can set `resp.header` and `resp.status`.
- To authenticate once for every service, use gateway Middleware instead: a service with `"gateway": {}` verifies the token and sets a Request Context field (`@encore.dev/sdk/reqctx`) that every service behind it reads with `field.get()`, and that service calls forward. See `encore-beta-service`'s TypeScript reference.
- Otherwise, if one service owns sessions (say `auth`), give it a private endpoint that takes the cookie or `Authorization` header and returns the caller (mark it `sensitive: true`), and have the other services' `identify` call it.
- v1 carried auth across service calls; v2 carries Request Context fields, not middleware data. To call another service as the same user, use a Request Context field or pass on the `Cookie`/`Authorization` headers.

## Calling other services

List the target in the caller's `encore.service.json` (`"clients": ["users"]`). `encore run` writes a client named `api` into the caller's `encore_gen/clients/`; `encore gen clients` regenerates it. Calls forward the trace and Request Context and reach private endpoints.

```typescript
import { users } from "./encore_gen/clients/index.js";
import { CallError, unlessNotFound } from "@encore.dev/sdk/services";

const user = await users.api.get(1, { limit: 10, acceptLanguage: "en" }); // path params, then the body, then query/header options
const maybe = await unlessNotFound(users.api.get(2, {}));          // undefined on not_found

try {
  await users.api.prune();
} catch (err) {
  if (err instanceof CallError && err.code === "permission_denied") { /* ... */ }
}
```

- Arguments are positional: path parameters, then the request body, then an options object holding query and header parameters (by their names on the wire, camelCased: `Accept-Language` is `acceptLanguage`; required ones make the object required) and call settings (`timeout`, `signal`, `headers`). `new users.api.Client({ ... })` holds settings for every call. Check the generated module for exact names.
- The endpoint's `APIError` arrives as a `CallError` with the same `code`, `message` and `details`. Rethrowing it from your own endpoint answers 500 unless you convert it: `throw new APIError(err.code, err.message)`.
- Left out of clients: raw endpoints, cookies, and response headers, cookies and status. Responses arrive as JSON, so `Date` fields are strings.
- Streams connect and resolve once connected. Under Node they need the `ws` package (`npm install ws`; Bun has its own). The client's direction is the reverse of the endpoint's: `streamInOut` gives a `StreamInOut` (`send`, `recv`, `for await`, `close`), `streamOut` a `StreamIn` (`recv`, `for await`, `close`), `streamIn` a `StreamOut` (`send`, `response()`, `close`). A `timeout` limits connecting only; abort the `signal` or `close()` to end it. A refused handshake or the endpoint's error rejects with `CallError`; only a normal close ends iteration without one (a shutting-down service gives `unavailable`).

```typescript
const chat = await rooms.api.chat("lobby", { name: "ada" }); // "rooms" in clients
await chat.send({ text: "hi" });
for await (const msg of chat) console.log(msg.text);
```

A frontend reaches the same endpoints through the Gateway Client of a gateway that exposes them (`@encore.dev/frontend`), including streams; there a failed stream is a `StreamError` (`code` is `unavailable` when the browser doesn't say why a handshake was refused).

## Testing

An endpoint value is callable as its handler: `await get({ id: 1 })`. Under `encore test` only the service under test runs, and calls to other services answer 501: for code that calls another service, mock the call or have the helper invoke the target endpoint in-process in tests. Middleware doesn't run on direct calls: set the caller in tests some other way (e.g. an `AsyncLocalStorage` that `getAuthData()` checks first). **Neither does request validation:** `Min`, `IsEmail` and the other validation types are checked when Encore decodes an HTTP request, so a direct call with an invalid request reaches the handler. Test validation over HTTP (`encore check`), not with direct calls. A stream endpoint called directly takes a stream object the test writes (`StreamIn`, `StreamOut` and `StreamInOut` are interfaces): an async iterable with `recv`, and `send`/`close` that record messages. See `encore-beta-testing` for running the suite.
