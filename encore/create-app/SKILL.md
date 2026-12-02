---
name: encore-beta-create-app
description: Create a new Encore v2 (beta) app with `encore app new`, turn an existing repository into one with `encore app init`, link either to an Encore Cloud app with `--attach`, add services from templates with `encore service new` without interactive prompts, add the gateway that exposes them, and install agent instruction files with `encore llm-rules init`.
when_to_use: >-
  User wants a new Encore v2 app or project, wants to adopt an existing repo or backend into Encore v2, wants to scaffold a service from a template (FastAPI, Django, Flask, Fastify, Next.js, Prisma, Axum, hello world, Stripe, Clerk, Sentry, Resend, Slack bot, uptime monitor, URL shortener, webhook processor), or a create command hangs on a picker. Trigger phrases: "new Encore v2 app", "encore app new", "encore app init", "--attach", "encore service new", "template", "scaffold", "adopt this repo", "llm-rules". SKIP for v1 apps.
---

# Creating an Encore v2 app

Commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`).

An app is a directory with `encore.app.json`. Services are added separately, each a directory with `encore.service.json`, and reached from outside through a gateway (`encore.gateway.json`).

## New app

```bash
encore app new my-app --llm-rules none     # or agentsmd, cursor, claudecode, vscode, zed (repeatable)
cd my-app
```

- Creates `my-app/` (must not exist or must be empty), `encore.app.json` (`{"$schema": ...}`), a `.gitignore` (`/.encore`, `/dist`, `secrets.user.toml`, `secrets.test.user.toml`, `*.user.config.*`), and a git repo with a first commit.
- Inside an existing git repository it adds the app as a subdirectory.
- The name is a single directory name, not a path. **There's no `--template` on `app new`**; templates are per service.
- `--llm-rules` defaults to the `bootstrap.llm-rules` setting, or `none`. Existing files are never overwritten.
- `--attach <app-id-or-slug>` links it to an existing Encore Cloud app, as `encore cloud link --attach` does (see `encore-beta-deploy`). `encore app create` is accepted as an alias of `app new`.

## Existing repository

```bash
encore app init                 # in the repo root; writes encore.app.json, leaves code alone
encore app init path/to/dir
encore app init --attach my-app-x7k2    # and link to an Encore Cloud app (commit encore.app.json before pushing)
```

Then add an `encore.service.json` to each service directory (see `encore-beta-service`), or let a coding agent do the migration with `encore migrate` (see `encore-beta-migrate-from-v1` for v1 apps).

## Add services from templates

The interactive picker blocks an agent. **Always pass `--ui plain` (or `json`) and `--template`:**

```bash
encore service new --ui plain                                   # list templates
encore service new --ui json --lang python                      # filter: --lang, --category integration|framework|demo
encore service new --ui plain --describe "stripe payments"      # match by description
encore service new api --template typescript-fastify --ui plain
encore service new notes --template python-fastapi --ui plain --dir services/notes
```

The name is lowercase letters, digits and hyphens (`user-events`), and also the directory unless `--dir` says otherwise. It writes the files, pins the SDK to the CLI version, and installs dependencies (`--no-install` prints the commands instead).

Templates as of 2.0.0-beta.18 (list them for the current set):

| Category | Templates |
|---|---|
| Frameworks | `typescript-fastify`, `typescript-nextjs`, `typescript-prisma`, `python-fastapi`, `python-django`, `python-flask`, `rust-axum` |
| Integrations | `typescript-clerk`, `typescript-sentry`, `typescript-stripe`, `typescript-resend`, `typescript-slack-bot`, `go-slack-bot` |
| Demos | `{typescript,python,go,rust}-hello-world`, `{typescript,go}-todo-api`, `{typescript,go}-url-shortener`, `{typescript,go}-uptime-monitor`, `{typescript,go}-webhook-processor`, `typescript-file-upload`, `typescript-signup-events` |

The `python-fastapi`, `python-flask` and `python-django` templates import `ConsoleHandler` from `encore.logs`, which the SDK renamed: the service fails to start with `ImportError: cannot import name 'ConsoleHandler'`. In its `main.py`, import and use `StructuredLogHandler` instead.

Template routes keep the service's prefix: the FastAPI notes service at `"prefix": "/notes"` serves `/notes/notes`, not `/notes`.

## Expose services through a gateway

**A template service is reachable locally but not through a gateway.** Its manifest has `api.specs` and no `api.expose`, and a new app has no gateway at all: there is no default one. To serve routes to the outside (and for `encore check`, which needs a gateway):

1. Declare a gateway in a directory of its own, never inside or above a service's directory (ENC0020). `gateway/encore.gateway.json`:

   ```json
   { "name": "api" }
   ```

2. Add expose rules to the service's `api`, naming the gateway. For a service with `{"type": "http", "prefix": "/hello"}`:

   ```json
   "api": {
     "specs": [{ "type": "http", "prefix": "/hello", "name": "hello" }],
     "expose": [
       { "gateway": "api", "path": "/hello" },
       { "gateway": "api", "path": "/hello/{*rest}" }
     ]
   }
   ```

Exposure decides what the gateway routes, not who may call it: add auth before deploying anything you expose. Rewrites, gRPC, CORS and the rest: `encore-beta-service`.

## Agent instruction files

```bash
encore llm-rules init --llm-rules claudecode --lang typescript   # both repeatable; --force to replace
```

Writes Encore's own instructions for the chosen tools (`agentsmd`, `cursor`, `claudecode`, `vscode`, `zed`), for the languages it detects (or all, in an empty app) or the ones you pass. It doesn't configure MCP (see `encore-beta-mcp`).

## Next

Run and verify it with `encore-beta-run`.
