# Object storage in TypeScript

Package: `@encore.dev/sdk/storage/objects`. Close to v1's `encore.dev/storage/objects`, but `download` returns a `Download`, not a `Buffer`.

## Declare

```typescript
import { Bucket } from "@encore.dev/sdk/storage/objects";

export const avatars = new Bucket("avatars");                          // public, versioned default false
export const images = new Bucket("public-images", { public: true });
export const archive = new Bucket("archive", {
  versioned: true,
  storageClass: "infrequent",                                          // "standard" | "infrequent" | "cold" | "auto"
  lifecycle: [
    { prefix: "tmp/", deleteAfterDays: 1 },
    { moveToInfrequentAfterDays: 30, moveToColdAfterDays: 90 },
    { deleteNoncurrentAfterDays: 30, keepNoncurrentVersions: 5 },
  ],
  retention: { days: 2555 },
  objectRetention: true,                                               // per-object retainUntil
});
```

Another service's bucket: `const avatars = Bucket.named("avatars");`

## Operations

```typescript
import { ObjectNotFound, PreconditionFailed } from "@encore.dev/sdk/storage/objects";

const attrs = await avatars.upload(`users/${userId}.png`, buffer, {
  contentType: "image/png",
  cacheControl: "public, max-age=3600",
  contentDisposition: 'inline; filename="avatar.png"',
  metadata: { owner: userId },
  storageClass: "standard",
  preconditions: { notExists: true },          // throws PreconditionFailed if taken
});
await avatars.uploadStream(key, readable);     // Web ReadableStream, Node Readable or async iterable

try {
  const d = await avatars.download(key);       // resolves when the provider answers
  const data = await d.bytes();                // or d.stream(): a Web ReadableStream; read once
  d.revision; d.size; d.contentType; d.lastModified;
  const tail = await (await avatars.download(key, { range: { last: 1024 } })).bytes(); // or { offset, length }
} catch (err) {
  if (err instanceof ObjectNotFound) { /* 404 */ }
  throw err;
}

await avatars.exists(key);                     // boolean
await avatars.attrs(key);                      // name, size, etag, version, contentType, cacheControl, metadata, storageClass, retainUntil, ...
for await (const e of avatars.list({ prefix: "users/", delimiter: "/", limit: 100 })) {
  console.log(e.name, e.isPrefix, e.size);     // isPrefix: a folder rolled up by the delimiter
}
for await (const v of archive.listVersions({ prefix: key })) console.log(v.version, v.latest);
await avatars.remove(key);
await avatars.updateAttrs(key, { cacheControl: "no-store", metadata: {} }); // "" clears a field
await archive.extendRetention(key, new Date("2030-01-01"));
```

In a versioned bucket, `download`, `attrs`, `exists`, `remove`, `updateAttrs` and `extendRetention` take `{ version }`. An unread `Download` holds its connection; `await d.stream().cancel()` releases it.

## Conditional writes

```typescript
const d = await docs.download("state.json");
const state = JSON.parse((await d.bytes()).toString());
try {
  await docs.uploadIfMatch("state.json", Buffer.from(JSON.stringify(next(state))), d.revision);
} catch (err) {
  if (err instanceof PreconditionFailed) { /* someone else wrote it: reload and retry */ }
  throw err;
}
await docs.removeIfMatch("state.json", attrs);  // ObjectAttrs is a Revision too
```

## Signed and public URLs

```typescript
const { url } = await avatars.signedUploadUrl(key, { ttl: 600 });        // client PUTs to it
const { url: dl } = await avatars.signedDownloadUrl(key, { ttl: 3600 }); // ttl seconds; default 1h, max 7 days

const publicUrl = images.publicUrl("logo.png"); // throws unless the bucket is public
```

## Errors

All subclass `ObjectsError`: `ObjectNotFound`, `PreconditionFailed`, `InvalidArgument` (a range past the end, a revision without the fields the provider matches on), `ObjectRetained` (retention blocks a remove or overwrite).

## Passing a bucket to other code

```typescript
import type { Uploader, Downloader } from "@encore.dev/sdk/storage/objects";

async function resize(bucket: Uploader & Downloader, key: string) {
  const original = await (await bucket.download(key)).bytes();
  await bucket.upload(`thumbs/${key}`, await makeThumbnail(original));
}
await resize(avatars.ref<Uploader & Downloader>(), key);
```

Permissions: `Uploader`, `SignedUploader`, `Downloader`, `SignedDownloader`, `Attrser` (`attrs`, `exists`), `Lister`, `Remover`, `PublicUrler`, `AttrsUpdater` (`updateAttrs`, `extendRetention`), `IfMatchUploader`, `IfMatchRemover`. `ReadWriter` is all of them except `PublicUrler`. On AWS, the if-match operations also need read access, which Encore grants.
