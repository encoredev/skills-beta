---
name: encore-beta-redis
description: Use Redis in an Encore v2 (beta) app in TypeScript, Python, Go or Rust, for caching, counters, rate limits, sessions, queues and leaderboards. Covers declaring a Redis database, command groups, reading typed replies, TTLs, pipelines, transactions, `watch`, Lua scripts, raw commands, blocking pops, read/write handles, and other Redis clients.
when_to_use: >-
  User is in an Encore v2 app and wants to cache something, store sessions or OTPs with a TTL, count or rate-limit, build a leaderboard, use Redis lists, streams or HyperLogLog, take a lock, or replace v1 cache keyspaces. Trigger phrases: "Redis", "cache", "TTL", "expire", "rate limit", "session store", "leaderboard", "counter", "key-value", "lock", "pipeline", "MULTI", "Lua script", "CacheCluster", "keyspace". SKIP for durable messaging (use `encore-beta-pubsub`) and v1 apps.
---

# Redis in Encore v2

CLI commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`).

v2 replaces v1's cache clusters and typed keyspaces with a Redis database and direct Redis commands. Encore provisions local Redis for `encore run`, a namespace per test, and ElastiCache or Memorystore when deployed.

**Read `references/<lang>.md`** for the service's language (`typescript`, `python`, `go`, `rust`). All four SDKs have the same feature set: command groups, pipelines, transactions, `watch`, Lua scripts, `command()` for anything else, blocking pops, and read handles. They differ in naming and in how you pick a reply's type.

## Rules for every language

- Declare at module/package scope. Name: a string literal of lowercase letters, digits, `-` and `_`, unique in the app. Never rename a deployed database.
- The only option is `persistent` (plus `tags` for policies). Without it, the database is a cache: data may be lost on restart, and the least recently used keys are evicted when memory is full. There is no eviction policy option any more (v2 betas before beta.8 had one; remove it). Don't keep the only copy of anything in a cache.
- Commands are grouped by data type (string, hash, list, set, sorted set, stream, geo, bitmap, hyperloglog, pubsub, generic; Python also json) and named after the Redis command. **Call a command on its group in one expression** (`cache.string.get(...)`). Storing a group in a variable is a parse error, because Encore reads each call to grant access.
- Encore prefixes every key per database (and per test). You always read and write unprefixed keys, and keys in replies come back unprefixed. Clients connected through the raw connection string bypass the prefix and won't see the same keys.
- Values come back as bytes or a reply you decode explicitly; pick the type when reading. A missing key reads as null/None.
- Hand the database to other code as a handle: `read()` (a primary-only variant exists in each SDK) or `write()`. A read handle refuses every write command before sending it. It reads from a replica when the environment has one; Encore Cloud doesn't provision Redis replicas yet, so today it reads the primary.
- Set TTLs on cache entries (`setEx`/`ex=`) so stale data expires.
- `command("NAME")` runs a command the groups don't cover. The name must be a string literal; mark every key argument with `.key()` so it gets the prefix. Commands that escape the database or have their own API (`MULTI`, `SUBSCRIBE`, `EVAL`, `SCAN`, `FLUSHALL`, ...) are refused.
- Lua scripts: pass every key the script touches with `.key()`; hardcoded keys and keys built from `ARGV` bypass the prefix. Declare a script read-only to run it on a read handle.
- Blocking commands (`blpop`, `brpop`, `blmove`, `bzpopmin`, stream reads with a block timeout) get a connection of their own. They can't be queued in a pipeline or transaction or run on an acquired connection.
- Redis channels (`pubsub` group) are fire-and-forget to current subscribers. For durable, retried messaging use Pub/Sub topics.

## v1 keyspace to v2

```typescript
// v1
const sessions = new StringKeyspace<{ id: string }>(cluster, { keyPattern: "session/:id", defaultExpiry: expireIn(3600 * 1000) });
await sessions.set({ id }, token);

// v2
const sessions = new Database("sessions");
await sessions.string.setEx(`session/${id}`, token, 3600);
```
