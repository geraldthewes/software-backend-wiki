# Go Fuzzing

> Captured: 2026-12-03 from https://go.dev/doc/security/fuzz/
> Native fuzz tests exist since Go 1.18. OSS-Fuzz supports them.
> © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.
> The linked tutorial at /doc/tutorial/fuzz and the design draft were not fetched.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-testing/fuzzing.md` from this summary.

Fuzzing mutates inputs to find bugs. Go's engine is coverage-guided. It is useful for edge cases people miss and for security bugs.

## Writing

- The test is `FuzzXxx(*testing.F)` in a `_test.go` file, with no result.
- Exactly one call to `(*testing.F).Fuzz`. The target is `func(*testing.T, args...)` and returns nothing.
- Every `f.Add(...)` and every file in `testdata/fuzz/<FuzzName>` has the same types, in the same order, as the target's arguments after `*testing.T`.
- Argument types are only: `string`, `[]byte`, the signed and unsigned integers including `rune` and `byte`, `float32`, `float64`, and `bool`.

Suggestions from the page: the target is fast and deterministic, so new coverage and new failures reproduce. It runs in parallel on many workers, in an unspecified order. State must not survive a call. Behavior must not depend on global state.

## Running

`go test` runs each seed and then stops. `go test -fuzz=FuzzName` fuzzes. The regex must match one fuzz test. By default the other tests in the package run first, so fuzzing does not report a bug an existing test already catches.

Fuzzing runs until it finds a failure or the user stops it, unless `-fuzztime` is set. It can run forever. Coverage instrumentation, which lets the corpus grow, is currently AMD64 and ARM64. The page says "currently"; do not treat that list as permanent without re-reading the doc.

While fuzzing, the log reports elapsed time, executions and executions per second, and "new interesting" inputs. Interesting means the input expanded coverage beyond the corpus. The count grows quickly, then slows, with bursts when a new branch appears.

A failure is a panic, `t.Fail` (including `t.Error` and `t.Fatal`), a non-recoverable error (`os.Exit`, stack overflow), or a target that exceeds the execution timeout. The timeout is 1 second. A slow target, a deadlock, or an infinite loop fails for that reason, which is why the target should be fast.

The engine minimizes the input, then writes it under `testdata/fuzz/<Name>/` and prints a `go test -run=FuzzName/<id>` command. That file is a regression seed on later `go test` runs. Fix the bug, re-run `go test`, and commit the file.

## Flags

Defaults are enough for most runs: `go test -fuzz=FuzzName`.

- `-fuzztime`: stop after a duration or a number of iterations. Default is unlimited.
- `-fuzzminimizetime`: time or iterations per minimization attempt. Default 60 seconds. `0` disables minimization.
- `-parallel`: worker count. Default `$GOMAXPROCS`. `-cpu` has no effect during fuzzing.

Corpus files start with `go test fuzz v1`, then one Go value per line (`[]byte("...")`, `int64(572293)`). Those lines match the target parameters in order. `f.Add` is the easy way to write a seed. Large binaries can be converted with `golang.org/x/tools/cmd/file2fuzz` into `[]byte` corpus files.

## Terms

- Seed corpus: `f.Add` plus `testdata/fuzz/<Name>`. Always run by `go test`.
- Generated corpus: kept by the engine under `$GOCACHE/fuzz`. Used only while fuzzing.
- Failing input: a corpus entry that panics or fails the target.
- Mutator: randomly changes corpus entries before calling the target.

Property-based testing is a different technique. This page does not replace it. A fuzz target may check an invariant, and the engine's goal is to find a crashing or failing input by expanding coverage.
