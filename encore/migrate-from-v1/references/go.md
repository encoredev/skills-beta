# Encore.go v1 to v2

Replace the `encore.dev` module with `sdk.encore.dev/v2`, and add `framework.encore.dev/v2` for Encore's API framework. Both are published Go modules; require them at the CLI's version (Go 1.27.4 or newer):

```bash
go get sdk.encore.dev/v2@v2.0.0-beta.18
go get framework.encore.dev/v2/api@v2.0.0-beta.18   # the api package, so go.sum covers a generated main
```

Two ways to serve each service:

- **Keep the `//encore:api` endpoints** on Encore's API framework (`"type": "encore-api"`, see `encore-beta-api`'s Go reference). Endpoints become methods, path parameters move into the request struct, `public` becomes `expose=api`, and Encore generates `main` unless you write one.
- **Port to `net/http` or a router**: the service becomes a `main` package (or names one with `"package": "./cmd/server"`) that ends with `encore.Run(mux)`, declares its routes with an `api.specs` entry and makes them public with `api.expose` rules. See the service skill.

Either way the app needs a gateway: `gateway/encore.gateway.json` with `{"name": "api"}`.

## API mapping

| v1 (`encore.dev/...`) | v2 |
|---|---|
| `//encore:api` functions, `raw` too | Methods with `//encore:api` (`framework.encore.dev/v2/api`), or your router's handlers with an `api.specs` entry |
| `//encore:api public`, `private`, `auth` | `expose=api` (naming the gateway), or nothing for private; `auth` has no equivalent |
| `//encore:service` struct, `initService` | The directive goes; `initService` still builds the value for a generated `main` |
| `//encore:authhandler`, `auth.UserID()` | Middleware (`srv.Use`) or gateway Middleware (`sdk.encore.dev/v2/gateway`) setting a `reqctx` field |
| `//encore:middleware` | `srv.Use` net/http middleware, or your framework's |
| `beta/errs` | `framework.encore.dev/v2/errs` (same `Error`, codes and builder; `errs.HTTPError(w, err)` writes one from any handler). The SDK has no `errs`. |
| `storage/sqldb`: `sqldb.NewDatabase`, `sqldb.Named` | `sdk.encore.dev/v2/storage/postgres`: `postgres.NewDatabase`, `postgres.Named` |
| `sqldb.ErrNoRows` | `postgres.ErrNoRows` (it is `sql.ErrNoRows`) |
| `db.Stdlib()`, `sqldb.Driver` | `db.ConnectionString()` with your own driver |
| `storage/objects` | `storage/objects` (same API) |
| `pubsub` | `pubsub` (handler receives `pubsub.Message[T]`) |
| `storage/cache`: `cache.NewCluster`, keyspaces | `storage/redis`: `redis.NewDatabase` with Redis commands |
| `cron`: `JobConfig{Endpoint: ...}` | `cron`: `JobConfig{Path: ...}` |
| `var secrets struct { Key string }` (app-wide) | `secrets.New[string]("Key", secrets.Config{Scope: secrets.Shared})`; without a scope it's the service's own |
| `config.Load[T]()` with CUE, `config.Value[T]` fields | `config.New[T]("name")` with TOML/JSON files, plain field types |
| `metrics.NewCounter`, `NewGauge`, groups | Same names, plus up-down counters, histograms; scope option |
| `rlog` | `log/slog` |
| `encore.Meta()`, `encore.CurrentRequest()` | `env.Meta()` (`sdk.encore.dev/v2/env`), `gateways.URL("api")`; no `CurrentRequest` |
| Direct calls into another service's package | The generated client `usersapi` (`"clients": ["users"]`), or `services.NewClient("users")` |
| `et` (`MockEndpoint`, `NewTestDatabase`, `Topic`) | None; tests get per-test infrastructure (see the testing skill) |

## Changes per API

Databases: same calls, new package.

```go
// v1
var db = sqldb.NewDatabase("users", sqldb.DatabaseConfig{Migrations: "./migrations"})
// v2
var db = postgres.NewDatabase("users", postgres.DatabaseConfig{Migrations: "./migrations"})
```

`Exec`, `Query`, `QueryRow`, `Begin` keep their signatures. Pass `db.Read()`/`db.Write()` to helpers; passing `db` itself is a parse error.

Pub/Sub:

```go
// v1
var _ = pubsub.NewSubscription(Signups, "send-welcome", pubsub.SubscriptionConfig[*SignupEvent]{
	Handler: func(ctx context.Context, e *SignupEvent) error { return welcome(ctx, e.UserID) },
	RetryPolicy: &pubsub.RetryPolicy{MaxRetries: 10},
})
// v2
var _ = pubsub.NewSubscription(Signups, "send-welcome", pubsub.SubscriptionConfig[*SignupEvent]{
	Handler: func(ctx context.Context, msg pubsub.Message[*SignupEvent]) error { return welcome(ctx, msg.Data.UserID) },
	MaxAttempts: 11, // v1 counted retries, v2 counts deliveries; MinBackoff, MaxBackoff are top-level too
})
```

