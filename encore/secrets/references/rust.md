# Secrets in Rust

Module: `encore::secrets`.

```rust
use encore::secrets::Secret;

/// Stripe secret key. Issued in the Stripe dashboard under Developers > API keys; roll it there.
static STRIPE_KEY: Secret = Secret::new("StripeKey");                  // the declaring service's own
static SIGNING_KEY: Secret = Secret::new("SigningKey").shared();       // one app-wide value
static SENTRY_DSN: Secret = Secret::new("SentryDSN")
    .global()                                                          // app-wide, every service, untracked
    .description("Sentry DSN. Find it under Project settings > Client keys.");

let key = STRIPE_KEY.value();               // Value<String>: derefs to the value
let client = stripe::Client::new(&*key);
if SENTRY_DSN.value().is_empty() { /* unset locally: skip Sentry */ }
```

- `String` is the only value type. Each secret is read once per process; a changed value takes effect on restart.
- Locally (`encore run`, `encore test`), an unset secret is `""`. Deployed, `value()` panics (`secret "X" is not set`), failing only the request or task that reads it.
- `Value`'s `Debug` prints a redacted form, never the value.
- A doc comment on the `static` wins over `.description(...)`. `.tag(key, value)` adds a policy tag.
- v2 beta.7's `SharedSecret`, `GlobalSecret`, `Vec<u8>` and `Json<T>` values are gone; use `.shared()`/`.global()`.

Passing a secret to other code: take `&Secret` (as `encore::testing::set_secret(&STRIPE_KEY, "sk_test")` does), or pass the `Value` itself.
