# Logging, metrics and tracing in Go

Module: `sdk.encore.dev/v2`, at the version `encore version` reports.

## Logging: `log/slog`

The SDK installs its handler as slog's default at startup, so `slog.Info` and the standard `log` package print in Encore's format with no setup. Use the `Context` variants so records carry the trace and span IDs:

```go
slog.InfoContext(ctx, "order placed", "order_id", order.ID, "total", order.Total)

if err := charge(ctx, order); err != nil {
	slog.ErrorContext(ctx, "charge failed", "order_id", order.ID, "err", err)
	return err
}

ordersLog := slog.With("customer_id", customerID) // fields on every record
```

A named logger, or other options:

```go
import "sdk.encore.dev/v2/env"

logger := slog.New(env.NewLogHandler(&env.LogHandlerOptions{
	Name:      "orders",        // instrumentation scope; default is the main module's path
	Level:     slog.LevelDebug, // default Info
	AddSource: true,
}))
```

`ENCORE_LOG_FORMAT` (`pretty`, `json`, `gcp`, `off`) overrides the format. There's no `rlog` in v2: use slog.

## Metrics: `sdk.encore.dev/v2/metrics`

```go
import "sdk.encore.dev/v2/metrics"

// Orders placed.                                         (doc comment = description)
var ordersPlaced = metrics.NewCounter[uint64]("orders_placed", metrics.CounterConfig{Unit: "{order}"})
var queuedJobs = metrics.NewUpDownCounter[int64]("queued_jobs", metrics.UpDownCounterConfig{})
var openConnections = metrics.NewGauge[int64]("open_connections", metrics.GaugeConfig{})
var uploadSize = metrics.NewHistogram("upload_size", metrics.HistogramConfig{Unit: "By", Buckets: []float64{1024, 65536, 1048576}})
var revenue = metrics.NewCounter[float64]("revenue", metrics.CounterConfig{Scope: metrics.Shared}) // Service (default), Shared, Global; a literal

ordersPlaced.Increment(ctx) // every call takes ctx: sampled spans become exemplars
queuedJobs.Add(ctx, int64(len(batch)))
openConnections.Set(ctx, int64(pool.Size()))
uploadSize.Record(ctx, float64(len(file)))

type Outcome struct {
	Method string // label "method"; fields become snake_case labels
	Status int
}

var requests = metrics.NewCounterGroup[Outcome, uint64]("requests_handled", metrics.CounterConfig{})
requests.With(Outcome{Method: "GET", Status: 200}).Increment(ctx)
```

Value types: counters `uint64`/`float64`, up-down counters `int64`/`float64`, gauges `int64`/`uint64`/`float64`, histograms `float64`. Labels are strings, bools or integers. Groups: `NewCounterGroup`, `NewUpDownCounterGroup`, `NewGaugeGroup`, `NewHistogramGroup`. Bind a shared or global metric by name: `metrics.NamedCounterGroup[Served, uint64]("greetings.served")`. Pass to other code with `metric.Ref()`.

OpenTelemetry instruments: `metrics.MeterProvider().Meter("payments")`.

## Tracing: `sdk.encore.dev/v2/tracing`

`encore.Run(mux)` (or `encore.Serve`, which returns instead of exiting) serves on `ENCORE_LISTEN_ADDR` and wraps the handler in `tracing.Middleware`: a server span per request, named after the `http.ServeMux` pattern it matched, continuing the caller's trace and Request Context.

```go
import encore "sdk.encore.dev/v2"

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("POST /orders/{id}", placeOrder)
	encore.Run(mux)
}
```

Serving yourself, wrap the router once: `&http.Server{Handler: tracing.Middleware(mux)}`. With another router (chi, gin, echo), call `tracing.SetRoute(ctx, "/orders/{id}")` from its middleware once it matched, so the span gets the route template. Use `http.ResponseController` for Flush/Hijack, not type assertions on the wrapped writer.

Own spans:

```go
ctx, span := tracing.Start(ctx, "place_order")
defer span.End()
span.SetAttributes(tracing.String("order.id", id))
if err := save(ctx); err != nil {
	span.RecordError(err) // records the exception and an error status
	return err
}
```

Database, Redis, bucket and Pub/Sub calls are children of the span in the `ctx` you pass. Calls to other services: generated clients, `services.NewClient("orders")`, or an `http.Client` with `services.Transport(...)` carry the trace and Request Context.

## Third-party OpenTelemetry instrumentation

Encore installs no OTel globals. Pass its providers to instrumentation options, or install them yourself:

```go
otelhttp.NewTransport(http.DefaultTransport,
	otelhttp.WithTracerProvider(tracing.TracerProvider()),
	otelhttp.WithPropagators(tracing.Propagator()))

// or, first thing in main:
otel.SetTracerProvider(tracing.TracerProvider())
otel.SetMeterProvider(metrics.MeterProvider())
otel.SetTextMapPropagator(tracing.Propagator()) // W3C trace context in; Request Context extraction
```

`tracing.Propagator()` injects only W3C trace context, so third parties never see Request Context. Don't wrap a handler in both `tracing.Middleware` (or `encore.Run`) and `otelhttp.NewHandler`. A service on Encore's API framework (`"type": "encore-api"`, see `encore-beta-api`) gets a server span per endpoint already; don't add server instrumentation to it.
