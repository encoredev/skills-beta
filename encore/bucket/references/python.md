# Object storage in Python

Import: `from encore.storage import objects`.

## Declare

```python
profile_pictures = objects.Bucket("profile-pictures")                  # versioned=False, public=False
avatars = objects.Bucket("public-avatars", public=True)
archive = objects.Bucket(
    "archive",
    versioned=True,
    storage_class="infrequent",                                         # "standard" | "infrequent" | "cold" | "auto"
    lifecycle=[
        objects.LifecycleRule(prefix="tmp/", delete_after_days=1),
        objects.LifecycleRule(move_to_infrequent_after_days=30, move_to_cold_after_days=90),
        objects.LifecycleRule(delete_noncurrent_after_days=30, keep_noncurrent_versions=5),
    ],
    retention=objects.Retention(days=2555),
    object_retention=True,                                              # per-object retain_until
)
```

Another service's bucket: `objects.Bucket.named("profile-pictures")` at module scope.

## Operations

```python
attrs = await profile_pictures.upload(
    "ada.jpeg", data,
    content_type="image/jpeg", cache_control="public, max-age=3600",
    content_disposition='inline; filename="ada.jpeg"', metadata={"owner": "42"},
    if_not_exists=True,                                                # PreconditionFailed if taken
)

d = await profile_pictures.download("ada.jpeg")                       # returns once the provider answers
data = await d.read()                                                 # bytes; d.revision, d.size, d.content_type, d.last_modified
tail = await (await profile_pictures.download("ada.jpeg", last=512)).read()  # or offset=, length=

await profile_pictures.exists(key)                                    # False if missing
await profile_pictures.attrs(key)                                     # name, version, size, etag, content_type, metadata, storage_class, retain_until, ...
await profile_pictures.remove(key)
await profile_pictures.update_attrs(key, cache_control="no-store")    # None leaves a field, "" clears it
await archive.extend_retention(key, datetime(2030, 1, 1, tzinfo=UTC))

async for entry in profile_pictures.list(prefix="users/", delimiter="/", limit=100):
    print(entry.name, entry.is_prefix, entry.size)
async for v in archive.list_versions(prefix=key):
    print(v.version, v.latest)
```

Versioned buckets: `download`, `attrs`, `exists`, `remove`, `update_attrs` and `extend_retention` take `version=`.

## Streaming

```python
from contextlib import aclosing

await videos.upload_stream("intro.mp4", chunks, content_type="video/mp4")   # async iterable of bytes

d = await videos.download(src)
async with aclosing(d):                      # aclosing if you may stop early; reading to the end closes it
    async for chunk in d:
        hasher.update(chunk)
```

Wrap `list()` in `aclosing` too if you might break out of the loop. `download_stream` is gone: iterate the `Download` instead.

## Conditional writes

```python
d = await docs.download("state.json")
state = json.loads(await d.read())
try:
    await docs.upload_if_match("state.json", json.dumps(next_state(state)).encode(), d.revision)
except objects.PreconditionFailed:
    ...  # someone else wrote it: reload and retry
await docs.remove_if_match("state.json", attrs)                       # an ObjectAttrs works as a revision
```

## Signed and public URLs

```python
url = await profile_pictures.signed_upload_url("ada.jpeg", ttl=7200)    # client PUTs to it
url = await archive.signed_download_url("letter.pdf", ttl=7200)         # ttl 1..604800 s, default 3600
url = avatars.public_url("ada.jpeg")                                    # sync; public buckets only (parse error otherwise)
```

Unlike TypeScript, signed URL methods return the URL string directly.

## Errors

`objects.ObjectsError` (subclass of `encore.EncoreError`), with `ObjectNotFound`, `PreconditionFailed`, `InvalidArgument`, `ObjectRetained`:

```python
try:
    return await (await profile_pictures.download(f"{user_id}.jpeg")).read()
except objects.ObjectNotFound:
    return None
```

## Passing a bucket to other code

Call methods on the module-level variable, or pass a reference with only the permissions the code needs:

```python
from typing import Protocol

async def store(bucket: objects.Uploader, key: str, data: bytes) -> None:
    await bucket.upload(key, data)

await store(profile_pictures.ref(objects.Uploader), "a.txt", b"hi")

class Archiver(objects.Lister, objects.Remover, Protocol): ...   # several permissions
archiver = archive.ref(Archiver)
```

Permissions: `Uploader`, `SignedUploader`, `Downloader`, `SignedDownloader`, `Attrser`, `Lister`, `Remover`, `PublicUrler`, `AttrsUpdater`, `IfMatchUploader`, `IfMatchRemover`, `ReadWriter`. A method the reference doesn't grant raises `AttributeError`. Assigning the bucket itself to another variable or passing it to a function is a parse error.
