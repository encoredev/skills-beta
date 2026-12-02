# Testing in Python

`encore test` runs `pytest` in each Python service's directory, through the package manager detected from its lockfile (`uv run`, `poetry run`, ..., or plain `python3`). Plain `pytest` works too: Encore's pytest plugin, loaded wherever the SDK is installed, finds the app and starts the daemon with the `encore` on `PATH` (it must be v2, see the skill).

```bash
encore test
encore test -s orders
encore test -s orders -- uv run pytest tests/test_orders.py -x   # runs in that service's directory
encore test --report-dir out --coverage                          # JUnit + lcov; coverage needs `coverage` in dev deps
```

## Setup

```toml
# pyproject.toml
[dependency-groups]
dev = ["pytest>=8", "pytest-asyncio>=0.24"]

[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["."]          # tests import service modules the way the service does
asyncio_mode = "auto"       # optional: no @pytest.mark.asyncio needed
```

## Per-test infrastructure

Every test gets its own migrated, empty databases, buckets and Redis databases, with no setup, released when it ends:

```python
from resources import db
from users import create_user

async def test_creates_a_user():
    await create_user("ada")   # the module-level db, isolated to this test
    row = await db.query("SELECT count(*) AS n FROM users").one()
    assert row["n"] == 1
```

Resource calls belong to the active test, including its fixtures, tasks and threads. Using a resource at import time or in a session- or module-scoped pytest fixture raises. Work on a thread the test didn't start joins it with `with testing.current():`.

## Pub/Sub, secrets, config

```python
from encore import testing
from resources import signups, send_welcome, stripe_key, checkout

async def test_signup_sends_a_welcome():
    await signup("ada")
    assert [m.data.name for m in testing.published(signups)] == ["ada"]
    assert await testing.deliver(send_welcome) == 1   # runs the subscription's handler

def test_small_limit():
    testing.set_secret(stripe_key, "sk_test")          # this test only
    testing.set_config(checkout, {"max_items": 1})     # checked against the config's type
```

## Fixtures

```python
import pytest
from encore import testing

async def seed() -> None:
    await db.exec("INSERT INTO users (name) VALUES ('ada'), ('grace')")

SEEDED = testing.Fixture("users.seeded", setup=seed)          # parent=... to build on another

@pytest.mark.encore(fixture=SEEDED)        # on a test, class, or module (pytestmark = ...); fixture=None opts out
async def test_lists_users():
    assert len(await list_users()) == 2
```

Or `await SEEDED.load()` in a test before its first resource use.

## Other services

Service clients (`encore.services.httpx.client("billing")` and the generated clients) answer `501` in service tests. Mock the client, or the function wrapping the call, or test the flow as a system test.

## System tests: `encore.testing.system`

A directory with `encore.systest.json` and a `pyproject.toml`; run with `encore test` or `pytest` inside it.

```python
from encore.services import httpx as services
from encore.storage import postgres
from encore.testing import system

orders = services.client("orders")
billing = postgres.Database.named("billing")

async def test_placing_an_order_charges_the_card():
    response = await orders.post("/orders", json={"sku": "tee", "qty": 2})
    await system.settled()                          # billing's subscription has run
    row = await billing.query(
        "SELECT amount FROM charges WHERE order_id = $1", response.json()["id"]
    ).one()
    assert row["amount"] == 4000
```

`system.url(name)`, `system.headers()` and `await system.telemetry()` as in the other languages; `sync_settled()`/`sync_telemetry()` for sync tests. Encore's service clients wait for cold starts with no timeout; a plain `httpx` client keeps its 5-second default. Browsers: `encore.testing.playwright`, or the `encore` marker's `frontend=`, `record=` and `browser=` options with pytest-playwright.

## Django

Use plain pytest and Django's test `Client`, not Django's test runner (it would create its own database). With `DATABASES = {"default": database(db.write())}` (`encore.django`), each test's connections go to that test's own database, and leftover connections from an earlier test are reopened. Sync tests call SDK methods through `asgiref.sync.async_to_sync`.
