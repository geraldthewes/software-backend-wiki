# Contexts and structs

> Captured: 2026-12-03 from https://go.dev/blog/context-and-structs
> Jean Barkhuysen and Matt T. Proud, 24 February 2021. © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/context-and-structs.md` from this summary.

This page wins on "may I store a context?" The 2014 context post does not state the storage rule.

## The rule the article quotes

The `context` documentation, as quoted here:

> Contexts should not be stored inside a struct type, but instead passed to each function that needs it.

The article gives the reasons and one rare exception. The usual place for `context.Context` is the first parameter. It carries deadlines, caller cancellation, and other request-scoped values across API boundaries and between processes. Libraries use it when they talk, directly or through other code, to remote servers such as databases and APIs.

Go 1.7 introduced `context.Context` into the standard library. The post uses the standard library type, not `golang.org/x/net/context`.

## Why a stored context is the wrong default

Preferred shape: the long-lived value holds no `Context`. Each method takes the `Context` for that call. `(*Worker).Fetch` and `(*Worker).Process` each take `ctx context.Context`. The caller can set a deadline, cancellation, and metadata per call. A `Context` passed to one method is not used by the other. The scope is as small as the operation.

Storing `ctx` on `Worker`, set once in `New`, and reading `w.ctx` from both methods:

- The caller cannot put a deadline on `Fetch` alone, or cancel only `Process`.
- The caller's lifetime is mixed with one shared context whose scope is the moment `Worker` was created.
- It is unclear whether `New` itself does cancelable work, and whether the stored context applies to `Fetch`, to `Process`, to both, or to neither. The API then needs documentation, or the user has to read the body, because the signature no longer says it.
- A production server whose requests do not each have a context cannot honor cancellation. Without per-call deadlines the process can backlog and exhaust resources such as memory.

## The rare case, as the article describes it

The exception is preserving backwards compatibility while retrofitting an API that already shipped, not a new API.

When Go 1.7 appeared, existing APIs had to grow context support without breaking callers. `net/http` `Client` methods such as `Get` and `Do` are the case study. Before context, `Do` was:

```go
func (c *Client) Do(req *Request) (*Response, error)
```

Adding `ctx context.Context` as the first parameter would break the Go 1 compatibility promise. That change was not made.

Two compatible approaches:

1. Duplicate the function. The duplicate accepts `context.Context` and has `Context` as its name suffix. The original keeps its signature and calls the duplicate with `context.Background`. The article says to prefer this. It points at "Keeping your modules compatible" for the rest of that discussion. Duplicating can be impractical when the API exposes a large number of functions.
2. Store a `context.Context` in a struct. `net/http` did this only because changing `Do` was incompatible. The context was added to `http.Request`, not to `Client`. `NewRequestWithContext` returns a `Request` for which, in the article's words, "The given ctx is used for the lifetime of the Request." `Do` keeps `Do(req *Request)` and uses the context stored on that request.

How the article says to do the struct case, and how not to:

- Consider the duplicate first. The safe retrofit the article shows for a small API is `Call`, which uses `context.Background` internally, and `CallContext`, which takes the `Context`. The comment on `Call` says to use `CallContext` to specify the context.
- Store a context only when that duplication is impractical, on the value whose lifetime the context covers (the `Request`), set in the constructor, with the lifetime documented. Do not store one context on a long-lived object and share it across every method. That is the `Worker` case the article rejects, not the exception.

```go
func (c *Client) Call() error {
    return c.CallContext(context.Background())
}

func (c *Client) CallContext(ctx context.Context) error {
    // ...
}
```

The conclusion repeats the documentation: pass `context.Context` in as an argument; do not store it in structs. Passed as an argument, the caller can build a tree of cancellation, deadlines, and metadata, and the scope of each value is visible.

## Source

Jean Barkhuysen and Matt T. Proud, "Contexts and structs", The Go Blog, 24 February 2021. https://go.dev/blog/context-and-structs. © The Go Authors. BSD-3-Clause. https://go.dev/LICENSE
