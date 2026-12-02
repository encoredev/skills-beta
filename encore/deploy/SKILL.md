---
name: encore-beta-deploy
description: Deploy an Encore v2 (beta) app. Covers linking to Encore Cloud with `encore cloud link` (push-to-deploy or GitHub), deploying with `git push encore` or `encore deploy new`, following rollouts with `encore deploy list|logs|wait`, environments (`encore env list`), streaming deployed logs, secrets for cloud environments, and self-hosting with `encore build docker|oci|dist` and `encore build infracfg`.
when_to_use: >-
  User wants to deploy an Encore v2 app, connect it to Encore Cloud, push to staging or production, deploy a branch or commit, redeploy, check whether a deploy finished or why it failed, stream production logs, or build Docker images to self-host. Trigger phrases: "deploy", "encore cloud link", "link app", "git push encore", "encore deploy", "redeploy", "rollout", "deploy failed", "production", "staging", "environments", "deployed logs", "encore build docker", "self-host", "Docker image", "OCI", "infracfg". SKIP for v1 apps (`encore app link`).
---

# Deploying an Encore v2 app

Commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`). v1's `encore platform ...` commands are now `encore cloud link` and `encore deploy ...`.

**Deploying sends code to Encore Cloud and changes live environments. Confirm with the user before linking an app, pushing to the `encore` remote, or running `encore deploy new`, and name the target environment.**

## Before deploying

- Logged in (`encore auth whoami`, see `encore-beta-login`).
- `encore check` passes locally, and `encore test` passes: Encore Cloud runs the tests during the build (`encore test --report-dir`), so a failing test fails the deploy. `encore deploy new --skip-tests` skips them for one deploy.
- Every route a gateway exposes (the `expose` rules in `encore.service.json` and `encore.gateway.json`) is meant to be public, with auth where it needs it. A rule like `{"gateway": "api", "path": "/{*rest}"}` publishes everything the service serves, cron routes included.
- Secrets have cloud values: `encore secret list --missing` checks every environment type and exits non-zero if any is missing. App-wide secrets and a service's own secrets (`encore secret set --type production users.SigningKey`) are both stored on Encore Cloud; only that service can read its own. Set values with `encore secret set --type development,preview,production <name>` or `--env <name>` (see `encore-beta-secrets`).
- TypeScript: `encore build` installs each service's packages from its lockfile before bundling (`npm ci`, `pnpm install --frozen-lockfile`, `bun install --frozen-lockfile`, ...), as Encore Cloud's build does, so commit an up-to-date lockfile. `"build": { "install": [...] }` names another install command; `false` installs nothing (for a pipeline that installs first).

## 1. Link the app

```bash
encore cloud link                         # creates an Encore Cloud app, records its id in encore.app.json, adds the `encore` git remote
encore cloud link --name shop             # name for the new app (four random characters are appended; apps can't be renamed)
encore cloud link --attach shop-a1b2      # link to an existing app
encore cloud link --github                # deploy through the GitHub integration instead; uses origin's repo
encore cloud link --github acme/shop
encore app new shop --attach shop-a1b2    # a new local app, linked at creation
```

`--new` replaces an already-recorded id (this orphans local databases keyed to the old id). `--force` with `--attach` links to a different app. `--no-remote` skips the git remote. Commit the `encore.app.json` change. Through the local MCP server, `cloud_app_link` links to an existing app, and `build_release` / `build_infra_config` do what `encore build` and `encore build infracfg` do (see `encore-beta-mcp`).

## 2. Deploy

Push-to-deploy:

```bash
git push encore main
```

GitHub-linked apps deploy from pushes to the connected repository.

Deploy a commit or branch Encore Cloud already has, to a named environment:

```bash
encore env list                                         # names, types, URLs; production first
encore deploy new --env staging --branch main --wait    # --wait follows it and exits non-zero on failure
encore deploy new --env production --commit HEAD --logs # any ref inside the checkout; it must be pushed
encore deploy new --env staging --redeploy              # the commit already running there
```

`--env` is required. Without `--wait`/`--logs` it returns as soon as the rollout starts; nothing is built locally. `--force-rebuild` skips build caches, `--force-redeploy` restarts unchanged services, `--format json` for scripts.

## 3. Watch it

```bash
encore deploy list --env staging --state failed   # newest first
encore deploy logs                                # build, infrastructure and deploy stage logs of the newest deploy
encore deploy logs <deploy-id> --json
encore deploy wait --env production --timeout 20m
encore logs --env staging                         # stream the running app's logs; defaults to the primary environment
```

Traces and metrics for deployed environments are in the Encore Cloud dashboard. `encore postgres shell --env <name>` connects to a deployed database (see `encore-beta-database`).

## Self-hosting

```bash
encore build docker --tag 'registry.example.com/shop/{name}:v1'          # one image per service, loaded into Docker
encore build docker --tag '...' --push --platform linux/amd64
encore build docker -s 'users | billing' --tag '...'
encore build oci --native                                                # OCI image layouts, no Docker needed
encore build dist                                                        # release folders on disk
```

- Images run on Encore's shared runtime image (`encoredotdev/runtime:node<N>-python<M>`, Debian with Node, Python and Bun) as user `nonroot` (65532), so `/app` isn't writable. A service that needs root, or a base of its own, sets `"build": { "docker": { "base_image": "encoredotdev/runtime:node24-python3.14-root" } }` (top-level `docker` is refused). `--group-by-base-image` packs services into as few images as possible; `encore.build.toml` (or `--build-config`) groups them by hand.
- `--build-env vars.toml` gives build-time variables over the `.env` files: `[all]` for every target, `[<service>]` for one. Values aren't kept in images or metadata.
- `--gateway-url-template 'https://{gateway}.example.com'` and `--gateway-url api=https://api.example.com` give static frontends their gateways' URLs.
- `--metadata-out DIR` writes build metadata; `encore build infracfg DIR --env-type production` turns it into a runtime infrastructure config per image, with a skeleton for databases, caches and topics to fill in. Inter-container calls are signed with the key in `ENCORE_SERVICE_AUTH_KEY` (`--auth-key-env`).
- Build hooks: `"build": { "before": "...", "after": "..." }` run around the build (not under `encore run` or `encore test`).
