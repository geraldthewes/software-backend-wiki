# Go Wiki — Table-Driven Tests

> Captured: 2026-12-03 from https://go.dev/wiki/TableDrivenTests
> © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-testing/table-driven-tests.md` from this summary.

A table-driven test is a way of writing tests, not a package. Each entry is a case: inputs, expected results, and often a name. The test loops once. When a test is being copied, make it a table or pull the copy into a helper. Because the loop body is shared, spend the effort on its failure messages.

`t.Errorf` is not an assertion. The test continues, so a failure across every input, only odd inputs, or only powers of two is visible in one run.

The page's slice example stores anonymous structs and calls `t.Run(tt.in, ...)`, then compares with `t.Errorf("got %q, want %q", ...)`. The input is the subtest name. The Go Test Comments page wants the function name in the message as well; that page wins when they differ.

## Map of cases

Cases may live in a `map[string]struct{...}`. The map key is the name passed to `t.Run`. Map iteration order is not specified and need not repeat, so a passing test does not depend on order.

The page's map example calls `t.Parallel` inside the subtest and `t.Fatalf` with the function, input, got, and expected. It comments that `test := test` must be uncommented for Go before 1.22 (see the FAQ on closures and goroutines).

## Parallel

Mark the parent with `t.Parallel` so it can run beside other tests, and mark each subtest with `t.Parallel` so cases run beside each other. The same Go < 1.22 capture comment applies. On Go 1.22 and newer the loop variable is already per iteration.

## References named by the page

- https://go.dev/doc/code#Testing
- https://go.dev/doc/faq#assertions
- https://go.dev/doc/faq#testing_framework
- https://pkg.go.dev/testing/
