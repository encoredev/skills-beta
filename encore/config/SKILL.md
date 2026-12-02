---
name: encore-beta-config
description: Typed, live-reloading configuration in an Encore v2 (beta) app, in TypeScript, Python, Go or Rust. Covers declaring a config type and scope, TOML/JSON value files beside the service, per-environment overlays, user overrides, constraints, secret fields, the `encore config` commands, `.env` files, and the MCP forms that ask the developer for a value.
when_to_use: >-
  User is in an Encore v2 app and wants feature flags, limits, timeouts, allowed values or other non-secret settings that differ per environment, wants to change a setting without a deploy, or needs an environment variable for a library. Trigger phrases: "config", "configuration", "feature flag", "setting", "per environment", "production value", "checkout.config.toml", "encore config set", "environment variable", ".env", "config_ask". SKIP for credentials (`encore-beta-secrets`).
---

# Config in Encore v2

CLI commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`).

A config is a typed value. You declare its type in code and write its value in files beside the code. Encore validates the files against the type before your code sees the value, refuses to start a service whose value is invalid, and pushes changes to running services without a restart.

Prefer config over branching on the environment name in code.

**Read `references/<lang>.md`** for the service's language (`typescript`, `python`, `go`, `rust`).

## Files

For a config named `checkout`, beside the declaring service's `encore.service.json` (or beside `encore.app.json` for shared/global configs):

| File | Applies to |
|---|---|
| `checkout.config.toml` | Every environment |
| `checkout.<type>.config.toml` | Environment type: `local` (`encore run`), `test`, `development`, `preview`, `production` |
| `checkout.@prod-eu.config.toml` | One named environment |
| `checkout.user.config.toml` | Your own `encore run` only. Gitignored, never used in tests or deployed |

`.json` works instead of `.toml`. More specific layers override less specific ones field by field (JSON Merge Patch). Each file is checked as a partial value, then the merged value in full. A file whose name is close to a config's is reported as a likely typo.

Durations are written as strings: `"30s"`, `"250ms"`, `"1h30m"`.

```toml
# shop/checkout.config.toml
maxItems = 100
currencies = ["USD", "EUR"]
paymentTimeout = "30s"
```

## Scopes

Every SDK declares a config one way and takes the scope as an option, like secrets: `service` (default: the declaring service's own, which must declare it inside the service), `shared` (one app-wide value, readers tracked), `global` (one value, every service). A name has one scope across the app: a shared or global name can't also be a service config.

Configs never hold secret values. A field typed as a secret reads the secret of that name, in the config's scope, instead; config files can't set it, and the secret must still be declared.

## CLI

```bash
encore config list                                   # every config, its scope, and whether its local value is valid
encore config show shop.checkout                     # merged value, and the file and line each field came from
encore config show shop.checkout --env-type production --no-user
encore config validate                               # every file, for every environment type and @env overlay
encore config validate shop.checkout --value-file candidate.toml [--layer]
encore config schema shop.checkout                   # the JSON Schema derived from the type (--url for its address)
encore config set shop.checkout maxItems 200         # writes the user override by default
encore config set shop.checkout maxItems 500 --env-type production   # or --base, --env <name>, --user
encore config unset shop.checkout maxItems
encore config link [--check]                         # add schema references for editor validation
```

Name a service's config `<service>.<name>`, a shared or global one by name. Paths look like `maxItems`, `promo.code`, `rules[0].id`. A value that parses as JSON is read as JSON; pass `--string` to force a string. `set` validates before writing and preserves the rest of the file.

With the MCP server, `config_show`, `config_set` and `config_validate` do the same, and **`config_ask`** shows the developer a form for one value (with the field's type, docs and current value) that writes it itself. Use it when the value is the developer's to decide or know (a limit, an account ID, a URL) instead of asking in the chat.

## Reading

**Read a config inside a service.** Encore grants a config to the services that read it, so a call from shared code outside any service fails with ENC0035, even for a global config. Declare it once in shared code and have each service call it.

Read the value where you use it (it can change while running). Each language also has an on-change callback for things like resizing a pool. Tests use the base file plus the `test` overlay, never user overrides; a test can override a value for itself with `setConfig` / `set_config` from the testing module (system tests read `<name>.test.config.toml` instead).

## Environment variables and `.env` files

For a library that reads an environment variable, write it in `.env` (committed) or `.env.local` at the app root (every service) or beside a service's `encore.service.json` (that service only). `.env.local` wins over `.env`, and a service's files over the app's. Encore records the values in the build, so they are the same in every environment: anything that differs per environment belongs in config. `$NAME` refers only to the same two files, never to your shell. `${secret:<name>}` inserts a secret at process start (see `encore-beta-secrets`). Names Encore sets itself (`ENCORE_*`, `PORT`) are ignored.

The MCP server's `env_set` writes one variable to a chosen `.env` file, and `env_ask` shows the developer a form for it (for account IDs or local paths). Running services pick up a change on restart.
