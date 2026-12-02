# Logging, metrics and tracing in Rust

Crate: `encore-dev` (imported as `encore`), at the version `encore version` reports. `encore::opentelemetry` re-exports the OTel API version the SDK uses; `encore::log` re-exports the `log` crate.

## Logging: pick one path

**`tracing` (recommended):** install a subscriber with Encore's layer once at startup. It prints events in Encore's format with trace and span IDs, and records `tracing` spans as Encore spans.

```toml
tracing = "0.1"
tracing-subscriber = { version = "0.3", default-features = false, features = ["registry", "std"] }
tracing-log = "0.2"   # only to forward `log` records too
```

```rust
use tracing_subscriber::prelude::*;

tracing::subscriber::set_global_default(
    tracing_subscriber::registry()
        .with(tracing_subscriber::filter::LevelFilter::INFO)
        .with(encore::telemetry::tracing::layer()),
)?;
tracing_log::LogTracer::init()?; // optional: `log` records go to the same subscriber

tracing::info!(order_id = %order.id, total = order.total, "order placed");
tracing::error!(order_id = %order.id, %error, "charge failed");
```

`logs_layer()` and `traces_layer()` are the two halves of `layer()`.

**`log` only:** Encore's direct logger, without spans from `tracing`:

```rust
encore::log::set_logger(encore::telemetry::log::logger())?;
encore::log::set_max_level(encore::log::LevelFilter::Info);
encore::log::info!(order_id = order.id; "order placed");
```

Use one or the other, not both. Nothing is installed for you: without either, only `println!` output (uncorrelated) is collected.

## Metrics: `encore::metrics`

```rust
use encore::metrics::{Counter, CounterGroup, Gauge, Histogram, Labels, UpDownCounter};

/// Orders placed.                                         // doc comment = description
static ORDERS_PLACED: Counter = Counter::new("orders_placed").unit("{order}");
static QUEUED_JOBS: UpDownCounter = UpDownCounter::new("queued_jobs");
static OPEN_CONNECTIONS: Gauge = Gauge::new("open_connections");
static UPLOAD_SIZE: Histogram =
    Histogram::new("upload_size").unit("By").buckets(&[1024.0, 65536.0, 1048576.0]);
static REVENUE: Counter<f64> = Counter::new("revenue").shared();   // .shared() / .global(); default is the service's

ORDERS_PLACED.increment();       // synchronous
QUEUED_JOBS.add(batch.len() as i64);
OPEN_CONNECTIONS.set(pool_size as f64);
UPLOAD_SIZE.record(file.len() as f64);

#[derive(Labels)]
struct Outcome { method: &'static str, status: u16 }
static REQUESTS: CounterGroup<Outcome> = CounterGroup::new("requests_handled");
REQUESTS.with(&Outcome { method: "GET", status: 200 }).increment();
```

- Value types: `Counter<u64|f64>`, `UpDownCounter<i64|f64>`, `Gauge<f64|i64|u64>`, `Histogram<f64>` (first is the default).
- Groups: `CounterGroup`, `UpDownCounterGroup`, `GaugeGroup`, `HistogramGroup`. Scope and options chain in any order, written directly in the `static`.
- Bind a shared or global metric declared elsewhere by name: `static SERVED: CounterGroup<Served> = CounterGroup::named("greetings.served");`
- Pass to other code with `METRIC.reference()`. Service-owned metrics export as `<service>.<name>`.
- OTel instruments: `encore::metrics::meter_provider()`; pass it to instrumentation libraries (no global is installed).

## Tracing

Run each request under a server span: `encore::telemetry::http::start_span(&request)` continues the gateway's `traceparent` and reads Request Context. Database, Redis, bucket and Pub/Sub calls parent on the current context.

```rust
use axum::{extract::Request, middleware::Next, response::Response};
use encore::opentelemetry::trace::{FutureExt, TraceContextExt};

async fn trace_request(req: Request, next: Next) -> Response {
    let cx = encore::telemetry::http::start_span(&req);
    let response = next.run(req).with_context(cx.clone()).await;
    cx.span().end();
    response
}

let app = Router::new().route(/* ... */).layer(axum::middleware::from_fn(trace_request));
```

The span is named after the deployed route when one resolves, else by method alone; set its status yourself on a 5xx if you want it marked failed.

Own spans, either way:

```rust
// tracing crate, with Encore's layer installed: entered spans are Encore spans
let price = price_order(&order)
    .instrument(tracing::info_span!("price_order", order.id = %order.id))
    .await?;

// OTel API: a tracer recording into Encore's pipeline
use encore::opentelemetry::trace::{FutureExt, TraceContextExt, Tracer};
let tracer = encore::telemetry::tracer("orders");
let span = tracer.start("price_order");
let price = price_order(&order)
    .with_context(encore::opentelemetry::Context::current_with_span(span))
    .await?;
```

Use `tracing::Instrument` for futures; never hold an `enter()` guard across an `.await`. Calls to other services through `encore::services` clients (`static ORDERS: encore::services::Client = encore::services::client("orders");`) carry the trace and Request Context.

For libraries that use OTel globals: `encore::opentelemetry::global::set_tracer_provider(encore::telemetry::tracer_provider())`. Encore installs none itself.
