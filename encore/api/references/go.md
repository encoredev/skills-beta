# Encore's API framework in Go

Module: `framework.encore.dev/v2` (package `framework.encore.dev/v2/api`, errors in `framework.encore.dev/v2/errs`), published beside `sdk.encore.dev/v2`. Require both at the CLI's version:

```bash
go get framework.encore.dev/v2/api@v2.0.0-beta.18   # the api package, not just the module
go get sdk.encore.dev/v2@v2.0.0-beta.18             # if the service uses the Infra SDK
```

**`go get` the `api` package even when Encore generates `main`:** the generated `main` imports it, but your code doesn't, so `go mod tidy` leaves its dependencies out of `go.sum` and the build fails with `missing go.sum entry ... (imported by framework.encore.dev/v2/api)`. Bodies are `encoding/json/v2`, so the service needs Go 1.27.4 or newer.

## The program

Either let Encore generate `main`, or write it. **Generated:** a service whose root package isn't `main` (and that sets no `package` or `dev`) gets a `main` at build time, never written into the app. It makes each endpoint type with the package's `initService` if it declares one returning that type, else `new(T)`, binds them, starts Pub/Sub subscriptions and serves:

```go
// orders/orders.go: package orders, no main
type Service struct{ mu sync.Mutex; orders []*Order }

func initService() (*Service, error) { return &Service{}, nil } // optional, may be unexported
```

**Your own `main`**, needed for middleware or to construct values yourself:

```go
package main

import (
	"log"

	"framework.encore.dev/v2/api"
	encore "sdk.encore.dev/v2"
)

func main() {
	srv := api.NewServer()
	api.Handle(srv, &Service{users: map[int64]*User{}}, &admin.Admin{}) // pointers for pointer receivers
	srv.Use(authMiddleware)                                               // optional
	encore.Start()                                                        // starts Pub/Sub subscriptions
	log.Fatal(api.ListenAndServe(srv))
}
```

- `ListenAndServe` listens on `ENCORE_LISTEN_ADDR`, takes part in Encore's graceful shutdown and exits the process when it's done. `*api.Server` is an `http.Handler`, so it can also be mounted in another mux. It records its own server span per request: don't wrap it in `otelhttp` or `tracing.Middleware`.
- `api.Handle` panics on a value whose type has no endpoints, an endpoint bound twice, a bad signature, or a call after serving began. An endpoint no value serves answers 501 and is warned about at startup. Outside Encore (plain `go run`) `Handle` always panics: run with `encore run`.
- The generated `main` imports only the packages that declare endpoints. A subscription in a package none of them imports never starts (the runtime warns).

## Endpoints

```go
import (
	"context"

	"framework.encore.dev/v2/errs"
)

type GetParams struct {
	ID     int64  `path:"id"`
	Locale string `header:"Accept-Language"`
	Fields []string                              // untagged on GET: query ?fields=a&fields=b
}

type UserResponse struct {
	User                                         // embedded: its fields are in the body
	Greeting string `header:"X-Greeting"`        // response header, not in the body
}

// Get returns a user.
//
//encore:api expose=api method=GET path=/users/{id}
func (s *Service) Get(ctx context.Context, p *GetParams) (*UserResponse, error) {
	u, ok := s.find(p.ID)
	if !ok {
		return nil, &errs.Error{Code: errs.NotFound, Message: "no such user"}
	}
	return &UserResponse{User: *u, Greeting: "hello"}, nil
}

type CreateResponse struct {
	User
	Status int `encore:"httpstatus"` // 0 means 200
}

//encore:api expose=api method=POST path=/users bodylimit=1KiB
func (s *Service) Create(ctx context.Context, p *CreateParams) (*CreateResponse, error) { /* ... */ }

// Private: other services can call it, no gateway routes it.
//
//encore:api
func (s *Service) Ping(ctx context.Context) error { return nil }
```

