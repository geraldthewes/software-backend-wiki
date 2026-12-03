# Go Concurrency Patterns: Pipelines and cancellation

> Captured: 2026-12-03 from https://go.dev/blog/pipelines
> Sameer Ajmani, 13 March 2014. © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/pipelines.md` from this summary.

Dated 13 March 2014. The context post is 29 July 2014. The 2021 structs post says `context.Context` entered the standard library in Go 1.7. This article's cancellation tool is an ad-hoc `done` channel, not `context.Context`. It does not mention `context`. New code uses `context.Context` for cancellation rather than a new ad-hoc `done` channel, unless the code is teaching this pattern.

The post's own programs (squaring integers, then an MD5 walk of a directory) are not copied here. The shape and the send/receive rules are.

## Pipeline shape

A pipeline is a series of stages connected by channels. Each stage is a group of goroutines running the same function. In each stage the goroutines:

- receive values from upstream on inbound channels
- do some work, usually producing new values
- send those values downstream on outbound channels

A stage may have any number of inbound and outbound channels, except the first (source, or producer), which has only outbound channels, and the last (sink, or consumer), which has only inbound channels.

The article's guidelines:

- Stages close their outbound channels when all the send operations are done.
- Stages keep receiving from inbound channels until those channels are closed or the senders are unblocked.

Fan-out: multiple functions read the same channel until it is closed, to spread CPU or I/O across workers.

Fan-in: one function reads many inputs until all of them are closed, by copying them onto a single channel that is closed once every input is closed. `merge` starts one goroutine per input and one more goroutine that waits and then closes the outbound channel. That closer must start after `wg.Add`. A send on a closed channel panics, so every send must be finished before `close`.

A known, fixed set of values may be placed in a buffered channel with no extra goroutine. `gen` can allocate `make(chan int, len(nums))`, send each integer, close the channel, and return it. That buffer size is known at creation. A buffer chosen as "enough room for the values the consumer might not read" is not. The article calls a one-element buffer on `merge`, sized to the unread remainder of one example, bad code: one more input, or one fewer receive, blocks a goroutine again.

## The leak

If a downstream stage returns without receiving every value, a goroutine blocked on send never proceeds. The article's example consumes one merged value and returns; one of the output goroutines stays blocked sending the other value.

That is a resource leak. Goroutines use memory and runtime resources. Heap references on their stacks keep data from being collected. Goroutines are not garbage collected. They must exit on their own. The same fact is the code-review comment on goroutine lifetimes: the garbage collector will not end a goroutine blocked on a channel send or receive.

Early return is normal. The receiver may need only a subset, or an earlier stage may have failed. Upstream must stop producing values nobody will take.

## Done-channel discipline

The owner of the pipeline tells every sender to stop. The first attempt sends one `struct{}` per potentially blocked sender on a buffered `done` channel. The receiver has to know that count. The article discards this. The count is unknown and unbounded, and keeping it is error-prone.

Closing `done` is the broadcast. A receive on a closed channel proceeds immediately and yields the zero value. `main` (and, in the file-digest program, `MD5All`) creates the channel and closes it with `defer`, so every return path signals exit:

```go
done := make(chan struct{})
defer close(done)
```

The element type is `struct{}` because the value does not matter. The receive is the signal. Stages take `done <-chan struct{}`. They do not close `done`. The owner does.

A send that can outlive the receiver is a `select`, not a bare send. Taking the `done` branch abandons the send and returns. Do not send the value anyway. Do not send on a closed channel.

```go
select {
case out <- v:
case <-done:
    return
}
```

After `done` is closed, a stage may return without draining its inbound channel. The upstream sender stops too, so it will not block forever on this stage. `defer wg.Done()` so the wait is released on that path as well as on the normal path. A stage that owns its outbound channel closes it on every path, including cancellation (`defer close(out)`), so a downstream `range` ends. Several goroutines sending on one shared channel must not close it. The coordinator `Wait`s, then closes. In the bounded digest example the digesters do not close the results channel; `MD5All` does, after the wait group.

`errc` in the walk is buffered (size 1). The error send needs no `select`. The collector reads that error only after it has finished receiving results. Earlier, the walk may still be blocked sending downstream. An early return still unblocks the walk because `defer close(done)` runs.

Bounded parallelism: one goroutine per file can allocate more memory than the machine has. The bounded program uses a fixed number of digester goroutines (the example uses 20) that read paths and send results. The number is the example's constant, not a quota this summary invents. The rule is to bound the number of goroutines when the input can be large. The walk's send of a path also selects on `done` and returns an error so the walk stops.

## Source

Sameer Ajmani, "Go Concurrency Patterns: Pipelines and cancellation", The Go Blog, 13 March 2014. https://go.dev/blog/pipelines. © The Go Authors. BSD-3-Clause. https://go.dev/LICENSE
