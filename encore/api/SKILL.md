---
name: encore-beta-api
description: Write endpoints with Encore's own API framework in an Encore v2 (beta) app, for TypeScript (`@encore.dev/framework`) and Go (`framework.encore.dev/v2/api`, `//encore:api` methods). Covers `"type": "encore-api"`, exposing endpoints on a gateway, `api()` and `api.raw()`, path, query, header and cookie parameters, validation, `APIError`, middleware and auth by tags, WebSocket streams (`api.streamIn`/`streamOut`/`streamInOut`, Go `*api.StreamInOut`), the clients Encore generates for these services, and testing endpoints.
when_to_use: >-
  User is in an Encore v2 app and wants Encore-style typed endpoints instead of a third-party framework, is porting a v1 Encore.ts or Encore.go app and wants to keep its `api()` endpoints, sees `"type": "encore-api"`, `@encore.dev/framework` or `framework.encore.dev`, or needs auth, middleware, validation or exposure for such endpoints. Trigger phrases: "api()", "@encore.dev/framework", "@encore.dev/api", "encore-api", "Encore API framework", "typed endpoint", "APIError", "Query<>", "Header<>", "middleware", "keep my v1 endpoints", "//encore:api", "framework.encore.dev", "api.Handle", "ENC0028", "keep my Encore.go endpoints", "streamInOut", "WebSocket", "streaming endpoint", "~encore/clients", "call an encore-api service". SKIP for services written with Express, Hono, Fastify, FastAPI or another framework (`encore-beta-service`), and for v1 apps (`encore.dev/api`): use the stable `encore-api` skill.
---

# Encore's API framework in v2

CLI commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`).

In v2 a service can bring its own HTTP framework, or use Encore's. With Encore's API framework you declare endpoints in code, as in v1, and Encore generates the server: no `listen`, no `api.specs` in the manifest. Encore reads the endpoints' types to route, decode, validate and document requests.

It's the shortest path for a v1 app: endpoint code moves over almost unchanged, and the error JSON (`{"code", "message", "details"}`) is the same, so existing clients keep working.

**Read `references/<lang>.md`** for the service's language. The framework exists for TypeScript (`typescript`) and Go (`go`); `"type": "encore-api"` is refused for Python and Rust, which use their own framework (`encore-beta-service`).

## Turning it on

Set `"type": "encore-api"` at the top of the service's manifest. Leave out the process keys and `api.specs`: Encore starts the service and learns its routes from the code. In Go, `main` is generated when the service root isn't a `main` package; write your own to add middleware.

```json
{
  "name": "users",
  "lang": "typescript",
  "type": "encore-api",
  "description": "Signs users up and manages their profiles.",
  "api": {
    "expose": [{ "gateway": "api", "path": "/users/{id}" }]
  }
}
```

## Exposing endpoints

Endpoints are private unless a gateway routes them, and **there is no default gateway**: the app needs an `encore.gateway.json` (`{"name": "api"}`, in a directory of its own; see `encore-beta-service`).

- **TypeScript:** add `api.expose` rules in the manifest, one per public route (`"path": "/users/{id}"`, `"/files/{*rest}"`). `expose: true` on `api()` fails with ENC0028.
- **Go:** name the gateway in the directive, `//encore:api expose=api`, or use `api.expose` rules. A bare `expose` fails with ENC0028.

Through the gateway a private route answers 404 (or falls through to a public catch-all); other services, and the service's own URL under `encore run` (`localhost:4000/<service>/...`), still reach it. Exposure is routing, not authorization: protect endpoints with middleware.

## What carries over from v1, and what doesn't

| v1 (`encore.dev/api`) | v2 API framework |
|---|---|
| `api()`, `api.raw()`, `Query`, `Header`, `Cookie`, `HttpStatus`, validation types, `APIError` | Same names, from `@encore.dev/framework` |
| `expose: true` | An `api.expose` rule in `encore.service.json` naming the gateway |
| `new Service("users")` in `encore.service.ts` | `encore.service.json` with `"type": "encore-api"`; optionally `export default new Service({ middlewares })` in the service's `index.ts` |
| `middleware()` | Same, with `target: { expose, isRaw, tags }` |
| `authHandler`, `Gateway`, `auth: true`, `getAuthData()` | None. Middleware on tagged endpoints, or gateway Middleware (see the reference) |
| `~encore/clients` | Generated clients: list the service in the caller's `"clients"` and import from its `encore_gen/clients/` (`users.api.get(1)`). Arguments are positional: path parameters, then the body, then an options object with query and header parameters |
| `api.static` | None. Serve files from a raw catch-all endpoint |
| `api.streamIn` / `streamOut` / `streamInOut` | Same, with v1's protocol (JSON messages over a WebSocket, typed handshake), so v1 clients still connect |

The table is TypeScript's. In Go, `//encore:api` stays, on exported methods with path parameters in the request struct; `beta/errs` is `framework.encore.dev/v2/errs`; there's no auth handler (`srv.Use` middleware). See the Go reference.

## Streams

`api.streamInOut`, `api.streamOut` and `api.streamIn` (Go: a method whose last parameter is `*api.StreamInOut[In, Out]`, `*api.StreamOut[Out]` or `*api.StreamIn[In]`) exchange JSON messages with the client over a WebSocket.

- The handshake is a GET request: its fields are path parameters, `Query`, `Header` or `Cookie`, decoded before the connection is upgraded, so a bad handshake gets a normal 400. A stream takes no `method` or `bodyLimit`. The handshake type may be left out.
- A message that doesn't match its type is logged and skipped. A `streamIn` handler's return value is sent as the last message; a WebSocket can't be half-closed, so the client marks its last message (`{ done: true }`) and the handler returns on it.
- The handler returning closes the stream (1000). An error closes it with 1008 (a 4xx error) or 1011, reason `<code>: <message>`. A service shutting down closes streams with 1001 and waits for handlers.
- Browsers apply no CORS to WebSockets, so the gateway does: a page from another origin connects only if the gateway's CORS policy allows that origin (with credentials when it sends cookies or `Authorization`).
- Middleware runs before the upgrade (TS: target streams with `isStream`, use `req.stream`).

## Calling these services

List the service in the caller's `"clients"`; Encore generates a client named `api` from its endpoints, in every language: `users.api.getUser(1)` in TypeScript, Python and Rust, package `usersapi` in Go. Raw endpoints, cookies and response headers/status are left out of it. Stream endpoints get a function that returns once connected (TypeScript and Go only; Python and Rust clients leave streams out). A frontend gets the same endpoints through the Gateway Client of a gateway that exposes them. Failures throw or return the SDK's `CallError`, with the endpoint's error code. See the reference for the call form.

## Rules the router enforces

- Routes may name parameters in the same position differently (`/wines/:id/notes` beside `/wines/:from/merge`); each keeps its own names. The same route twice under one method is refused.
- A wildcard is the last segment, `{*rest}`, and doesn't match the bare prefix: `/{*path}` doesn't take `/`, so add a `/` endpoint too (and a `/` expose rule beside `/{*rest}`).
- More specific routes win, also across services: one service's `/{*path}` catch-all doesn't shadow another service's `/users/:id`.

## Verify

```bash
encore debug meta --format json   # each service's "encore" API spec: endpoints, paths, request/response types
encore check 'curl /users/1'      # through the gateway; a status >= 400 fails the check
```
