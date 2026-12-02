# Testing in Rust

`encore test` runs each Rust service's default strategy, `cargo test` in the service directory with the infrastructure provisioned. Ordinary `#[test]`, `#[tokio::test]` and `#[encore::test]` tests all work. `cargo test`, `cargo-nextest` and IDE runners also work directly: the SDK finds the app and starts the daemon with the `encore` on `PATH` (it must be v2, see the skill). A direct run doesn't load the app's `.env` files.

```bash
encore test                                   # every service
encore test -s api                            # one service
encore test -s api -- cargo test creates_a_user   # a command of your own, in the service's directory
```

Or set it in `encore.service.json`: `"test": { "cmd": ["cargo", "nextest", "run"] }`. `encore test --report-dir` / `--coverage` write no JUnit or coverage for Rust services yet: they still run, and `manifest.json` lists them without a report.

## Isolation

Every test gets its own infrastructure: a freshly migrated, empty database, empty buckets and Redis databases, and its own topics. Tests run in parallel without cleanup. The test is worked out from the thread: the test's own (named after it by the harness), or a thread of the Tokio runtime it runs in, including spawned tasks and `spawn_blocking`.

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[encore::test] // like #[tokio::test] (flavor, worker_threads), but registers the test up front
    async fn creates_a_user() -> Result<(), encore::Error> {
        create_user("ada").await?;
        let row = DB.query_one("SELECT count(*) FROM users", &[]).await?;
        assert_eq!(row.get::<_, i64>(0), 1);
        Ok(())
    }
}
```

A thread from `std::thread::spawn` must join the test: `let scope = encore::testing::current()?;` then `let _guard = scope.enter();` on that thread (or `scope.scope(future).await`).

## Pub/Sub, secrets, config

```rust
place_order("o1").await?;
let published = encore::testing::published(&ORDER_PLACED)?;        // Vec<Message<OrderPlaced>>
assert_eq!(published.len(), 1);
assert_eq!(encore::testing::deliver(&SEND_CONFIRMATION).await?, 1); // runs the subscription's handler

encore::testing::set_secret(&STRIPE_KEY, "sk_test")?;              // this test only
encore::testing::set_config(&CHECKOUT, serde_json::json!({ "max_items": 2 }))?; // checked against the schema
```

## Fixtures

Start tests from a saved state instead of an empty one. The setup runs once per run; each test gets a copy:

```rust
encore::fixture! {
    /// Two users.
    pub static SEEDED = async {
        DB.execute("INSERT INTO users (name) VALUES ('ada'), ('grace')", &[]).await?;
        Ok(())
    };
}

#[encore::test(fixture = SEEDED)] // or call SEEDED.load().await? before any resource use
async fn lists_users() { /* ... */ }
```

`pub static INVOICED: SEEDED = ...;` builds on another fixture. `pub static SEEDED for mod = ...;` makes it the default for every `#[encore::test]` in that module; opt out with `#[encore::test(fixture = none)]` or `encore::testing::without_fixture()?`. Tests without `#[encore::test]` in such a module must load a fixture or opt out before using a resource. Without the macro: `static SEEDED: Fixture = Fixture::new("seeded", || Box::pin(seed()));`.

## Other services

`encore::services` clients answer `Error::Status { status: 501, .. }` in service tests, the body naming the service and path called. Mock the call, for example by pointing a generated client at a local stub server with its `.base_url(...)` builder method, or test the flow as a system test.

## System tests: `encore::testing::system`

A crate in a directory with `encore.systest.json`; run with `encore test` or `cargo test` inside it.

```rust
static ORDERS: encore::services::Client = encore::services::client("orders");

#[encore::test]
async fn placing_an_order_charges_the_card() -> Result<(), Box<dyn std::error::Error>> {
    ORDERS.post("/orders").json(&serde_json::json!({ "sku": "tee", "qty": 2 })).send().await?;
    encore::testing::system::settled().await?;     // subscriptions have run
    let telemetry = encore::testing::system::telemetry().await?;
    Ok(())
}
```

`system::url(name)?` and `system::headers()?` for custom clients. Browsers: `encore::testing::chromiumoxide::connect().await?` (the `chromiumoxide` feature of `encore-dev`).

## Cron

Not scheduled. Call the handler, or the function behind it, directly.
