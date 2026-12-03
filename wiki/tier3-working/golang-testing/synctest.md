# testing/synctest (Tier 3)

> **Tier 3** | Source: package `testing/synctest`, docs rendered for go1.27.4 | Authority: working | Derives From: `wiki/tier3-working/golang-testing/testing-time.md`

## Summary

`testing/synctest` runs concurrent code in a bubble so a test can advance a fake clock and wait until the other goroutines are idle. `Test` has been in the standard library since Go 1.25.0. `Sleep` was added in Go 1.27.0. The August 2025 blog is the rationale and stops at `Test` and `Wait`. This page is the API. Where they differ, follow this page.

Each bubble has its own clock, starting at midnight UTC on 2000-01-01. Time advances only when every goroutine in the bubble is durably blocked, and it stops when the bubble's root goroutine returns.

## Key Concepts

### Functions

`Test(t *testing.T, f func(*testing.T))` runs `f` in a new bubble and waits until every goroutine in the bubble has exited. A deadlock fails the test. `Test` must not be called from inside a bubble.

The `*testing.T` passed to `f` has three differences. `Cleanup` functions run inside the bubble, immediately before `Test` returns. `Context` returns a context whose `Done` channel belongs to the bubble. `Run`, `Parallel`, and `Deadline` must not be called.

`Wait()` blocks until every other goroutine in the bubble is durably blocked. Call it from inside a bubble, and not from two goroutines in the same bubble at once.

`Sleep(d)` blocks until the bubble's clock has advanced by `d` and every other goroutine is durably blocked. It is `time.Sleep(d)` followed by `Wait()`. Prefer it when the test sleeps for the same duration as the code under test. The scheduler may run either goroutine first after a plain sleep, and the test wants the system to have settled.

When every goroutine is durably blocked, `Wait` returns if it has been called. Otherwise, if the root has not exited, time jumps to the next instant that unblocks someone. Otherwise `Test` panics. The runtime prints the bubble's stacks and marks durably blocked goroutines.

### Durably blocked

The goroutine is blocked, and only another goroutine in the same bubble can unblock it.

Durable:

- A blocking send or receive on a channel created in the bubble.
- A blocking `select` whose every case uses a channel created in the bubble.
- `sync.Cond.Wait`.
- `sync.WaitGroup.Wait` when `Add` was called in the bubble. The blog also counts a first `Go` call. Follow the blog when the code uses `WaitGroup.Go`.
- `time.Sleep`.

The blog also counts an empty `select` as durable, and a `select` with cases when every operation is durable. The package overview's list is the one above.

Not durable, even while the goroutine is blocked: locking a `Mutex` or `RWMutex`, I/O including a network socket, and system calls.

### Isolation

A channel, `time.Timer`, or `time.Ticker` created in a bubble panics if something outside the bubble uses it.

A `WaitGroup` is tied to a bubble on the first `Add` or `Go`. A later `Add` or `Go` from outside that bubble is fatal. A package-level value (`var wg sync.WaitGroup`) cannot be tied to a bubble, and operations on it may not count as durably blocking. A package-level pointer (`var wg = new(sync.WaitGroup)`) does not have that limitation.

Waking a goroutine that is in `Cond.Wait` inside a bubble, from outside the bubble, is fatal.

`runtime.AddCleanup` and `runtime.SetFinalizer` functions run outside any bubble.

### What the package examples check

`context.AfterFunc`: `Wait` before cancel shows the function has not run. Cancel, `Wait` again, and it has run.

`context.WithTimeout`: sleep to one nanosecond before the deadline and `ctx.Err()` is nil. Sleep the last nanosecond and `ctx.Err()` is `context.DeadlineExceeded`.

An HTTP 100-continue handler is tested with `net.Pipe`, because a loopback dial never lets the bubble go idle. `Wait` sits between "body not sent yet" and "body sent after 100 Continue".

### Package rules

Do not touch goroutines the test did not start. Do not use the network, including loopback. Use a fake. A goroutine blocked on network I/O is not durably blocked, so the bubble never goes idle. Do not talk to external processes. Do not leak background goroutines.

## Agent Guidance

### Do

- Call `synctest.Test` from an ordinary `TestXxx` on Go 1.25 or newer.
- Call `synctest.Sleep` on Go 1.27 or newer when the test and the system under test share a duration.
- Use `net.Pipe` or another in-memory stand-in for a socket.
- Register bubble-sensitive teardown with the inner `t.Cleanup`.

### Do Not

- Do not call `t.Run`, `t.Parallel`, or `t.Deadline` on the `*testing.T` inside the bubble.
- Do not call `synctest.Test` from inside a bubble, or `Wait` from two goroutines at once.
- Do not share a package-level `sync.WaitGroup` value with the bubble.
- Do not use the Go 1.24 `Run` function.

## Checklist

- [ ] The Go version in `go.mod` is at least 1.25, and at least 1.27 if the test calls `Sleep`
- [ ] The body is `synctest.Test`, and it does not call `t.Run` or `t.Parallel`
- [ ] Observations of "not happened yet" and "happened" are separated by `Wait` or `Sleep`
- [ ] Sockets are in-memory fakes
- [ ] The test starts every goroutine it interacts with, and those goroutines exit before `Test` returns

## See Also

- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang-testing/testing-time.md
- wiki/tier3-working/golang-testing/race-detector.md
- wiki/tier3-working/golang-testing/testing-package.md
- wiki/tier3-working/golang/concurrency.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Package `testing/synctest` documentation, https://pkg.go.dev/testing/synctest, rendered for go1.27.4. `Test` added in Go 1.25.0. `Sleep` added in Go 1.27.0. © The Go Authors, BSD-3-Clause. Structured summary in `references/golang-testing/synctest.md`.
