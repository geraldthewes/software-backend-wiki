# testing/synctest

> Captured: 2026-12-03 from https://pkg.go.dev/testing/synctest
> Rendered against go1.27.4. `Test` added in go1.25.0. `Sleep` added in go1.27.0.
> © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction of the three examples.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-testing/synctest.md` from this summary.

The package tests concurrent code by running it in a bubble. Goroutines started in the bubble belong to the bubble. Each bubble has its own fake clock, starting at midnight UTC on 2000-01-01. Time advances only when every goroutine in the bubble is durably blocked. Time stops when the bubble's root goroutine exits.

Guidelines on the package overview:

- Do not interact with goroutines that the test did not start.
- Do not use the network. Use a fake. A goroutine blocked on network I/O is not durably blocked, so the bubble never goes idle. This includes loopback.
- Do not interact with external processes.
- Do not leak goroutines in background tasks.

## API

`Test(t *testing.T, f func(*testing.T))` runs `f` in a new bubble and waits for every goroutine in the bubble to exit. A deadlock fails the test. `Test` must not be called from inside a bubble.

The `*testing.T` passed to `f`:

- `Cleanup` functions run inside the bubble, immediately before `Test` returns.
- `Context` returns a context whose `Done` channel is associated with the bubble.
- `Run`, `Parallel`, and `Deadline` must not be called.

`Wait()` blocks until every other goroutine in the bubble is durably blocked. It must be called from inside a bubble, and not concurrently by two goroutines in the same bubble.

`Sleep(d)` blocks until the bubble's clock has advanced by `d` and every other goroutine is durably blocked. It is `time.Sleep(d)` followed by `Wait()`. Prefer it when the test sleeps for the same duration as the code under test, because which goroutine the scheduler runs first would otherwise be unspecified. The test wants the system to settle after the sleep.

When every goroutine is durably blocked:

- `Wait` returns if it has been called.
- Otherwise, if the root has not exited, time jumps to the next instant that unblocks someone.
- Otherwise `Test` panics. The runtime prints the bubble's stacks and marks durably blocked goroutines.

## Durably blocked

Blocked, and only another goroutine in the same bubble can unblock it.

Durable:

- Blocking send or receive on a channel created in the bubble.
- Blocking `select` whose every case uses a channel created in the bubble.
- `sync.Cond.Wait`.
- `sync.WaitGroup.Wait` when `Add` was called in the bubble.
- `time.Sleep`.

Not durable, even if the goroutine is blocked: locking a `Mutex` or `RWMutex`, I/O including a network socket, system calls.

## Isolation

A channel, `time.Timer`, or `time.Ticker` created in a bubble is tied to it. Using one from outside panics.

A `WaitGroup` is tied to a bubble on the first `Add` or `Go`. Further `Add` or `Go` from outside that bubble is fatal. A `WaitGroup` declared as a package variable (`var wg sync.WaitGroup`) cannot be tied to a bubble, and operations on it may not be durably blocking. A pointer in a package variable (`var wg = new(sync.WaitGroup)`) does not have that limitation.

Waking a goroutine that is in `Cond.Wait` inside a bubble, from outside the bubble, is fatal.

`runtime.AddCleanup` and `runtime.SetFinalizer` functions run outside any bubble.

## Examples the package uses

- `context.AfterFunc`: `Wait` before cancel shows the func has not run; cancel, `Wait`, then it has run.
- `context.WithTimeout`: sleep to one nanosecond before the timeout, `Wait`, `ctx.Err()` is nil; sleep the last nanosecond, `Wait`, `ctx.Err()` is `context.DeadlineExceeded`.
- HTTP 100-continue: `net.Pipe` instead of a loopback dial, because network I/O prevents the bubble from idling. The test checks that the body is not sent before `100 Continue` and is sent after, using `Wait` between those observations.

The blog post is the rationale. This page is the API. Where they differ, follow this page: call `Sleep` when the test must both advance time and settle, and do not call `t.Run`, `t.Parallel`, or `t.Deadline` inside the bubble.
