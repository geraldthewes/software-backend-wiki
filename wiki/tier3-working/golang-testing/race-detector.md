# Data Race Detector (Tier 3)

> **Tier 3** | Source: Go data race detector article | Authority: working | Derives From: SWEBOK KA5, `wiki/tier3-working/golang/concurrency.md`

## Summary

A data race is two goroutines accessing the same variable at the same time, with at least one access a write. Races crash programs and corrupt memory. The detector reports races that happen on the path that actually ran. `go test -race` is part of the minimum CI command already recorded on the toolchain page.

The detector does not prove the absence of races. A test that never schedules the conflicting accesses stays green. A `-race` binary under a realistic workload finds more.

## Key Concepts

### Enabling it

Pass `-race` to `go test`, `go run`, `go build`, or `go install`. cgo must be enabled. Targets other than Darwin need a C compiler.

Platforms listed at capture: `linux/amd64`, `linux/ppc64le`, `linux/arm64`, `linux/s390x`, `linux/loong64`, `freebsd/amd64`, `netbsd/amd64`, `darwin/amd64`, `darwin/arm64`, `windows/amd64`.

On Windows, as of Go 1.21, the C compiler needs mingw-w64 runtime libraries version 8 or later. `<compiler> --print-file-name libsynchronization.a` prints a path for a new enough compiler and echoes the argument for an old one.

A report is headed `WARNING: DATA RACE`. It includes stacks for the two accesses and stacks for where the goroutines were created. Read the stacks in the report you have.

### Cost

Memory is typically about 5–10× and time about 2–20×. The detector allocates an extra 8 bytes for each `defer` and `recover`, freed when the goroutine exits (issue 26813). A long-lived goroutine that keeps deferring and recovering can grow without bound. Those allocations do not appear in `runtime.ReadMemStats` or `runtime/pprof`.

### `GORACE`

Set `GORACE="option1=val1 option2=val2"`.

| Option | Default | Meaning |
|--------|---------|---------|
| `log_path` | `stderr` | Write `log_path.<pid>`. `stdout` and `stderr` are special |
| `exitcode` | `66` | Status when exiting after a race |
| `strip_path_prefix` | empty | Strip this prefix from reported paths |
| `history_size` | `1` | Per-goroutine history is `32K * 2**history_size` elements. Raise it when the report says the stack could not be restored |
| `halt_on_error` | `0` | Exit after the first race when non-zero |
| `atexit_sleep_ms` | `1000` | Milliseconds the main goroutine sleeps before exit |

### Build tag

Building with `-race` defines the `race` tag. The article excludes a test with the legacy line `// +build !race`. New files use `//go:build !race`.

The tag is for a test that is intentionally racy and tracked, that times out under the detector, or that is too slow to run there. The comment says why. Excluding a test does not fix a race in production code.

### Patterns the article walks through

- A goroutine closes over the loop index. Pass the index as an argument, or give the iteration its own variable.
- A goroutine assigns the outer function's `err` with `=`. Use `:=` so the goroutine has its own variable.
- A map is read and written with no mutex. Guard both the lookup and the update, or stop sharing the map. Concurrent map writes crash. The article's FAQ notes that map reads are safe when no goroutine updates the map. The rule on this page is the unprotected update.
- A plain `int64` field is written in one goroutine and read in another. Use a channel, a mutex, or `sync/atomic`. A race on a primitive still breaks under reordering.
- One goroutine sends on a channel and another closes it with no happens-before edge. Receive the value, then close.

`synctest.Wait` is a synchronization point the race detector understands. `time.Sleep` is not. That rule is on the testing-time page.

## Agent Guidance

### Do

- Run `go test -race -cover ./...` in CI, as the toolchain page already specifies.
- Fix the race the report names. Pass loop values into the goroutine. Give each goroutine its own `err`.
- Add a comment that names the issue when a test must be excluded with `//go:build !race`.

### Do Not

- Do not treat a green `-race` run of a narrow unit test as proof the package is race-free.
- Do not hide a production race behind a build tag.
- Do not copy the article's `// +build !race` line into a new file.

## Checklist

- [ ] CI runs `go test -race`
- [ ] A new exclusion uses `//go:build !race` and says why
- [ ] Loop indexes and `err` values are not shared with a goroutine by accident
- [ ] Shared maps and primitive fields are guarded, channeled, or atomic
- [ ] A channel is closed only after the send that must precede the close has happened

## See Also

- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang-testing/testing-time.md
- wiki/tier3-working/golang-testing/synctest.md
- wiki/tier3-working/golang/concurrency.md
- wiki/tier3-working/golang/toolchain.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

The Go Authors, "Data Race Detector", https://go.dev/doc/articles/race_detector, captured 2026-12-03. © The Go Authors, BSD-3-Clause. Structured summary in `references/golang-testing/race-detector.md`. Memory model: https://go.dev/ref/mem/.
