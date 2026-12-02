# Pub/Sub in Python

Import: `from encore import pubsub`.

## Declare a topic

```python
# orders/events.py
from encore import pubsub
from pydantic import BaseModel

class OrderPlaced(BaseModel):
    order_id: int
    amount: int

orders = pubsub.Topic[OrderPlaced]("order-placed")             # type arg optional, for type checking only
payments = pubsub.Topic("payment-received", exactly_once=True)
```

Bind a topic declared elsewhere: `pubsub.Topic.named("user.signed-up")` (or `OrderedTopic.named`).

## Publish

```python
message_id = await orders.publish(OrderPlaced(order_id=1, amount=100))
await signups.publish({"user_id": 42}, attributes={"region": "eu"})

try:
    ids = await orders.publish_batch([                         # at most pubsub.MAX_BATCH_SIZE (1000)
        pubsub.BatchMessage(OrderPlaced(order_id=2, amount=5), attributes={"region": "eu"}),
        pubsub.BatchMessage(OrderPlaced(order_id=3, amount=7)),
    ])
except pubsub.PublishBatchError as err:
    err.results                                                # per message: id or exception, input order
```

Payload: a top-level Pydantic v2 model, any JSON-serializable value, or `bytes`. A dataclass, or a model nested inside a plain dict, raises `TypeError`.

## Subscribe

```python
async def send_receipt(message: pubsub.Message[OrderPlaced]) -> None:
    print("Sending receipt for", message.data.order_id)

receipts = pubsub.Subscription[OrderPlaced](orders, "send-receipt", handler=send_receipt)
```

The subscription's **type argument** chooses the decoder (the handler annotation doesn't):

| Declaration | `message.data` |
|---|---|
| `Subscription[MyModel]` | Pydantic v2 model, validated |
| `Subscription` or `Subscription[pubsub.JSON]` | `json.loads` output, unvalidated |
| `Subscription[bytes]` | raw bytes |

Dataclasses, unions of models and string forward references aren't supported.

Message fields: `data`, `raw_data`, `attributes`, `id`, `delivery_attempt`, `publish_time` (UTC datetime), `ordering_key`.

### Start the consumers

`encore.run(app)` starts them for you (see the service skill). With your own server, **nothing is delivered until `await encore.start()` runs on the app's event loop**, after the modules declaring subscriptions are imported:

```python
import encore
import orders.events  # noqa: F401  (declares the subscriptions)

@asynccontextmanager
async def lifespan(app: FastAPI):
    await encore.start()
    yield

app = FastAPI(lifespan=lifespan)
```

Don't call it under a separate `asyncio.run()` that closes before the server starts. If a declared subscription has no running handler, Encore logs a warning shortly after startup.

### Options (literals only)

```python
pubsub.Subscription[SignupEvent](
    signups, "send-welcome-email", handler=send_welcome_email,
    filter='attrs.region == "eu"',  # only matching messages are delivered
    ack_deadline="60s",       # default 30s; the lease is extended while the handler runs
    message_retention="7d",   # default 7d
    min_backoff="5s",         # default 10s
    max_backoff="5m",         # default 10m
    max_attempts=10,          # default 100, counting the first delivery; 1 (no retries) to 100
    max_concurrency=20,       # per instance, default 100
    worker="mailer",          # consumed by this Worker of the service instead of its main process
    tags={"data": "pii"},
)
```

A non-literal value is silently ignored and the default is used. `max_retries`, `NO_RETRIES` and `INFINITE_RETRIES` are gone.

## Ordered topics

```python
cart_events = pubsub.OrderedTopic("cart-events")
await cart_events.publish({"event": "checkout_started"}, ordering_key=str(cart_id))
await cart_events.publish_batch([pubsub.OrderedBatchMessage({"event": "paid"}, ordering_key=str(cart_id))])
```

## Passing a topic to other code

```python
publisher = orders.ref(pubsub.Publisher)   # can only publish

async def notify(publisher: pubsub.Publisher[OrderPlaced], event: OrderPlaced) -> None:
    await publisher.publish(event)
```

For an ordered topic: `topic.ref(pubsub.OrderedPublisher)`.

## Tracing and Request Context

A handler runs in its message's delivery span: spans it starts, and calls it makes through `encore.services` clients, join the message's trace. Request Context fields declared with `pubsub=True` and set when publishing are readable in the handler (`field.get()`).

## Tests

```python
from encore.testing import deliver, published

async def test_order_sends_receipt():
    await place_order(1)
    assert len(published(orders)) == 1
    assert await deliver(receipts) == 1   # runs the handler on captured messages
```
