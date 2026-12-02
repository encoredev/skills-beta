# ClickHouse in Go

Package: `sdk.encore.dev/v2/storage/clickhouse`.

## Declare

```go
// analytics/db.go
import "sdk.encore.dev/v2/storage/clickhouse"

var Events = clickhouse.NewDatabase("events", clickhouse.DatabaseConfig{
	Migrations: "./migrations",
	// Tags: map[string]string{"data": "pii"},
})
```

Another service's database: `clickhouse.Named("events")`.

## Query

Name parameters in the SQL as `{name:Type}` and pass `clickhouse.Param(name, value)`. Always pass the request's context.

```go
rows, err := Events.Read().Query(ctx, `
	SELECT path, count() AS views FROM page_views
	WHERE user_id = {user:UInt64} AND at >= {since:DateTime64(3)}
	GROUP BY path ORDER BY views DESC LIMIT 10`,
	clickhouse.Param("user", userID),
	clickhouse.Param("since", since),
	clickhouse.Settings{"max_execution_time": 10},
	clickhouse.QueryID(requestID))
if err != nil {
	return err
}
defer rows.Close() // closing early (or cancelling ctx) stops a read query on the server
for rows.Next() {
	var path string
	var views uint64
	if err := rows.Scan(&path, &views); err != nil {
		return err
	}
}
if err := rows.Err(); err != nil { // an exception mid-stream surfaces here
	return err
}

var n uint64
err = Events.Read().QueryRow(ctx, "SELECT count() FROM page_views").Scan(&n) // ErrNoRows, or Kind TooManyRows

res, err := Events.Admin().Exec(ctx, "ALTER TABLE page_views DELETE WHERE user_id = {user:UInt64}",
	clickhouse.Param("user", userID)) // res.RowsWritten, RowsRead, QueryID, Elapsed, ...
```

Parameter values: integers, floats, `bool`, `string`, `[]byte`, slices (`Array`/`Tuple`), maps, `net.IP`/`netip.Addr`, `*big.Int` for 128/256-bit, `[16]byte` or a `TextMarshaler` (UUIDs), `driver.Valuer`, `nil` for `NULL`. A `time.Time` is its instant to the microsecond (its UTC date for `Date`). Pass decimals as strings.

`Scan` works much like `database/sql`: integers into any integer type (overflow-checked), `Decimal` into `string` (exact) or `float64`, `DateTime*` into `time.Time`, `Time*` into `time.Duration`, `UUID` into `string`/`[16]byte`, `Array` into slices, `Map` into maps, `JSON` into `json.RawMessage` or anything `json.Unmarshal` takes, `Nullable` into pointers or `sql.Null*`. `*any` gives the natural Go value.

## Insert

```go
type PageView struct {
	At      time.Time `ch:"at"`
	UserID  uint64    `ch:"user_id"`
	Path    string    `ch:"path"`
	Referer *string   `ch:"referer"` // nil is NULL
}

_, err := Events.Insert(ctx, "page_views", views) // []PageView or []map[string]any
_, err = Events.Insert(ctx, "page_views", views, clickhouse.Settings{"async_insert": 1, "wait_for_async_insert": 1})
```

A field's column is its `ch:"name"` tag, else its `json` tag, else its name; `ch:"-"` skips it, and `omitempty` with a zero value leaves the column to its default. A `Date` column takes a `"2006-01-02"` string, not a `time.Time`.

## Errors

```go
if errors.Is(err, &clickhouse.Error{Kind: clickhouse.Server, Name: "UNKNOWN_TABLE"}) {
	// ...
}
```

`*clickhouse.Error` has `Kind` (`Server`, `Unavailable`, `Canceled`, `Decode`, `InvalidArgument`, `NoRows`, `TooManyRows`), and for server errors `Code` and `Name`. `ErrNoRows` matches `sql.ErrNoRows` too. A cancelled context returns the context's error.

## Passing the database to other code

A `*clickhouse.Database` can't be passed around; pass a handle:

```go
func countViews(ctx context.Context, db clickhouse.DatabaseRef) (n uint64, err error) {
	err = db.QueryRow(ctx, "SELECT count() FROM page_views").Scan(&n)
	return n, err
}
n, err := countViews(ctx, Events.Read()) // Read(), Write(), Admin()
```

## Other clients

`Events.Read().ConnectionString()` returns an `http[s]://user:password@host:port/db` URL for clickhouse-go (HTTP) and others.
