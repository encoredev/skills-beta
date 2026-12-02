# Logging, metrics and tracing in Python

## Logging: `from encore import logs`

```python
from encore import logs

logs.info("Order placed", order_id=order.id, total=14900)   # keyword arguments are fields

try:
    await charge_customer(customer_id, amount)
except PaymentError:
    logs.exception("Payment authorization failed", customer_id=customer_id)  # ERROR + the active exception
    raise
```

Helpers: `debug`, `info`, `warning`, `error`, `critical`, `exception`. They write through the `encore.logs` logger, at `INFO` by default, in Encore's JSON line format with trace and span IDs. Field names that collide with reserved ones (`message`, `level`, `trace_id`, ...) are prefixed with `raw.`.

Standard `logging` calls become structured when you attach Encore's handler (Encore never touches root handlers itself):

```python
import logging
from encore.logs import StructuredLogHandler

logging.basicConfig(level=logging.INFO, handlers=[StructuredLogHandler()])
log = logging.getLogger(__name__)
log.info("order created", extra={"order_id": order.id})
```

`print()` output is collected as plain text.

## Metrics: `from encore import metrics`

```python
orders_placed = metrics.Counter("orders_placed", description="Orders placed.")
queued = metrics.UpDownCounter("jobs_queued", unit="{job}")
oven = metrics.Gauge("oven_temperature", unit="Cel")
latency = metrics.Histogram("order_latency", unit="s", buckets=[0.1, 1, 10])   # literal list
requests = metrics.Counter("requests", scope="shared", unit="{request}")       # "service" (default), "shared", "global"

orders_placed.increment()   # add() ignores negative amounts on a Counter
queued.add(12)
oven.set(180.5)
latency.record(0.25)
```

Labels (`TypedDict` or frozen dataclass, named directly in the subscript):

```python
class Outcome(TypedDict):
    method: str
    status: int

requests_handled = metrics.CounterGroup[Outcome]("requests_handled")
requests_handled.with_labels({"method": "GET", "status": 200}).increment()
```

Label values: `str`, `int`, `bool`. Bind a shared or global metric declared elsewhere (any language) by name: `metrics.Counter.named("cache.hits")`, `metrics.CounterGroup[Outcome].named(...)`; it takes the declaration's options. Pass to other code with `metric.ref()`. OTel instruments: `metrics.meter_provider().get_meter("payments")`.

## Tracing: `from encore import tracing`

**With `encore.run(app)`** each request gets a server span, named after the deployed route, continuing the caller's trace and Request Context. It turns FastAPI's own spans off for its requests; `encore.run(app, server_spans=False)` leaves them to FastAPI, and `tracing=False` records none. **With your own server**, add Encore's middleware:

```python
from encore.server import asgi, wsgi

app.add_middleware(asgi.Middleware)   # FastAPI, Starlette
app = wsgi.Middleware(app)            # Flask, Django's WSGI app
```

Own spans:

```python
with tracing.span("load_user", attributes={"user.id": user_id}) as span:
    user = await load_user(user_id)
    span.set_attribute("user.plan", user.plan)
```

The span is current inside the block (plain `with`, also in async code); an uncaught exception is recorded and marks it failed. Calls to other services through `encore.services.httpx` (or the `requests`, `aiohttp`, `niquests` modules) carry the trace and Request Context.

## Third-party OpenTelemetry instrumentation

Neither `encore.run` nor the middleware installs OTel globals. Pass Encore's provider to the instrumentor:

```python
from encore.tracing import tracer_provider
from opentelemetry.instrumentation.httpx import HTTPXClientInstrumentor

HTTPXClientInstrumentor().instrument(tracer_provider=tracer_provider())
tracer = tracer_provider().get_tracer(__name__)   # standard OTel tracer, nests with tracing.span
```

Or, if the app owns global OTel setup, install it once before instrumenting: `trace.set_tracer_provider(tracer_provider())`. FastAPI's own telemetry takes `FastAPI(telemetry={"tracer_provider": tracer_provider()})` (with `server_spans=False`). Importing `encore` sets `OTEL_SEMCONV_STABILITY_OPT_IN=http`, which instrumentation packages read at import, so import `encore` first.
