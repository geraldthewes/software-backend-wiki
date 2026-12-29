# Go Testing Best Practices (Tier 3)

> **Tier 3** | Source: sixteen Go testing documents in `references/golang-testing/` | Authority: working | Derives From: SWEBOK KA5, `wiki/tier2-core/testing-strategies/`

## Summary

This page is the working guide for writing and reviewing Go tests. It reconciles sixteen sources captured on 2026-12-03: the Go wiki, the `testing` and `testing/synctest` package docs as rendered for Go 1.27.4, the Go FAQ, four Go blog posts, the Go fuzzing and race-detector articles, the module tutorial, `github.com/google/go-cmp/cmp` at the v0.7.0 docs, Google's Go style decisions and best practices, and the Uber Go style guide's test-table page.

The sources agree on a small set of habits. A test lives in a `_test.go` file. It is a `TestXxx` function. Cases that share one check belong in a table of subtests. A failure names the function, the input, the value returned, and the value wanted, and then the test keeps going. Equality of a struct, slice, or map uses `cmp`. Concurrency is checked with `go test -race`. Asynchronous time is checked inside `testing/synctest`, not with a real `time.Sleep`.

SWEBOK KA5 and the Tier 2 testing pages win on test levels, coverage targets, properties, and mutation score. Official Go documents and Google's testing decisions win over Uber's `testify` examples. Open a source page only for that document's specific rule. Open `wiki/tier3-working/golang/toolchain.md` for the `go test` flags a CI job already runs.

## Key Concepts

### Source map

| Page | Source | Read it for |
|------|--------|-------------|
| `wiki/tier3-working/golang-testing/test-comments.md` | Go Wiki, Test Comments | Failure messages, `cmp`, keep going, no assert libraries |
| `wiki/tier3-working/golang-testing/table-driven-tests.md` | Go Wiki, TableDrivenTests | Slice and map tables, `t.Parallel`, Go 1.22 loop variables |
| `wiki/tier3-working/golang-testing/subtests.md` | Marcel van Lohuizen, Go Blog, 2016-10-03 | `t.Run` / `b.Run`, `-run` filters, group parallelism |
| `wiki/tier3-working/golang-testing/testing-package.md` | `testing`, go1.27.4 | Signatures, `B.Loop`, examples, `TestMain`, isolation helpers |
| `wiki/tier3-working/golang-testing/faq-assertions.md` | Go FAQ | Why there is no `assert` in the language or in tests |
| `wiki/tier3-working/golang-testing/google-useful-test-failures.md` | Google Go style decisions | The same failure rules, plus package placement and error semantics |
| `wiki/tier3-working/golang-testing/google-style-tests.md` | Google Go style best practices | Helpers versus assertions, real clients, `t.Fatal` and goroutines |
| `wiki/tier3-working/golang-testing/uber-test-tables.md` | Uber Go style, test tables | `give`/`want`, split conditional tables. `testify` is rejected |
| `wiki/tier3-working/golang-testing/fuzzing.md` | Go fuzzing, since Go 1.18 | `FuzzXxx`, seeds, `-fuzztime` |
| `wiki/tier3-working/golang-testing/race-detector.md` | Data race detector | `-race`, report, cost, typical races |
| `wiki/tier3-working/golang-testing/testing-time.md` | Damien Neil, Go Blog, 2025-08-26 | Why real-clock waits are slow or flaky. Go 1.25 bubble |
| `wiki/tier3-working/golang-testing/synctest.md` | `testing/synctest`, go1.27.4 | `Test`, `Wait`, `Sleep`. Current API |
| `wiki/tier3-working/golang-testing/go-cmp.md` | `github.com/google/go-cmp/cmp` | `Equal`, `Diff`, unexported fields, test-only |
| `wiki/tier3-working/golang-testing/add-a-test.md` | Tutorial, Add a test | File name, `Test` signature, `go test -v` |
| `wiki/tier3-working/golang-testing/testable-examples.md` | Andrew Gerrand, Go Blog, 2015-05-07 | `Example` functions and output comments |
| `wiki/tier3-working/golang-testing/cover.md` | Rob Pike, Go Blog, 2013-12-02 | `-cover`, modes, what statement coverage does not measure |

