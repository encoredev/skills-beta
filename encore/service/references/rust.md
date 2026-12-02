# Rust services

## Install the SDK

The Cargo package is `encore-dev`; the crate is `encore`. Pin it to the CLI's version:

```toml
[dependencies]
encore-dev = "=2.0.0-beta.18"   # `encore version` reports the CLI's
log = { version = "0.4", features = ["kv"] }
tokio = { version = "1", features = ["rt-multi-thread", "macros", "net"] }
axum = "0.8"
```

`encore service new <name> --template rust-axum` writes this for you (`rust-hello-world` uses only the standard library, no SDK). The SDK needs a recent stable Rust: 1.89 fails to compile it, 1.99 works.

**The `rust-axum` template doesn't compile against the current crate**: it calls the removed `encore::log::init()` and uses `?` on `postgres::Error` where `encore::Error` is expected. Fix both as below.

## Starting the process

The manifest needs no process keys: Encore runs `cargo build`, then `cargo run`, with `--features=encore-dev/local` (the local infrastructure providers, also on by default). The feature goes through the name the crate depends on the SDK by (`encore = { package = "encore-dev", ... }` gets `encore/local`). `"bin": "api"` picks a `[[bin]]` target for `encore run` and the release build. A custom command:

```json
"dev": { "cmd": ["cargo", "run", "--bin", "api", "--features", "encore-dev/local"] }
```

Release builds run `cargo build --release`; `build.cmd` plus a top-level `start` replace that.

## Server

Keep the framework. Initialize the SDK, install the logger, listen on `ENCORE_LISTEN_ADDR` and drain on shutdown:

```rust
#[tokio::main]
async fn main() {
    encore::initialize(); // fails fast on bad runtime config; starts registered subscriptions
    encore::log::set_logger(encore::telemetry::log::logger()).expect("logger"); // `encore::log` is the `log` crate
    encore::log::set_max_level(encore::log::LevelFilter::Info);

    let app = axum::Router::new().route("/api/hello", axum::routing::get(|| async { "hi" }));

    let addr = std::env::var("ENCORE_LISTEN_ADDR").unwrap_or_else(|_| "127.0.0.1:8080".into());
    let listener = tokio::net::TcpListener::bind(&addr).await.expect("bind");
    axum::serve(listener, app)
        .with_graceful_shutdown(encore::shutdown::signal())
        .await
        .expect("serve");
    std::process::exit(encore::shutdown::drained().await.code());
}
```

The service gets the full path, its prefix included (`/api/hello`, not `/hello`). With `tracing` instead of `log`, compose `encore::telemetry::tracing::layer()` into your subscriber (see `encore-beta-observability`).

On `SIGTERM`/`SIGINT`, Encore stops taking Pub/Sub messages, waits for handlers, flushes telemetry and exits (0 within the deadline, 1 after it). Awaiting `shutdown::signal()` defers that until `drained()` is called. A process that serves no HTTP calls `encore::run_blocking()` instead.

`initialize()` is optional (resources initialize on first use), but it is what starts `#[encore::pubsub::register]` subscriptions, so call it.

## Declaring resources

Resources are module-level `static`s with literal names, in any file of the crate. Inside an inline `mod name { ... }` block, write the SDK type's full path (`encore::pubsub::Topic::new(..)`) or import it at the top of the file: the parser ignores `use` statements inside inline modules, and a declaration it can't resolve is **silently skipped** (no error, no resource). Check with `encore debug meta --format json`.

## Errors

SDK calls that return `encore::Error` carry `err.code` (an `encore::ErrCode`: `NotFound`, `InvalidArgument`, `AlreadyExists`, `Unavailable`, ...) and `err.message`. Postgres (`postgres::Error`), ClickHouse and object storage errors are their own types and don't convert into `encore::Error`, so `?` needs a `map_err` (or a `From` impl on your error type). There is no built-in HTTP mapping; translate in your handlers:

```rust
let obj = match AVATARS.download(&key).await {
    Ok(obj) => obj,
    Err(encore::objects::Error::NotFound) => return Err(StatusCode::NOT_FOUND),
    Err(e) => { log::error!(error:% = e; "download failed"); return Err(StatusCode::INTERNAL_SERVER_ERROR) }
};

let row = DB
    .query_opt("SELECT name FROM users WHERE id = $1", &[&id])
    .await
    .map_err(|e| encore::Error::internal(e.to_string()))?; // postgres::Error into encore::Error
```

## Calling other services

```rust
use encore::services;

static ORDERS: services::Client = services::client("orders"); // string literal, `const`

let resp = ORDERS.get("/orders/123").send().await?.error_for_status()?; // reqwest
```

- Also `post`, `put`, `patch`, `delete`, `head`, `request(method, path)`, `.header(k, v)`. Append the full path the target serves, its prefix included.
- `services::base_url("orders")` gives the URL alone (no trailing slash), without propagation. For Tower clients (hyper, tonic) use `services::PropagateLayer`.
- Spawned tasks don't inherit the trace or Request Context: wrap them with `fut.with_current_context()` (`encore::opentelemetry::trace::FutureExt`).

Generated clients, for a target with an `openapi`, `graphql` or `grpc` spec, or an `encore-api` service (its client is named `api`), listed in `"clients": ["catalog"]`. Declare `mod encore_gen;` at the crate root:

```rust
mod encore_gen;
use encore_gen::clients::catalog;

let product = catalog::openapi::get_product("xyz").await?;        // CallError converts into encore::Error
let users = catalog::openapi::list_users().limit(10).await?;      // optional parameters on the builder
```

The client needs `reqwest`, `serde` and `serde_json` in `Cargo.toml`; gRPC clients use tonic. `src/encore_gen/` carries its own `.gitignore`. Don't edit it.

## Gateway Middleware

A service with `"gateway": {}` can serve Middleware from `encore::gateway` (the SDK's `gateway` feature), setting Request Context fields from `encore::reqctx`. See the crate docs for `gateway::serve`.

## Metadata

```rust
use encore::env::{CloudProvider, EnvironmentType};

let meta = encore::app_meta();
matches!(meta.environment.r#type, EnvironmentType::Production); // Production | Development | Ephemeral | Test
matches!(meta.environment.cloud, CloudProvider::Local);          // AWS | GCP | Azure | Encore | Local
encore::gateways::url("api");                                    // the gateway's base URL
meta.gateway("api").map(|gw| gw.url.as_str());                   // None if it has no URL here
```

The enums don't implement `PartialEq`, so compare with `matches!`, not `==`.

There is no current-request API. Pub/Sub handlers get the details on their `Message`.
