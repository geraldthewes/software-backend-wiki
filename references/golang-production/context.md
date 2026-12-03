# Go Concurrency Patterns: Context

> Captured: 2026-12-03 from https://go.dev/blog/context
> Sameer Ajmani, 29 July 2014. © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/context.md` from this summary.

The captured post does not import `golang.org/x/net/context`. It calls the package `context` and links it to `/pkg/context`. Examples use `context.Context`, `context.Background`, `context.WithCancel`, `context.WithTimeout`, and `context.WithValue`. New code imports the standard library package `context`. The post says its interface description is condensed and that the godoc is authoritative. Do not add methods this text does not show. `WithDeadline` is not among them.

## What a server passes down

Each incoming request runs in its own goroutine and often starts more goroutines for databases and RPC. Those goroutines need request-scoped values (end-user identity, authorization tokens, the request's deadline). When the request is canceled or times out, all of them should exit quickly so the process can reclaim what they hold.

`Context` carries a deadline, a cancellation signal, and request-scoped values across API boundaries. Its methods are safe for simultaneous use by multiple goroutines. One `Context` may be passed to any number of goroutines; canceling it signals all of them.

At Google, the post says, a `Context` is the first parameter of every function on the call path between incoming and outgoing requests, so timeouts, cancellation, and values such as security credentials cross team boundaries. This post does not say whether a function may store a `Context`. The 2021 article is that rule.

## Methods and functions the post shows

| Name | What the post says |
|------|--------------------|
| `Done() <-chan struct{}` | Closed when this `Context` is canceled or times out. Functions running for it should abandon their work and return. Receive-only. |
| `Err() error` | Why it was canceled, after `Done` is closed. |
| `Deadline() (deadline time.Time, ok bool)` | When it will be canceled, if it has a deadline. Callers use it to skip work that cannot finish, or to set I/O timeouts. |
| `Value(key interface{}) interface{}` | The value for `key`, or nil. Stored values must be safe for simultaneous use by multiple goroutines. |
| `Background() Context` | Empty root. Never canceled, no deadline, no values. Used in `main`, `init`, and tests, and as the top-level `Context` for incoming requests. |
| `WithCancel(parent) (ctx, cancel)` | Child whose `Done` closes when the parent's `Done` closes or `cancel` is called. Also used to cancel redundant replica requests. |
| `CancelFunc` | `func()` that cancels a `Context`. |
| `WithTimeout(parent, timeout) (Context, CancelFunc)` | `Done` closes when the parent is done, `cancel` is called, or `timeout` elapses. The deadline is the sooner of `now+timeout` and the parent's deadline, if any. If the timer is still running, `cancel` releases it. Used for a deadline on a backend call. |
| `WithValue(parent, key, val) Context` | Child whose `Value` returns `val` for `key`. |

`Context` has no `Cancel` method, for the same reason `Done` is receive-only: the function that receives the signal is usually not the one that sends it. A sub-operation must not cancel its parent. `WithCancel` cancels a new `Context`, not the parent.

Derived values form a tree. Canceling a `Context` cancels every `Context` derived from it. The `Context` for an incoming request is typically canceled when the handler returns.

## The server in the example

`handleSearch` builds the `Context` from `Background`. If the `timeout` query parameter parses, it uses `WithTimeout`; otherwise `WithCancel`. It defers `cancel`, so the `Context` is canceled when the handler returns.

```go
ctx, cancel = context.WithTimeout(context.Background(), timeout)
defer cancel()
```

The handler reads the query, rejects an empty query, extracts the client IP, attaches it with `userip.NewContext`, and passes that `Context` and the query to `google.Search`.

## Keys

Keys and values are both `interface{}`. Key types must support equality. To avoid collisions, `userip` uses an unexported key type and hides it behind typed functions. The post does not discuss string keys.

```go
type key int

const userIPKey key = 0

func NewContext(ctx context.Context, userIP net.IP) context.Context {
    return context.WithValue(ctx, userIPKey, userIP)
}
```

The zero value is arbitrary. Other keys in the same package would use other integers. `FromContext` type-asserts the result of `Value`; `Value` returns nil when the key is absent, and the assertion then reports false. `FromRequest` reads `req.RemoteAddr`.

## Cancellation inside the outbound call

`Search` takes `ctx` and returns if `ctx.Done` is closed while the request is in flight. `httpDo` copies the request with `req.WithContext(ctx)`, runs `http.DefaultClient.Do` and the response closure in a goroutine, and sends the error on a buffered channel of size 1. On `Done` it still waits for that goroutine, then returns `ctx.Err()`. It does not cancel a parent, and it does not abandon the goroutine.

```go
select {
case <-ctx.Done():
    <-c // wait for f to return
    return ctx.Err()
case err := <-c:
    return err
}
```

The post points at the pipelines article for the `Done` channel idiom.

## Bridges the post mentions

A type may implement `Context` to connect older frameworks to callers that take a `Context`. The post's examples are a Gorilla adapter (`github.com/gorilla/context`) whose `Value` reads that request map, and a Tomb adapter canceled when the parent `Context` is canceled or the `Tomb` is killed (`Kill` closes `Dying`; `Tomb` also waits, like `sync.WaitGroup`). Those are bridges for code that already uses those packages. They are not extra `context` functions.

## Source

Sameer Ajmani, "Go Concurrency Patterns: Context", The Go Blog, 29 July 2014. https://go.dev/blog/context. © The Go Authors. BSD-3-Clause. https://go.dev/LICENSE
