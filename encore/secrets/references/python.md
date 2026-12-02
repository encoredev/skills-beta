# Secrets in Python

Import: `from encore.secrets import Secret`.

```python
from encore.secrets import Secret

stripe_key = Secret[str](
    "StripeKey",                                                  # the declaring service's own
    description="Issued in the Stripe dashboard under Developers > API keys; roll it there.",
)
signing_key = Secret[str]("SigningKey", scope="shared")          # one app-wide value; readers are granted it
sentry_dsn = Secret[str]("SentryDSN", scope="global")            # app-wide, every service, untracked

headers = {"Authorization": f"Bearer {stripe_key.value}"}
if not sentry_dsn.value:   # "" when unset locally
    ...
```

A shared secret is declared once. Another service (which can't import the declaring service's modules) binds it by name at module scope:

```python
signing_key = Secret[str].named("SigningKey")
```

- The type argument is **required on the constructor**: `Secret[str]("X")`. `key: Secret[str] = Secret("X")` raises `TypeError` on `.value`. `str` is the only value type.
- `scope`, `description` and `tags` must be literals.
- Locally (`encore run`, `encore test`), an unset secret reads as `""`. Deployed, reading it raises `KeyError`.
- The value is resolved once per process; a changed value takes effect when the service restarts.
- Pass `.value` to other code, not the secret object.
- v2 beta.7's `SharedSecret`, `GlobalSecret` and `Secret[bytes]` are gone; pass `scope`.
