# Cron jobs in TypeScript

Package: `@encore.dev/sdk/cron`.

```typescript
import { CronJob } from "@encore.dev/sdk/cron";

export const cleanup = new CronJob("cleanup-expired-sessions", {
  title: "Delete expired sessions",   // optional
  path: "/internal/cleanup",
  every: "1h",                        // or schedule: "0 4 * * *" (UTC). One of the two.
  runIn: { local: true },             // also run on schedule while a local session is open (default false)
});
```

Serve the path as a `POST` route with your framework. `cleanup.cfg` is the declaration, read-only:

```typescript
import { IDEMPOTENCY_KEY_HEADER, TRIGGER_HEADER } from "@encore.dev/sdk/cron";

app.post(cleanup.cfg.path, async (req, res) => {
  const runId = req.get(IDEMPOTENCY_KEY_HEADER);   // same across retries of one run
  const trigger = req.get(TRIGGER_HEADER);         // "scheduled" or "manual"
  const { rowsAffected } = await db.exec`DELETE FROM sessions WHERE expires_at < now()`;
  res.json({ deleted: Number(rowsAffected) });
});
```

On Encore's API framework (`"type": "encore-api"`), serve it with an endpoint at the same path that no gateway exposes, in a module the service's entry imports:

```typescript
import { api } from "@encore.dev/framework";

export const cleanupExpired = api({ method: "POST", path: "/internal/cleanup" }, async (): Promise<void> => {
  await db.exec`DELETE FROM sessions WHERE expires_at < now()`;
});
```

v1 took `endpoint: someApi`; v2 takes `path`.
