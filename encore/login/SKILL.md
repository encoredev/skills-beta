---
name: encore-beta-login
description: Log the Encore v2 beta CLI in to Encore Cloud, in a browser or without one using an auth key, check who is logged in, authenticate in CI with `ENCORE_AUTH_KEY`, and control whether local runs fetch the team's shared secrets.
when_to_use: >-
  User wants to log in or out of Encore Cloud with the v2 beta CLI, check the logged-in account, authenticate a headless machine or CI, or a v2 command fails because it isn't logged in. Trigger phrases: "encore auth login", "log in to Encore", "not logged in", "auth key", "ENCORE_AUTH_KEY", "whoami", "CI login", "secrets.cloud". SKIP when only running locally: no login is needed for `encore run`, `encore test` or `encore check`.
---

# Logging in to Encore Cloud (v2 beta)

Commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`).

Local development needs no login. Log in to link an app to Encore Cloud (`encore cloud link`), deploy (`encore deploy`), list environments (`encore env list`), stream deployed logs (`encore logs --env`), connect to cloud databases (`encore postgres ... --env`), or set secrets for cloud environments.

```bash
encore auth whoami          # "logged in as ...", if anyone
encore auth login           # opens a browser to approve
encore auth logout
```

`encore cloud link` and `encore app new/init --attach` log in first when you're logged out and there's a terminal to do it on.

## Without a browser

`encore auth login` waits for a browser approval, so an agent shouldn't run it unattended. Either hand it to the user (`! encore-beta auth login` in Claude Code runs it in their session), or use an auth key from the Encore Cloud dashboard:

```bash
encore auth login --auth-key                    # prompts with echo off
echo "$ENCORE_AUTH_KEY" | encore auth login --auth-key
```

Don't pass the key as an argument (`--auth-key KEY`): it lands in shell history and process listings. Never write a key into the repo.

## CI

Every command falls back to `$ENCORE_AUTH_KEY`, so CI usually needs no explicit login: set the variable from the CI provider's secret store.

## Team secrets on local runs

When logged in, `encore run`, `encore test` and `encore exec` also fetch the secret values the team shares on Encore Cloud for local use; values in `secrets.user.toml` take precedence (see `encore-beta-secrets`). On a machine that is never logged in, such as a CI job that writes `secrets.user.toml` itself, turn that off so nothing tries to reach Encore Cloud:

```bash
encore settings set --user secrets.cloud false
```
