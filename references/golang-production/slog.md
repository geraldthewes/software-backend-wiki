# Structured Logging with slog

> Captured: 2026-12-03 from https://go.dev/blog/slog
> Jonathan Amsterdam, 22 August 2023. © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/slog.md` from this summary.

`log/slog` was added in Go 1.21. The post is the design tour, not a full API list. It says the package documentation is the place to learn the rest. Names below are only names the post uses. It does not mention a `Record` type. It does not name `InfoContext` or any other `*Context` method. It says some log functions take a `context.Context`, that the final design has two sets of methods (one with a context and one without), and the only call it shows taking a context is `slog.LogAttrs`. Canceling that context does not prevent the log entry from being written.

The post does not discuss credentials, tokens, or other secrets. It says a `LogValue` method can redact sensitive data. That is not a statement of the logging prohibition in `wiki/tier1-sources/owasp/a09-logging-monitoring.md`. This summary does not weaken that page.

## Why it is in the standard library

Structured logs are key-value pairs so they can be parsed, filtered, searched, and analyzed. Server logs are large; search and filter have to be cheap. The original `log` package dates from Go 1. Many third-party structured loggers already existed. The post names logrus as an early one, used widely. A program often linked more than one and had to configure each so the output agreed. `log/slog` is a common framework those packages can share. Replacing existing third-party loggers was not a goal. The post says they work, and replacing code that already works is rarely a good use of time. Handlers for other packages were written or in progress, including Zap, logr, and hclog, so those packages can share a backend. It also names go-kit/log and zap's `SugaredLogger` as prior users of alternating keys and values.

New services use `log/slog`. Do not add zap, logrus, logr, hclog, or go-kit/log because this post names them. Do not migrate an existing zap or logrus repository as part of unrelated work.

## Frontend and backend

The API is split into a frontend, `Logger`, and a backend interface, `Handler`. Top-level functions use the default logger. `slog.Info("hello, world")` prints at Info through that default, which initially is the default `log.Logger` (the same logger as `log.Printf`). The sample line is `2023/08/04 16:09:19 INFO hello, world`. Only the level word is new.

Besides `Info`, the post names `Debug`, `Warn`, and `Error`, plus `Log`, which takes the level as an argument. Every top-level function corresponds to a method on `slog.Logger`. `slog.Default()` returns the default logger. `slog.New(handler)` builds a logger with a chosen handler.

Levels are integers, not an enum of four. `Info` is 0 and `Warn` is 4, so a level between them can be 2. The integers for `Debug` and `Error` are not given. `slog.LevelInfo` appears in the `LogAttrs` call.

## Attributes, handlers, groups

Key-value pairs follow the message, alternating key and value:

```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
logger.Info("hello, world", "user", os.Getenv("USER"))
```

Built-in handlers the post names:

- `TextHandler`, constructed with `slog.NewTextHandler(os.Stdout, nil)`. Output is `key=value`, strings quoted when needed. The sample includes `time=... level=INFO msg="hello, world" user=jba`.
- `JSONHandler`, constructed with `slog.NewJSONHandler(os.Stdout, nil)`. One JSON object per call. The sample is `{"time":"...","level":"INFO","msg":"hello, world","user":"jba"}`.

The second argument in both constructor calls is nil. No options type is shown. Anyone can implement `slog.Handler`. A handler may format output or wrap another handler. The post points at a documentation example of a wrapper that changes the minimum level. It does not reproduce that example. `testing/slogtest` verifies handlers. A handler-writing guide is linked, not included here.

For a frequently executed call, the post prefers the `Attr` type and `LogAttrs`, to cut allocations. It says there are functions that build `Attr` values from strings, numbers, and other common types. The calls it actually shows are `slog.String` and, in the design discussion, `slog.Int`.

```go
slog.LogAttrs(context.Background(), slog.LevelInfo, "hello, world",
    slog.String("user", os.Getenv("USER")))
```

`Logger.With` adds attributes that appear on every later record from that logger. Attributes can be combined into groups, to add structure and to separate keys that would otherwise be identical. The post does not show a `Group` constructor or a `Logger.WithGroup` method. It names `WithAttrs` and `WithGroup` as methods on the `Handler`, used so a handler can format attributes from `Logger.With` once instead of on every call. `Enabled` is called at the start of every event so a handler can drop an event quickly. A large attribute such as an `http.Request`, added once with `Logger.With`, is the case where that pre-formatting matters. A study cited in the post found that over 95% of logging calls passed five or fewer attributes, and that a handful of common types accounted for most attribute values. The largest speedups came from fewer allocations.

A type may provide a `LogValue` method to control how it is logged: struct fields as a group, or redaction of sensitive data, among other uses. The design history names the `LogValuer` interface. No method signature is shown.

The JSON sample's keys are `time`, `level`, `msg`, plus the attributes. The language-neutral page `wiki/tier3-working/observability/structured-logging.md` is the requirement for what a production log line must contain. Its names include `timestamp`, `level`, and `message` (and also `service` and `correlation_id`). Those names are not the sample's names. Do not invent a mapping. When both pages apply, the observability page wins on contents. `slog`'s `JSONHandler` is how a Go service meets that.

## Design choices that constrain callers

- Alternating keys and values stayed, despite objections that a missing key or value is an easy mistake. Explicit `Attr` values are also supported. A vet check catches common mistakes in the alternating form. The checker is not given a name in the post.
- Putting a logger in a `context.Context` was proposed and removed. Supporters wanted to plumb a logger through code that did not care about it. The objection that won was that this smuggles an implicit dependency. The post does not show a replacement plumbing API.
- Passing a context into logging methods was resisted because not every call has a context, then accepted as a second set of methods. The post never names that set. `LogAttrs` is the call that takes a context. Cancellation does not suppress the write.

The post has no "library authors" section. The ways it shows to log are the top-level functions on the default logger, and methods on a `Logger` from `slog.Default` or `slog.New`. The agent rule taken from that, not from an extra sentence in the post: a library uses the default logger, or it accepts a `Logger` the caller built. It does not store a logger in a context.

## Source

Jonathan Amsterdam, "Structured Logging with slog", The Go Blog, 22 August 2023. https://go.dev/blog/slog. © The Go Authors. BSD-3-Clause. https://go.dev/LICENSE. Package `log/slog`, Go 1.21.