- An endpoint is an **exported method of a named, non-generic type**, anywhere in the service's directory. Signatures: `func(ctx) error`, `func(ctx, *Req) error`, `func(ctx) (*Resp, error)`, `func(ctx, *Req) (*Resp, error)`, with `Req`/`Resp` structs, or a stream (below). A plain function is rejected (ENC0045).
- Directive words: `expose=api` or `expose=api,admin` (gateway names; a bare `expose` fails with ENC0028, since there's no default gateway); `raw`; `sensitive` (traces keep only method, route, status, timing); `method=GET,POST` (`*` for all); `path=/users/{id}` (`:id` also works; last segment may be `*rest`); `name=get_user`; `bodylimit=4MiB` (`KB`, `KiB`, `MB`, `MiB`, `GB`, `GiB`, or `none`); `tag:name`. Rules in the manifest's `api.expose` can route endpoints too.
- Defaults: name is the method's, path `/<service>.<Name>`, methods `POST` with a request, `GET` and `POST` without one, all for `raw`. v1's `public`, `private` and `auth` are rejected; `//encore:service`, `//encore:authhandler` and `//encore:middleware` too.
- Request fields: `path:"name"` (exactly one per `{name}`), `query:"name"`, `header:"Name"`, `cookie:"name"`, `"-"` drops a field. Untagged fields are query parameters in snake_case (`PageSize` is `page_size`) for GET, HEAD and DELETE, and the JSON body otherwise. Path, query, header and cookie values are strings, bools, numbers, named types of those, or `encoding.TextUnmarshaler`s (`time.Time` as RFC 3339); query and header fields may be slices. An empty value leaves the zero value; one that doesn't parse answers 400.
- Response fields: `header:"Name"` (not sent when empty), `cookie:"name"` (an `http.Cookie` or `*http.Cookie` keeps its options), `encore:"httpstatus"`. Everything else is the JSON body. A nil response answers `null`; an error-only endpoint answers 200 with no body. `X-Encore-*` headers are Encore's.
- JSON follows `encoding/json/v2` defaults: names match case-sensitively, nil slices and maps encode as `[]`/`{}`, `[]byte` is base64. What v2 refuses fails at parse time (ENC0045): `time.Duration` fields, the `format` tag option, duplicate JSON names, tags on unexported fields, structs with no exported fields.
- A body over the limit (2 MiB by default) answers 400 `invalid_argument`.
- **No request validation:** there are no validation tags. Check in the handler and return `errs.InvalidArgument`.
- Through the gateway, a route no gateway exposes answers 404.

## Errors

```go
return nil, &errs.Error{Code: errs.InvalidArgument, Message: "a user needs a name"}
return nil, errs.B().Code(errs.PermissionDenied).Msg("not your order").Meta("order", id).Err()
return nil, errs.WrapCode(err, errs.Unavailable, "billing is down")
```

- Answers `{"code": "not_found", "message": "...", "details": ...}` with the code's status. `Meta` is never sent to clients.
- Errors that aren't `*errs.Error` keep a meaningful code: `context.Canceled`/`DeadlineExceeded`, `sql.ErrNoRows` (= `postgres.ErrNoRows`) as `not_found`, and database errors by SQLSTATE (unique violation as `already_exists`). Anything else answers 500 `internal` with no detail, and is logged. A panic is recovered, logged and answered the same way.
- A `*services.CallError` from a call to another service answers `internal` unless you translate it (`services.Code(err) == services.NotFound`).
- `errs.HTTPError(w, err)` writes the same JSON from a raw endpoint or middleware.

## Raw endpoints

```go
//encore:api expose=api raw method=POST path=/webhooks/{provider}
func (s *Service) Webhook(w http.ResponseWriter, r *http.Request) {
	provider := r.PathValue("provider")
	// ... read r.Body (no body limit is applied), write w
	w.WriteHeader(http.StatusAccepted)
}
```

## Streams

An endpoint whose last parameter is a stream exchanges JSON messages with its client over a WebSocket:

```go
type ChatParams struct {
	Room string `path:"room"`
	Name string `query:"name"`
}

//encore:api expose=api path=/chat/{room}
func (s *Service) Chat(ctx context.Context, p *ChatParams, stream *api.StreamInOut[Post, Said]) error {
	for msg, err := range stream.All() { // ends when the client closes; a lost connection yields an error
		if err != nil {
			return err
		}
		if err := stream.Send(Said{From: p.Name, Text: msg.Text}); err != nil {
			return err
		}
	}
	return nil
}

//encore:api expose=api path=/feed
func (s *Service) Feed(ctx context.Context, stream *api.StreamOut[Said]) error { /* stream.Send(...) */ }

//encore:api path=/sum
func (s *Service) Sum(ctx context.Context, stream *api.StreamIn[Add]) (*SumResponse, error) {
	var total int
	for {
		msg, err := stream.Recv() // io.EOF once closed
		if err != nil {
			return nil, err
		}
		if msg.Done { // the client marks its last message: a WebSocket can't be half-closed
			return &SumResponse{Total: total}, nil
		}
		total += msg.N
	}
}
```

- Signatures: `(ctx, [*Handshake,] *api.StreamInOut[In, Out]) error`, `*api.StreamOut[Out]` likewise, `*api.StreamIn[In]` returning `error` or `(*Resp, error)` (the response is the last message). No directive option: the signature makes it a stream.
- The handshake is decoded like a GET request's struct before the connection is accepted, so a bad one answers 400. A stream is always GET; `method=` and `bodylimit=` can't be set.
- `Recv`, `All`, `Send` (safe concurrently, and from outside the method while it runs, to broadcast) and `Close`. Sending to a closed stream returns an error wrapping `api.ErrStreamClosed`. `ctx` is canceled when the client disconnects.
- Returning closes the stream (1000); an error closes it with 1008 (4xx codes) or 1011, reason `<code>: <message>`. On shutdown streams get 1001 and the methods are waited for.
- Middleware added with `srv.Use` runs before the upgrade.

## Middleware and auth

There's no auth handler, and tags aren't visible at runtime. Add `net/http` middleware with `srv.Use` (own `main` only; the first added runs outermost). It runs after the request's trace and Request Context are in its context; `r.Pattern` is the matched route, as `net/http` writes it (`"GET /users/{id}"`).

Carry the caller in a Request Context field, so endpoints read it and calls to other services forward it:

```go
// auth/auth.go, a package the services share
type User struct {
	ID string `json:"id"`
}

var CurrentUser = reqctx.NewField[User]("user", reqctx.FieldConfig{}) // sdk.encore.dev/v2/reqctx

var public = map[string]bool{"POST /login": true}

func Middleware(identify func(ctx context.Context, header string) (User, error)) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			if public[r.Pattern] {
				next.ServeHTTP(w, r)
				return
			}
			user, err := identify(r.Context(), r.Header.Get("Authorization"))
			if err != nil {
				errs.HTTPError(w, &errs.Error{Code: errs.Unauthenticated, Message: "not signed in"})
				return
			}
			next.ServeHTTP(w, r.WithContext(CurrentUser.With(r.Context(), user)))
		})
	}
}
```

```go
// in an endpoint
user, ok := auth.CurrentUser.Get(ctx)
```

Clients can't set Request Context fields (Encore strips them at the edge), so a called service can trust the user it receives. To authenticate once for every service instead, use gateway Middleware (`sdk.encore.dev/v2/gateway`) that calls `gateway.Set(req, auth.CurrentUser, user)` (see `encore-beta-service`'s Go reference).

