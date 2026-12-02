# ClickHouse in TypeScript

Package: `@encore.dev/sdk/storage/clickhouse`.

## Declare

```typescript
// analytics/db.ts
import { Database } from "@encore.dev/sdk/storage/clickhouse";

export const events = new Database("events", { migrations: "./migrations" }); // tags: { data: "pii" } optional
```

Another service's database: `Database.named("events")`.

## Query

Tagged templates bind each `${value}` as `{p0:Type}`, the type inferred from the value:

```typescript
import { typed } from "@encore.dev/sdk/storage/clickhouse";

const since = new Date(Date.now() - 24 * 3600 * 1000);
const rows = await events.read().queryAll<{ name: string; n: number }>`
  SELECT name, count() AS n FROM events WHERE at > ${since} GROUP BY name ORDER BY n DESC`;

const one = await events.read().queryRow`SELECT count() AS n FROM events WHERE user_id = ${typed(userId, "UUID")}`; // row or null
for await (const row of events.read().query`SELECT * FROM events`) { /* streamed; breaking out stops the query */ }
await events.admin().exec`ALTER TABLE events DELETE WHERE user_id = ${typed(userId, "UUID")}`;
```

| Value | Bound as |
|---|---|
| `boolean` | `Bool` |
| integer `number` / other `number` | `Int64` / `Float64` |
| `bigint` | `Int64`, or wider unsigned/128/256-bit as needed |
| `string`, `Buffer` | `String` |
| `Date` | `DateTime64(6, 'UTC')` |
| `Decimal` (`@encore.dev/sdk/types`) | `Decimal(76, s)` |
| array / plain object or `Map` | `Array(T)` / `Map(String, T)` |
| `null`, `undefined` | `Nullable(String)` |

Wrap with `typed(value, "UUID")` (or any ClickHouse type) when the inferred type is wrong.

Named parameters use the `raw` forms:

```typescript
const rows = await events.rawQueryAll(
  "SELECT * FROM events WHERE user_id = {user:UUID} AND at > {since:DateTime64(3)}",
  { user: userId, since },
);
```

`rawQuery`, `rawQueryAll`, `rawQueryRow`, `rawExec`, and `insert` take options: `{ settings: { max_execution_time: 5 }, queryId: "report-1" }`.

Rows: integers and floats are `number` (`bigint` beyond ±2^53 and for 128/256-bit), `Decimal` a string (`"12.30"`), `Date`/`Date32` a `YYYY-MM-DD` string, `DateTime`/`DateTime64` a `Date` (millisecond precision), `UUID`/`Enum`/`IP` strings, `Map` an object (or a `Map` for non-string keys), `JSON` the parsed value, `NULL` `null`.

## Insert

```typescript
await events.insert("events", [
  { id: 1, user_id: userId, name: "signup", at: new Date(), props: { plan: "pro" } },
  { id: 2, user_id: userId, name: "login", at: new Date() },      // missing props: column default
]);
await events.insert("events", rows, { settings: { async_insert: 1 } });
```

`insert`, `exec` and `rawExec` return `{ rowsWritten, bytesWritten, rowsRead, queryId }`.

## Errors

```typescript
import { DatabaseError, TooManyRowsError } from "@encore.dev/sdk/storage/clickhouse";

try {
  await events.exec`SELECT * FROM nope`;
} catch (err) {
  if (err instanceof DatabaseError && err.codeName === "UNKNOWN_TABLE") { /* ... */ }
  throw err;
}
```

`DatabaseError` has `kind` (`"server"`, `"unavailable"`, `"canceled"`, `"decode"`, `"invalid_argument"`, `"too_many_rows"`), and for server errors `code` (`60`) and `codeName` (`"UNKNOWN_TABLE"`). A write through `read()` fails with `codeName: "READONLY"`.

## Passing the database to other code

```typescript
import type { Queryable } from "@encore.dev/sdk/storage/clickhouse";

async function topEvents(q: Queryable) {
  return q.queryAll`SELECT name, count() AS n FROM events GROUP BY name`;
}
await topEvents(events.read());
```

`events.read()`, `write()` and `admin()` return a `DatabaseRef` with the same methods.

## Other clients

```typescript
import { createClient } from "@clickhouse/client";
const client = createClient({ url: events.read().connectionString });
```
