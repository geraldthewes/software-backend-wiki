# Pipelines and Cancellation (Tier 3)

> **Tier 3** | Source: Sameer Ajmani, "Go Concurrency Patterns: Pipelines and cancellation", Go Blog, 13 March 2014 | Authority: working

## Summary

A pipeline is a chain of stages connected by channels. Each stage receives from inbound channels, does its work, and sends on outbound channels. The article's problem is the goroutine that blocks forever on send after a downstream stage stops reading. Goroutines are not garbage collected. They must exit on their own.

The post is 13 March 2014, before the context article and before `context.Context` was the usual cancellation tool. Its signal is a `done` channel that the owner closes. New code uses `context.Context` for cancellation rather than a new ad-hoc `done` channel, unless the code is teaching this pattern. The send and close rules below are the part that still applies: a send must be abandonable, and the owner of a channel is the one that closes it.

This page is Tier 3. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins if they conflict. Bounded goroutine lifetimes are the construction rule this post and `wiki/tier3-working/golang-production/code-review-comments.md` agree on. The code-review page states that the garbage collector will not end a goroutine blocked on a channel.

## Key Concepts

The first stage is the source (outbound only). The last is the sink (inbound only). Middle stages have both. A stage is one or more goroutines running the same function.

Fan-out: several goroutines read one channel until it is closed. Fan-in: one stage copies many inputs onto one output and closes that output after every input is closed. The closer runs after `wg.Add`. A send on a closed channel panics, so `close` happens only when every send is finished.

The article's two guidelines:

- A stage closes its outbound channels when all of its sends are done.
- A stage keeps receiving until the inbound channels are closed or the senders are unblocked.

If the consumer returns early, a bare `out <- v` in an upstream goroutine blocks for the rest of the process. That goroutine holds memory, and pointers on its stack keep objects alive. A buffer sized to "how many values this example will not read" hides the bug until the counts change. The article calls that bad code. A buffer is appropriate when the count is known at creation, as when the source sends a fixed list into `make(chan int, len(nums))` and closes it with no extra goroutine.

### Who closes `done`, and what a send must not do

The owner creates `done` and closes it with `defer`, so every return path broadcasts. A receive on a closed channel proceeds at once. Closing is the broadcast. Sending one token per blocked sender is the scheme the article rejects, because the receiver must know the count.

```go
done := make(chan struct{})
defer close(done)
```

Stages receive from `done`. They do not close it. The value is irrelevant; the type is `struct{}`.

A send that might outlive the receiver is a `select`. The `done` case returns without sending. Do not follow it with a send. Do not send on a closed channel.

```go
select {
case out <- v:
case <-done:
    return
}
```

On cancellation a stage may leave its inbound channel undrained. Upstream will stop sending too. `defer` the `WaitGroup` done-call so that path still releases the closer. The stage that owns an outbound channel closes it on the cancellation path as well (`defer close(out)`), or the next `range` never ends. Several senders of one channel do not close it. The coordinator waits, then closes. An error channel that must not stick the sender is buffered; the article uses size 1, and the collector reads it only after results can no longer block the producer.

The realistic example walks a directory, digests files, and collects sums. One goroutine per file can allocate more memory than the machine has, so the bounded version uses a fixed number of digesters (20 in the example). That constant is the example's, not a required pool size. The rule is to cap parallelism when the input is unbounded. The programs themselves are not copied here.

New code expresses the same broadcast with `context.Context`: the owner defers `cancel`, and each send selects on `ctx.Done()`. See `wiki/tier3-working/golang-production/context.md`.

## Agent Guidance

### Do

- Give every stage a way to stop when the consumer stops. In new code that signal is `context.Context`, not a fresh `done` channel.
- Close the cancellation signal from the owner, on every return path.
- Put a send that can block in a `select` with the cancellation signal, and return without sending.
- Close an outbound channel only after its sends are finished, from the goroutine that owns that close. Use a `WaitGroup` when many goroutines send.
- Bound the number of goroutines when each input would otherwise start one.
- Make the exit obvious, or document when the goroutine exits, as the code-review comments require.

### Do Not

- Do not copy this article's `done` channel into production code that is not teaching the pattern.
- Do not size a buffer to the number of values you hope the consumer will skip.
- Do not send one cancellation token per sender and hope the count stays right.
- Do not close `done` from a stage, close a shared results channel from each sender, or send on a channel you have closed.
- Do not assume a blocked goroutine will be collected. It will not.
- Do not treat the example's 20 digesters as a default pool size.

## Checklist

- [ ] Each stage receives, works, and sends, and the source and sink ends have only one direction
- [ ] New cancellation uses `context.Context`, unless this pattern is the thing being taught
- [ ] The owner closes or cancels on every return path
- [ ] Sends select on cancellation and do not send after giving up
- [ ] A channel is closed by its owner, and only after the last send
- [ ] Fan-out is bounded when the input size is not
- [ ] No goroutine is left blocked on a send or receive

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/golang-production/context.md
- wiki/tier3-working/golang-production/context-and-structs.md
- wiki/tier3-working/golang-production/code-review-comments.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier3-working/golang/concurrency.md
- wiki/tier3-working/golang/idioms.md
- wiki/tier3-working/checklists/pre-commit.md

## Source

Sameer Ajmani, "Go Concurrency Patterns: Pipelines and cancellation", The Go Blog, 13 March 2014. https://go.dev/blog/pipelines. © The Go Authors. BSD-3-Clause. https://go.dev/LICENSE. Structured summary: `references/golang-production/pipelines.md`.
