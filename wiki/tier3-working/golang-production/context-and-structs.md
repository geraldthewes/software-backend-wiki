# Contexts and Structs (Tier 3)

> **Tier 3** | Source: Jean Barkhuysen and Matt T. Proud, "Contexts and structs", Go Blog, 24 February 2021 | Authority: working

## Summary

The `context` docs say not to store a `Context` inside a struct. Pass it to each function that needs it. This article is why, and it is the only place in these notes that describes a rare exception. It wins on "may I store a context?" The 2014 context post does not decide that question.

This page is Tier 3. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction if they conflict. A stored context that callers cannot cancel is how a server fails to bound in-flight work. Goroutine lifetimes stay bounded, as `wiki/tier3-working/golang-production/code-review-comments.md` requires.

## Key Concepts

`context.Context` is usually the first argument. It carries deadlines, caller cancellation, and other request-scoped values across APIs and processes. Go 1.7 introduced it in the standard library. This post uses that type.

Pass the context into each method. `Fetch` and `Process` each take their own `ctx`. The caller sets a deadline, cancellation, and metadata for that call only. Nothing in the signature suggests that the context passed to one method is reused by the other.

Storing one `ctx` on a long-lived `Worker` and reading it from every method removes that. The caller cannot deadline `Fetch` alone or cancel only `Process`. The context's scope becomes "when `New` ran," mixed with later callers. Readers cannot tell whether `New` does cancelable work, or which methods use the stored value, without docs or the function body. A server whose requests have no per-call context cannot honor cancellation. The process can backlog and exhaust memory.

### The rare case

The exception is a backwards-compatible retrofit of an API that already shipped. It is not a design for new code.

Two compatible options, in the order the article wants:

1. Prefer a duplicate. The new function accepts `context.Context` and ends in `Context`. The old function keeps its signature and calls the new one with `context.Background`. The article points at "Keeping your modules compatible" for the broader compatibility rules. Duplicating every function can be impractical when there are a great many of them.
2. Only then, store a `context.Context` on a struct, the way `net/http` did. `Client.Do` stayed `Do(req *Request)` because a new first parameter would break the Go 1 compatibility promise. The context was added to `Request`, not to `Client`. `NewRequestWithContext` sets it. The article says the given `ctx` is used for the lifetime of the `Request`.

```go
func (c *Client) Call() error {
    return c.CallContext(context.Background())
}

func (c *Client) CallContext(ctx context.Context) error {
    // ...
}
```

Doing it safely, as the article describes it: try the duplicate first. If you must store a context, put it on the value whose lifetime it covers, set it in the constructor, and document that lifetime. Do not put it on the long-lived object and share it across unrelated methods. That is the `Worker` the article rejects.

The conclusion still says: pass `context.Context` as an argument; do not store it in structs.

## Agent Guidance

### Do

- Take `context.Context` as an argument on each operation. Keep one call's deadline and cancellation off the other calls.
- For a new API, stop there. Do not add a context field.
- When retrofitting an exported API, add `NameContext` and keep `Name` as a wrapper around `context.Background`, unless duplicating the whole surface is impractical.
- If the struct exception applies, store the context on the operation value (the request), set it only in the constructor, and document that it lasts for that value's lifetime. Leave the old method signature in place.
- Give every request a context so cancellation and deadlines can run. Pair that with a goroutine that can actually exit.

### Do Not

- Do not store a `Context` on a service, client, or worker and reuse it for every method.
- Do not treat `http.Request`'s field as a pattern for new types. It is the compatibility exception.
- Do not break an existing exported signature to add a context parameter. Duplicate, or use the `Request` approach if duplication is impractical.
- Do not let this page override the 2014 post's rule that a child must not cancel its parent, or KA4 when they conflict.
- Do not invent a storage helper this article does not show.

## Checklist

- [ ] New APIs take `context.Context` as an argument and do not store it
- [ ] A stored context is only a compatibility retrofit, after duplication was considered
- [ ] The field sits on the operation value, is set by a constructor, and its lifetime is documented
- [ ] Callers can still set a deadline and cancel a single call
- [ ] A long-lived type does not share one context across unrelated methods
- [ ] In-flight work can exit when the context is canceled

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/golang-production/context.md
- wiki/tier3-working/golang-production/pipelines.md
- wiki/tier3-working/golang-production/code-review-comments.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier3-working/golang/concurrency.md
- wiki/tier3-working/golang/idioms.md
- wiki/tier3-working/checklists/pre-commit.md

## Source

Jean Barkhuysen and Matt T. Proud, "Contexts and structs", The Go Blog, 24 February 2021. https://go.dev/blog/context-and-structs. © The Go Authors. BSD-3-Clause. https://go.dev/LICENSE. Structured summary: `references/golang-production/context-and-structs.md`.
