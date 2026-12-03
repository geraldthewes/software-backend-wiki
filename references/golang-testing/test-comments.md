# Go Wiki — Test Comments

> Captured: 2026-12-03 from https://go.dev/wiki/TestComments
> Go Wiki supplement to Go Code Review Comments. The page asks that changes be discussed before editing.
> © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-testing/test-comments.md` from this summary.

## Assert libraries

Do not use assert libraries. They either stop the test early (`t.Fatalf` or panic) or hide what the test got right. They also invent a sub-language instead of using Go. Print the structure with Go, for example one `t.Errorf` that shows the whole value when several fields are wrong. Tests should be precise about what failed and what succeeded.

`t.Helper` must not be used to build an assert library. A helper that hides the conditions of the failure is the wrong shape.

## Names and messages

- Subtest names passed to `t.Run` must stay readable after the runner replaces spaces with underscores and escapes non-printing characters. Put long inputs in `t.Log` or in the failure message, where they are not escaped.
- Failure messages name the function: `YourFunc(%v) = %v, want %v`, not only `got %v, want %v`.
- Include short inputs in the message. If inputs are large or opaque, name the case and print that name. Do not identify a case by its index in the table.
- Print the actual value before the expected value. State the order in the message, because existing code is inconsistent. For diffs, add a key such as `diff -want +got` when `cmp` is called as `(want, got)`, and print a newline before the diff.

## Comparisons

- Compare a returned struct, array, or map in one shot against a constructed expected value. Do not hand-compare each field. Multiple return values are compared individually; do not wrap them only to compare them.
- If equality is approximate, or a field cannot be compared (an `io.Reader`), adjust `cmp.Diff` or `cmp.Equal` with `cmpopts` (for example `cmpopts.IgnoreInterfaces`). Otherwise compare some other way.
- Compare stable, semantic results. Do not depend on the exact bytes of a package you do not control. `json.Marshal` does not promise a stable encoding and has changed. Unmarshal and compare the value.
- Prefer `github.com/google/go-cmp/cmp` (`cmp.Equal`, `cmp.Diff`). It is maintained by the Go team, is configurable, and is stable across Go versions. It is not in the standard library. Older code may use `reflect.DeepEqual`; prefer `cmp` for new code. `reflect.DeepEqual` follows unexported fields and other implementation details. Protocol buffer messages need `cmp.Comparer(proto.Equal)`.

`==` uses language-defined comparison. Two pointers are equal only when they point at the same variable.

## Keep going

After a mismatch, keep checking so one run prints every failure. Prefer `t.Error` over `t.Fatal` when comparing several properties.

`t.Fatal` is for setup that makes the rest of the test impossible. In a table:

- Without `t.Run`: `t.Error` and `continue` for a row that cannot continue.
- Inside `t.Run`: `t.Fatal` ends that subtest and the loop continues.

## Helpers

A helper does setup or teardown that does not depend on the code under test. If it takes `*testing.T`, it calls `t.Helper` so the failure is reported at the caller.

## Tables versus functions

Use a table when many cases share the same logic: output equals an expected value, or every output satisfies the same invariants. When cases need different logic, use separate test functions. A table full of conditionals is harder to read. If setup is shared but the checks differ, a sequence of subtests in one function can work.

Split success and error cases into two table-driven functions when that keeps each loop free of mixed logic.

## Errors

Do not compare error strings, or use `reflect.DeepEqual` on errors, to decide which kind of error came back. Rewording the message then breaks the test. That is a change detector. It is fine to check that a message from the package under test has a property, such as containing the parameter name.

If the exact error type matters, keep the human text separate from the value callers inspect. `fmt.Errorf` tends to drop that structure. If the API does not distinguish error kinds, `fmt.Errorf` is enough in production and the test only checks non-nil versus nil.
