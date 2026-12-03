# Data Race Detector

> Captured: 2026-12-03 from https://go.dev/doc/articles/race_detector
> © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction of the sample programs.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-testing/race-detector.md` from this summary.

A data race is two goroutines accessing the same variable concurrently, at least one access a write. The memory model is https://go.dev/ref/mem/. Races cause crashes and memory corruption. The article's first sample writes two different keys of one map from two goroutines.

Enable the detector with `-race` on `go test`, `go run`, `go build`, and `go install`.

## Report

A report is headed `WARNING: DATA RACE` and includes stacks for the conflicting accesses and stacks for where the goroutines were created.

## GORACE

`GORACE="option1=val1 option2=val2"`.

| Option | Default | Meaning |
|--------|---------|---------|
| `log_path` | `stderr` | Write `log_path.<pid>`. `stdout` and `stderr` are special |
| `exitcode` | `66` | Status when exiting after a race |
| `strip_path_prefix` | empty | Strip this prefix from reported paths |
| `history_size` | `1` | Per-goroutine history is `32K * 2**history_size` elements. Raise it to avoid "failed to restore the stack", at the cost of memory |
| `halt_on_error` | `0` | Exit after the first race when non-zero |
| `atexit_sleep_ms` | `1000` | Milliseconds the main goroutine sleeps before exit |

## Build tag

Building with `-race` defines the `race` build tag. The article excludes tests that are intentionally racy, that time out under the detector, or that are too slow, using the legacy line `// +build !race`. New files use `//go:build !race`. Excluding a test does not fix a race in production code. The article's own comment on the racy example is "The test contains a data race. See issue 123." Prefer fixing the race. Use the tag for a test that cannot run under the detector, and say why.

## What it finds

The detector reports races that happen on the executed path. Incomplete tests miss races. A `-race` binary under a realistic workload finds more.

Typical races the article walks through:

- Loop counter captured by a goroutine. Pass the index as an argument (or use a per-iteration variable).
- `err` assigned with `=` inside a goroutine while the outer function also assigns `err`. Use `:=` so the goroutine has its own variable.
- A global map read and written without a mutex. Concurrent map writes crash. Guard both lookup and update, or use a design that does not share the map.
- A plain `int64` field written from one goroutine and read from another. Use a channel, a mutex, or `sync/atomic` (`StoreInt64` / `LoadInt64` in the article). "Innocent" primitive races still break under reordering and compiler assumptions.
- Unsynchronized send and close on the same channel. The detector cannot invent a happens-before edge. Receive the value, then close.

The article also notes that map reads are safe when no goroutine updates the map. That sentence is in the FAQ, not restated as a detector rule here. The detector page's map example is the unprotected update.

## Requirements and cost

cgo must be enabled. Non-Darwin targets need a C compiler. Supported platforms listed on the page at capture: `linux/amd64`, `linux/ppc64le`, `linux/arm64`, `linux/s390x`, `linux/loong64`, `freebsd/amd64`, `netbsd/amd64`, `darwin/amd64`, `darwin/arm64`, `windows/amd64`.

On Windows, as of Go 1.21, `-race` needs a C compiler with mingw-w64 runtime libraries version 8 or later. Check with `<compiler> --print-file-name libsynchronization.a`. A new compiler prints a path. An old one echoes the argument.

Typical cost: memory about 5–10×, time about 2–20×. The detector allocates an extra 8 bytes per `defer` and `recover`, not freed until the goroutine exits (issue 26813). A long-lived goroutine that keeps deferring and recovering can grow without bound. Those allocations do not appear in `runtime.ReadMemStats` or `runtime/pprof`.