### Authority resolution

| Conflict | Winner | Rule an agent applies |
|----------|--------|------------------------|
| Uber's listings call `assert` and `require` | Go Wiki, Go FAQ, Google decisions | New tests use `testing` and `cmp`. Do not add `testify`, goconvey, or an assert helper |
| Uber still says a parallel subtest must recapture the loop variable. The 2016 subtest post does too | Go Wiki table page, Go 1.22 | On a module whose `go` version is 1.22 or newer, the loop variable is already per iteration. Do not add `tt := tt` |
| Google says package `testing` is the only framework in the Google codebase | This page, for new tests | Same rule here. Do not migrate a repository that already depends on `testify` unless the change asks for that |
| The cover post's example prints 42.9%, and it defines the percentage as a share of statements | KA5 | Unit-level targets stay statement coverage above 90% and branch coverage above 80%. `go test -cover` reports statements. It does not report branches. A high percentage is not a mutation score |
| The testing-strategies pages and the testing-review checklist name `rapid` for Go properties | Both | A property stays a property. Native `FuzzXxx` searches for a failing input by coverage. Use it for parsers, decoders, and other code where a crash or a broken invariant is the bug. Do not delete a `rapid` property because fuzzing exists |
| The August 2025 blog documents `synctest.Test` and `Wait` only | `pkg.go.dev/testing/synctest` for go1.27.4 | Also use `synctest.Sleep` when the test must advance the fake clock and then wait until the bubble is idle. Do not use the Go 1.24 `Run` API or `GOEXPERIMENT=synctest` |
| The race-detector article excludes tests with `// +build !race` | Current build constraints | New files use `//go:build !race`, and only for a test that cannot run under the detector. Say why. Do not hide a production race |
| The Go wiki allows a map of cases so order cannot matter. Google and Uber show a slice | Slice, unless order is the point | A slice fails in a stable order. Use a map only when independence from order is what the test is checking |
| `cmp.Diff` argument order has no Google consensus | Go Wiki legend | Call `cmp.Diff(want, got)` and print `diff (-want +got)` with a newline before the diff |
| `reflect.DeepEqual` and `pretty` appear in older code | Go Wiki and Google decisions | New comparisons use `cmp`. Do not introduce `reflect.DeepEqual` or `godebug/pretty` |
| The tutorial tests from inside `package greetings`. Examples in the blog use `package reverse_test` | `testing` package docs | Use the same package when the test needs unexported names. Use `package foo_test` for a public-API test and for examples, so the example shows the import a caller writes |

### What one test contains

Arrange the inputs in the test or in one table row. Act on one behavior. Assert the outcome with `t.Errorf` in the form `Name(input) = %v, want %v`. Compare a composite value with `cmp.Diff(want, got)` and stop printing both sides in full when the diff is the clearer message.

`t.Fatal` is for setup that makes the rest of the test meaningless, and for a single subtest that cannot continue. `t.Fatal` runs on the test goroutine only. A goroutine the test starts uses `t.Error` and returns.

Name the file `foo_test.go`. Name the function `Test` plus the behavior and the condition, for example `TestWithdrawInsufficientFunds`. A table slice is `tests`. The row is `tt`. Inputs use a `give` prefix and outputs a `want` prefix when a row has several of each. The subtest name is a short identifier with no spaces and no slashes.

### Layout

```text
foo.go
foo_test.go          # package foo, or package foo_test
testdata/            # inputs, golden files
testdata/fuzz/FuzzXxx/   # seed corpus, including minimized failures
```

Integration tests that talk to a real engine are marked or live where the fast `go test` run can skip them. `testing.Short` skips the slow ones under `-short`. The unit tier does no network and no real clock. A repository test against a real database is an integration test, as `test-pyramid.md` already says.

## Agent Guidance

### Do

