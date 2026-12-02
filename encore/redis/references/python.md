# Redis in Python

Import: `from encore.storage import redis`.

## Declare

```python
sessions = redis.Database("sessions")                    # a cache: LRU keys may be evicted
ledger = redis.Database("ledger", persistent=True)      # never evicted
```

Options (keyword-only literals): `persistent`, `tags`. Another service's database: `redis.Database.named("sessions")` at module scope.

## Commands

Families are properties of the database; methods are named after the Redis command, with options as keyword arguments:

```python
await sessions.string.set("user:1", "Ada", ex=60)
await sessions.string.set(key, value, ex=60, nx=True)                       # b"OK" if written, else None
await sessions.hash.hset("user:1:profile", ("name", "Ada"), ("lang", "en"))  # tuples for grouped values
await sessions.list.rpush("queue", "job-1", "job-2")
await sessions.sorted_set.zadd("leaderboard", (100, "ada"), (85, "grace"))   # (score, member)
await sessions.string.mset(("first", "Ada"), ("last", "Lovelace"))
await sessions.set.sadd("tags", *tags)
await sessions.generic.expire("queue", 300)
await sessions.generic.delete("queue")                                       # `delete`, not `del`
```

Families: `generic`, `string`, `bitmap`, `hash`, `list`, `set`, `sorted_set`, `geo`, `stream`, `hyperloglog`, `json`, `pubsub`.

```python
await sessions.hyperloglog.pfadd("visitors", user_id)
job = await sessions.list.blpop[str]("jobs", timeout=5)          # (key, value) or None; own connection
freq = await sessions.command("OBJECT").arg("FREQ").key("hot").invoke()   # any other command
```

Call a command directly on its family (`sessions.string.get(...)`). Storing a family in a variable is a parse error.

## Values

Store `bytes`, `str`, `int` or `float` (not `bool`). Reads return **bytes** by default; subscript the command to decode:

```python
await sessions.string.get("user:1")                         # b"Ada" or None
visits = await sessions.string.get[int]("visits")           # int | None
names = await sessions.list.lrange[str]("names", 0, -1)     # list[str]
top = await sessions.sorted_set.zrange[str]("lb", 0, 9, withscores=True)  # list[tuple[str, float]]
```

Custom types: give the class `encode(self) -> bytes` and `@classmethod decode(cls, data: bytes)`, then `get[User](...)`.

## Pipelines, transactions, watch, scripts

Queuing a command on a batch returns a `Queued`; read `.value` after `execute()`:

```python
pipe = sessions.pipeline()                       # one round trip, not atomic
name = pipe.string.get[str]("name:1")
hits = pipe.string.incr("hits")
await pipe.execute()                             # BatchError if some failed (.results has each)
print(name.value, hits.value)

tx = sessions.transaction()                      # MULTI/EXEC
tx.string.incr("hits")
await tx.execute()

async def debit(conn: redis.Connection, tx: redis.WatchedTransaction) -> int:
    balance = await conn.string.get[int]("balance") or 0   # optimistic, rerun on conflict (64 tries)
    tx.string.set("balance", balance - 10)
    return balance - 10
left = await ledger.watch(["balance"], debit)

RELEASE = redis.Script('if redis.call("get", KEYS[1]) == ARGV[1] then return redis.call("del", KEYS[1]) end return 0')
released = await locks.script(RELEASE).key(f"lock:{job}").arg(token).invoke()   # int/bytes/list/None
```

`redis.Script(src, read_only=True)` runs on a read handle. `async with sessions.acquire() as conn:` gives a dedicated connection.

## Handles

```python
async def count_visits(db: redis.DatabaseRef, page: str) -> int:
    return await db.string.incr(f"visits:{page}")

await count_visits(sessions.write(), page)   # sessions.read() / read(primary=True) -> ReadOnlyDatabaseRef
```

A read handle has only read commands; writes are refused before they're sent.

## Errors

`redis.ServerError` (with `code`, e.g. `"WRONGTYPE"`) for a command the server rejects; `redis.CommandRefused` for one the runtime won't send (an unmarked key, a forbidden command, a blocking command in a batch). Both are `EncoreError`s. JSON commands need RedisJSON, which the local emulator doesn't have.

## Other clients

`sessions.connection_string` (on the database and write handles) gives full access but bypasses Encore's key namespacing, so it won't see the same keys under `encore test`.
