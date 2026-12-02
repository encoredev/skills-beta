---
name: encore-beta-observability
description: Logging, metrics and distributed tracing in an Encore v2 (beta) app, in TypeScript, Python, Go or Rust. Covers structured logs correlated with traces, counters/gauges/histograms with labels and scopes, the SDK's own span helpers and HTTP server instrumentation, passing Encore's OpenTelemetry providers to third-party instrumentation, cross-service trace and Request Context propagation, redaction, and the `encore logs`, `encore trace` and `encore metrics` commands.
when_to_use: >-
  User is in an Encore v2 app and wants to add or improve logs, count or measure something, see their framework's requests or outgoing HTTP calls in traces, connect traces across services, add custom spans, or read logs, traces or metrics locally. Also use when requests show up untraced, spans are missing a parent, or logs have no trace IDs. Trigger phrases: "logging", "log fields", "metrics", "counter", "histogram", "tracing", "OpenTelemetry", "OTel", "span", "instrumentHTTP", "tracing.Middleware", "traceparent", "encore logs", "encore trace", "encore metrics", "dev dashboard", "instrumentation", "redact".
---

# Observability in Encore v2

CLI commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`).

Encore records telemetry through its own pipeline, with no setup: gateway requests, calls between services, and every SDK operation (queries, publishes, message handling, bucket, Redis and ClickHouse calls). Two things are yours:

1. **A server span per request in your service.** Use the SDK's server wrapper: TypeScript `instrumentHTTP`, Go `encore.Run`/`encore.Serve` (or `tracing.Middleware`), Python `encore.run(app)` (or Encore's ASGI/WSGI middleware), Rust `encore::telemetry::http::start_span` in a middleware. It continues the gateway's trace and reads the request's Request Context, so SDK calls in the handler become its children. Without it, each SDK call starts a trace of its own.
2. **Spans of your own** with the SDK's span helper (`span()`, `tracing.Start`, `tracing.span`, `tracing` crate spans with Encore's layer).

**Encore installs no OpenTelemetry globals** (tracer, meter or logger provider, propagator, context manager). Third-party instrumentation (Express, Fastify, `pg`, Prisma, `otelhttp`, httpx, ...) records into Encore only when you pass it Encore's provider (`tracerProvider()`, `meterProvider()` and equivalents), or when you install those as the globals yourself. Native spans and OTel spans share one context and nest either way. Don't wrap one handler in both Encore's server wrapper and a framework's server instrumentation: that records two server spans.

**Read `references/<lang>.md`** for the service's language (`typescript`, `python`, `go`, `rust`).

## Logging

- Use the SDK's structured logger (Go: `slog`, which the SDK installs as the default handler; Rust: Encore's `tracing` layer or `log` logger) so each record carries fields and the active trace/span IDs. Plain `console.log`/`print` output is collected but uncorrelated.
- **Constant messages, details in fields:** `log.info("order placed", { orderId })`, not an interpolated string. Constant messages can be searched and counted.
- Log errors with the error object so type and stack are recorded. Log a failure once, where it's handled.
- `ERROR` for operations that failed unexpectedly; expected outcomes (declined payment, failed validation) are not errors. `WARNING` for recovered problems. `INFO` for meaningful, low-volume events.
- Don't log what the trace already shows ("querying database"). Log business events and decisions with their IDs.
- **Never log** passwords, tokens, API keys, authorization headers, secret values or payment details. Prefer internal IDs over emails. Encore does not redact log fields.

## Metrics

- Declare at module scope with a literal name. Kinds: `Counter` (only up), `UpDownCounter`, `Gauge` (last value), `Histogram` (distributions), plus a `*Group` of each for typed labels. Units are UCUM (`"s"`, `"By"`, `"{request}"`).
- **Scope** is an option, written as a literal: `service` (default; owned by the declaring service, exported as `<service>.<name>`), `shared` (several services record to one app-wide name), `global` (any code, including shared libraries). Declare a shared or global metric once; elsewhere, import it or bind it by name (`named(...)`), which works across languages.
- Pass a metric to helpers as its reference (`ref()`/`Ref()`/`reference()`), so Encore attributes the usage.
- Labels: one time series per combination. Use low-cardinality values (status, region), **never user IDs or URLs**.
- When you only need how often something happens, use a metric, not a log line.
- OpenTelemetry instruments of your own (observable gauges, ...) come from the SDK's meter provider and are exported beside Encore's metrics.

## Tracing

- Name spans after the operation, with bounded names (`place_order`); put IDs in attributes, never in the name.
- Calls between services join one trace and carry Request Context when made through the SDK's service clients (TypeScript `client("orders")`, Go `services.Transport`/generated clients, Python `encore.services.httpx`, Rust `encore::services`). A plain HTTP client sends neither unless you inject them. Traces cross languages.
- Request Context fields (such as the signed-in user) follow the request into every service it reaches and into Pub/Sub handlers for fields declared with `pubsub: true`. The MCP `propagation` tool lists calls that lost them.
- Encore decides sampling. Deployed environments redact endpoints and fields marked sensitive; `encore run --redact` (and `encore test --redact`) shows the redacted form locally. **Third-party spans are not redacted**, even through Encore's provider: they may record raw URLs, queries or headers.

## Viewing locally

```bash
encore logs                                   # latest session; works when the app isn't running
encore logs --errors --svc orders --since 10m
encore logs req/4f2a91c0                      # one entry, by printed ID or trace ID prefix
encore trace list                             # add --test for the system test session
encore trace get <trace-id>
encore metrics list --since 15m               # add --watch to refresh
encore metrics get shop.orders_placed --since 5m --attr outcome=error --group-by outcome
encore dashboard                              # local dev dashboard: traces, logs, metrics, architecture
```

With the `encore` MCP server, the same data is in `logs`, `traces_list`, `traces_get`, `metrics_list`, `metrics_get` and `attributes_list` (pass `test_session: true` for system tests). Deployed logs: `encore logs --env <name>` (see `encore-beta-deploy`); deployed traces and metrics are in the Encore Cloud dashboard.
