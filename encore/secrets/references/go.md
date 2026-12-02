# Secrets in Go

Package: `sdk.encore.dev/v2/secrets`.

```go
import "sdk.encore.dev/v2/secrets"

// Stripe secret key. Issued in the Stripe dashboard under Developers > API keys; roll it there.
var stripeKey = secrets.New[string]("StripeKey") // the declaring service's own

var signingKey = secrets.New[string]("SigningKey", secrets.Config{Scope: secrets.Shared}) // one app-wide value
var sentryDSN = secrets.New[string]("SentryDSN", secrets.Config{
	Scope:       secrets.Global, // app-wide, every service, untracked
	Description: "Sentry DSN. Find it under Project settings > Client keys.",
})

key := stripeKey.Value() // string
if sentryDSN.Value() == "" { /* unset locally: skip Sentry */ }
```

- Declare at package scope with a literal name and at most one literal `secrets.Config`. A doc comment wins over `Description`.
- `string` is the only value type. The value is loaded on first `Value()` and fixed for the process; a changed value takes effect on restart.
- Locally (`encore run`, `encore test`), an unset secret returns `""`. Deployed, `Value()` panics with the secret's name (never its value), failing only the request that reads it.
- `stripeKey.String()` returns a redacted form, never the value.
- A function can take `*secrets.Secret[string]` to require a secret handle.
- v2 beta.7's `NewShared`, `NewGlobal`, `StringValue` and JSON-decoded types are gone. v1's `var secrets struct { StripeKey string }` is gone too; declare each secret with `secrets.New`.
