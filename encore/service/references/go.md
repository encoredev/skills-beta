# Go services

## Install the SDK

The module is `sdk.encore.dev/v2` (and `framework.encore.dev/v2` for Encore's API framework), published like any Go module. Require it at the CLI's version:

```bash
go get sdk.encore.dev/v2@v2.0.0-beta.18   # matches `encore version`
```

```
module orders

go 1.27.4

require sdk.encore.dev/v2 v2.0.0-beta.18
```

The SDK needs Go 1.27.4 or newer (with `GOTOOLCHAIN=auto` Go downloads it). Encore builds from the app's own `go.mod`, statically; there's no generated `go.work`. `encore service new` writes the `go.mod` for you (the `go-hello-world` template uses only the standard library, no SDK).

## Starting the process

Go has a launch convention, so the manifest needs no process keys: Encore builds and runs the main package in the service directory. `"package": "./cmd/server"` picks another main package, for `encore run` and the deploy build alike. A service with `"type": "encore-api"` and no `main` at its root gets a generated one (see `encore-beta-api`). Anything else:

```json
"dev": { "cmd": ["./bin/server"], "before": "make server" },
"build": { "cmd": ["make", "release"] },
"start": ["/app/server"]
```

`test` defaults to `go test ./...`; `"test": { "packages": ["./internal/..."] }` narrows it.

## Server

Keep the router (`net/http`, chi, gin, echo). End `main` with `encore.Run`:

```go
package main

import (
	"net/http"

	encore "sdk.encore.dev/v2"
)

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /orders/{id}", getOrder)
	// ... routes ...
	encore.Run(mux)
}
```

`encore.Run(h)` listens on `ENCORE_LISTEN_ADDR` (outside Encore, `PORT` or 8080) over HTTP/1.1 and h2c, starts Pub/Sub subscriptions, gives each request its trace and Request Context and a server span named after the `ServeMux` pattern it matched, drains in-flight requests on shutdown, and exits: 0 if the shutdown finished in time, else 1. It never returns, so `main`'s deferred calls don't run.

- `encore.Serve(mux)` does the same and returns once the shutdown is complete (nil, or why not), for a `main` with work to do afterwards.
- `encore.Run(nil)`: a service that only handles Pub/Sub messages.
- Options: `encore.WithServer(func(*http.Server))` to set timeouts, `encore.WithoutTracing()`.
- Another router: name the span from its middleware with `tracing.SetRoute(ctx, "/orders/{id}")` (a route template, never the raw path).
- Serving without `Run`/`Serve`: wrap the handler once with `tracing.Middleware(mux)` (`sdk.encore.dev/v2/tracing`), call `encore.Start()` before serving (**no subscription receives anything until it's called**), and register the drain with `shutdown.OnShutdown(srv.Shutdown)`.

On `SIGTERM`/`SIGINT`, Encore stops fetching Pub/Sub messages, waits for in-flight handlers and `OnShutdown` drains (each gets `shutdown.DrainContext()`), closes infrastructure, flushes telemetry and exits. A second signal stops the waiting. Other hooks in `sdk.encore.dev/v2/shutdown`: `Started()` and `Cleanup()` channels, `CurrentPhase()` for readiness checks, `Begin(err)`, `ForceCleanup()`, `IgnoreSignals()`, `Wait()`, `Finish()`, `Exit()`.

## Calling other services

```go
import "sdk.encore.dev/v2/services"

var users = services.NewClient("users") // string literal, at package scope or called directly

resp, err := users.Get(ctx, "/users/123") // also Post, Put, Patch, Delete, Do
```

- Pass the incoming request's context, or the trace and Request Context are lost. For a goroutine that outlives the request, pass `context.WithoutCancel(ctx)`.
- `services.BaseURL("users")` gives the URL alone (no trailing slash). With your own `http.Client`, set `Transport: services.Transport(nil)` (wrap another `RoundTripper` by passing it).

Generated clients, for a target with an `openapi`, `graphql` or `grpc` spec, or an `encore-api` service (its client is named `api`), listed in the caller's `"clients": ["users"]`: one package per API at `<service dir>/encore_gen/clients/<service><api>`, imported by module path:

```go
import "orders/encore_gen/clients/usersopenapi"

user, err := usersopenapi.GetUser(ctx, &usersopenapi.GetUserInput{ID: 1}, services.WithTimeout(time.Second))
if services.Code(err) == services.NotFound { /* ... */ }
user, err = services.UnlessNotFound(usersopenapi.GetUser(ctx, in)) // nil, nil when not found
slow := &usersopenapi.Client{Timeout: 2 * time.Second}              // shared settings; BaseURL for mocks
```

Failed calls return `*services.CallError`. Don't edit `encore_gen/`.

## Gateway Middleware

A service with `"gateway": {}` serves only its Middleware, from `sdk.encore.dev/v2/gateway`:

```go
func main() {
	authenticate := &gateway.Middleware{
		Name:  "authenticate",
		Match: gateway.Not(gateway.PathPrefix("/webhooks")), // optional
		OnRequest: func(ctx context.Context, req *gateway.Request) error {
			user, err := verify(req.Header("Authorization"))
			if err != nil {
				return gateway.Reject(gateway.Unauthenticated, "invalid token")
			}
			return gateway.Set(req, auth.CurrentUser, user) // a reqctx field
		},
	}
	if err := gateway.Serve(authenticate); err != nil {
		log.Fatal(err)
	}
}
```

Also `OnResponse`, `OnComplete`, `Timeout`, `gateway.Respond(...)`. Middleware only see public requests routed by that gateway.

## Metadata

```go
import (
	"sdk.encore.dev/v2/env"
	"sdk.encore.dev/v2/gateways"
)

meta := env.Meta()
meta.Environment.Type  // env.EnvProduction, EnvDevelopment, EnvEphemeral, EnvLocal, EnvTest
meta.Environment.Cloud // env.CloudAWS, CloudGCP, CloudAzure, EncoreCloud, CloudLocal
gateways.URL("api")    // the gateway's base URL, no trailing slash
```

`meta.Gateways["api"]` has `Name`, `URL` (a `url.URL`) and `Origins`.

Request Context: typed values the gateway (or a caller) attaches to a request. Declare with `reqctx.NewField[T]("user", reqctx.FieldConfig{})` from `sdk.encore.dev/v2/reqctx`, read with `field.Get(ctx)`, set for outgoing calls with `field.With(ctx, v)`; bind one declared elsewhere with `reqctx.Named[T]("user")`. `encore.Run`/`Serve` and `tracing.Middleware` extract it from requests; clients can't set it.
