# Pub/Sub in TypeScript

Package: `@encore.dev/sdk/pubsub`.

## Declare a topic

```typescript
// orders/topics.ts
import { Topic } from "@encore.dev/sdk/pubsub";

export interface OrderPlaced { orderId: string; customerId: string; total: number }

export const orderPlaced = new Topic<OrderPlaced>("order-placed", {
  deliveryGuarantee: "at-least-once", // default; or "exactly-once"
});
```

Bind a topic declared elsewhere (another service or language). Give the type, it can't be inferred:

```typescript
const orderPlaced = Topic.named<OrderPlaced>("order-placed");
```

An ordered topic binds with `OrderedTopic.named<T>("name")`.

## Publish

```typescript
const messageId = await orderPlaced.publish({ orderId, customerId, total });
await orderPlaced.publish(event, { region: "eu" }); // string attributes, usable in filters

import { PublishBatchError } from "@encore.dev/sdk/pubsub";
try {
  const ids = await orderPlaced.publishBatch([          // at most MaxBatchSize (1000)
    { data: a, attributes: { region: "eu" } },
    { data: b },
  ]);
} catch (err) {
  if (err instanceof PublishBatchError) err.results;     // per message: { id } or { error }, input order
}
```

Payloads are JSON. For bytes, declare `Topic<Buffer>` (or `Uint8Array`) and publish a `Buffer`. Always `await` publish.

## Subscribe

```typescript
// email/subscriptions.ts: must be imported at startup
import { Subscription } from "@encore.dev/sdk/pubsub";
import { orderPlaced } from "../orders/topics";

export const sendConfirmation = new Subscription(orderPlaced, "send-confirmation", {
  handler: async (message) => {
    await sendEmail(message.data.customerId, `Order ${message.data.orderId} confirmed`);
  },
});
```

Subscriptions start as soon as they're declared. There's no start call in TypeScript, but the declaring module must be imported by the service's entry point.

The handler gets a `Message<T>`: `data` (already decoded), `rawData` (Buffer), `id` (stable across redeliveries), `attributes`, `deliveryAttempt` (from 1), `publishTime` (Date), `orderingKey` (or `null`). It is **not** the payload itself (v1 handlers received the payload), and `data` is not a string: don't `JSON.parse` it.

### Validate at runtime

```typescript
import { z } from "zod";
const Schema = z.object({ orderId: z.string(), customerId: z.string(), total: z.number() });

new Subscription(orderPlaced, "send-confirmation", {
  decode: (data) => Schema.parse(data), // failure = failed handler, retried
  handler: async (message) => { /* message.data is validated */ },
});
```

Write callbacks as properties (`decode: (data) => ...`). The parser rejects shorthand (`{ handler }`) and method syntax (`decode(data) { ... }`).

Bytes: `encoding: "raw"` makes `data` the raw `Buffer`; a `Topic<Buffer>` subscription must set it. With `encoding: "raw"`, `decode` parses a custom format from the bytes.

### Options (literals only)

```typescript
new Subscription(orderPlaced, "send-confirmation", {
  handler,
  filter: `attrs.region in ["eu", "uk"]`,  // only matching messages are delivered
  retryPolicy: { minBackoff: "10s", maxBackoff: "10m", maxAttempts: 20 }, // defaults 10s / 10m / 100
  ackDeadline: "60s",       // default 30s; the lease is extended while the handler runs
  messageRetention: "7d",   // default 7 days
  maxConcurrency: 20,       // per instance, default 100; no effect on Encore Cloud
  worker: "mailer",         // consumed by this Worker of the service instead of its main process
  tags: { data: "pii" },
});
```

`maxAttempts` counts the first delivery and must be a literal from 1 (no retries) to 100. `maxRetries`, `NoRetries` and `InfiniteRetries` are gone.

## Ordered topics

```typescript
import { OrderedTopic } from "@encore.dev/sdk/pubsub";

export const accountEvents = new OrderedTopic<AccountEvent>("account-events");
await accountEvents.publish({ type: "deposit", amount: 100 }, accountId); // key: non-empty string, required
await accountEvents.publishBatch([{ data: e1, orderingKey: accountId }, { data: e2, orderingKey: accountId }]);
```

## Passing a topic to other code

```typescript
import type { Publisher } from "@encore.dev/sdk/pubsub";

async function notify(topic: Publisher<OrderPlaced>, event: OrderPlaced) {
  await topic.publish(event);
}
await notify(orderPlaced.ref<Publisher<OrderPlaced>>(), event);
```

For an ordered topic the permission is `OrderedPublisher<T>`.

## Tests

```typescript
import { deliver, published } from "@encore.dev/sdk/testing";

test("placing an order sends a confirmation", async () => {
  await placeOrder({ customerId: "c1" });
  expect(published(orderPlaced)).toHaveLength(1);
  expect(await deliver(sendConfirmation)).toBe(1); // runs the handler on captured messages
});
```