- Write the failing test that pins a bug before changing production code, when the bug can be reproduced in process.
- Put rows that share one relationship in a table of `t.Run` subtests. Include the empty input, the boundaries, and the error case. Give the error case its own table when the success check would otherwise branch.
- Check errors with `errors.Is`, `errors.As`, or a nil check. Check that a message contains a parameter name only when that property is the contract.
- Call `t.Helper` from a setup helper. Register teardown with `t.Cleanup`. Isolate files with `t.TempDir`, the process environment with `t.Setenv`, and the working directory with `t.Chdir`. Cancel work with `t.Context`.
- Run `go test -race -cover ./...` in CI. Fuzz parsers and decoders with a bounded `-fuzztime` outside the fast suite, and commit the failing seed the engine writes.
- Test time and other asynchronous waits with `synctest.Test` on Go 1.25 or newer. Prefer `synctest.Sleep` on Go 1.27 or newer when both the clock and quiescence matter.
- New benchmarks use `for b.Loop()`.
- Add an `Example` with an `Output:` comment for exported behavior a caller needs to see.

### Do Not

- Do not add an assertion library. Do not hide a check behind a helper that calls `t.Fatal`.
- Do not identify a failing row by its index.
- Do not compare `json.Marshal` bytes, or any other unstable encoding, to a golden string. Unmarshal and compare the value.
- Do not compare error strings to classify an error.
- Do not call `t.Fatal`, `t.FailNow`, or `t.SkipNow` from a goroutine other than the one running the test.
- Do not use `time.Sleep` on the real clock to wait until a goroutine has finished.
- Do not call `t.Run`, `t.Parallel`, or `t.Deadline` inside `synctest.Test`. Do not dial a real network inside a bubble.
- Do not put `cmp` in production code. It panics on a bad comparison.
- Do not lower KA5's unit-level coverage targets because `go test -cover` prints one statement percentage.
- Do not start a fuzz job with an unbounded `-fuzz` in the pull-request suite.
- Do not copy the pre-1.22 loop capture, the Go 1.24 `synctest.Run`, or Uber's `testify` calls into new tests.

## Checklist

- [ ] The file ends in `_test.go`. The function is `Test` plus the behavior and the condition
- [ ] Shared cases are a table of subtests. The name is a short identifier. The failure prints the function, the input, got, and want
- [ ] `t.Error` is used for a mismatch. `t.Fatal` is used for setup or for a subtest that cannot continue
- [ ] Structs, slices, and maps are compared with `cmp.Diff(want, got)` and the legend `(-want +got)`
- [ ] Errors are checked with `errors.Is`, `errors.As`, or a nil check
- [ ] The test passes alone. It does not depend on another test's state, on a real clock, or on the network
- [ ] Helpers call `t.Helper`. Teardown uses `t.Cleanup`. Process changes use `t.Setenv`, `t.Chdir`, or `t.TempDir`
- [ ] Concurrent code is run with `-race` in CI
- [ ] Asynchronous time uses `testing/synctest` when the module is on Go 1.25 or newer
- [ ] Examples that document exported API use `package foo_test` and an output comment
- [ ] Unit-level statement and branch coverage meet KA5. Critical logic has a mutation-score plan from the Tier 2 page. Fuzz seeds for parsers are committed

## See Also

- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier2-core/testing-strategies/overview.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier2-core/testing-strategies/property-based-testing.md
- wiki/tier3-working/property-based-testing/overview.md
- wiki/tier2-core/testing-strategies/mutation-testing.md
- wiki/tier3-working/golang/toolchain.md
- wiki/tier3-working/golang/concurrency.md
- wiki/tier3-working/golang-testing/test-comments.md
- wiki/tier3-working/golang-testing/synctest.md
- wiki/tier3-working/checklists/testing-review.md

## Source

Structured summaries in `references/golang-testing/` of the sixteen documents listed in `references/golang-testing/SOURCE.txt`, captured 2026-12-03. Go documents © The Go Authors, BSD-3-Clause. Google Go style © Google, CC BY 3.0. Uber test tables © Uber Technologies, Inc., Apache-2.0. `go-cmp` module docs as published at pkg.go.dev.