## Calling other services

List the target in the caller's `encore.service.json` (`"clients": ["users"]`). `encore run` writes a package `usersapi` (the service's name plus `api`) into the caller's `encore_gen/clients/`, imported by module path; `encore gen clients` regenerates it. Calls forward the trace and Request Context and reach private endpoints.

```go
import (
	"orders/encore_gen/clients/usersapi"
	"sdk.encore.dev/v2/services"
)

u, err := usersapi.Get(ctx, &usersapi.GetInput{ID: 1}) // one function per endpoint: ctx, input, ...services.CallOption
if services.Code(err) == services.NotFound {
	// ...
}
```

- `<Endpoint>Input` holds path, query and header parameters as fields (optional ones are pointers) and the request in `Body`. Raw endpoints, cookies, and response headers and status are left out of the client.
- The endpoint's `*errs.Error` arrives as a `*services.CallError` with the same code and message. Returning it from your own endpoint answers `internal` unless you translate it.
- `services.WithTimeout(d)` per call, or a `usersapi.Client` (a `services.ClientSettings`) for settings on every call.
- Streams (package `sdk.encore.dev/v2/services/streamclient`) return once connected: `streamInOut` gives a `*streamclient.Stream[Out, In]` (`Send`, `Recv`, `All`, `Close`), `streamOut` a `*Receiver[In]`, `streamIn` a `*Sender[Out]` (`Wait` for how it ended) or a `*Caller[Out, Resp]` (`Response()`). `ctx` ends the stream and a timeout limits connecting only; `Close` a stream you're done with. Failures are `*services.CallError` (`Unavailable` when the connection is lost or the service shuts down).

```go
chat, err := roomsapi.Chat(ctx, &roomsapi.ChatInput{Room: "lobby"})
if err != nil {
	return err
}
defer chat.Close()
_ = chat.Send(roomsapi.Post{Text: "hi"})
msg, err := chat.Recv()
```

For a service that isn't listed in `clients`, `services.NewClient("users")` (a string literal, called directly) gives a plain HTTP client with the same propagation.

## Testing

Call the methods directly under `encore test`: `svc, _ := initService()` (or build the value), then `svc.Get(ctx, &GetParams{ID: 1})`. Request decoding, middleware and the error-to-HTTP mapping don't run on direct calls, so set the caller yourself (`ctx = auth.CurrentUser.With(ctx, auth.User{ID: "u1"})`) and test HTTP behavior with `encore check 'curl /users/1'`. Calls to other services get 501 under `encore test`: mock them. A stream method is tested with `framework.encore.dev/v2/api/apitest`: `stream, client := apitest.StreamInOut[Post, Said]()`, run the method in a goroutine, and `client.Send`/`client.Recv`/`client.Close` from the test (`StreamIn` and `StreamOut` likewise). See `encore-beta-testing`.
