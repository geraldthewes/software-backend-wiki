# Go Blog — Subtests and Sub-benchmarks

> Captured: 2026-12-03 from https://go.dev/blog/subtests
> Marcel van Lohuizen, 2016-10-03. Introduces `Run` on `testing.T` and `testing.B` in Go 1.7.
> © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-testing/subtests.md` from this summary.

`t.Run` and `b.Run` give finer failure handling, command-line selection, parallelism, and shared setup. The post's pre-subtest table uses `t.Fatalf` on the first bad row, so later rows never run. Inside `t.Run`, `Fatal` skips that subtest only. The parent and the later subtests still run. Messages can be shorter because the subtest name already identifies the case.

## Benchmarks

Before 1.7 a table could not benchmark each row, because a benchmark times the whole function. The workaround was one top-level benchmark per case, calling a shared helper. `b.Run` makes each row its own benchmark. The enclosing function runs once and is not measured. Shared setup stays outside the timed region, so `ResetTimer` is unnecessary for that setup. The post says the result is more code and is easier to maintain.

## Names and -run

The full name is a slash-separated path from the top-level function through each `Run` argument. The runner replaces spaces with underscores and escapes non-printing characters, and it sanitizes the `-run` and `-bench` expressions the same way.

`-run` and `-bench` take a slash-separated list of regular expressions, one per name element. A slash inside a name is also a separator. `-run=TestTime/New_York` matches nothing when the name is `12:31 in America/New_York`, because that name has more elements than the pattern. `-run=Time//New_York` matches: the empty element matches anything. Escape slashes in names (the post suggests backslashes) when that splitting is a problem. Duplicate names get a sequence number. An empty `Run` name is acceptable when the sequence number is enough.

## Setup and teardown

Code before the first `t.Run` and after the last `t.Run` runs when any enclosed subtest runs, and at most once, including when a subtest calls `Skip`, `Fail`, or `Fatal`.

## Parallelism

A test is parallel when its function calls `t.Parallel`. A parallel test does not run beside a sequential test. It waits until the calling function (the parent) has returned. `-parallel` caps how many parallel tests run at once.

A test does not finish until its function returns and its subtests finish. Parallel subtests started by a sequential parent finish before the next sequential test.

Top-level tests are subtests of a hidden master test. The same rules apply at every level.

To run a group in parallel with itself and not with other parallel tests, call `t.Run` plus `t.Parallel` from one parent and do not return until those subtests finish. The 2016 listing captures the range variable (`tc := tc`) before `t.Run`. That capture is required before Go 1.22 and is unnecessary when the module's go version is 1.22 or newer.

Cleanup of a shared resource goes after a `t.Run("group", ...)` whose body starts the parallel subtests. That `Run` returns only when they finish.

The post frames the feature as extending the old one-level hierarchy (package, then tests) so each test can have the same structure, recursively.
