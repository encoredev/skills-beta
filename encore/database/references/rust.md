# Postgres in Rust

Module: `encore::storage::postgres`, from the `encore-dev` crate.

## Declare

```rust
use encore::storage::postgres::Database;

static DB: Database = Database::new("users").migrations("./migrations");
```

- A module-level `static` with a literal snake_case name (`encore_` is reserved). The migrations path is relative to the file that declares the database (`src/main.rs` → `src/migrations/`).
- Another service's database: `static USERS: Database = Database::named("users");` (no options).
- `.tag("data", "pii")` classifies it for policies.

## Query

The query methods are `tokio_postgres::Client`'s, with `$1`, `$2`, ... parameters:

```rust
let row = DB.query_opt("SELECT id, name FROM users WHERE email = $1", &[&email]).await?; // Option<Row>
let row = DB.query_one("SELECT count(*) FROM users", &[]).await?;                      // Row
let rows = DB.query("SELECT id, name FROM users ORDER BY name", &[]).await?;            // Vec<Row>
let n: u64 = DB.execute("DELETE FROM users WHERE id = $1", &[&id]).await?;             // rows affected
DB.batch_execute("DELETE FROM carts; DELETE FROM sessions").await?;                     // no parameters

let name: String = row.get("name");          // panics on a missing column or wrong type
let id: i64 = row.try_get("id")?;            // postgres::Error instead
```

- Use `INSERT ... RETURNING ...` with `query_one` to read generated values.
- Streaming: `query_raw` returns a `RowStream`.
- Types are tokio-postgres's. For `uuid`, `chrono`, `serde_json` and so on, enable the matching feature on the SDK's tokio-postgres fork:

```toml
encore-tokio-postgres = { version = "=2.0.0-beta.18", features = ["with-uuid-1", "with-chrono-0_4"] }
```

## Transactions and connections

```rust
let tx = DB.transaction().await?;
tx.execute("UPDATE accounts SET balance = balance - $2 WHERE id = $1", &[&from, &amount]).await?;
tx.execute("UPDATE accounts SET balance = balance + $2 WHERE id = $1", &[&to, &amount]).await?;
tx.commit().await?; // dropping without commit ROLLS BACK

use encore::storage::postgres::IsolationLevel;
let tx = DB.build_transaction()
    .isolation_level(IsolationLevel::Serializable)
    .read_only(true)
    .deferrable(true)
    .start().await?;
```

A read-write transaction on a read handle fails with `Error::Other`.

## Errors

Operations return `encore::storage::postgres::Error`, which does **not** convert into `encore::Error` with `?`:

```rust
use encore::storage::postgres::{DatabaseError, Error, ErrorCode};

match DB.execute("INSERT INTO users (email) VALUES ($1)", &[&email]).await {
    Ok(_) => Ok(true),
    Err(Error::Database(DatabaseError { code: ErrorCode::UniqueViolation, .. })) => Ok(false),
    Err(err) => Err(encore::Error::internal(err.to_string())),
}
```

| Variant | When |
|---|---|
| `Error::Database(DatabaseError)` | Postgres reported it, or the database is unreachable (`ErrorCode::ConnectionFailure`, SQLSTATE `08001`). Fields `code`, `sql_state`, `severity`, `message`, and `details` (`detail`, `hint`, `table_name`, `constraint_name`, ...). |
| `Error::NoRows` | `query_one` found no row |
| `Error::TooManyRows` | `query_one` or `query_opt` found more than one |
| `Error::Other(..)` | client-side: a parameter that doesn't encode, a value that doesn't decode |

`err.database_error()` returns the `DatabaseError`, if any. Where a function returns `encore::Error` (a handler), map it: `.map_err(|e| encore::Error::internal(e.to_string()))`.

Session settings: each call on `DB` may get a different pooled connection, and a connection's settings and role (`SET`, `set_config`, `SET ROLE`) are reset before the pool lends it again. Scope a setting to a transaction (`SET LOCAL ...` or `set_config(name, value, true)`), or hold a `Connection` while you need it. A setting changed inside a SQL function (`SELECT set_tenant($1)`) isn't noticed and reaches the connection's next borrower.

One connection for several statements, prepared statements or `COPY`:

```rust
let conn = DB.acquire().await?;           // back to the pool on drop
let stmt = conn.prepare("SELECT name FROM users WHERE id = $1").await?;
let row = conn.query_one(&stmt, &[&id]).await?;
```

## Passing the database to other code

A `Database` can't be passed as a value (the parser rejects it). Pass a handle; library code takes `&impl Queryable`:

```rust
use encore::storage::postgres::{DatabaseRef, Queryable};

async fn count(db: &impl Queryable) -> Result<i64, encore::storage::postgres::Error> {
    Ok(db.query_one("SELECT count(*) FROM users", &[]).await?.get(0))
}

count(&DB.read()).await?;
static REPORTS: DatabaseRef = DB.read(); // handles are const
```

| Handle | Access |
|---|---|
| `DB.read()` | Read-only; may use a read replica. Writes fail with `ErrorCode::ReadOnlyTransaction` (SQLSTATE `25006`). |
| `DB.read_primary()` | Read-only, always the primary |
| `DB.write()` | Read and write |
| `DB.admin()` | Read, write and administration |

Query methods on the `static` itself count as write access. `DatabaseRef`, `Transaction` and `Connection` implement `Queryable`; `Database` does not.

## ORMs and other clients

```rust
let url = DB.connection_string()?;      // read-write, through the local proxy
let ro = DB.read().connection_string()?; // read-only session
```

Use it with sqlx, Diesel or SeaORM. Queries through another client are not in Encore's database spans.
