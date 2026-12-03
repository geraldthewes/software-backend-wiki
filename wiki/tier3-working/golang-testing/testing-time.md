# Testing Time (Tier 3)

> **Tier 3** | Source: Damien Neil, Go Blog, 2025-08-26 | Authority: working | Derives From: SWEBOK KA5, `wiki/tier3-working/golang-testing/synctest.md`

## Summary

A synchronous function returns after its work. An asynchronous function returns and finishes later, or arranges later work, as `context.WithDeadline` does. Waiting on the real clock is either too short, and then flaky on a loaded CI machine, or too long, and then slow. The post's deadline example sleeps until the deadline and then adds 100 milliseconds, and is still both.

This page is why `testing/synctest` exists and how the Go 1.25 bubble behaves. The current function list, including `synctest.Sleep` from Go 1.27, is on the synctest page. The August 2025 post documents `Test` and `Wait` only.

The post uses "test" for arrange, act, and check at any level of the pyramid. That wording does not collapse unit, integration, and system tests. The test-pyramid page still decides the level.

## Key Concepts

### What to try before a bubble

1. Push concurrency up. Prefer a synchronous `Cleanup`, and let the caller write `go cache.Cleanup()`. Some APIs cannot be rewritten this way. `WithDeadline` is one of them.
2. Inject a fake clock and a way to wait until background work is idle. This forces a non-idiomatic time API through every dependency. The author could not instrument the HTTP/2 server this way.
3. Parse `runtime.Stack` to see which goroutines are idle. The format is not stable. A prototype was useful only as evidence that a fake clock plus a wait for quiescence was worth building.

Those two features have to be scoped to one test. There is one fake time, and it only moves forward. The standard `time` package keeps working. The test opts that package into the fake clock for the duration of the bubble, the way the playground does.

### The API the post describes

`synctest.Test` runs the test function in a bubble. Goroutines the function starts are in the bubble. `synctest.Wait` blocks until every other goroutine in the bubble is durably blocked.

The post's deadline test sleeps with `time.Sleep(time.Until(deadline))`, calls `Wait`, and checks `ctx.Err()`. It does not modify `context`. The sleep is fake, so the test is fast.

Go 1.27 adds `synctest.Sleep`, which is `time.Sleep` followed by `Wait`. Use it when the test and the code under test sleep the same duration, because which goroutine runs first would otherwise be unspecified. That function is not in this post.

### Clock rules

Fake time starts at 2000-01-01 00:00:00 UTC. A 25-year sleep does not take 25 years. Time advances only when every goroutine in the bubble is blocked. Computation takes no fake time. A tight loop observes `0s`. `time.Sleep(10 * time.Second)` returns immediately and `time.Since` reports `10s`.

`Wait` is a synchronization point. The race detector knows it. A write in another goroutine, then `Wait`, then a read, is not a race. Sleeping is not synchronization. After `time.Sleep`, a write from another goroutine can still be reported as a race. Call `Wait` before the read.

`Test` waits for every goroutine in the bubble to finish. Time stops when the root goroutine returns. A `time.AfterFunc` scheduled after that moment never runs. A leftover goroutine blocked in `time.Sleep` deadlocks the bubble, and `Test` panics with stacks that mark the durably blocked goroutines.

### Durably blocked

A goroutine is durably blocked when it is blocked and only another goroutine in the same bubble can unblock it.

When every goroutine is durably blocked, `Wait` returns if it was called. Otherwise, if the root is still running, fake time jumps to the next wakeup. Otherwise the bubble is deadlocked and the test fails.

Durable: `time.Sleep`; send, receive, or `select` on a channel created in the same bubble; an empty `select`; `sync.WaitGroup.Wait` when `Add` or `Go` was first called in the bubble; `sync.Cond.Wait`. A channel created outside any bubble is not bubbled, so a process-wide coordination channel still works. Using a bubbled channel from outside panics. `Add` or `Go` on a bubbled `WaitGroup` from another bubble is an error. Waking a bubbled `Cond` waiter from outside is an error.

Not durable: I/O, including a loopback connection, because the data goes through the kernel and the runtime cannot tell "already queued" from "will never arrive"; syscalls, cgo, and other non-Go code; `sync.Mutex` and `sync.RWMutex`. Mutexes were left out because they often guard global state and are performance-sensitive. The fake clock does not advance while a goroutine blocks on one. The post says this has not been a problem in practice. Networked tests use an in-memory fake such as `net.Pipe`.

### History

Go 1.24 shipped an experiment behind `GOEXPERIMENT`. Do not use that API. The 1.25 changes were: `Run(f func())` became `Test(t *testing.T, f func(*testing.T))`, so `t.Cleanup` runs inside the bubble before `Test` returns; time stops when the root goroutine returns, so a `time.Ticker` that never exits no longer pins the clock; channels record which bubble created them; deadlock stacks default to that bubble; timers scheduled for the same instant fire in a random order instead of creation order.

Later work the post names, and does not promise: mutex operations that are durable when the mutex is acquired and released in the same bubble, and standard-library fakes for `net.Listener` and `net.PacketConn`. `net.Pipe` is synchronous. A write blocks until a read, which is not how a real network behaves.

## Agent Guidance

### Do

- Make the function under test synchronous when the API can take the concurrency from the caller.
- On Go 1.25 or newer, put asynchronous time inside `synctest.Test`.
- Call `synctest.Wait` before reading state another goroutine wrote, including after a fake sleep, so `-race` agrees with the bubble.

### Do Not

- Do not `time.Sleep` on the real clock to wait until work has finished.
- Do not parse `runtime.Stack` to decide that a test is idle.
- Do not enable `GOEXPERIMENT=synctest` or call `synctest.Run`.
- Do not dial a real socket, including loopback, inside a bubble.

## Checklist

- [ ] A wait for asynchronous work uses the bubble, or the function under test was made synchronous
- [ ] The module's Go version is 1.25 or newer before `synctest.Test` is called
- [ ] A read of another goroutine's write is preceded by `Wait` when `-race` must accept the order
- [ ] The test does not leave a sleeper running after the root function returns
- [ ] Network stand-ins are in-memory

## See Also

- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang-testing/synctest.md
- wiki/tier3-working/golang-testing/race-detector.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier3-working/golang/concurrency.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Damien Neil, "Testing Time", The Go Blog, 2025-08-26, https://go.dev/blog/testing-time. Describes `testing/synctest` as shipped in Go 1.25. © The Go Authors, BSD-3-Clause. Structured summary in `references/golang-testing/testing-time.md`.
