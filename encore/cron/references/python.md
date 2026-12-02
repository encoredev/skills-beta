# Cron jobs in Python

Import: `from encore import cron`.

```python
from encore import cron
from fastapi import FastAPI, Request

app = FastAPI()

WELCOME = cron.Job(
    "welcome-email",                  # unique
    path="/internal/welcome-emails",
    title="Send welcome emails",      # optional
    every="2h",                       # or schedule="0 4 15 * *" (UTC). Exactly one.
    run_in={"local": True},           # also run on schedule while a local session is open (default off)
)

@app.post(WELCOME.path)
async def send_welcome_emails(request: Request) -> None:
    run_id = request.headers.get(cron.IDEMPOTENCY_KEY_HEADER)   # same across retries of one run
    trigger = request.headers.get(cron.TRIGGER_HEADER)          # "scheduled" or "manual"
    ...
```

- Assign it to a module-level variable. A bare `cron.Job(...)` expression, or one inside a function, `if` or `try`, is a parse error. Its `name`, `path` and `title` are read-only properties.
- `cron.Job` raises `ValueError` at import if both or neither of `every`/`schedule` is set, or `path` doesn't start with `/`.
- `run_in` must be a dict literal.
- Django and Flask views work the same; they must accept `POST`.
