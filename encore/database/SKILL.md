---
name: encore-beta-database
description: Use PostgreSQL in an Encore v2 (beta) app in TypeScript, Python, Go or Rust. Covers declaring a database, SQL migrations, parameterized queries, transactions and their options, `DatabaseError` codes, read/write handles, ORMs through the connection string, extensions such as PostGIS, pointing a database at an external server, and the `encore postgres` commands.
when_to_use: >-
  User is in an Encore v2 app and wants a Postgres table, a migration, a query, an insert/update/delete, a transaction, to handle a unique violation, an ORM (Drizzle, Prisma, Django ORM, SQLAlchemy, sqlx, GORM) on an Encore database, a Postgres extension (PostGIS, pgvector), seed data, a psql shell, or to query a deployed environment's database. Trigger phrases: "database", "Postgres", "table", "migration", "SQL", "queryRow", "query", "transaction", "unique violation", "DatabaseError", "Drizzle", "Prisma", "Django", "PostGIS", "seed", "encore postgres shell", "encore db", "migration failed", "dirty database". SKIP for analytics tables (use `encore-beta-clickhouse`) and for v1 apps using `SQLDatabase` from `encore.dev/storage/sqldb`: use the stable skills.
---

# Postgres databases in Encore v2

CLI commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`).

Declare a database in code. Encore provisions it: a local Postgres 19 cluster for `encore run` (Encore's own build, downloaded on first use, no Docker), an isolated copy per test, RDS or Cloud SQL when deployed.

**Read `references/<lang>.md`** for the service's language (`typescript`, `python`, `go`, `rust`) for the declaration, query API and transaction semantics. They differ: TypeScript rolls back an uncommitted transaction on dispose, Python's `async with` commits on success.

## Rules for every language

- Declare at module/package scope, name it with a string literal of lowercase letters, digits, `-` and `_` (`encore_`/`encore-` prefixes are reserved), unique in the app. **Never rename a deployed database**: Encore would create a new, empty one.
- Keep the declaration in its own module (`db.ts`, `db.py`, ...) and import it, so tests and scripts can use it without starting the server.
- The database belongs to the declaring service. Another service binds it by name (`Database.named("users")` or equivalent), but prefer one owner exposing the data over its API.
- **Always parameterize.** Never build SQL from request input.
- To hand the database to a helper, pass a handle (`read()`, `write()`, `admin()`), not the declaration.
- Session settings (`SET`, `set_config(name, value, false)`, `SET ROLE`) are reset before a pooled connection is lent again, except ones changed inside a SQL function. Scope a per-request setting to a transaction with `SET LOCAL` or `set_config(name, value, true)`.
- An optional `tags` option (`{ data: "pci" }`) classifies the database for `encore policy` checks; literals only.

## Errors

Every SDK reports server errors (and an unreachable database) as a database error with the SQLSTATE and a normalized code, the same in every language: `unique_violation`, `foreign_key_violation`, `not_null_violation`, `check_violation`, `exclude_violation`, `serialization_failure`, `deadlock_detected`, `read_only_transaction` (a write through a read handle), `lock_not_available`, `query_canceled`, `transaction_failed`, `too_many_connections`, `connection_failure` (SQLSTATE `08001`), `other`. Optional fields: detail, hint, schema, table, column, data type and constraint name. Map `unique_violation` to a 409 and `connection_failure` to a 503. A caller's mistake (a parameter of the wrong type) is a plain error, not a database error.

## Transactions

Every SDK takes an isolation level (`read_committed`, the default; `repeatable_read`; `serializable`), read-only and deferrable. Retry a `serializable` transaction that fails with `serialization_failure`. Asking a read handle for a read-write transaction is an error. There are no savepoints.

## Migrations

```
users/migrations/1_create_users.up.sql
users/migrations/2_add_status.up.sql
users/migrations/2_add_status.down.sql   # optional; Encore never runs it on its own
```

- Named `<number>_<description>.up.sql`, applied in ascending order before the service starts, recorded in `schema_migrations`.
- **Never edit an applied migration.** Add a new one with a higher number. A new file numbered below the latest applied one is never run.
- Keep migrations compatible with the previous release's code, which may still be running during a deploy.
- A migration runs as one batch. If it fails, the database is marked dirty at that version.
- ORM-generated migrations: set the migrations source (`drizzle`, `drizzle/v1` or `prisma`; TypeScript only, see the reference). If the ORM owns the schema entirely (Django, Alembic), declare the database without migrations and run the ORM's migrations through `encore exec`.

## Extensions

`CREATE EXTENSION` in a migration. The common ones (`pgcrypto`, `uuid-ossp`, `pg_trgm`, `citext`, `vector`, ...) are in Encore's Postgres build. Larger ones are optional components that Encore downloads the first time a migration creates them: PostGIS is `postgres/postgis` (PostGIS 3.7 with `postgis`, `postgis_topology`, `postgis_raster`, `postgis_sfcgal`). Install it ahead of time with `encore component add postgres/postgis`. A plain `CREATE EXTENSION postgis` outside a migration may fail once with "it is being installed now"; run it again. `postgis_tiger_geocoder` and `address_standardizer` aren't in PostGIS 3.7; locally they need the Docker driver (`encore settings set --user postgres.default-driver docker` with a `docker` driver section).

## CLI

All `encore postgres` commands take the database as `--database <name>` (`-d`):

```bash
encore postgres list
encore postgres shell -d users                   # psql
encore postgres query -d users "SELECT count(*) FROM users"
encore postgres conn-uri -d users                # connection string for other tools
encore postgres conn-uri -d users --shadow       # an empty shadow database for Prisma Migrate (`shadowDatabaseUrl`)
encore postgres proxy                            # local proxy to every database
encore postgres version -d users                 # version and dirty flag
encore postgres migrate -d users --up            # or --down[=N], --to N, --set N
encore postgres reset -d users                   # drop and recreate locally; --all for every database
encore postgres upgrade                          # move a cluster made by an older Encore Postgres to this one
```

`encore db` was renamed to `encore postgres`.

**Deployed environments:** `shell`, `conn-uri` and `proxy` take `--env <name>` (see `encore env list`) to reach an Encore Cloud environment's database through the daemon. Read-only by default; add `--write`, `--admin` or `--superuser` deliberately.

```bash
encore postgres shell -d users --env staging
```

Recovering from a failed migration: `encore postgres migrate -d users --set <last good version>` (`--set=-1` if the first failed), fix the file, run again.

## Pointing a database somewhere else locally

By default `encore run` uses a local cluster. To run against an existing server instead, remap the database in the app's `.encore/settings.toml` (or user settings). Encore then neither creates nor migrates it, tests never use it, and `encore postgres` refuses it:

```toml
[resources.sqldb]
users = "postgres://db.example.com:5432/users_dev?user=app&password=$DB_PASS&sslmode=require"
```

`password` must be a `$ENV` reference. A database the team adds for **Local** under External Databases on Encore Cloud is remapped the same way for everyone (TLS unless the string says `sslmode=disable`); a `[resources.sqldb]` entry overrides it. `encore run` lists the databases it reaches elsewhere when it starts. To host all local databases on one external cluster, use a `postgres.driver.<name>` with `type = "external"`, `host` and `sslmode = "require"` for TLS-only servers.

## Seed data

- Data every environment needs (lookup tables): a migration.
- Local dev data: a script run with `encore exec`, which attaches it to the same local databases as `encore run`:

```bash
encore exec bun scripts/seed.ts
encore exec -- uv run python seed.py
```

Tests start from the migrated schema, never from local data.
