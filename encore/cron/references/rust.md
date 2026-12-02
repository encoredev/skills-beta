# Cron jobs in Rust

Module: `encore::cron`.

```rust
use encore::cron::{Job, Schedule};

static CLEANUP: Job = Job::new(
    "cleanup-expired-sessions",
    "/internal/cleanup",
    Schedule::Every("1h"),          // or Schedule::Cron("0 4 * * *") (UTC)
)
.title("Delete expired sessions")  // optional
.run_in_local(true);               // also run on schedule while a local session is open (default false)
```

- Name and path are string literals; the schedule is written inline. Path starts with `/`.
- `Every` must divide 24 hours evenly (`"30m"`, `"6h"`; not `"50m"` or `"7h"`), at most `"24h"`.

Serve the path as a `POST` route, using the job's own path so they stay in step:

```rust
use axum::http::HeaderMap;

async fn cleanup(headers: HeaderMap) -> Result<String, StatusCode> {
    let _run_id = headers.get(encore::cron::IDEMPOTENCY_KEY_HEADER); // same across retries of one run
    let deleted = DB.execute("DELETE FROM sessions WHERE expires_at < now()", &[]).await
        .map_err(|_| StatusCode::INTERNAL_SERVER_ERROR)?;
    Ok(format!("deleted {deleted}"))
}

let app = Router::new().route(CLEANUP.path(), post(cleanup));
```

`encore::cron::TRIGGER_HEADER` says `scheduled` or `manual`. `CLEANUP.name()`, `.schedule()` and `.runs_in_local()` read the rest of the declaration.
