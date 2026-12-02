---
name: encore-beta-install
description: Install, update and find the Encore v2 beta CLI (`encore-beta`), keep it next to a v1 install, manage Encore's optional components (local Postgres, PostGIS, ClickHouse, language runtimes, Encore v1), and install the language toolchains Encore runs services with (Bun or Node.js, uv, Go, Cargo). Also covers how the SDK version follows the CLI.
when_to_use: >-
  User wants to try or set up Encore v2 / the Encore beta, install or update the beta CLI, or sees `encore-beta: command not found`, a v1 `encore` answering when v2 was intended, an SDK/CLI version error, a component download failing, or a service failing with "failed to spawn bun/uv/go/cargo". Trigger phrases: "install Encore beta", "encore-beta", "Encore v2", "brew install encore-beta", "update the beta", "encore version upgrade", "encore component", "PostGIS", "offline install", "command not found", "version mismatch", "failed to spawn". SKIP for the stable v1 CLI.
---

# Installing the Encore v2 beta CLI

## The CLI name

The beta installs as **`encore-beta`**, next to any v1 `encore`, so v1 apps keep working. The Encore v2 docs and these skills write commands as `encore ...`. **When you run them, use `encore-beta` unless `encore version` reports `2.x`.** Shell aliases don't apply in an agent's non-interactive shell, so don't rely on `alias encore=encore-beta`.

```bash
command -v encore-beta && encore-beta version     # e.g. 2.0.0-beta.18+<sha>
command -v encore && encore version               # v1 prints v1.x
```

If `command -v encore-beta` points somewhere other than Homebrew (a local dev build, for example), call the Homebrew one by its full path (`$(brew --prefix)/bin/encore-beta`): each CLI restarts the shared daemon on its own build.

## Install

macOS and Linux, through Encore's Homebrew tap:

```bash
brew install encoredev/tap/encore-beta
encore-beta version
```

Update:

```bash
encore-beta version upgrade        # latest release on its channel, via Homebrew if installed with it
brew upgrade encoredev/tap/encore-beta
```

Both are fine. The CLI restarts the background daemon whenever the daemon isn't its own build (`the daemon is another build of Encore ...; restarting it`), so there's nothing to restart by hand after an upgrade.

Shell completions: `encore-beta completion zsh` (also `bash`, `fish`, `powershell`) prints a script for the name it was run as.

The CLI starts a background daemon on first use. **Docker is not required** to run apps: Postgres runs from a native build, and Pub/Sub, object storage and Redis are emulated. Docker is only used by `encore build docker`.

### Next to Encore v1

- In a v1 app (an `encore.app` with a `go.mod` or `package.json` requiring v1's `encore.dev`), the v2 CLI runs v1's app commands (`run`, `test`, `db`, `secret`, ...) on Encore v1, which it downloads as the `encore-v1` component. Its dashboard goes to 127.0.0.1:9401.
- The v2 daemon serves its dashboard and MCP on 127.0.0.1:9400. A standalone v1 `encore` daemon wants the same port; if one is already running, the v2 daemon can't take it. Stop the v1 daemon, or start v2's elsewhere: `ENCORE_DEVDASH_LISTEN_ADDR=127.0.0.1:9402 encore-beta daemon` (the MCP URL moves with it; read it from `encore status`).

## Optional components

Parts of Encore install separately from the CLI, the first time something needs them: local Postgres and its extensions, ClickHouse, each language's runtime, protoc plugins, a headless browser for system tests, and Encore v1. They live in one store shared by every installed Encore version.

```bash
encore component list                   # what exists, what's installed, what this app needs
encore component add                    # inside an app: install everything it needs (e.g. before going offline or in CI)
encore component add postgres/postgis   # PostGIS for local Postgres
encore component rm <name>              # remove one
encore component prune                  # remove versions nothing uses
encore component path                   # where the store is
```

Settings: `components.auto-install` (default `true`; `false` fails instead, naming what to add), `components.dir` or `ENCORE_COMPONENTS_DIR` (e.g. a CI cache directory), `components.url` or `ENCORE_COMPONENTS_URL` (a mirror).

## Language toolchains

Encore starts each service with its own toolchain, so install what the services use:

| Language | Needs | Notes |
|---|---|---|
| TypeScript | Bun or Node.js, plus the package manager matching the lockfile | Most templates run on Bun (`brew install oven-sh/bun/bun`). |
| Python | The package manager matching the lockfile: usually `uv` (`brew install uv`), or poetry, pipenv, pdm | Templates use `uv`. |
| Go | Go at least the SDK's `go` line (1.27.4 for beta.18), or `GOTOOLCHAIN=auto` to fetch it | Encore raises the module's `go` line to the SDK's. |
| Rust | `cargo` (rustup), a recent stable | `rustup update stable` if the SDK fails to compile. |

A missing toolchain shows up when the service starts (`failed to spawn uv for unit notes: No such file or directory`), and requests to it fail.

## The SDK follows the CLI

Each SDK runs against what the CLI ships (native runtimes, generated code, runtime config), so it must be the CLI's version. With CLI `2.0.0-beta.18`:

| Language | Dependency |
|---|---|
| TypeScript | `@encore.dev/sdk@2.0.0-beta.18` (and `@encore.dev/framework` for API framework services) |
| Python | `encore-dev==2.0.0b18` |
| Go | module `sdk.encore.dev/v2` (and `framework.encore.dev/v2` for API framework services) |
| Rust | package `encore-dev = "=2.0.0-beta.18"`, imported as the crate `encore` |

**Before `encore run`, `test` or `build` uses a service, Encore rewrites an older SDK pin to the CLI's version and reinstalls** (Go: `go mod edit -require` and `go mod tidy`). A pin newer than the CLI is an error: upgrade Encore. So after upgrading the CLI, expect lockfile and `go.mod` changes on the next run; commit them.

Go templates require the unpublished `sdk.encore.dev/v2 v2.0.0`, which Encore moves to the CLI's version (raising the module's `go` line with it) before building. If a build still fails with `no required module provides package sdk.encore.dev/v2/...`, run `go get sdk.encore.dev/v2@v2.0.0-beta.18 && go mod tidy` in the service directory (use the CLI's version).

## Next

Log in (`encore-beta-login`), or go straight to creating an app (`encore-beta-create-app`). Logging in is only needed for Encore Cloud.
