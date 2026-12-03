# testing package

> Captured: 2026-12-03 from https://pkg.go.dev/testing
> Documentation rendered for go1.27.4. Method index was not copied line for line.
> © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-testing/testing-package.md` from this summary.

`go test` runs functions of the form `TestXxx(*testing.T)` where `Xxx` does not start with a lowercase letter. Signal failure with `T.Error`, `T.Fail`, or the related methods. Put them in a file ending in `_test.go`. That file is excluded from ordinary builds.

The file may use the same package, and then it may use unexported names, or a package with the `_test` suffix. The `_test` package must import the package under test and can use only exported names. The docs call that black-box testing.

`go help test` and `go help testflag` are the flag references. This summary does not replace them.

## Benchmarks

`BenchmarkXxx(*testing.B)` runs when `-bench` is set. Benchmarks run sequentially.

New benchmarks use `for b.Loop() { ... }`. Only the loop body is timed. Setup before `b.Loop` is not counted and is not repeated the way the old `b.N` ramp does. The reported line is iterations and ns/op.

The older style is `for range b.N` (or `for i := 0; i < b.N`). The function must execute the target `b.N` times and is called repeatedly with `b.N` adjusted. Setup before the loop may run many times; call `b.ResetTimer` after expensive setup. Prefer `b.Loop` for new benchmarks.

`b.RunParallel` plus `go test -cpu` measures parallel work. `benchstat` at `golang.org/x/perf/cmd/benchstat` compares results. The result format is specified at https://go.dev/design/14313-benchmark-format.

`B.FailNow`, `B.Fatal`, `B.Fatalf`, `B.SkipNow`, `B.Skip`, and `B.Skipf` must be called only from the goroutine running the benchmark. `Log` and `Error` variants may be called from several goroutines. Benchmark logs are always printed.

## Examples

See also the 2015 blog summary. The package page adds:

- The output comparison ignores leading and trailing space.
- `Unordered output:` matches lines in any order.
- Names: `Example`, `ExampleF`, `ExampleT`, `ExampleT_M`, plus a suffix that starts with a lowercase letter (`Example_suffix`, `ExampleF_suffix`, `ExampleT_suffix`, `ExampleT_M_suffix`).
- A whole-file example is a test file with one example, at least one other function, type, variable, or constant, and no test or benchmark. The whole file is the example.

## Fuzzing

`FuzzXxx(*testing.F)`. Seed with `F.Add` or files in `testdata/fuzz/<Name>`. Seeds run on ordinary `go test` and also seed generation. One `F.Fuzz` target takes `*testing.T` and then the input parameters. `F.Add` argument types must match those parameters. Failure is `T.Fail` (including `Error` and `Fatal`) or a panic.

`-fuzz` is a regular expression that must match one fuzz test. On supported platforms the test binary is built with coverage instrumentation. The engine caches inputs that add coverage. A failing input is written to `testdata/fuzz/<Name>`, or to the fuzz cache if that directory is not writable. It then acts as a seed.

With fuzzing off, the target runs only the seeds, like a test whose subtests come from `F.Fuzz` instead of `T.Run`.

`t.Skip` inside a fuzz target means the input is invalid, not a failure. The docs show this for `json.Unmarshal` of arbitrary bytes before checking `Marshal`.

Full rules: https://go.dev/doc/fuzz and the fuzzing summary in this directory.

## Skipping

`T.Skip` and `B.Skip`. `testing.Short` reports `-test.short`. Skip slow tests when it is set.

## Subtests

`T.Run` and `B.Run`. The full name is slash-separated. A duplicate gets a trailing sequence number. `-run`, `-bench`, and `-fuzz` are unanchored regular expressions. For a multi-element name the argument is slash-separated and each element is matched in turn. An empty element matches anything.

Examples from the docs: `-run ''` runs all tests; `-run Foo` matches top-level names containing `Foo`; `-run Foo/A=` matches subtests; `-run /A=1` matches that subtest under every top-level test; `-fuzz FuzzFoo` fuzzes that target; `-run=FuzzFoo/<seed>` reruns one seed. `-fuzz` and `-run` together fuzz one target and skip other tests.

A parent finishes only after its subtests finish. `t.Parallel` inside subtests of one parent runs that group together. `Run` does not return until parallel subtests it started have finished, which is how shared cleanup waits.

## TestMain

`func TestMain(m *testing.M)` replaces the default runner. It runs on the main goroutine. Call `m.Run` and pass the code to `os.Exit`, or return and let the wrapper exit with `m.Run`'s code. `flag.Parse` has not run yet inside `TestMain`. Call it if `TestMain` reads flags, including testing flags. By the time a test or benchmark function runs, flags are parsed. `TestMain` is a low-level hook. Ordinary tests do not need it.

`testing.Main` is a leftover internal entry point. Simulators should use `MainStart`. `RegisterCover` is internal and is not covered by the Go 1 compatibility promise.

## Functions an agent actually calls

| Name | Role |
|------|------|
| `testing.Short` | `-test.short` is set |
| `testing.Verbose` | `-test.v` is set. Added in Go 1.1 |
| `testing.Testing` | True in a `go test` binary, false in a `go build` binary. Added in Go 1.21 |
| `testing.Coverage` | Fraction in `[0, 1]`, or 0 if coverage is off. Not a replacement for `go test -cover` |
| `testing.CoverMode` | `"set"`, `"count"`, `"atomic"`, or empty. Added in Go 1.8 |
| `testing.AllocsPerRun` | Average allocation count. Sets `GOMAXPROCS` to 1 for the measurement. Added in Go 1.1 |
| `testing.Init` | Registers testing flags when calling `Benchmark` outside `go test`. Not safe to call concurrently. Added in Go 1.13 |

## T, B, and F methods that change how a test is written

Present on `T` unless noted. `B` and `F` have the same helpers where the index lists them.

| Method | Since | Use |
|--------|-------|-----|
| `Error` / `Errorf` |  | Record a failure and continue. Safe from other goroutines |
| `Fatal` / `Fatalf` / `FailNow` |  | Record a failure and stop this test function. Only from the goroutine running the test, benchmark, or fuzz target |
| `Fail` / `Failed` |  | Mark failure without stopping |
| `Skip` / `Skipf` / `SkipNow` / `Skipped` |  | Skip. `SkipNow` is like `FailNow`: only from the test goroutine |
| `Log` / `Logf` |  | Extra context. Shown on failure, and always for benchmarks |
| `Helper` |  | Attribute the failure to the caller of a setup helper |
| `Cleanup` | Go 1.14 | Register a function to run when the test completes. LIFO |
| `TempDir` |  | A unique directory removed when the test finishes |
| `Setenv` |  | Set an environment variable and restore it afterward. Cannot be used in parallel with other tests that call `Setenv` on the same process; the docs' parallel warning applies |
| `Chdir` | Go 1.24 | `os.Chdir` plus cleanup that restores the previous directory |
| `Context` | Go 1.24 | A context canceled when the test finishes |
| `Parallel` | `T` only | Mark the test parallel |
| `Run` | `T` and `B` | Subtest or sub-benchmark |
| `Deadline` | `T` only | The test deadline, if any. `synctest.Test` forbids calling it |
| `Name` |  | The full slash-separated name |
| `Output` |  | Writer for test output |
| `ArtifactDir` | Go 1.26 | Directory for output files. Unique per test. Kept when `-artifacts` is set; otherwise a temp dir removed after the test |
| `Attr` | Go 1.25 | Emit a key/value attribute for CI. Key has no whitespace. Value has no newlines. Order is not significant |
| `Loop` | `B` | Preferred benchmark loop |
| `RunParallel`, `ResetTimer`, `StartTimer`, `StopTimer`, `ReportAllocs`, `ReportMetric`, `SetBytes`, `Elapsed`, `SetParallelism` | `B` | Benchmark controls |
| `Add`, `Fuzz` | `F` | Seed corpus and fuzz target |

`TB` is the interface `T`, `B`, and `F` share for the common methods.

`Setenv` and `Chdir` affect the process. Do not combine them with `t.Parallel` in a way that races other tests in the same process. The package documents the failure modes on those methods; this summary does not restate every sentence.
