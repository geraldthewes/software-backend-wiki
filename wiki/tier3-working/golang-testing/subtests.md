# Subtests and Sub-benchmarks (Tier 3)

> **Tier 3** | Source: Marcel van Lohuizen, Go Blog, 2016-10-03 | Authority: working | Derives From: `wiki/tier3-working/golang-testing/testing-package.md`

## Summary

Go 1.7 added `Run` on `testing.T` and `testing.B`. A subtest has its own pass/fail, its own name on the command line, and its own place in the parallelism rules. `Fatal` inside a subtest stops that subtest. The parent and the later cases still run.

The post's range-variable capture predates Go 1.22. Current modules do not need it. The rest of the post still describes the runner.

## Key Concepts

### Names and filters

The full name joins the top-level function and each `Run` argument with slashes. Spaces become underscores. `-run` and `-bench` are slash-separated lists of regular expressions, one element each, and they are unanchored. An empty element matches anything.

A slash inside a name is another separator. `America/New_York` is two elements, so `-run=TestTime/New_York` matches nothing and `-run=Time//New_York` is the awkward form that does. Do not put slashes in names. Do not put prose in names. Duplicate names receive a sequence number.

### Setup

Statements before the first `Run` and after the last `Run` execute when any enclosed subtest is selected, and at most once, including when a subtest skips or fails. For teardown that must run even when the test function returns early, prefer `t.Cleanup`, which the 2016 post does not mention. `t.Cleanup` is on the testing-package page.

### Parallel groups

A test that calls `t.Parallel` waits until its parent function has returned, and it does not run beside a sequential test. `-parallel` caps the number of parallel tests.

A parent does not finish until its subtests finish. Parallel cases started from one sequential parent therefore form a group: they run together, and the next sequential test waits. Cleanup of a resource shared by that group belongs after a `t.Run("group", ...)` that starts the parallel cases, because that `Run` returns only when they finish.

Top-level tests are subtests of a hidden master test. The same rules apply at every depth.

### Benchmarks

`b.Run` makes each row its own benchmark. The outer function runs once and is not timed, so shared setup sits outside the measured region. New benchmarks still prefer `b.Loop` inside the `b.Run` function. The post's `b.N` loop is the pre-`Loop` style.

## Agent Guidance

### Do

- Select one case with `go test -run=TestName/case`.
- Group parallel cases under one parent when they share a fixture and must not overlap other parallel tests.

### Do Not

- Do not call `t.Fatal` in the parent loop and expect later rows to run. Put `t.Fatal` inside `t.Run`.
- Do not encode a slash in a subtest name.
- Do not depend on another subtest having run. `-run` can select one case.

## Checklist

- [ ] Each case is a `t.Run` whose name is a single path element
- [ ] `t.Fatal` sits inside the subtest when only that case should stop
- [ ] Shared teardown uses `t.Cleanup`, or it sits after the `Run` that waits for the group
- [ ] Parallel cases do not depend on sibling order
- [ ] A benchmark row uses `b.Run` and `b.Loop`

## See Also

- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang-testing/table-driven-tests.md
- wiki/tier3-working/golang-testing/testing-package.md
- wiki/tier3-working/golang-testing/google-useful-test-failures.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Marcel van Lohuizen, "Using Subtests and Sub-benchmarks", The Go Blog, 3 October 2016, https://go.dev/blog/subtests. © The Go Authors, BSD-3-Clause. Structured summary in `references/golang-testing/subtests.md`.
