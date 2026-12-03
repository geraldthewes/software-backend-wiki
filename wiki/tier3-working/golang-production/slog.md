# Structured Logging with slog (Tier 3)

> **Tier 3** | Source: Jonathan Amsterdam, "Structured Logging with slog", Go Blog, 22 August 2023 | Authority: working

## Summary

`log/slog`, added in Go 1.21, is the standard-library logger for structured key-value lines. New Go services use it. `wiki/tier3-working/observability/structured-logging.md` is the language-neutral page for what a production line must contain. `slog` is the Go mechanism. This page does not weaken `wiki/tier1-sources/owasp/a09-logging-monitoring.md`: do not log credentials, tokens, or other secrets. The slog blog did not say that. It only notes that a `LogValue` method can redact sensitive data.

This page is Tier 3. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins if they conflict. When this page and the observability page both apply, the observability page wins on contents (level, timestamp, message). `JSONHandler` is how a Go service meets that. The sample object uses `time`, `level`, and `msg`. This page does not map `time` or `msg` onto the observability names.

## Key Concepts

The frontend is `Logger`. The backend is the `Handler` interface. Top-level functions use the default logger. `slog.Info`, `slog.Debug`, `slog.Warn`, `slog.Error`, and `slog.Log` (level passed in) are the functions the post names. Each has a matching method on `slog.Logger`. `slog.Default()` returns the default logger. Until a handler is installed, output goes through the default `log.Logger`, so a line looks like the historical `log` text plus a level word.

`slog.New` builds a logger from a handler. The built-in handlers the post constructs:

- `slog.NewTextHandler(os.Stdout, nil)` emits `key=value`. The sample includes `time`, `level`, `msg`, and the attributes.
- `slog.NewJSONHandler(os.Stdout, nil)` emits one JSON object per call. The sample keys are `time`, `level`, `msg`, and the attributes.

The options argument in both calls is nil. No options type appears. A program may implement `Handler` or wrap another handler. The post names `Enabled` (drop an event at the start), and `WithAttrs` and `WithGroup` (format `Logger.With` attributes once). It does not show their signatures. `testing/slogtest` is how a custom handler is checked. The handler-writing guide is not reproduced here.

Attributes follow the message as alternating keys and values. That syntax was kept on purpose. A vet check catches common mistakes. The post also shows explicit attributes, which allocate less on a hot path:

```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
logger.Info("hello, world", "user", os.Getenv("USER"))
```

```go
slog.LogAttrs(context.Background(), slog.LevelInfo, "hello, world",
    slog.String("user", os.Getenv("USER")))
```

`slog.String` and `slog.Int` are the `Attr` builders the post writes out. It says builders exist for other common types and does not name them. `Logger.With` attaches attributes to every later line from that logger. Groups add structure and separate keys that would otherwise collide. No `Group` constructor is shown. `WithGroup` is named as a `Handler` method, not as a method on `Logger`.

Levels are integers. `Info` is 0 and `Warn` is 4. A level between them may be 2. `Debug` and `Error` exist; their integers are not in the post. `slog.LevelInfo` is the constant the `LogAttrs` call uses.

`LogAttrs` is the one call the post shows that takes a `context.Context`. The design ended with two method sets, one with a context and one without. The post does not name `InfoContext` or the other context methods. Canceling the context does not stop the line from being written. A type may define `LogValue` to choose its representation, including logging struct fields as a group or redacting sensitive data. The design history names `LogValuer`. No signature is shown. There is no `Record` type in the post.

The post has no library-author section. The calls it shows are top-level functions on the default logger, and methods on a `Logger` from `slog.Default` or `slog.New`. Putting a logger in a `context.Context` was rejected as an implicit dependency. A library therefore uses the default logger, or accepts a `Logger` the caller built. It does not store one in a context.

The post names logrus, Zap, logr, hclog, and go-kit/log as existing loggers, and says replacing code that already works was not the goal. Handlers for Zap, logr, and hclog were written or in progress so those frontends can share a backend. That history is not a reason to import them.

## Agent Guidance

### Do

- Use `log/slog` in a new Go service. Install `NewJSONHandler` or `NewTextHandler` when the process needs structured lines rather than the default `log` bridge.
- Prefer `LogAttrs` and `Logger.With` on hot paths. Let `Enabled` drop events the handler does not want.
- Pass a `context.Context` only to the logging calls that take one. Do not expect cancellation to suppress the write.
- Let a library call the default logger, or accept a `Logger` the caller built. The post does not show a pointer or a library signature.
- Satisfy `wiki/tier3-working/observability/structured-logging.md` for what a production line contains. Use the JSON handler as the Go mechanism. Do not rename `time` or `msg` from a mapping this post does not provide.
- Keep secrets out of logs. A09 wins. `LogValue` redaction is not a substitute for never logging them.

### Do Not

- Do not invent `Record`, `InfoContext`, `slog.Group`, `Logger.WithGroup`, level numbers for `Debug` or `Error`, or handler-option fields. They are not in this post.
- Do not add zap, logrus, logr, hclog, or go-kit/log because this post, or another guide, names them.
- Do not migrate an existing zap or logrus repository as part of unrelated work.
- Do not store a logger in a `context.Context`. The post removed that design.
- Do not claim the slog blog forbids logging credentials, tokens, or secrets. It does not. A09 does, and this page does not weaken it.
- Do not treat the sample keys `time` and `msg` as a translation of the observability page's `timestamp` and `message`.

## Checklist

- [ ] A new Go service logs with `log/slog`
- [ ] Production structured output uses `NewJSONHandler` or `NewTextHandler`, not only the default `log` bridge
- [ ] A library uses the default logger or a caller-supplied `Logger`, and does not stash one in a context
- [ ] Hot paths use `LogAttrs` or `Logger.With` where allocation matters
- [ ] The line still meets the observability page (level, timestamp, message) without a made-up field mapping
- [ ] Credentials, tokens, and other secrets are absent, per A09
- [ ] No zap or logrus migration is folded into unrelated work

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/owasp/a09-logging-monitoring.md
- wiki/tier3-working/observability/structured-logging.md
- wiki/tier3-working/observability/overview.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier3-working/golang-production/context.md
- wiki/tier3-working/golang/idioms.md
- wiki/tier3-working/checklists/pre-commit.md

## Source

Jonathan Amsterdam, "Structured Logging with slog", The Go Blog, 22 August 2023. https://go.dev/blog/slog. © The Go Authors. BSD-3-Clause. https://go.dev/LICENSE. Package `log/slog`, Go 1.21. Structured summary: `references/golang-production/slog.md`.
