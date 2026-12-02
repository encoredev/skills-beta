# ClickHouse in Python

Import: `from encore.storage import clickhouse` (package `encore-dev`).

## Declare

```python
# analytics/db.py
from encore.storage import clickhouse

events = clickhouse.Database("events", migrations="./migrations")   # tags={"data": "pii"} optional
```

`migrations` is keyword-only, a literal path relative to the declaring file. Another service's database: `clickhouse.Database.named("events")` at module scope.

## Query

Name parameters in the SQL as `{name:Type}` and pass the values in a mapping:

```python
rows = await events.read().query(
    "SELECT name, count() AS n FROM events WHERE at >= {since:DateTime64(6)} GROUP BY name",
    {"since": since},
).all()                                                      # list[dict]

row = await events.read().query("SELECT count() AS n FROM events").one()   # NoRowsError / TooManyRowsError
maybe = await events.read().query("SELECT * FROM events WHERE id = {id:UInt64}", {"id": 7}).first()

async for row in events.read().query("SELECT * FROM events"):
    ...                                                      # streamed; consume a cursor once

await events.admin().exec(
    "ALTER TABLE events DELETE WHERE user_id = {u:UUID}", {"u": user_id},
    settings={"mutations_sync": 1}, query_id="gdpr-42",
)
```

`query` and `exec` take keyword-only `settings=` and `query_id=`. Close a cursor you stop early (`async with ... as rows:` or `aclose()`).

Types: integers `int`, floats `float`, decimals `Decimal`, `String` `str` (or `bytes` if not UTF-8), `UUID` `uuid.UUID`, `Date` `datetime.date`, `DateTime*` an aware `datetime` in the column's time zone, `Time*` `timedelta`, `IPv4/6` `ipaddress` objects, `Enum` its name, `Array` `list`, `Tuple` `tuple`, `Map` `dict`, `JSON` the decoded value, `NULL` `None`. Parameters take the same plus `bool`, `bytes`, `None`; a naive `datetime` is UTC. Use `clickhouse.Typed(value, "JSON")` (or `"DateTime"`, `"Tuple(...)"`, `"UUID"`, ...) when the Python type is ambiguous, e.g. to send a `dict` as JSON instead of a `Map`.

## Insert

```python
await events.insert("events", [
    {"id": 1, "user_id": user_id, "name": "signup", "at": datetime.now(UTC)},
    {"id": 2, "user_id": user_id, "name": "login", "at": datetime.now(UTC)},
], settings={"async_insert": 1})
```

`insert` and `exec` return an `ExecResult` (rows and bytes written, rows read, query id).

## Errors

```python
try:
    await events.exec("SELECT * FROM nope")
except clickhouse.DatabaseError as e:
    if e.name == "UNKNOWN_TABLE":
        ...
    raise
```

`DatabaseError` (an `EncoreError`) has `kind` (`ErrorKind.SERVER`, `UNAVAILABLE`, `CANCELED`, `DECODE`, `INVALID_ARGUMENT`, `NO_ROWS`, `TOO_MANY_ROWS`), and for server errors `code` (`60`) and `name` (`"UNKNOWN_TABLE"`). `NoRowsError` and `TooManyRowsError` are subclasses.

## Passing the database to other code

```python
async def top_events(db: clickhouse.DatabaseRef) -> list[clickhouse.Row]:
    return await db.query("SELECT name, count() AS n FROM events GROUP BY name").all()

await top_events(events.read())          # events.read(), write(), admin()
```

## Other clients

`events.read().connection_string` is an `http://user:password@host:port/db` URL for `clickhouse-connect` and others.
