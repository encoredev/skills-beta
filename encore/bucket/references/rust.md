# Object storage in Rust

Module: `encore::objects`.

## Declare

```rust
use encore::objects::{Bucket, LifecycleRule, Retention, StorageClass};

pub static AVATARS: Bucket = Bucket::new("avatars");                 // options: .public(), .versioned()
pub static IMAGES: Bucket = Bucket::new("public-images").public();
pub static ARCHIVE: Bucket = Bucket::new("archive")
    .versioned()
    .storage_class(StorageClass::Infrequent)                         // Standard, Infrequent, Cold, Auto
    .lifecycle(&[
        LifecycleRule::new().prefix("tmp/").delete_after_days(1),
        LifecycleRule::new().move_to_infrequent_after_days(30).move_to_cold_after_days(90),
        LifecycleRule::new().delete_noncurrent_after_days(30).keep_noncurrent_versions(5),
    ])
    .retention(Retention::days(2555))
    .object_retention();                                             // per-object .retain_until(..)
```

Another service's bucket: `static AVATARS: Bucket = Bucket::named("avatars");`

## Operations

Methods that take options return a request builder: chain setters, then `.await`. (The `*_with` methods and option structs of earlier betas are gone.)

```rust
use encore::objects::{self, UploadBody};

let attrs = AVATARS
    .upload(&format!("users/{user_id}.png"), bytes)                 // Vec<u8>, Bytes, String, &'static [u8]
    .content_type("image/png")
    .cache_control("public, max-age=3600")
    .metadata([("owner", user_id.as_str())])
    .not_exists()                                                    // Error::PreconditionFailed if taken
    .await?;
AVATARS.upload(&key, UploadBody::reader(file)).await?;               // or UploadBody::chunks(stream)

match AVATARS.download(&key).await {                                 // a Download, once the provider answers
    Ok(d) => {
        let (rev, size) = (d.revision(), d.size());                  // also content_type(), last_modified()
        let data = d.bytes().await?;                                 // or bytes_stream(), into_async_read()
    }
    Err(objects::Error::NotFound) => { /* 404 */ }
    Err(e) => return Err(encore::Error::internal(e.to_string())),
}
let head = AVATARS.download(&key).range(0..1024).await?.bytes().await?; // .last(n) for the final n bytes

AVATARS.exists(&key).await?;                                         // bool
AVATARS.attrs(&key).await?;                                          // name, size, etag, version, content_type, metadata, storage_class, retain_until, ...
let mut entries = AVATARS.list().prefix("users/").delimiter("/").await?;
while let Some(entry) = entries.next().await { let e = entry?; println!("{} {}", e.name, e.is_prefix); }
let mut versions = ARCHIVE.list_versions().prefix(&key).await?;     // .next(): name, version, latest, ...
AVATARS.remove(&key).await?;
AVATARS.update_attrs(&key).cache_control("no-store").await?;
ARCHIVE.extend_retention(&key, until).await?;                        // SystemTime
```

In a versioned bucket, `download`, `attrs`, `exists`, `remove`, `update_attrs` and `extend_retention` take `.version(..)`.

## Conditional writes

```rust
let seen = DOCS.attrs("state.json").await?;
match DOCS.upload_if_match("state.json", next, seen.revision()).await {
    Ok(_) => {}
    Err(objects::Error::PreconditionFailed) => { /* someone else wrote it: reload and retry */ }
    Err(e) => return Err(e),
}
DOCS.remove_if_match("state.json", seen.revision()).await?;
DOCS.update_attrs("state.json").if_match(seen.revision()).content_type("application/json").await?;
```

## Signed and public URLs

```rust
use std::time::Duration;

let up = AVATARS.signed_upload_url(&key).ttl(Duration::from_secs(600)).await?;
let dl = AVATARS.signed_download_url(&key).await?;  // default 1h, max 7 days
// up.url, dl.url: String

let url = IMAGES.public_url("logo.png")?;           // String
```

`public_url` on a bucket not declared `.public()` is a parse error (and `InvalidArgument` at runtime).

## Errors

Bucket operations return `encore::objects::Error`, which does **not** convert into `encore::Error` with `?`: `NotFound`, `PreconditionFailed`, `Retained`, `InvalidArgument(String)`, `Other(..)` (backend errors). Where a function returns `encore::Error`, map it: `.map_err(|e| encore::Error::internal(e.to_string()))`.

## Passing a bucket to other code

A `Bucket` can't be passed as a value. Make a `BucketRef` with the permissions the code needs; library code takes the permission traits:

```rust
use encore::objects::{self, perms, BucketRef, Downloader, Uploader};

async fn resize(bucket: &(impl Uploader + Downloader), key: &str) -> Result<(), objects::Error> {
    let original = bucket.download(key).await?.bytes().await?;
    bucket.upload(&format!("thumbs/{key}"), make_thumbnail(&original)).await?;
    Ok(())
}

resize(&AVATARS.reference::<(perms::Uploader, perms::Downloader)>(), &key).await?;
static UPLOADER: BucketRef<perms::Uploader> = AVATARS.reference::<perms::Uploader>(); // const
```

Permissions (`perms::X` for the type argument, trait `X` for bounds): `Uploader`, `SignedUploader`, `Downloader`, `SignedDownloader`, `Attrser` (`attrs`, `exists`), `Lister` (`list`, `list_versions`), `Remover`, `PublicUrler`, `AttrsUpdater`, `IfMatchUploader`, `IfMatchRemover`. `ReadWriter` is all of them except `PublicUrler`. Combine with a tuple.
