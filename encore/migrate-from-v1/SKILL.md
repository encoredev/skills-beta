---
name: encore-beta-migrate-from-v1
description: Move an Encore v1 app (Encore.ts or Encore.go) to Encore v2 (beta). Covers the file and package changes, keeping `api()` endpoints on Encore's API framework or porting them to another framework, declaring a gateway and expose rules, replacing `~encore/clients`, mapping each infrastructure API, and verifying with `encore check`. Also covers `encore migrate` for driving the migration with a coding agent.
when_to_use: >-
  User wants to try an existing Encore v1 app on the v2 beta, keep or port `api()` endpoints or `//encore:api` handlers (Encore's API framework, Express/Hono/Fastify/net/http), replace `~encore/clients`, or map a v1 API (SQLDatabase, CacheCluster, CronJob endpoint, secrets) to v2. Also for `encore migrate`. Trigger phrases: "migrate to v2", "upgrade to Encore v2", "port to the beta", "v1 to v2", "encore.service.ts to encore.service.json", "replace ~encore/clients", "encore migrate". SKIP for migrating a non-Encore backend into Encore v1 (use the stable `encore-migrate`).
---

# Migrating from Encore v1 to v2

Commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`).

**v2 is a beta. There's no need to migrate production apps yet; v1 stays fully supported.** Work on a branch. The v2 CLI runs a v1 app's commands on Encore v1 (the optional `encore-v1` component, installed when first needed), so one CLI serves both lines.

The biggest change is the HTTP layer. Each v2 service is its own process, and either uses a framework of your choice or **Encore's API framework** (`"type": "encore-api"`, TypeScript and Go). Exposure moves out of code into gateway routing rules. The infrastructure APIs carry over with mostly the same design under new packages.

**For a v1 app, start with Encore's API framework** (`encore-beta-api`): `api()`, `api.raw()`, `Query`/`Header`, validation types, middleware and `APIError` keep working from `@encore.dev/framework` (Go: `//encore:api` methods with `framework.encore.dev/v2`), so endpoint code barely changes and existing clients keep working. What you rebuild: exposure (expose rules), auth (middleware on tagged endpoints, or gateway Middleware), service-to-service calls (generated clients: list the target in `clients`; call sites change from v1's one object to positional arguments), `api.static` (a raw catch-all) and tests that called other services. Streaming endpoints (`api.streamIn`/`streamOut`/`streamInOut`) keep v1's protocol, so v1 clients still connect. Porting to Express, Hono or Fastify also works, but means rewriting every endpoint, its validation and its errors.

**Read `references/<lang>.md`** for the language being migrated (`typescript` for Encore.ts, `go` for Encore.go) for the API-by-API mapping.

## File and structure changes

| v1 | v2 |
|---|---|
| `encore.app` | `encore.app.json` (rename it; v2 refuses `encore.app`) |
| `encore.service.ts` / Go service package | `encore.service.json` with `name` (lowercase, `-` allowed) and `lang` |
| `expose: true` / `//encore:api public` | An `encore.gateway.json` (`{"name": "api"}`, in its own directory) plus `api.expose` rules in the service manifest (Go can also write `expose=api`) |
| `global_cors` in `encore.app` | `cors` in `encore.gateway.json` (same snake_case keys) |
| One process for all services | One process per service |
| Encore's API framework | Encore's API framework (`"type": "encore-api"`, no `api.specs`), or any framework, routed with `api.specs` + `api.expose` |
| `~encore/clients` / direct Go service calls | Generated clients (`"clients": ["users"]`, then `users.api.get(id)` / `usersapi.Get(ctx, &usersapi.GetInput{ID: id})`), or the SDK's service client |
| `.secrets.local.cue` | `secrets.user.toml` (`[shared]` and `[<service>]` tables) |
| `secret("X")` app-wide | `secret("X")` is per service; `{ scope: "shared" }` for one app-wide value |

Existing migration files work as they are.

## Steps

1. `brew install encoredev/tap/encore-beta` and create a branch.
2. Rename `encore.app` to `encore.app.json`.
3. For each service, choose Encore's API framework (keep the `api()` endpoints; see `encore-beta-api`) or a framework of your own (Express, Hono and Fastify map closely to `api()`; Go uses `net/http` or a router with `encore.Run(mux)`).
4. Replace `encore.service.ts` with `encore.service.json`: `"type": "encore-api"` for Encore's framework, otherwise an `api.specs` entry for its routes (routes keep their prefix) and an `entry`/`dev` start command for TypeScript.
5. Add `gateway/encore.gateway.json` with `{"name": "api"}` (and v1's CORS settings), and an `api.expose` rule for each route v1 had `expose: true` on. Drop `expose: true` from `api()`, which v2 refuses (ENC0028).
6. Switch imports to the v2 packages (see the reference) and pin them to the CLI version.
7. Port auth handlers to middleware (or gateway Middleware). With your own framework, also port `APIError` to its error responses and validation types to Zod or equivalent.
8. Replace service-to-service calls with generated clients (list each target in the caller's `clients`), or the SDK's service client for a target without endpoints or a spec.
9. Run `encore check` with a request for every route that used to exist (a status of 400 or above fails it), and `encore test`.

## `encore migrate`

`encore migrate` drives a coding agent (any ACP agent: Claude Code, Codex, Gemini CLI, ...) through a migration from the dev dashboard. It finds services and what they use, proposes phases, migrates each phase's services in their own git worktrees, verifies them under `encore run`, merges them, and asks you when a choice is yours. Progress lives in `.encore/migration/`.

```bash
encore app init           # if the checkout isn't a v2 app yet
encore migrate            # opens it in the dashboard
encore migrate status
encore migrate answer ...
encore migrate pause | resume | complete
```
