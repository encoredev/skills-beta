# Testing in Go

`encore test` runs each Go service's `test` strategy: `go test ./...` in the service directory, with the infrastructure provisioned. Use the standard `testing` package and `sdk.encore.dev/v2/encoretest`.

```bash
encore test                                         # every service
encore test -s api                                  # one service
GOFLAGS="-v -run=TestInsert" encore test -s api     # pass go test flags
encore test -s api -- go test -run TestInsert ./... # own command, in the service's directory
encore test --report-dir out --coverage             # junit.xml per service + merged coverage.lcov
```

Set packages in `encore.service.json`: `"test": { "packages": ["./internal/..."] }` (default `["./..."]`), or `{ "cmd": [...] }`. `--report-dir` runs `go test -json` through Encore's reporter, and `--coverage` adds `-coverprofile` in atomic mode (so `GOFLAGS=-race` still works); it can't be combined with your own command.

## Per-test infrastructure: `encoretest.Begin`

```go
import "sdk.encore.dev/v2/encoretest"

func TestSignup(t *testing.T) {
	t.Parallel()
	ctx := encoretest.Begin(t) // this test's own databases, buckets, Redis; released when t ends
	if err := Signup(ctx, "ada"); err != nil {
		t.Fatal(err)
	}
	var n int
	if err := db.QueryRow(ctx, "SELECT count(*) FROM users").Scan(&n); err != nil || n != 1 {
		t.Fatalf("got %d users, %v", n, err)
	}
}
```

Calls with the returned context (or one derived from it) use the test's resources. A call with an unbound context (`context.Background()` deep in a library) still finds the test on its goroutine, goroutines it spawned, or when only one test runs; with several parallel tests and no context it fails and asks for one. A subtest shares its parent's resources unless it calls `Begin` itself. Code in `TestMain` uses the binary's shared instances.

## Pub/Sub, secrets, config

```go
if got := encoretest.Published(ctx, Signups); len(got) != 1 { // messages this test published
	t.Fatalf("published %d", len(got))
}
n, err := encoretest.Deliver(ctx, SendWelcome) // run the subscription's handler on them

encoretest.SetSecret(t, stripeKey, "sk_test")            // this test only
encoretest.SetConfig(t, checkoutCfg, CheckoutConfig{MaxItems: 1}) // validated against the schema
```

Subscriptions never run on their own in service tests, even after `encore.Start`.

## Fixtures

```go
var seeded = encoretest.NewFixture("users.seeded", func(ctx context.Context) error {
	_, err := db.Exec(ctx, "INSERT INTO users (name) VALUES ('ada'), ('grace')")
	return err
})
var invoiced = seeded.Extend("users.invoiced", func(ctx context.Context) error { /* ... */ return nil })

func TestListUsers(t *testing.T) {
	ctx := encoretest.Begin(t, encoretest.WithFixture(seeded)) // or encoretest.WithoutFixture()
	// ...
}
```

`encoretest.UseFixture(seeded)` in `TestMain` or `init` makes it the default for the binary.

## HTTP routes

Build the router in a function that doesn't listen, and test it with `net/http/httptest`, passing the test's context:

```go
func TestMissingUser(t *testing.T) {
	ctx := encoretest.Begin(t)
	rec := httptest.NewRecorder()
	newMux().ServeHTTP(rec, httptest.NewRequestWithContext(ctx, "GET", "/users/999999", nil))
	if rec.Code != http.StatusNotFound {
		t.Fatalf("got %d", rec.Code)
	}
}
```

Encore's API framework: call endpoint methods directly. Request decoding, middleware and the error-to-status mapping don't run, so set Request Context fields yourself and check HTTP behavior with a system test or `encore check`.

## Other services

Generated clients and `services.NewClient("orders")` answer `501` in service tests. Mock them, for example with an `http.Client` whose transport you control, or test the flow as a system test. There's no v1 `et` package.

## System tests: `sdk.encore.dev/v2/encoretest/system`

A package directory with `encore.systest.json`, inside a Go module. Encore generates clients for the app's services into its `encore_gen/`. Tests start with `encoretest.Begin` too, and run with `encore test` or `go test` inside the suite directory.

```go
var billing = postgres.Named("billing")

func TestPlacingAnOrderChargesTheCard(t *testing.T) {
	ctx := encoretest.Begin(t)
	order, err := orders.Place(ctx, &orders.PlaceParams{SKU: "tee", Qty: 2}) // generated client in encore_gen
	if err != nil {
		t.Fatal(err)
	}
	system.Settled(ctx) // billing's subscription has run
	var amount int64
	if err := billing.QueryRow(ctx, "SELECT amount FROM charges WHERE order_id = $1", order.ID).Scan(&amount); err != nil {
		t.Fatal(err)
	}
}
```

Custom clients: `system.URL(ctx, "api")` and `system.Headers(ctx)`. `system.Telemetry(ctx)` returns what the test caused. Browser: `system.Browser(ctx)` with the chromedp adapter (`encoretest/system/chromedp`).
