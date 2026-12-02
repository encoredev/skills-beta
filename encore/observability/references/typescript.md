# Logging, metrics and tracing in TypeScript

## Logging: `@encore.dev/sdk/log`

```typescript
import log, { LogLevel } from "@encore.dev/sdk/log";

log.info("order placed", { orderId: order.id, total: order.total });

try {
  await charge(order);
} catch (err) {
  log.error(err, "charge failed", { orderId: order.id }); // warn/error/fatal take the error first
  throw err;
}

const ordersLog = log.withName("orders");          // names the logger
const reqLog = ordersLog.with({ customerId });     // adds fields to every record
const quiet = log.withLevel(LogLevel.Warn);
```

Levels: `trace`, `debug`, `info`, `warn`, `error`, `fatal`; `ENCORE_LOG` sets the lowest logged (`trace` by default, `off` for none). `console.log`, pino and winston output still appears, but as plain text with no fields or trace IDs.

## Metrics: `@encore.dev/sdk/metrics`

```typescript
import { Counter, Gauge, Histogram, UpDownCounter, CounterGroup } from "@encore.dev/sdk/metrics";

/** Orders placed. */                                      // JSDoc = description
export const ordersPlaced = new Counter("orders_placed", { unit: "{order}" });
export const queuedJobs = new UpDownCounter("queued_jobs");
export const openConnections = new Gauge("open_connections");
export const uploadSize = new Histogram("upload_size", { unit: "By", buckets: [1024, 65536, 1048576] });
export const signups = new Counter("signups", { scope: "shared" });   // "service" (default), "shared", "global"

ordersPlaced.increment();          // synchronous
queuedJobs.add(batch.length);
openConnections.set(pool.size);
uploadSize.record(file.length);

interface Outcome { method: string; status: number }
export const requests = new CounterGroup<Outcome>("requests_handled");
requests.with({ method: "GET", status: 200 }).increment();
```

Groups: `CounterGroup`, `UpDownCounterGroup`, `GaugeGroup`, `HistogramGroup`. Bind a shared or global metric declared elsewhere (any language) by name: `CounterGroup.named<Served>("greetings.served")`; it takes the declaration's options. Pass to other code with `metric.ref()`.

OpenTelemetry instruments: `meterProvider().getMeter("payments")` (from `@encore.dev/sdk/metrics` or `@encore.dev/sdk`), exported beside Encore's metrics.

## Tracing: `@encore.dev/sdk/tracing`

Wrap the HTTP listener once, so each request gets a server span that continues the gateway's trace and carries its Request Context. Context then follows `await`, timers and callbacks, with no OTel context manager.

```typescript
// node:http, Express, Fastify's serverFactory, ...: `tracing/node` traces until the response finishes
import { createServer } from "node:http";
import { instrumentHTTP } from "@encore.dev/sdk/tracing/node";

const server = createServer(instrumentHTTP(app));     // app: an Express app or (req, res) handler
```

```typescript
// fetch-style handlers (Bun.serve, Hono, Deno-style): `tracing`
import { instrumentHTTP } from "@encore.dev/sdk/tracing";

Bun.serve({ hostname, port, fetch: instrumentHTTP(app.fetch) });
```

The span is named after the deployed route when one resolves. The fetch variant ends the span when the handler returns its `Response`, not when a streamed body finishes.

Own spans with `span()`, which ends the span when the callback returns or its promise settles, and records a throw or rejection as an error:

```typescript
import { span } from "@encore.dev/sdk/tracing";

const total = await span("price_order", { attributes: { "order.id": order.id } }, async (current) => {
  const total = await priceOrder(order);
  current.setAttribute("order.total", total);
  return total;
});
```

Don't call `end()` inside the callback. Calls to other services through `client("orders")` (`@encore.dev/sdk/services`) carry the trace and Request Context; a plain `fetch` to them carries neither.

## Third-party OpenTelemetry instrumentation

The SDK registers no OTel globals. Pass Encore's providers to the instrumentation, or install them as globals yourself in a module imported first:

```typescript
// otel.ts: import it FIRST in the entry point (import "./otel.ts";)
import { meterProvider, tracerProvider } from "@encore.dev/sdk";
import { context, metrics, trace } from "@opentelemetry/api";
import { AsyncLocalStorageContextManager } from "@opentelemetry/context-async-hooks";
import { registerInstrumentations } from "@opentelemetry/instrumentation";
import { PgInstrumentation } from "@opentelemetry/instrumentation-pg";

context.setGlobalContextManager(new AsyncLocalStorageContextManager().enable());
trace.setGlobalTracerProvider(tracerProvider());
metrics.setGlobalMeterProvider(meterProvider());
registerInstrumentations({ instrumentations: [new PgInstrumentation()] });
```

`tracerProvider().getTracer("orders")` gives a standard OTel tracer whose spans nest with `span()` and the server span. Skip framework server instrumentation (`@opentelemetry/instrumentation-express`, `-http` server spans) when `instrumentHTTP` already wraps the listener: it records a second server span. `@opentelemetry/api` must resolve to the same major version the SDK depends on (1.x).

**Bun:** OTel instrumentations only patch modules loaded through CommonJS (`createRequire(import.meta.url)("pg")`), and Bun's `fetch` has none. Prefer `span()` and the SDK's clients there.
