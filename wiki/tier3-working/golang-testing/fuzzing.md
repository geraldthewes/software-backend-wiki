# Go Fuzzing (Tier 3)

> **Tier 3** | Source: Go fuzzing documentation, since Go 1.18 | Authority: working | Derives From: SWEBOK KA5, `wiki/tier2-core/testing-strategies/property-based-testing.md`

## Summary

Native fuzzing mutates inputs and keeps the ones that reach new code, looking for panics and failed checks. It has been in `go test` since Go 1.18, and OSS-Fuzz can run the same targets. Use it on parsers, decoders, and other functions where a crash or a broken invariant is the bug and a person will not enumerate the inputs.

A fuzz target complements a property test. It does not replace one. The testing-strategies page and the testing-review checklist still name `rapid` for stated Go properties. A `FuzzXxx` function may check the same kind of invariant. The engine's job is to find a failing input by expanding coverage.

The tutorial at `/doc/tutorial/fuzz` and the design draft were not part of this ingest.

## Key Concepts

### Shape

The function is `FuzzXxx(*testing.F)` in a `_test.go` file and returns nothing. It calls `(*testing.F).Fuzz` exactly once. The target is `func(*testing.T, args...)` and returns nothing.

`f.Add` and every file under `testdata/fuzz/<FuzzName>` use the same types, in the same order, as the arguments after `*testing.T`. Allowed types are `string`, `[]byte`, the signed and unsigned integers including `rune` and `byte`, `float32`, `float64`, and `bool`.

The target is fast and deterministic. Workers run it in parallel, in an unspecified order. State does not survive a call. Behavior does not depend on globals.

### Seeds and generated inputs

`go test` runs each seed and stops. Seeds are `f.Add` plus `testdata/fuzz/<Name>`. The generated corpus lives under `$GOCACHE/fuzz` and is used only while fuzzing.

`go test -fuzz=FuzzName` fuzzes one test. The regex matches exactly one fuzz test. Other tests in the package run first, so fuzzing does not rediscover a bug an existing test already catches. Set `-run` as well when those other tests should be skipped.

Fuzzing continues until it finds a failure or the process is stopped, unless `-fuzztime` is set. The default is unlimited. Do not put an unbounded `-fuzz` in the pull-request suite. Give the job a duration or an iteration count.

Coverage instrumentation that grows the corpus is, at the time of capture, available on AMD64 and ARM64. The document says "currently". Re-read it before treating that list as permanent.

### Failures

A failure is a panic, `t.Fail` (including `t.Error` and `t.Fatal`), a non-recoverable error such as `os.Exit` or a stack overflow, or a target that exceeds the execution timeout. The timeout is one second. A slow target, a deadlock, or an infinite loop fails for that reason.

The engine minimizes the input, writes it under `testdata/fuzz/<Name>/`, and prints `go test -run=FuzzName/<id>`. That file is a regression seed on later `go test` runs. Fix the bug, re-run `go test`, and commit the file.

`t.Skip` inside a fuzz target marks the input invalid. It does not fail the target.

### Flags and corpus files

| Flag | Default | Use |
|------|---------|-----|
| `-fuzztime` | unlimited | Stop after a duration or a number of iterations |
| `-fuzzminimizetime` | 60s | Time or iterations spent minimizing. `0` disables minimization |
| `-parallel` | `$GOMAXPROCS` | Worker count. `-cpu` has no effect during fuzzing |

Corpus files start with `go test fuzz v1`, then one Go value per line. `f.Add` is the ordinary way to write a seed. `golang.org/x/tools/cmd/file2fuzz` converts a binary into a `[]byte` corpus file.

While fuzzing, the log reports elapsed time, executions, and inputs that expanded coverage. The interesting-input count grows quickly, then slows, with bursts when a new branch appears.

## Agent Guidance

### Do

- Seed the obvious cases with `f.Add`, including the empty input.
- Bound every CI fuzz job with `-fuzztime`.
- Commit the minimized file the engine writes after a real failure.
- Keep a `rapid` property when the invariant is the thing under test. Add a fuzz target when coverage-guided mutation is likely to find an input a generator would not.

### Do Not

- Do not fuzz with more than one `f.Fuzz` call.
- Do not keep state on the fuzz target across calls.
- Do not treat fuzzing as a substitute for the test pyramid or for a mutation-score plan.
- Do not leave an unbounded `-fuzz` in the fast suite.

## Checklist

- [ ] The function is `FuzzXxx(*testing.F)` with one `f.Fuzz` target
- [ ] Argument types are on the allowed list, and every seed matches them
- [ ] The target is deterministic and does not touch process-wide state
- [ ] `go test` runs the seeds without `-fuzz`
- [ ] A scheduled fuzz job sets `-fuzztime`
- [ ] A minimized failure under `testdata/fuzz/` is committed with the fix
- [ ] A stated property still has a property test when that is the contract

## See Also

- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang-testing/testing-package.md
- wiki/tier2-core/testing-strategies/property-based-testing.md
- wiki/tier3-working/property-based-testing/libraries.md
- wiki/tier2-core/testing-strategies/mutation-testing.md
- wiki/tier3-working/golang/toolchain.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

The Go Authors, "Go Fuzzing", https://go.dev/doc/security/fuzz/, captured 2026-12-03. Native fuzz tests since Go 1.18. © The Go Authors, BSD-3-Clause. Structured summary in `references/golang-testing/fuzzing.md`.
