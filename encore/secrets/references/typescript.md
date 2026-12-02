# Secrets in TypeScript

Package: `@encore.dev/sdk/config`.

```typescript
import { secret } from "@encore.dev/sdk/config";

/** Stripe secret key. Issued in the Stripe dashboard under Developers > API keys; roll it there. */
const stripeKey = secret("StripeKey");                                   // the declaring service's own
const signingKey = secret("SigningKey", { scope: "shared" });            // one app-wide value; readers are granted it
const sentryDsn = secret("SentryDSN", {
  scope: "global",                                                       // app-wide, every service, untracked
  description: "Sentry DSN for the app. Find it under Project settings > Client keys.",
});

const stripe = new Stripe(stripeKey());        // a secret is a function: call it to read
if (!sentryDsn()) { /* unset locally: skip Sentry */ }
```

- Declare at module scope with a literal name; options are literals (`scope`, `description`, `tags`). A doc comment wins over `description`.
- The value is loaded once per process; a changed value takes effect when the service restarts.
- Locally (`encore run`, `encore test`), an unset secret returns `""`. Elsewhere, reading it throws an `Error` naming it.
- `${stripeKey}` stringifies to `Secret<StripeKey>(*********)`, never the value.
- v2 beta.7's `sharedSecret()` and `globalSecret()` are gone; pass `scope`.

Passing a secret to other code:

```typescript
import type { Secret, AnySecret } from "@encore.dev/sdk/config";
function stripeClient(key: Secret<"StripeKey">) { return new Stripe(key()); }
```

`AnySecret` accepts any secret.
