---
name: encore-beta-bucket
description: Store files in object storage buckets in an Encore v2 (beta) app, in TypeScript, Python, Go or Rust. Covers declaring public and versioned buckets, storage classes, lifecycle rules and retention, upload with metadata, download (with its revision and size), conditional writes and deletes, listing with a delimiter and listing versions, attributes, signed upload and download URLs, public CDN URLs, errors, and the `encore objects` commands.
when_to_use: >-
  User is in an Encore v2 app and wants to upload or serve files, images, avatars, documents, exports or generated reports, let a browser upload directly, store blobs, expire or archive old objects, keep objects for compliance, or update an object only if nobody else changed it. Trigger phrases: "bucket", "object storage", "S3", "GCS", "R2", "file upload", "image upload", "profile picture", "signed URL", "presigned URL", "public URL", "CDN", "blob", "lifecycle", "expire after", "storage class", "retention", "object lock", "If-Match", "versioning". SKIP for v1 apps.
---

# Object storage in Encore v2

CLI commands are written `encore`; run them as `encore-beta` unless `encore version` reports 2.x (see `encore-beta-install`).

Declare a bucket in code. Encore provisions a local GCS emulator for `encore run`, an isolated bucket per test, and S3 or GCS when deployed.

**Read `references/<lang>.md`** for the service's language (`typescript`, `python`, `go`, `rust`).

## Rules for every language

- Declare at module/package scope. Name: a string literal of lowercase letters, digits, `-` and `_`, unique in the app. All options must be literals.
- Call operations on the declared variable. To hand a bucket to other code, use a typed reference with the permissions it needs.
- Use another service's bucket by binding it by name; the service is granted the operations it calls.
- Missing objects raise a dedicated not-found error. Map it to a 404 in the HTTP handler.

## Bucket options

| Option | Effect |
|---|---|
| `public` | Objects are readable by anyone through a CDN; enables `publicUrl`. |
| `versioned` | Overwrites and removes keep old versions; operations take a `version`. |
| storage class | Default class for uploads: `standard` (default), `infrequent` (read about monthly; 30-day minimum, retrieval fee), `cold` (quarterly; 90-day minimum), or `auto` (provider moves objects by access; uploads can't then pick a class and lifecycle rules can't move them). |
| `lifecycle` | Up to 100 rules, each with an optional `prefix` and at least one of: move to infrequent after N days (at least 30), move to cold after N days (at least 30 after the infrequent move), delete after N days, and for versioned buckets delete noncurrent versions after N days or keep the newest N. Providers apply them within about a day. |
| `retention` | Every object is kept at least N days. A remove or overwrite within it fails with `ObjectRetained` on GCS, Encore Cloud and R2; on AWS it succeeds while Object Lock keeps the old version. |
| object retention | Lets uploads set a per-object retain-until time and lets you extend it later. On GCP it can't be turned off once deployed. |

## Reading and conditional writes

`download` resolves as soon as the provider answers, so a missing object or a bad range fails right there. The result carries the object's **revision** (etag and version), full size, content type and last modified time; read the body once, whole or as a stream. An unread download holds its connection.

For optimistic concurrency, pass that revision (or one from `attrs`, `upload` or `list`) to `uploadIfMatch` / `removeIfMatch`: they fail with `PreconditionFailed` if the object changed. Always pass a revision the SDK gave you: GCS (and the local emulator) match on the version and reject a revision without one as `InvalidArgument`; S3 and R2 match on the etag. R2 has no conditional deletes. `updateAttrs` changes content type, cache control, disposition or metadata in place (on S3 it rewrites the object).

Uploads take a content type, `Cache-Control`, `Content-Disposition`, custom metadata (keys `[a-z0-9][a-z0-9_-]*`, printable ASCII values; 8 KiB total on GCS, 2 KiB on S3 and R2), a storage class, a retain-until time, and a not-exists precondition.

## Choosing how files move

- **Small files through your API:** upload/download through the service.
- **Large files or direct browser uploads:** return a signed upload URL (the client `PUT`s to it) or signed download URL. TTL is in seconds, default 1 hour, max 7 days. Anyone holding the URL can use it until it expires. Signed uploads don't get the bucket's storage class or any metadata.
- **Public assets:** a `public` bucket and its public URL, served through a CDN.

## Local inspection

Every command takes `--bucket <name>` (`-b`):

```bash
encore objects list-buckets
encore objects list -b avatars --prefix users/       # rolls keys up into folders; -r for all
encore objects stat -b avatars users/1.png           # metadata
encore objects cat -b avatars notes.txt
encore objects download -b avatars users/1.png ./out/
encore objects upload -b avatars ./logo.png images/logo.png
encore objects rm -b avatars users/1.png             # --prefix p/ or -r to delete several
encore objects du -b avatars
```

Locally, signed and public URLs point at the emulator, which enforces expiry but not signatures. To use a real bucket under `encore run`, remap it in `.encore/settings.toml`: `[resources.objects]` `avatars = "s3://my-bucket?region=us-east-1"` (or `gs://...`); tests never use a remap.
