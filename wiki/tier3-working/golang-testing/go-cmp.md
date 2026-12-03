# go-cmp (Tier 3)

> **Tier 3** | Source: `github.com/google/go-cmp/cmp`, docs at v0.7.0 option links | Authority: working | Derives From: `wiki/tier3-working/golang-testing/test-comments.md`

## Summary

`cmp` reports whether two values are semantically equal. It is the comparison this wiki uses in new tests for structs, slices, and maps. It is safer than `reflect.DeepEqual` for that job, and it is not a production dependency. It may panic when it cannot compare a value. A panic in production can take down the process. Performance is not a goal of the package.

Call `cmp.Diff(want, got)` so the diff legend `(-want +got)` matches the arguments. An empty diff means the values are equal. `cmp.Equal` is the boolean form. Protobuf messages use `protocmp.Transform()`, which the Google decisions page records. That option is not part of the `cmp` overview this page summarizes.

## Key Concepts

### What is equal

A type with an `Equal` method, such as `time.Time.Equal`, may use that method. A nil receiver is still considered: `x.Equal(y)` can run when `x` or `y` is nil, when such a method exists. Otherwise equality walks the primitive kinds, as `reflect.DeepEqual` does.

Bools, integers, floats, complex numbers, strings, and channels use `==`. Functions are equal only when both are nil. Structs are equal when every field is equal, subject to the unexported-field rule. Map keys use `==`.

Slices are equal when both are nil, or both are non-nil and every non-ignored element is equal. A nil slice and an empty non-nil slice are not equal. The same rule applies to maps. `cmpopts.EquateEmpty` equates the nil and empty forms when that is the intended contract.

Unexported fields are not compared. Comparing a struct that has them panics unless `cmpopts.IgnoreUnexported` skips them or an `Exporter` permits them. Do not compare unexported fields of a dependency. That locks the test to an implementation that can change.

### Options

| Option | Role |
|--------|------|
| `cmp.Equal` / `cmp.Diff` | Compare, with optional `Option` values. `Diff` returns `""` when equal |
| `Comparer(f)` | Equality function. Symmetric, deterministic, and pure. Applied to types assignable to `f`'s argument type |
| `Transformer(name, f)` | Convert values before comparing. The name is part of the option |
| `Ignore` | Skip the current node. Usually wrapped in `FilterPath` or `FilterValues` |
| `FilterPath` / `FilterValues` | Apply another option only on a path or on a pair of values |
| `Exporter` | Allow unexported fields of selected types. Added in v0.4.0. Unsafe for types from another module, because their internals can change and flip the result. Reasonable for a type the test's module owns. A `Comparer` is often better, for example comparing `*regexp.Regexp` by `String` |
| `AllowUnexported` | Force unexported fields of the named struct types. The docs point at `Exporter` for the proper use of this option |
| `Reporter` | Observe the comparison |
| `cmpopts.IgnoreUnexported` | Skip unexported fields of the named types |
| `cmpopts.EquateEmpty` | Treat nil and empty slices and maps as equal |
| `cmpopts.EquateApprox` | Compare floats approximately |
| `cmpopts.EquateErrors` | Compare errors by semantic equality |

`cmpopts` links on the captured page point at v0.7.0. The Google decisions page also names `cmpopts.AnyError` and `cmpopts.IgnoreInterfaces`, and it says to use a `bool` when every expected error is only nil or not. Error policy for this wiki is `errors.Is`, `errors.As`, or a nil check. Reach for `EquateErrors` when a table compares error values as data.

`==` remains the comparison for language-comparable scalars. Do not import `cmp` to compare two integers.

## Agent Guidance

### Do

- Compare a composite with `cmp.Diff(want, got)` and print the legend `(-want +got)` on its own line before the diff.
- Use `cmpopts.EquateEmpty` when nil and empty are the same outcome.
- Use `cmpopts.IgnoreUnexported` for fields that are not part of the result.
- Compare `time.Time` with its `Equal` method or with `cmp`, which will call that method.

### Do Not

- Do not import `cmp` from a non-test file.
- Do not introduce `reflect.DeepEqual` or `godebug/pretty` in a new test.
- Do not export or inspect unexported fields of a dependency to make a comparison succeed.
- Do not pass `(got, want)` unless the legend is rewritten to match. This wiki's legend assumes `(want, got)`.

## Checklist

- [ ] The import of `cmp` is in a `_test.go` file
- [ ] `cmp.Diff` is called as `cmp.Diff(want, got)` with the legend `(-want +got)`
- [ ] Nil and empty slices are equated only when the contract says they match
- [ ] Unexported fields of dependencies are ignored or compared through an exported property
- [ ] Scalars that support `==` do not go through `cmp`
- [ ] A panic from `cmp` is treated as a bad test option, and the option is fixed

## See Also

- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang-testing/test-comments.md
- wiki/tier3-working/golang-testing/google-useful-test-failures.md
- wiki/tier3-working/golang-testing/table-driven-tests.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

`github.com/google/go-cmp/cmp` package documentation, https://pkg.go.dev/github.com/google/go-cmp/cmp, captured 2026-12-03. `cmpopts` links at v0.7.0. `Exporter` added in v0.4.0. pkg.go.dev marks the module redistributable. Repository: https://github.com/google/go-cmp. Structured summary in `references/golang-testing/go-cmp.md`.
