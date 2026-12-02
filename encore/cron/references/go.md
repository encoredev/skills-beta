# Cron jobs in Go

Package: `sdk.encore.dev/v2/cron`.

```go
import "sdk.encore.dev/v2/cron"

var cleanup = cron.NewJob("cleanup-expired-sessions", cron.JobConfig{
	Title: "Delete expired sessions", // optional
	Path:  "/internal/cleanup",
	Every: 1 * cron.Hour,             // or Schedule: "0 4 * * *" (UTC). One of the two.
	RunIn: cron.RunIn{Local: true},   // also run on schedule while a local session is open (default false)
})
```

`Every` is a constant `cron.Duration` (`10 * cron.Minute`, `6 * cron.Hour`): a multiple of a minute, at most 24 hours, and it must divide 24 hours evenly. Every field of `JobConfig` must be a constant.

Serve the path as a `POST` route, built from the job's own path so the two stay in step (reading a job's fields is fine; changing them is a parse error):

```go
mux.HandleFunc("POST "+cleanup.Path, func(w http.ResponseWriter, r *http.Request) {
	runID := r.Header.Get(cron.IdempotencyKeyHeader) // same across retries of one run
	_ = runID
	res, err := db.Exec(r.Context(), "DELETE FROM sessions WHERE expires_at < now()")
	if err != nil {
		http.Error(w, "cleanup failed", http.StatusInternalServerError)
		return
	}
	json.NewEncoder(w).Encode(map[string]int64{"deleted": res.RowsAffected()})
})
```

`cron.TriggerHeader` says `scheduled` or `manual`.

With Encore's API framework (`"type": "encore-api"`), serve it with an endpoint at the same path that no gateway exposes:

```go
// No expose=, so no gateway routes it.
//encore:api method=POST path=/internal/cleanup
func (s *Service) Cleanup(ctx context.Context) error {
	_, err := db.Exec(ctx, "DELETE FROM sessions WHERE expires_at < now()")
	return err
}
```

v1 took `Endpoint: SomeAPI`; v2 takes `Path`.
