---
name: encore-beta-clickhouse
description: Use ClickHouse databases in an Encore v2 (beta) app in TypeScript, Python, Go or Rust, for analytics: events, logs, metrics and other append-heavy tables you aggregate over. Covers declaring a database, migrations (no transactions, dirty versions), server-side query parameters, bulk inserts, per-query settings, read/write/admin access levels, errors, other clients, and the `encore clickhouse` commands.
when_to_use: >-
  User is in an Encore v2 app and wants analytics storage, an events or page-views table, time-series aggregation, a MergeTree table, to insert many rows in bulk, or to query ClickHouse. Trigger phrases: "ClickHouse", "analytics", "events table", "page views", "OLAP", "MergeTree", "aggregate", "count() GROUP BY", "time series", "bulk insert", "async_insert", "encore clickhouse shell". SKIP for transactional data (use `encore-beta-database` for Postgres) and for v1 apps (no ClickHouse there).
---

# ClickHouse databases in Encore v2

CLI commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`).

Declare a ClickHouse database in code beside its migrations. Encore runs a local ClickHouse server for `encore run` (downloaded on first use as the `clickhouse` component; Docker on Windows), gives each test its own database, and provisions it when deployed. No opt-in is needed since beta.17 (an old `"features": ["clickhouse"]` entry in `encore.app.json` only warns; remove it). Keep transactional data in Postgres and put events, logs and metrics here.

**Read `references/<lang>.md`** for the service's language (`typescript`, `python`, `go`, `rust`). Parameter binding differs: TypeScript has tagged templates that infer types; Python, Go and Rust name parameters in the SQL.

## Rules for every language

- Declare at module/package scope with a name that is a string literal of lowercase letters, digits, `-` and `_`, unique among the app's ClickHouse databases (it may share a name with a Postgres database). Optional `tags` for policies. Another service binds it by name (`Database.named("events")` or equivalent).
- **Parameters are bound on the server.** ClickHouse placeholders are `{name:Type}` (`{id:UInt64}`, `{since:DateTime64(3)}`, `{kinds:Array(String)}`). Never splice values into SQL.
- **No transactions, no sessions.** Each call is its own HTTP request, so `SET`, temporary tables and session state don't carry over. Pass ClickHouse settings with the call (`max_execution_time`, `async_insert`, ...) and an optional query id (shows in `system.query_log`).
- **Insert in batches.** `insert(table, rows)` sends many rows in one request as `JSONEachRow`. A key missing from a row gets the column's default; null is `NULL` (or the default for a non-`Nullable` column). Bytes that aren't UTF-8 don't survive JSON: insert those with a parameterized `INSERT ... VALUES`. For many small inserts, pass the setting `async_insert = 1`.
- **Access levels**, each a ClickHouse user of its own: `read()` (`SELECT`, `SHOW`, sent with `readonly = 2`), `write()` (plus `INSERT`, `ALTER ... UPDATE/DELETE`, lightweight `DELETE`), `admin()` (DDL, `TRUNCATE`, `OPTIMIZE`). Calls on the declaration itself are write access. Pass a handle to helpers so the parser records the level; a service seen only reading gets no user that can write.
- A one-row read that matches several rows raises a too-many-rows error. `Dynamic` and `AggregateFunction` columns can't be read: cast them in the query (`toString(c)`, `finalizeAggregation(c)`).

## Migrations

```
analytics/migrations/1_create_events.up.sql
analytics/migrations/2_add_props.up.sql
```

```sql
CREATE TABLE IF NOT EXISTS events (
  id UInt64,
  user_id UUID,
  name LowCardinality(String),
  at DateTime64(3, 'UTC'),
  props Map(String, String)
) ENGINE = MergeTree
ORDER BY (name, at);
```

- Same naming as Postgres (`<number>_<description>.up.sql`, optional `.down.sql`), run in order before first use.
- Statements run one at a time (Encore splits on `;`, minding quotes, comments and heredocs), each with `mutations_sync = 1` and `alter_sync = 1`.
- **No rollback.** A failed statement leaves earlier ones applied and the version dirty. Write statements that can run again (`IF NOT EXISTS`, `IF EXISTS`), fix the cause, then mark the version or rerun with the MCP `clickhouse_migrate` tool, or reset locally.
- The version table is golang-migrate's (`schema_migrations`), so a database migrated with golang-migrate keeps its version.
- `ON CLUSTER` isn't added for you.
- Grants: each database has roles `db_<name>_reader|writer|admin`, each service `svc_<service>`, and every service holds `encore_services`. `GRANT INSERT ON daily_views TO encore_services` in a migration gives every service that access.

## CLI

```bash
encore clickhouse shell [db]                       # clickhouse client as the superuser; db optional with one database
encore clickhouse conn-uri [db] --access read      # http://user:password@host:port/db; read|write|admin (default superuser)
encore clickhouse reset [db...]                    # drop, recreate and migrate; --all for every database
```

The `encore` MCP server has `clickhouse_query` (read-only), `clickhouse_execute`, `clickhouse_tables`, `clickhouse_migrations`, `clickhouse_migrate`, `clickhouse_reset` and `clickhouse_queries` (recent and running queries).

## Other clients

The connection string (the declaration's is write access; a handle's is its level) works with `@clickhouse/client`, clickhouse-go over HTTP, `clickhouse-connect` and others; they read the database from the URL path. Queries through another client aren't traced.