- `TopicConfig{DeliveryGuarantee: pubsub.AtLeastOnce}` becomes `pubsub.TopicConfig{}`; exactly-once is `ExactlyOnce: true`.
- `OrderingAttribute` becomes `pubsub.NewOrderedTopic`, with the key passed to `Publish`.
- `pubsub.MethodHandler` is gone; use a plain function.
- **Subscriptions start with `encore.Run`/`encore.Serve` (or `encore.Start()`)**; a generated `main` does it. A subscription must be in a package `main` imports.

Caching: no clusters, keyspaces or eviction policies; build keys yourself and encode structs (e.g. JSON).

```go
// v1
var cluster = cache.NewCluster("sessions", cache.ClusterConfig{EvictionPolicy: cache.AllKeysLRU})
var tokens = cache.NewStringKeyspace[string](cluster, cache.KeyspaceConfig{KeyPattern: "session/:key", DefaultExpiry: cache.ExpireIn(time.Hour)})
err := tokens.Set(ctx, id, token)
// v2
var sessions = redis.NewDatabase("sessions", redis.DatabaseConfig{})
err := sessions.String.SetEx(ctx, "session/"+id, token, 3600)
```

`cache.Miss` becomes `redis.ErrNil`.

Cron:

```go
// v1
var _ = cron.NewJob("cleanup", cron.JobConfig{Every: cron.Hour, Endpoint: Cleanup})
// v2: and serve POST /internal/cleanup, a private endpoint or a router route (not exposed)
var _ = cron.NewJob("cleanup", cron.JobConfig{Every: cron.Hour, Path: "/internal/cleanup"})
```

Secrets:

```go
// v1
var secrets struct{ StripeKey string }
stripe.Key = secrets.StripeKey
// v2: v1 secrets were app-wide, so the closest match is a shared one
var stripeKey = secrets.New[string]("StripeKey", secrets.Config{Scope: secrets.Shared})
stripe.Key = stripeKey.Value() // "" locally when unset
```

Metrics now take a context: `ordersPlaced.Increment(ctx)`, `gauge.Set(ctx, v)`.

## Keeping an endpoint (Encore's API framework)

```go
// v1
//encore:api public method=GET path=/users/:id
func Get(ctx context.Context, id int64) (*User, error) { ... }

// v2: service "users" with "type": "encore-api"
type Service struct{}

type GetParams struct {
	ID int64 `path:"id"`
}

//encore:api expose=api method=GET path=/users/{id}
func (s *Service) Get(ctx context.Context, p *GetParams) (*User, error) {
	var u User
	err := db.QueryRow(ctx, "SELECT id, name FROM users WHERE id = $1", p.ID).Scan(&u.ID, &u.Name)
	if errors.Is(err, postgres.ErrNoRows) {
		return nil, &errs.Error{Code: errs.NotFound, Message: "user not found"} // framework.encore.dev/v2/errs
	}
	return &u, err
}
```

- Every endpoint becomes an exported method; one value type per service is enough. Path parameters become `path:"name"` fields of the request struct, so a v1 endpoint with path parameters and a body merges both into one struct.
- `public` becomes `expose=api` (a bare `expose` fails with ENC0028). Endpoints with `auth` need middleware (see `encore-beta-api`).
- Returning `postgres.ErrNoRows` unwrapped also answers 404 `not_found`.

## Porting an endpoint (`net/http`)

```go
// v1
//encore:api public method=GET path=/users/:id
func Get(ctx context.Context, id int64) (*User, error) {
	var u User
	err := db.QueryRow(ctx, "SELECT id, name FROM users WHERE id = $1", id).Scan(&u.ID, &u.Name)
	if errors.Is(err, sqldb.ErrNoRows) {
		return nil, &errs.Error{Code: errs.NotFound, Message: "user not found"}
	}
	return &u, err
}

// v2: service "users" with "api": { "specs": [{ "type": "http", "prefix": "/users" }],
//   "expose": [{ "gateway": "api", "path": "/users/{id}" }] }, and main ending in encore.Run(mux)
mux.HandleFunc("GET /users/{id}", func(w http.ResponseWriter, r *http.Request) {
	id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
	if err != nil {
		http.Error(w, "invalid id", http.StatusBadRequest)
		return
	}
	var u User
	err = db.QueryRow(r.Context(), "SELECT id, name FROM users WHERE id = $1", id).Scan(&u.ID, &u.Name)
	if errors.Is(err, postgres.ErrNoRows) {
		http.Error(w, "user not found", http.StatusNotFound)
		return
	} else if err != nil {
		http.Error(w, "internal error", http.StatusInternalServerError)
		return
	}
	json.NewEncoder(w).Encode(u)
})
```

## Replacing direct service calls

```go
// v1
u, err := users.Get(ctx, id)
// v2: "clients": ["users"] in the caller's encore.service.json
import "orders/encore_gen/clients/usersapi" // by module path
u, err := usersapi.Get(ctx, &usersapi.GetInput{ID: id})
```

- Each endpoint is a function taking `ctx`, an `<Endpoint>Input` (path, query and header fields; the request in `Body`) and `...services.CallOption`. Raw endpoints are left out: call them with `services.NewClient("users")`.
- Errors arrive as `*services.CallError` with the endpoint's code, not the `*errs.Error` v1 returned; check with `services.Code(err)` and translate before returning it from your endpoint.
- For a router-based target, give it an OpenAPI spec (`{ "type": "openapi", "spec": "openapi.json" }` in `api.specs`) to get `encore_gen/clients/usersopenapi`.
