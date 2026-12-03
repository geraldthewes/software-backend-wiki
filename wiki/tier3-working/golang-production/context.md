# Go Concurrency Patterns: Context (Tier 3)

> **Tier 3** | Source: Sameer Ajmani, "Go Concurrency Patterns: Context", Go Blog, 29 July 2014 | Authority: working

## Summary

A `Context` carries a deadline, a cancellation signal, and request-scoped values across API boundaries to every goroutine working on one request. The server creates it, defers cancellation until the handler returns, and passes the same value down the call path. The captured 2014 post already calls the package `context` and does not import `golang.org/x/net/context`. New code imports the standard library package `context`.

This page is Tier 3. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins if they conflict. The Go rule these posts share with `wiki/tier3-working/golang-production/code-review-comments.md` is that a goroutine needs a way to stop. The 2014 post does not say whether code may store a `Context`. `wiki/tier3-working/golang-production/context-and-structs.md` wins on that question.

## Key Concepts

The post's interface description is condensed. The godoc is authoritative. Methods and functions it actually discusses:

| Name | Role in the post |
|------|------------------|
| `Done` | Receive-only channel, closed on cancel or timeout. The function should abandon its work and return. |
| `Err` | Why the `Context` was canceled, after `Done` is closed. |
| `Deadline` | When it will be canceled, if it has a deadline. Used to skip work or to set an I/O timeout. |
| `Value` | Request-scoped value for a key, or nil. The value must be safe for concurrent use. |
| `Background` | Root. Never canceled, no deadline, no values. For `main`, `init`, tests, and the top-level context of an incoming request. |
| `WithCancel` | Child canceled when the parent is canceled or `cancel` is called. Also used to drop redundant replica calls. |
| `WithTimeout` | Child canceled when the parent is canceled, `cancel` is called, or the timeout elapses. Deadline is the sooner of `now+timeout` and the parent's deadline. `cancel` releases the timer if it is still running. |
| `WithValue` | Child that returns `val` for `key`. |

`WithDeadline` is not in this post. Do not add it from this page.

`Context` has no `Cancel` method. `Done` is receive-only because the function that sees the signal is usually not the one that sends it. A sub-operation must not cancel its parent. `WithCancel` cancels the new child. Derived values form a tree: canceling a parent cancels the children. The methods are safe for simultaneous use. One `Context` may be handed to many goroutines.

The handler in the post builds the tree from `Background`. A parsed `timeout` query uses `WithTimeout`; otherwise `WithCancel`. `defer cancel()` runs when the handler returns. The handler then attaches the client IP and passes `ctx` into `google.Search`.

```go
ctx, cancel = context.WithTimeout(context.Background(), timeout)
defer cancel()
```

Keys are `interface{}` and must support equality. The collision rule in the post is an unexported key type owned by the package, plus typed wrappers (`NewContext`, `FromContext`). The zero constant is arbitrary; further keys in that package use other integers. The post does not discuss string keys.

```go
type key int

const userIPKey key = 0
```

The outbound call stores the `Context` on the HTTP request with `req.WithContext(ctx)` and runs the request in a goroutine. On `Done` it waits for that goroutine, then returns `ctx.Err()`. Waiting is what keeps the extra goroutine bounded. The pipelines post is where the `Done` channel idiom is explained. That post's ad-hoc `done` channel is not what new code should add.

Google's rule in this post: `Context` is the first parameter of every function on the path between an incoming request and an outgoing one, including so that values such as security credentials cross package boundaries. Carrying a credential is not permission to log it.

The post's Gorilla and Tomb types are adapters so older code can implement `Context`. They are not functions of package `context`.

## Agent Guidance

### Do

- Import the standard library package `context`.
- Pass `context.Context` as the first parameter on the path from an incoming request to outgoing calls.
- Derive the request's context with `WithCancel` or `WithTimeout`, and `defer cancel()` so the handler's return cancels the tree and a live timer is released.
- Select on `Done`, then return `Err`. If you started a goroutine for that work, wait for it to finish or make it select on `Done` too.
- Hide a context key behind an unexported type and typed accessors. Store only values that are safe for concurrent use.
- Treat a goroutine started for a request as bounded: it must exit when the request's context is canceled. `wiki/tier3-working/golang-production/code-review-comments.md` requires the same thing.

### Do Not

- Do not import `golang.org/x/net/context`. This post does not.
- Do not add `WithDeadline`, or any other `context` function this post does not show.
- Do not give a child a way to cancel its parent. There is no `Cancel` method on `Context`.
- Do not return on `Done` and leave the goroutine you started blocked on a send or receive.
- Do not store a `Context` in a struct. This post is silent on storage. The 2021 page is the rule, including its one exception.
- Do not log authorization tokens or other credentials that a context is carrying. That prohibition is not this post's; it is `wiki/tier1-sources/owasp/a09-logging-monitoring.md`.

## Checklist

- [ ] The call path takes `context.Context` as its first parameter
- [ ] The handler cancels its context on return, and `WithTimeout`'s `cancel` always runs
- [ ] Child work is derived from the request context, not from a fresh `Background`
- [ ] `Done` is honored, and every goroutine started for the request can exit
- [ ] Keys use an unexported type; stored values are safe for concurrent use
- [ ] No context is stored on a struct unless the 2021 exception applies
- [ ] Package `context` is the standard library, not `golang.org/x/net/context`

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/golang-production/context-and-structs.md
- wiki/tier3-working/golang-production/pipelines.md
- wiki/tier3-working/golang-production/code-review-comments.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier3-working/golang/concurrency.md
- wiki/tier3-working/golang/idioms.md
- wiki/tier3-working/checklists/pre-commit.md

## Source

Sameer Ajmani, "Go Concurrency Patterns: Context", The Go Blog, 29 July 2014. https://go.dev/blog/context. © The Go Authors. BSD-3-Clause. https://go.dev/LICENSE. Structured summary: `references/golang-production/context.md`.
