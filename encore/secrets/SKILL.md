---
name: encore-beta-secrets
description: Manage API keys, credentials and signing keys in an Encore v2 (beta) app in TypeScript, Python, Go or Rust. Covers the service, shared and global scopes, descriptions, reading values, `encore secret set|list|unset` locally and per Encore Cloud environment, `secrets.user.toml`, test secrets, `${secret:<name>}` in `.env` files, and external vaults.
when_to_use: >-
  User is in an Encore v2 app and needs a third-party API key, database password, webhook signing secret, OAuth client secret or JWT key without committing it, wants to give tests a secret, or sees an error that a secret has no value. Trigger phrases: "secret", "API key", "credentials", "Stripe key", "OpenAI key", "encore secret set", "secrets.user.toml", "secrets.test.toml", ".env", "${secret:", "secret not set", "KeyError secret", "external vault". SKIP for non-sensitive settings (`encore-beta-config`) and v1 apps (`.secrets.local.cue`).
---

# Secrets in Encore v2

CLI commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`).

Declare a secret by name in code; set its value outside the code, per machine or per Encore Cloud environment. Values are strings.

**Read `references/<lang>.md`** for the service's language (`typescript`, `python`, `go`, `rust`).

## Scopes

Every SDK declares a secret one way and takes the scope as an option (default `service`):

| Scope | Meaning |
|---|---|
| `service` (default) | The declaring service's own. Two services can each have `X` with different values. Must be declared inside a service. |
| `shared` | One app-wide value; each service that reads it is granted it. Can be declared outside a service, or in several. Python can bind one declared elsewhere with `Secret[str].named("X")`. |
| `global` | One app-wide value, available to every service without tracking. |

A name has one scope across the app. Start with a service secret: widening a scope later is easier than narrowing it. Encore Cloud stores service secrets too, so only that service can read the value when deployed.

**Document every secret** where it's declared: what it is, who issues it, how to rotate it. Use a doc comment (TS, Go, Rust) or the `description` option. It's shown wherever the secret is managed.

## Setting values locally

```bash
encore secret set payments.StripeKey          # a service's own secret: <service>.<Name>
encore secret set --service payments StripeKey
encore secret set SigningKey                  # shared/global: the bare name
cat key.pem | encore secret set SigningKey    # stdin works; otherwise it prompts without echo
encore secret set                             # prompt for every declared secret with no value
encore secret set --undeclared NewKey         # before the code declares it, or while the app doesn't parse
```

Values go in `secrets.user.toml` at the app root (gitignored by `encore app new`). **Never commit it.** You can edit it directly; app-wide secrets go in `[shared]`, a service's own in a table named after the service:

```toml
[shared]          # shared and global secrets
SigningKey = "..."

[payments]
StripeKey = "sk_test_..."
```

Setting a value non-interactively from an agent: pipe it on stdin (`printf %s "$VALUE" | encore secret set X`), never on the command line. Ask the user for real credentials rather than inventing them. With the MCP server, `secrets_list` shows the developer a form to enter values without them passing through the chat.

Running services keep the value they started with; they pick up a new one when they restart.

## Encore Cloud environments

```bash
encore secret set --type production SigningKey
encore secret set --type development,preview,local SigningKey   # types: production (prod), development (dev), preview (pr), local
encore secret set --env staging SigningKey                     # a named environment; overrides its type's value
encore secret set --type production payments.StripeKey         # a service's own, readable only by that service
```

`--type local` stores a value on Encore Cloud that every developer's `encore run` receives once the app is linked; `secrets.user.toml` overrides it on your machine. Enterprise apps can point a secret at an external vault (GCP Secret Manager) in the dashboard, so the value never enters Encore Cloud.

## Checking

```bash
encore secret list              # where each secret has values; never prints them
encore secret list --missing    # only declared secrets without a value; exits non-zero if any (good in CI)
encore secret list --user       # this machine only, without contacting Encore Cloud
encore secret unset SigningKey  # takes the same target flags as set; --group <id> from `list <name>`
```

## Tests

Tests read `secrets.test.toml` at the app root first: same format, **committed**, holding placeholders so every machine and CI get the same values. Never put real credentials in it. `secrets.test.user.toml` (gitignored) overrides it on one machine, e.g. a real key for a test against a live API. A secret neither file holds gets the value `encore run` would. Per-test overrides: `setSecret` / `set_secret` from the testing module (see `encore-beta-testing`).

## Secrets in environment variables

An `.env` or `.env.local` file at the app root (every service) or beside a service's `encore.service.json` (that service) can write a secret into a variable for libraries that read one:

```bash
DATABASE_URL="postgres://app:${secret:DbPassword}@db.example.com/app"
```

Encore substitutes it when the process starts; the file never holds the value. Every service that gets the variable must have the secret (its own of that name, or a shared/global one), or the parse fails with ENC0063. Use double quotes or none: single quotes and `\${` keep the text literal.

## Missing values

In every SDK, an unset secret reads as the empty string under `encore run`, `encore test` and `encore exec`, so you can skip an unconfigured integration with an emptiness check. In a deployed environment, reading an unset secret fails: TypeScript throws, Python raises `KeyError`, Go and Rust panic. The error names the secret, never a value.
