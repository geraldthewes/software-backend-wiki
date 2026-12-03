# testing Package (Tier 3)

> **Tier 3** | Source: package `testing`, docs rendered for go1.27.4 | Authority: working | Derives From: SWEBOK KA5, `wiki/tier3-working/golang-testing/overview.md`

## Summary

Package `testing` is the framework Go ships and the only framework this wiki uses for new tests. `go test` runs `TestXxx`, and with flags it runs benchmarks, examples, and fuzz targets, from files whose names end in `_test.go`. Those files are not part of an ordinary build.

This page is the mechanics. Failure style is on the Test Comments page. Fuzz rules are on the fuzzing page. Bubbles are on the synctest page.

## Key Concepts

### Where the test lives

`package foo` can read unexported names. `package foo_test` must import `foo` and sees only the exported API. The package docs call the second form black-box testing. Use `foo_test` for examples and for tests of the public contract. Use `package foo` when the behavior under test is unexported and exporting it only for the test would warp the API.

### What the runner recognizes

| Function | Runs when |
|----------|-----------|
| `TestXxx(*testing.T)` | `go test`. `Xxx` does not start with a lowercase letter |
| `BenchmarkXxx(*testing.B)` | `-bench` |
| `FuzzXxx(*testing.F)` | Seeds on every `go test`. Generation with `-fuzz` |
| `ExampleXxx()` | Compiled always. Executed when an output comment is present |
| `TestMain(m *testing.M)` | Instead of the default main. Call `m.Run`. Flags are not parsed yet |

`TestMain` is for process-wide setup that ordinary tests cannot express. It is not a place to load a fixture every test happens to share. Google's best-practices page says to call setup from the tests that need it.

### Reporting

`Error` and `Errorf` record a failure and continue. They may be called from other goroutines. `Fatal`, `Fatalf`, `FailNow`, `Skip`, `Skipf`, and `SkipNow` stop the current test function and must run on the goroutine that is running that function. `t.Parallel` does not change that.

`t.Helper` shifts the reported line to the caller. `t.Cleanup` runs registered functions when the test finishes, last registered first. `t.Log` is attached to the failure. Benchmark logs are always printed.

`testing.Short` is `-test.short`. Skip a slow test when it is set. `testing.Verbose` is `-test.v`.

### Isolation helpers

`t.TempDir` returns a directory removed at the end of the test. `t.Setenv` sets a variable and restores the previous value. `t.Chdir` (Go 1.24) changes the working directory and restores it. `t.Context` (Go 1.24) is canceled when the test ends. These change process state. Do not combine `t.Setenv` or `t.Chdir` with other parallel tests that touch the same process state.

`t.ArtifactDir` (Go 1.26) is a directory for files the test writes. It is kept when `-artifacts` is set. `t.Attr` (Go 1.25) emits a key/value pair for CI. The key has no whitespace. The value has no newline.

### Benchmarks

New code uses `for b.Loop()`. Setup before the loop is not timed and is not repeated. The older `for range b.N` style ramps `b.N` and may repeat setup. After expensive setup in that older style, call `b.ResetTimer`. `b.RunParallel` is the parallel measurement, used with `-cpu`. Compare results with `benchstat`.

### Examples and fuzz

Output comments are `Output:` and `Unordered output:`. The comparison ignores leading and trailing space. An example with no comment is compiled and not run. Naming and whole-file examples are on the examples page.

Fuzz seeds live in `f.Add` and in `testdata/fuzz/<Name>`. With `-fuzz` off, those seeds are the whole run. `t.Skip` inside a fuzz target marks an input invalid rather than failing.

### Coverage helpers

`testing.CoverMode` returns `set`, `count`, `atomic`, or empty. `testing.Coverage` returns a fraction in `[0, 1]`. Neither replaces `go test -cover` and `go tool cover`. `testing.Testing` (Go 1.21) reports whether the binary was built by `go test`.

## Agent Guidance

### Do

- Start from `TestXxx(*testing.T)` in `*_test.go`.
- Use `t.Cleanup`, `t.TempDir`, `t.Setenv`, and `t.Context` instead of hand-written restore code.
- Write new benchmarks with `b.Loop`.

### Do Not

- Do not call `t.Fatal` from a worker goroutine.
- Do not put shared slow setup in `TestMain`.
- Do not call the internal `testing.Main` entry point from a test.

## Checklist

- [ ] The test file is `*_test.go` and the function name matches `Test`, `Benchmark`, `Fuzz`, or `Example`
- [ ] Black-box tests and examples use `package foo_test`
- [ ] Fatal and skip calls run on the test goroutine
- [ ] Process-global changes are made through `t.Setenv`, `t.Chdir`, or `t.TempDir`
- [ ] New benchmarks use `b.Loop`
- [ ] `TestMain` parses flags itself if it reads them

## See Also

- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang-testing/add-a-test.md
- wiki/tier3-working/golang-testing/subtests.md
- wiki/tier3-working/golang-testing/testable-examples.md
- wiki/tier3-working/golang-testing/fuzzing.md
- wiki/tier3-working/golang/toolchain.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Package `testing` documentation, https://pkg.go.dev/testing, rendered for go1.27.4. © The Go Authors, BSD-3-Clause. Structured summary in `references/golang-testing/testing-package.md`.
