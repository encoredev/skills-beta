# Postgres in TypeScript

Package: `@encore.dev/sdk/storage/postgres`, installed at the version `encore version` reports.

## Declare

```typescript
// users/db.ts: its own module, so tests can import it without starting the server
import { Database } from "@encore.dev/sdk/storage/postgres";

export const db = new Database("users", { migrations: "./migrations" });
```

ORM-generated migrations:

```typescript
const db = new Database("users", {
  migrations: { path: "./drizzle", source: "drizzle" }, // "drizzle", "drizzle/v1" or "prisma"
  tags: { data: "pii" },                                // optional, for policies
});
```

## Query

Queries are tagged templates. Each `${value}` becomes a bound parameter (`$1`, `$2`, ...), never pasted into the SQL.

```typescript
interface User { id: number; email: string; name: string }

const user = await db.queryRow<User>`SELECT * FROM users WHERE email = ${email}`; // row or null; throws on >1 row
const users = await db.queryAll<User>`SELECT * FROM users ORDER BY name`;       // array

for await (const row of db.query<User>`SELECT * FROM users`) {                  // streamed
  console.log(row.name);
}

const { rowsAffected } = await db.exec`DELETE FROM users WHERE id = ${id}`;     // rowsAffected is a bigint
```

- `queryRow` throws `TooManyRowsError` when more than one row matches.
- The type argument describes rows; it does not convert or validate them.
- Types: integers and floats are `number` (`int8` beyond ±2^53 is `bigint`), `numeric` is a `Decimal` (from `@encore.dev/sdk/types`; `String(d)` for its text), `timestamp`/`timestamptz` a `Date`, `interval` an ISO 8601 string (`P1DT2H`; pass a string or an `Interval`), `json`/`jsonb` the parsed value. Types without a decoder (`money`, ranges, extension types such as PostGIS `geometry`) come back as Postgres text.
- `BYTEA` arrives as an `ArrayBuffer`. Wrap with `Buffer.from(value)` before calling `Buffer` methods.
- `exec` discards `RETURNING` rows. Use `queryRow` to read them.

Dynamic SQL uses the `raw` variants (`rawQuery`, `rawQueryAll`, `rawQueryRow`, `rawExec`), with parameters passed separately. Only interpolate trusted strings such as column names you choose:

```typescript
const column = sortByName ? "name" : "email"; // never user input
const rows = await db.rawQueryAll<User>(
  `SELECT * FROM users WHERE name ILIKE $1 ORDER BY ${column}`,
  `%${search}%`,
);
```

## Transactions and connections

```typescript
await using tx = await db.begin();
await tx.exec`UPDATE accounts SET balance = balance - ${amount} WHERE id = ${from}`;
await tx.exec`UPDATE accounts SET balance = balance + ${amount} WHERE id = ${to}`;
await tx.commit(); // required: leaving scope ROLLS BACK an uncommitted transaction
```

Without `await using`, call `commit()` or `rollback()` on every path.

Options: `db.begin({ isolation: "serializable", readOnly: true, deferrable: true })`. Isolation is `"read_committed"` (default), `"repeatable_read"` or `"serializable"`; `readOnly: false` on a read handle throws `TypeError`.

Several statements on one connection:

```typescript
await using conn = await db.acquire();
await conn.exec`SET statement_timeout = '5s'`;
```

A streaming `query` holds its connection until the loop ends; leaving the loop early closes it.

Session settings and roles (`SET`, `set_config(..., false)`, `SET ROLE`) sent on an acquired connection or in a transaction are reset before the pool lends the connection again; one changed inside a SQL function is not, and leaks to the next borrower. Separate statements on `db` may each run on a different connection, so scope a per-request setting (a tenant id for row-level security, a role) to a transaction:

```typescript
await using tx = await db.begin();
await tx.exec`SELECT set_config('app.tenant_id', ${tenantId}, true)`; // or SET LOCAL ROLE ...
// ... queries that RLS policies filter by app.tenant_id
await tx.commit();
```

## Errors

```typescript
import { DatabaseError, ErrorCode } from "@encore.dev/sdk/storage/postgres";

try {
  await db.exec`INSERT INTO users (email) VALUES (${email})`;
} catch (err) {
  if (err instanceof DatabaseError && err.code === ErrorCode.UniqueViolation) {
    return reply.code(409).send({ error: "email taken" });
  }
  throw err;
}
```

`DatabaseError` has `code` (`ErrorCode.UniqueViolation`, `ForeignKeyViolation`, `SerializationFailure`, `ReadOnlyTransaction`, `ConnectionFailure`, ...), `sqlState`, `severity`, and when sent `detail`, `hint`, `schemaName`, `tableName`, `columnName`, `dataTypeName`, `constraintName`. An unreachable database is `code: "connection_failure"`, `sqlState: "08001"`.

## Passing the database to other code

```typescript
import type { Queryable } from "@encore.dev/sdk/storage/postgres";

async function findUser(q: Queryable, id: number) {
  return q.queryRow`SELECT * FROM users WHERE id = ${id}`;
}

await findUser(db.read(), 1);
```

| Handle | Access |
|---|---|
| `db.read()` | Read-only; uses a read replica when the environment has one. Writes fail with `ErrorCode.ReadOnlyTransaction` (SQLSTATE `25006`). |
| `db.read({ primary: true })` | Read-only, always the primary |
| `db.write()` | Read and write |
| `db.admin()` | Read, write and administration |

Calling query methods on the declaration itself counts as write access. Handles, connections and transactions all implement `Queryable`.

Another service's database: `const users = Database.named("users");`

## ORMs and other clients

```typescript
import { drizzle } from "drizzle-orm/node-postgres";
export const orm = drizzle(db.connectionString);
```

`db.read().connectionString` connects read-only. Queries through another client are not in Encore's database spans; add that client's OpenTelemetry instrumentation (see the observability skill).
