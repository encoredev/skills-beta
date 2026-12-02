# ClickHouse in Rust

Module: `encore::storage::clickhouse`, from the `encore-dev` crate.

## Declare

```rust
use encore::storage::clickhouse::Database;

static EVENTS: Database = Database::new("events").migrations("./migrations"); // .tag("data", "pii") optional
```

Another service's database: `static EVENTS: Database = Database::named("events");`. The migrations path is relative to the declaring file.

## Query

`query(sql)` returns a builder: add `.param(name, value)` for each `{name:Type}`, optional `.setting(k, v)` and `.query_id(id)`, then fetch:

```rust
use encore::storage::clickhouse::{self, Database};

#[derive(serde::Deserialize)]
struct Count { name: String, n: u64 }

let rows: Vec<Count> = EVENTS
    .read()
    .query("SELECT name, count() AS n FROM events WHERE at >= {at:DateTime64(6)} GROUP BY name")
    .param("at", since)                                  // chrono::DateTime<Utc>
    .setting("max_execution_time", "30")
    .fetch_all()
    .await?;

let total: u64 = EVENTS.read().query("SELECT count() FROM events").fetch_one().await?; // NoRows / TooManyRows
let first: Option<Count> = EVENTS.read().query("...").fetch_optional().await?;
let mut stream = EVENTS.read().query("SELECT * FROM events").fetch::<clickhouse::Row>().await?; // .next(); drop cancels
EVENTS.admin().exec("ALTER TABLE events DELETE WHERE id = {id:UInt64}").param("id", 7u64).await?;
```

- Rows decode into any `serde::Deserialize` type: structs and maps by column name, tuples by position, a scalar for a one-column row, or `clickhouse::Row` for raw `Value`s (`row.get::<T>("col")`).
- Parameters: integers, floats, `bool`, strings, bytes, `uuid::Uuid`, `chrono` timestamps and dates, IP addresses, `Option`, `Vec`, maps, or a `clickhouse::Value`.
- `DateTime*` decodes as UTC text: read it as `chrono::DateTime<Utc>`, not `NaiveDateTime`. `Decimal` and `Int256` read as `String` (exact) or a number.

## Insert

```rust
#[derive(serde::Serialize)]
struct Event { id: u64, name: String, at: chrono::DateTime<chrono::Utc> }

EVENTS.insert("events", &events).await?;                                // &[T]
EVENTS.insert("events", &events).setting("async_insert", "1").await?;
```

A field skipped with `#[serde(skip_serializing_if = ...)]` leaves its column to the default; `None` is `NULL`. `exec` and `insert` return an `ExecResult` (`rows_written`, `bytes_written`, `rows_read`, `query_id`).

## Errors

Calls return `clickhouse::Error`, which does **not** convert into `encore::Error` with `?`:

```rust
match EVENTS.exec("SELECT * FROM nope").await {
    Err(clickhouse::Error::Server { name, .. }) if name == "UNKNOWN_TABLE" => { /* ... */ }
    Err(e) => return Err(encore::Error::internal(e.to_string())),
    Ok(_) => {}
}
```

Variants: `Server { code, name, message }`, `Unavailable(String)`, `Canceled`, `Decode(String)`, `InvalidArgument(String)`, `NoRows`, `TooManyRows`.

## Passing the database to other code

A `Database` can't be passed as a value; use a `DatabaseRef` (const, so it can be a `static`):

```rust
use encore::storage::clickhouse::DatabaseRef;

static REPORTS: DatabaseRef = EVENTS.read();          // read(), write(), admin()

async fn kinds(db: DatabaseRef) -> Result<Vec<(String, u64)>, clickhouse::Error> {
    db.query("SELECT name, count() FROM events GROUP BY name").fetch_all().await
}
```

## Other clients

`EVENTS.read().connection_string()?` is an `http://user:password@host:port/db` URL for other clients.
