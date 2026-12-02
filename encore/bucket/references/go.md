# Object storage in Go

Package: `sdk.encore.dev/v2/storage/objects`. Close to v1's `encore.dev/storage/objects`.

## Declare

```go
import "sdk.encore.dev/v2/storage/objects"

var avatars = objects.NewBucket("avatars", objects.BucketConfig{})           // Public, Versioned default false
var images = objects.NewBucket("public-images", objects.BucketConfig{Public: true})
var archive = objects.NewBucket("archive", objects.BucketConfig{
	Versioned:    true,
	StorageClass: objects.StorageInfrequent, // StorageStandard (default), StorageInfrequent, StorageCold, StorageAuto
	Lifecycle: []objects.LifecycleRule{
		{Prefix: "tmp/", DeleteAfterDays: 1},
		{MoveToInfrequentAfterDays: 30, MoveToColdAfterDays: 90},
		{DeleteNoncurrentAfterDays: 30, KeepNoncurrentVersions: 5},
	},
	Retention:       objects.Retention{Days: 2555},
	ObjectRetention: true, // per-object UploadAttrs.RetainUntil
})
```

Another service's bucket: `var avatars = objects.Named("avatars")`.

## Operations

**`Upload` returns a `*Writer`: the object exists only once `Close()` returns nil.**

```go
w := avatars.Upload(ctx, "users/"+userID+".png",
	objects.WithUploadAttrs(objects.UploadAttrs{
		ContentType:  "image/png",
		CacheControl: "public, max-age=3600",
		Metadata:     map[string]string{"owner": userID},
		StorageClass: objects.StorageStandard,
	}))
if _, err := io.Copy(w, r.Body); err != nil {
	w.Abort(err) // or cancel ctx
	return err
}
if err := w.Close(); err != nil {
	return err
}
attrs := w.Attrs() // after a successful Close

// Only if the key is free; Close fails with ErrPreconditionFailed otherwise.
w = avatars.Upload(ctx, key, objects.WithPreconditions(objects.Preconditions{NotExists: true}))
```

`Download` returns a `*Reader`; read it and close it. Errors surface from `Read` or `Err()`:

```go
rd := avatars.Download(ctx, key) // objects.WithRange(0, 1024), WithRangeFrom(512), WithRangeLast(1024)
defer rd.Close()
data, err := io.ReadAll(rd)
if errors.Is(err, objects.ErrObjectNotFound) {
	// 404
}
rev, size := rd.Revision(), rd.Size() // also ContentType(), LastModified()
```

```go
ok, err := avatars.Exists(ctx, key)
attrs, err := avatars.Attrs(ctx, key) // Name, Version, Size, ETag, ContentType, CacheControl, Metadata, StorageClass, RetainUntil, ...
for e, err := range avatars.List(ctx, &objects.Query{Prefix: "users/", Delimiter: "/", Limit: 100}) {
	if err != nil {
		return err
	}
	fmt.Println(e.Name, e.IsPrefix, e.Size)
}
for v, err := range archive.ListVersions(ctx, &objects.Query{Prefix: key}) { /* v.Version, v.Latest */ }
err = avatars.Remove(ctx, key)

nostore := "no-store"
_, err = avatars.UpdateAttrs(ctx, key, objects.UpdateAttrs{CacheControl: &nostore}) // nil leaves a field, "" clears it
_, err = archive.ExtendRetention(ctx, key, time.Now().AddDate(5, 0, 0))
```

In a versioned bucket, `Download`, `Attrs`, `Exists`, `Remove`, `UpdateAttrs` and `ExtendRetention` take `objects.WithVersion(v)`.

## Conditional writes

```go
rd := docs.Download(ctx, "state.json")
data, err := io.ReadAll(rd)
rd.Close()
// ...
w := docs.UploadIfMatch(ctx, "state.json", rd.Revision())
w.Write(next)
if err := w.Close(); errors.Is(err, objects.ErrPreconditionFailed) {
	// someone else wrote it: reload and retry
}
err = docs.RemoveIfMatch(ctx, "state.json", attrs.Revision())
_, err = docs.UpdateAttrs(ctx, key, upd, objects.WithIfMatch(attrs.Revision()))
```

`Remove` takes no preconditions; use `RemoveIfMatch`.

## Signed and public URLs

```go
up, err := avatars.SignedUploadURL(ctx, key, objects.WithTTL(10*time.Minute)) // up.URL; client PUTs to it
dl, err := avatars.SignedDownloadURL(ctx, key, objects.WithTTL(time.Hour))    // default 1h, max 7 days

u := images.PublicURL("logo.png") // *url.URL; panics unless the bucket is public
```

## Errors

`objects.ErrObjectNotFound`, `objects.ErrPreconditionFailed`, `objects.ErrInvalidArgument` (a bad range, an unusable revision), `objects.ErrObjectRetained`. Test with `errors.Is`.

## Passing a bucket to other code

A `*Bucket` can't be passed or assigned (parse error). Make a reference with the permissions the code needs:

```go
func resize(ctx context.Context, b objects.ReadWriter, key string) error {
	rd := b.Download(ctx, key)
	defer rd.Close()
	// ...
	w := b.Upload(ctx, "thumbs/"+key)
	// ...
	return w.Close()
}

err := resize(ctx, objects.BucketRef[objects.ReadWriter](avatars), key)
```

Permissions: `Uploader`, `SignedUploader`, `Downloader`, `SignedDownloader`, `Attrser` (`Attrs`, `Exists`), `Lister`, `Remover`, `PublicURLer`, `AttrsUpdater`, `IfMatchUploader`, `IfMatchRemover`. `ReadWriter` is all of them except `PublicURLer`. Combine with an interface: `objects.BucketRef[interface{ objects.Uploader; objects.Downloader }](avatars)`.
