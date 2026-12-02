# Pub/Sub in Go

Package: `sdk.encore.dev/v2/pubsub`.

## Declare a topic

```go
// orders/topics.go
import "sdk.encore.dev/v2/pubsub"

type OrderPlaced struct {
	OrderID    string  `json:"order_id"`
	CustomerID string  `json:"customer_id"`
	Total      float64 `json:"total"`
}

var OrderPlacedTopic = pubsub.NewTopic[*OrderPlaced]("order-placed", pubsub.TopicConfig{
	ExactlyOnce: false, // default: at-least-once
})
```

Bind a topic declared elsewhere (another service or language). Give the type, it can't be inferred:

```go
var orderPlaced = pubsub.Named[*OrderPlaced]("order-placed")
```

Encoding follows the type: `[]byte` as is, a protobuf message (`proto.Message` pointer) as protobuf, anything else as JSON.

## Publish

```go
id, err := OrderPlacedTopic.Publish(ctx, &OrderPlaced{OrderID: id, CustomerID: cid, Total: total})
if err != nil {
	return err
}
_, err = OrderPlacedTopic.Publish(ctx, event, pubsub.Attributes{"region": "eu"})

ids, err := OrderPlacedTopic.PublishBatch(ctx, []pubsub.BatchMessage[*OrderPlaced]{ // at most pubsub.MaxBatchSize (1000)
	{Data: a, Attributes: pubsub.Attributes{"region": "eu"}},
	{Data: b},
})
var batchErr *pubsub.BatchError
if errors.As(err, &batchErr) {
	// batchErr.Errs[i] != nil: message i was not published; ids[i] == ""
}
```

Always check the error. Publish with the request's context: it carries the trace and Request Context to the handler.

## Subscribe

```go
// email/subscriptions.go: its package must be imported by main
var _ = pubsub.NewSubscription(orders.OrderPlacedTopic, "send-confirmation",
	pubsub.SubscriptionConfig[*orders.OrderPlaced]{
		Handler: sendConfirmation,
	})

func sendConfirmation(ctx context.Context, msg pubsub.Message[*orders.OrderPlaced]) error {
	return sendEmail(ctx, msg.Data.CustomerID, "Order "+msg.Data.OrderID+" confirmed")
}
```

**Nothing is delivered until the runtime starts.** `encore.Run(mux)` and `encore.Serve(mux)` (package `sdk.encore.dev/v2`) start it; a `main` that serves another way (such as an API framework service's `api.ListenAndServe`) calls `encore.Start()`. The package declaring a subscription must be imported by `main`. Shortly after start, the runtime warns of each subscription the service hosts that has no handler. Returning `nil` acks; returning an error or panicking retries.

`pubsub.Message[T]` fields: `Data` (decoded), `RawData`, `ID` (stable across redeliveries), `Attributes`, `DeliveryAttempt` (from 1), `PublishTime`, `OrderingKey` (empty on plain topics). v1 handlers received the payload; v2 handlers receive the message.

A payload that fails to decode is logged and retried like a failed handler. There's no `decode` hook in Go: validate `msg.Data` in the handler.

### Options (constants only)

```go
pubsub.SubscriptionConfig[*OrderPlaced]{
	Handler:          sendConfirmation,
	Filter:           `attrs.region == "eu"`, // only matching messages are delivered
	AckDeadline:      60 * time.Second,       // default 30s; the lease is extended while the handler runs
	MessageRetention: 7 * 24 * time.Hour,     // default 7 days
	MinBackoff:       10 * time.Second,       // default 10s
	MaxBackoff:       10 * time.Minute,       // default 10m
	MaxAttempts:      20,                     // default 100, counting the first delivery; 1 (no retries) to 100
	MaxConcurrency:   20,                     // per instance, default 100; at least 1
	Worker:           "mailer",               // consumed by this Worker of the service instead of main
	Tags:             map[string]string{"data": "pii"},
}
```

`MaxRetries`, `pubsub.NoRetries` and `pubsub.InfiniteRetries` are gone.

## Ordered topics

```go
var AccountEvents = pubsub.NewOrderedTopic[*AccountEvent]("account-events", pubsub.TopicConfig{})

_, err := AccountEvents.Publish(ctx, &AccountEvent{Type: "deposit", Amount: 100}, accountID) // key: non-empty, required
```

Batch with `[]pubsub.OrderedBatchMessage[T]{{Data: e, OrderingKey: accountID}}`. Subscribe with `pubsub.NewSubscription` as usual. Bind one declared elsewhere with `pubsub.NamedOrdered[T]("account-events")`.

## Passing a topic to other code

A `*Topic` can't be passed or assigned (parse error). Make a reference:

```go
var publisher = pubsub.TopicRef[pubsub.Publisher[*OrderPlaced]](OrderPlacedTopic)

func notify(ctx context.Context, p pubsub.Publisher[*OrderPlaced], e *OrderPlaced) error {
	_, err := p.Publish(ctx, e)
	return err
}
```

For an ordered topic: `pubsub.OrderedTopicRef[pubsub.OrderedPublisher[T]](topic)`.

## Tests

```go
import "sdk.encore.dev/v2/encoretest"

func TestPlaceOrder(t *testing.T) {
	ctx := encoretest.Begin(t)
	placeOrder(ctx, "c1")
	if got := encoretest.Published(ctx, orders.OrderPlacedTopic); len(got) != 1 {
		t.Fatalf("published %d", len(got))
	}
	if _, err := encoretest.Deliver(ctx, sendConfirmationSub); err != nil { // runs the handler on captured messages
		t.Fatal(err)
	}
}
```

`Deliver` takes the `*pubsub.Subscription[T]`, so keep it in a variable rather than `_`.
