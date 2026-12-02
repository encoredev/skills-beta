# Testing in TypeScript

`encore test` runs each service's `test` script from `package.json` through the package manager detected from the lockfile. Add Encore's runner adapter to the runner's config: one line, which gives each test its own infrastructure.

| Runner | Configuration |
|---|---|
| Vitest | `test.setupFiles: ["@encore.dev/sdk/testing/vitest"]` in `vitest.config.ts` |
| Jest | `setupFilesAfterEnv: ["@encore.dev/sdk/testing/jest"]` |
| Bun | `[test] preload = ["@encore.dev/sdk/testing/bun"]` in `bunfig.toml` |
| `node:test` | `import "@encore.dev/sdk/testing/node";` at the top of each test file |

```typescript
// vitest.config.ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    setupFiles: ["@encore.dev/sdk/testing/vitest"],
    testTimeout: 30_000, // the first test in each worker waits for provisioning
  },
});
```

```json
{ "scripts": { "test": "vitest run" } }
```

Then `encore test` and `npx vitest` both work (a direct run needs a v2 `encore` on `PATH`, see the skill). With several TS services sharing one `package.json`, run the suite once with your own command (`encore test -- vitest run`) rather than once per service. Vitest's default pool is fine; the old `pool: "threads"` advice no longer applies now that databases are per test.

## Tests

```typescript
// notes/src/notes.test.ts
import { expect, it } from "vitest";
import { deliver, published, setSecret } from "@encore.dev/sdk/testing";
import { db, noteCreated, auditSub, apiKey } from "./resources.ts";
import { createNote } from "./app.ts";

it("starts from an empty, migrated database", async () => {
  await createNote("a");
  const row = await db.queryRow<{ n: string }>`SELECT count(*) AS n FROM notes`;
  expect(Number(row!.n)).toBe(1); // true in every test: each has its own copy
});

it("publishes, then delivers to the subscription", async () => {
  const id = await createNote("b");
  expect(published(noteCreated).map((m) => m.data.id)).toEqual([id]);
  expect(await deliver(auditSub)).toBe(1); // runs the handler; resolves to how many it handled
});

it("overrides a secret for this test only", () => {
  setSecret(apiKey, "test-value");   // setConfig(config, value) likewise, checked against its type
  expect(apiKey()).toBe("test-value");
});
```

Keep resource declarations in modules that don't start the server, and export subscriptions so tests can pass them to `deliver`.

Concurrent tests: the adapter's hooks can't tell them apart, so wrap each in `scoped()` (which also works with no adapter):

```typescript
import { scoped } from "@encore.dev/sdk/testing";
test.concurrent("one", scoped(async () => { /* ... */ }));
```

## Fixtures

```typescript
import { fixture, useFixture } from "@encore.dev/sdk/testing";

const seeded = fixture("users.seeded", async () => {
  await db.exec`INSERT INTO users (name) VALUES ('ada'), ('grace')`;
});
const invoiced = fixture("users.invoiced", async () => { /* ... */ }, { extends: seeded });

useFixture(seeded); // every following test in this file or describe block; useFixture(null) resets
```

A test can instead call `await seeded.load()` before its first resource use, and `scoped(fn, { fixture })` picks one for a scoped test.

## HTTP routes

Export the request handler or framework app from a module that doesn't listen, and call it in-process (`app.request()` in Hono, `app.inject()` in Fastify, `supertest` for Express, or the handler itself for a fetch-style one):

```typescript
const res = await handle(new Request("http://x/notes", { method: "POST", body: JSON.stringify({ body: "d" }) }));
expect(res.status).toBe(201);
```

## Other services

`client("orders").fetch(...)` answers `501` in service tests. Wrap calls to other services in a module of your own and mock it (`vi.mock("./orders-client.ts", ...)`), or test the flow as a system test.

## System tests

```typescript
// systest/flow.test.ts (systest/ has encore.systest.json, package.json and the same vitest.config.ts)
import { expect, test } from "vitest";
import { client } from "@encore.dev/sdk/services";
import { Database } from "@encore.dev/sdk/storage/postgres";
import { system } from "@encore.dev/sdk/testing";

const notes = client("notes");
const db = Database.named("notes");

test("creating a note writes an audit row", async () => {
  const res = await notes.fetch("/notes", { method: "POST", body: JSON.stringify({ body: "hi" }) });
  const { id } = (await res.json()) as { id: number };
  await system.settled();                                     // the subscription has run
  const row = await db.queryRow`SELECT count(*) AS n FROM audit WHERE note_id = ${id}`;
  expect(Number(row!.n)).toBe(1);
  console.log((await system.telemetry()).shape());            // which services the flow touched
});

test("through the gateway", async () => {
  const res = await fetch(`${system.url("api")}/notes`, { headers: system.headers() });
  expect(res.status).toBe(200);
});
```

Browsers: `@encore.dev/sdk/testing/playwright` (`connect(chromium)` with `playwright-core`, or `extend(base)` for Playwright Test with `test.use({ frontend: "web" })`) and `@encore.dev/sdk/testing/puppeteer`. No separate browser download is needed.

## Reports and coverage

`encore test --report-dir` sets `ENCORE_TEST_REPORT_DIR` (and `ENCORE_TEST_COVERAGE=1` with `--coverage`); Vitest must write there. Install `@vitest/coverage-v8` at Vitest's version:

```typescript
import path from "node:path";
const reportDir = process.env.ENCORE_TEST_REPORT_DIR;

export default defineConfig({
  test: {
    setupFiles: ["@encore.dev/sdk/testing/vitest"],
    ...(reportDir && {
      reporters: ["default", "junit"],
      outputFile: { junit: path.join(reportDir, "junit.xml") },
      coverage: {
        enabled: process.env.ENCORE_TEST_COVERAGE === "1",
        provider: "v8",
        reporter: ["lcovonly"],
        reportsDirectory: path.join(reportDir, "coverage"),
        reportOnFailure: true,
      },
    }),
  },
});
```

Without this, `manifest.json` records "vitest did not write a JUnit report to $ENCORE_TEST_REPORT_DIR".
