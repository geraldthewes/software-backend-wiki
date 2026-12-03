# Go Blog — Testing Time

> Captured: 2026-12-03 from https://go.dev/blog/testing-time
> Damien Neil, 2025-08-26. Blog version of a GopherCon Europe 2025 talk.
> Describes `testing/synctest` as shipped in Go 1.25. Go 1.24 was the experiment.
> © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.
> `synctest.Sleep` was added in Go 1.27 and is not in this post. Use the package summary for the current API.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-testing/testing-time.md` from this summary.

A synchronous function returns after its work. An asynchronous function returns and does the work later, or arranges for later work (`context.WithDeadline`). The post uses "test" for arrange, act, and check, at any pyramid level.

The hard cases are waiting until the async work has finished, and asserting that something has not happened. Waiting on the real clock is either too short (flaky, especially on a loaded CI machine) or too long (slow). The post's `WithDeadline` example sleeps until the deadline, then adds 100ms, and is still both slow and flaky. `net/http` had many tests of that shape.

## Three older approaches

1. Push concurrency up. Prefer `Cleanup` over `CleanupInBackground`, and let the caller write `go cache.Cleanup()`. Not every API can be rewritten this way. `WithDeadline` is inherently asynchronous.
2. Inject a fake clock and a way to wait until background work is idle. This is hard, forces non-idiomatic time APIs through every dependency, and is painful to retrofit. The author could not instrument the HTTP/2 server this way.
3. Parse `runtime.Stack` to see when goroutines are idle. The post says this is a bad idea because the format is not stable, and that a prototype of it worked well enough to show the idea was useful.

The two features required are a fake clock and a wait for quiescence, scoped to one test so other tests do not interfere. There is only one fake time: it moves forward. Unlike a fake network, tests do not need a second implementation with latency and errors. The standard `time` package should keep working, with the test opting that package into a fake clock the way the playground does, limited to one test.

## The 1.25 API in the post

```text
func Test(t *testing.T, f func(*testing.T))
func Wait()
```

`Test` runs `f` in a bubble. Goroutines started in the bubble are in the bubble. The time package uses a fake clock. `Wait` blocks until every other goroutine in the bubble is durably blocked.

The post's `WithDeadline` test wraps the body in `synctest.Test`, sleeps with `time.Sleep(time.Until(deadline))`, calls `synctest.Wait`, and checks `ctx.Err()`. It does not modify `context`. It is fast because the sleep is fake.

## Time rules from the post

- Fake time starts at 2000-01-01 00:00:00 UTC. Sleep to reach another instant. A 25-year sleep does not take 25 years.
- Time advances only when every goroutine in the bubble is blocked. Computation takes no fake time. A tight loop logs `0s`. `time.Sleep(10 * time.Second)` returns immediately and `time.Since` is `10s`.
- `Wait` is a synchronization point. The race detector knows it. A write in another goroutine followed by `Wait` and then a read is not a race. Sleeping is not synchronization: after `time.Sleep`, a write from another goroutine can still be reported as a race even though the fake clock ordered the wakeups. Add `Wait` before the read.
- `Test` waits for every goroutine in the bubble to exit. Time stops advancing when the root goroutine returns. A `time.AfterFunc` scheduled after that moment never runs. A leftover goroutine blocked in `time.Sleep` deadlocks the bubble, and `Test` panics. The panic prints stacks and marks durably blocked goroutines.

## What is durably blocked

A goroutine is durably blocked when it is blocked and only another goroutine in the same bubble can unblock it.

When all goroutines are durably blocked: `Wait` returns if it was called; otherwise fake time jumps to the next wakeup, if the root is still running and such a time exists; otherwise the bubble is deadlocked and the test fails.

Not durable:

- I/O, including a loopback connection. Data goes through the kernel, so the runtime cannot tell "already queued" from "will never arrive". Networked tests use an in-memory fake. The package docs include an HTTP 100-continue example with `net.Pipe`.
- Syscalls, cgo, and non-Go code.
- `sync.Mutex` and `sync.RWMutex`. Chosen because mutexes often guard global state and are performance-sensitive. The fake clock does not advance while a goroutine blocks on a mutex. The post says this has not been a problem in practice.

Durable:

- `time.Sleep`.
- Send, receive, or `select` on channels created in the same bubble. A channel created outside any bubble is not bubbled, so a global coordination channel still works. Operating on a bubbled channel from outside panics.
- `sync.WaitGroup.Wait` when `Add` or `Go` was first called in the bubble. `Add` or `Go` from another bubble is an error.
- `sync.Cond.Wait`. Waking a bubbled waiter from outside is an error.
- An empty `select`. A `select` with cases is durable when every operation is.

## Changes from the Go 1.24 experiment

The experiment required `GOEXPERIMENT`. Do not use that API.

- `Run(f func())` became `Test(t *testing.T, f func(*testing.T))` so the `*testing.T` is scoped to the bubble. `t.Cleanup` then runs inside the bubble, before `Test` returns.
- Time no longer keeps advancing after the root goroutine returns. A `time.Ticker` that never exits used to pin the clock. A bubble that still needs time to advance now deadlocks and panics, which can be read.
- Durable blocking was tightened so one bubble cannot unblock another. Channels record which bubble created them.
- Deadlock stacks default to the goroutines in that bubble and mark which are durably blocked.
- Timers scheduled for the same instant used to fire in creation order. That order is now randomized.

## Future work named in the post

The author did not expect major API changes aside from bug fixes. Possible later work: make mutex operations durable when the mutex is acquired and released in the same bubble, and add standard-library fakes for `net.Listener` and `net.PacketConn`. `net.Pipe` is synchronous (a write blocks until a read), which is not how a real network behaves. `synctest.Sleep` in Go 1.27 is a later addition; it is not promised by this post.
