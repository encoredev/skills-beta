---
name: encore-beta-pubsub
description: Asynchronous messaging in an Encore v2 (beta) app with Pub/Sub topics and subscriptions, in TypeScript, Python, Go or Rust. Covers declaring topics, publishing single messages and batches, subscriptions and the message wrapper, attribute filters, runtime validation, retries and dead letters, ordered topics, cross-language topics, testing with `published`/`deliver`, and the `encore pubsub` commands.
when_to_use: >-
  User is in an Encore v2 app and wants to publish an event, react to one in the background, fan out to several handlers, decouple services, retry failed work, keep per-entity ordering, route only some messages to a subscriber, or inspect or replay messages locally. Also use when a subscription never receives messages. Trigger phrases: "Pub/Sub", "topic", "subscription", "publish", "publishBatch", "event", "background job", "queue", "fan out", "filter", "ordered", "dead letter", "subscriber not receiving", "message.data". SKIP for Redis channels (`encore-beta-redis`) and for v1 apps.
---

# Pub/Sub in Encore v2

CLI commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`).

Topics are app-wide and language-neutral: a Python service can subscribe to a topic a Go service publishes. Encore provisions a local broker for `encore run`, captures messages per test under `encore test`, and uses SNS+SQS or GCP Pub/Sub when deployed.

**Read `references/<lang>.md`** for the service's language (`typescript`, `python`, `go`, `rust`).

## Starting subscriptions differs by language

- **TypeScript:** subscriptions start when declared. The declaring module must be imported at startup.
- **Python:** `encore.run(app)` starts them. With your own server, `await encore.start()` must run on the app's event loop.
- **Go:** `encore.Run(handler)` and `encore.Serve(handler)` start them; serving another way, call `encore.Start()` in `main`.
- **Rust:** `#[encore::pubsub::register]` on the subscription, then `encore::initialize()` (or `run_blocking()`).

A subscription that "never receives anything" is almost always a missing start call or a module that's never imported. A subscription with a `worker` option is consumed only by that Worker (declared under `workers` in `encore.service.json`), not the main process.

## Rules for every language

- Declare topics and subscriptions at module/package scope with literal names and options. Option values computed at runtime are rejected or ignored, depending on the language.
- Names: a topic is 1 to 63 lowercase letters, digits, `-`, `_` and `.` (`order.placed`), starting with a letter and ending with a letter or digit. Subscriptions take the same rule without `.`. Don't rename a deployed topic.
- **Handlers receive a message wrapper, not the payload.** Read `.data` (also `id`, `attributes`, delivery attempt, publish time, ordering key). This is the most common v1-to-v2 mistake.
- Delivery is at-least-once by default. **Make handlers idempotent**, e.g. record processed message IDs. `exactly-once` reduces redelivery but doesn't deduplicate double publishes, and caps throughput (300 msg/s per topic on AWS).
- Type annotations don't validate incoming JSON. Validate with a decoder (TS `decode`, Python Pydantic model as the type argument).
- Always await or check the error of `publish`. Batch publishing (up to 1000 messages) isn't atomic: on partial failure you get a batch error listing which messages failed.
- A throwing handler is retried with backoff (default 10s to 10m), then dead-lettered once it has had `maxAttempts` deliveries (default 100, counting the first; 1 to 100, so 1 means no retries; GCP treats anything below 5 as 5). There is no "retry forever". Concurrency per instance defaults to 100 (at least 1).
- **Filters:** a subscription's `filter` is a string literal over message attributes, so it gets only matching messages: `attrs.region == "eu"`, `!=`, `in [...]`, `not in [...]`, `startsWith "eu-"`, `"region" in attrs`, `and`/`or`/`not (...)`. Use `attrs["iana.org-lang"]` for names with other characters. Unmatched messages are never delivered to it.
- Ordered topics deliver per ordering key in publish order. A failing message blocks its key until it succeeds or is dead-lettered, so choose the retry policy deliberately. On GCP, messages already received behind a failing one can be handled before its retry and are then delivered again after it, and a redelivered message may keep its delivery attempt number.
- The subscription belongs to the service that declares it, and that service's instances handle its messages. Each subscription gets every (matching) message.
- Use another service's topic by binding it by name (`Topic.named(...)` and equivalents) rather than importing its code. To pass a topic to helper code, make a publisher reference (see the reference).
- Request Context fields declared for Pub/Sub travel with the message, and the handler joins the publisher's trace.
- Writing to the database and publishing aren't atomic. If that matters, use a transactional outbox.
- `tags` (string literals) classify a topic or subscription for policies.

## Local inspection

```bash
encore pubsub list                                     # topics, subscriptions, waiting/retrying/dead counts
encore pubsub queue order-placed send-confirmation --state dead
encore pubsub show <message-id>                        # message and its delivery attempts
encore pubsub release order-placed send-confirmation   # redeliver dead and retrying messages
encore pubsub publish order-placed '{"orderId": "1"}' --attr source=cli
encore pubsub publish account-events '{"amount": 5}' --ordering-key acct-1
encore pubsub history order-placed                     # newest first, with each subscription's status
```

Also `pause`, `resume`, `discard` (`--id`, `--state`, `--all`) and `purge`. The MCP server has the same as `pubsub_*` tools. The dev dashboard shows each message inside the trace that published it.

## Testing

Under `encore test`, publishes are captured per test and **subscriptions don't run on their own**. Assert on `published(topic)` and run a subscription's handler with `deliver(subscription)` from the language's testing module; `deliver` applies the filter and decoding as in production and returns how many messages were handled. In system tests (`encore.systest.json`) subscriptions run for real. See `encore-beta-testing`.
