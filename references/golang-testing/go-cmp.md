# github.com/google/go-cmp/cmp

> Captured: 2026-12-03 from https://pkg.go.dev/github.com/google/go-cmp/cmp
> Overview, equality rules, and the option list. Example programs were not copied.
> cmpopts links in the docs point at v0.7.0.
> pkg.go.dev marks the module redistributable. Repository: https://github.com/google/go-cmp
> Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-testing/go-cmp.md` from this summary.

`cmp` decides whether two values are semantically equal. It is a safer alternative to `reflect.DeepEqual` for tests. Performance is not a goal. It may panic when it cannot compare a value, so it does not belong in production, where a panic can take down a process.

## Defaults

- A type with an `Equal` method, such as `time.Time.Equal`, may use that method. The equality rules say a nil receiver is still considered: `x.Equal(y)` can run when `x` or `y` is nil, when such a method exists.
- Otherwise equality walks the primitive kinds, like `DeepEqual`.
- Unlike `DeepEqual`, unexported fields are not compared. Comparing a struct that has unexported fields panics unless an `Ignore` option skips them (`cmpopts.IgnoreUnexported`) or an `Exporter` permits them.
- Bools, integers, floats, complex numbers, strings, and channels use `==`. Functions are equal only when both are nil.
- Structs are equal when every field is equal, subject to the unexported-field rule.
- Slices are equal when both are nil or both are non-nil and every non-ignored element is equal. A nil slice and an empty non-nil slice are not equal. `cmpopts.EquateEmpty` equates them.
- Maps are equal when both are nil or both are non-nil and every non-ignored entry is equal. Map keys use `==`.

## Functions

- `Equal(x, y any, opts ...Option) bool`
- `Diff(x, y any, opts ...Option) string` — empty string means equal. The Go Wiki's legend `diff -want +got` assumes the call is `Diff(want, got)`.

## Options an agent reaches for

| Option | Role |
|--------|------|
| `Comparer(f)` | Equality function. Must be symmetric, deterministic, and pure (it does not modify the values). Filtered to types assignable to `f`'s argument type |
| `Transformer(name, f)` | Convert values before comparing. The name is part of the option |
| `Ignore()` | Skip the current node. Usually wrapped in `FilterPath` or `FilterValues` |
| `FilterPath` / `FilterValues` | Apply another option only on a path or on a pair of values |
| `Exporter(func(reflect.Type) bool)` | Allow introspection of unexported fields of selected types. Added in v0.4.0. Unsafe for types from external packages, because their internals can change and flip the result. Reasonable for types in an internal package the test owns. Often a `Comparer` is the better tool, for example comparing `*regexp.Regexp` by `String` |
| `AllowUnexported(types...)` | Force introspection of unexported fields of the named struct types. The docs say to see `Exporter` for the proper use of this option |
| `Reporter` | Observe the comparison |
| `Options` | A list of options |

`cmpopts` (v0.7.0 links from this page) supplies `IgnoreUnexported`, `EquateEmpty`, `EquateApprox`, `EquateErrors`, and sorted-slice helpers. The Go style decisions also name `cmpopts.EquateErrors`, `cmpopts.AnyError`, and `cmpopts.IgnoreInterfaces`. Use those pages for when to apply them. Do not compare unexported fields of a dependency to lock the test to its implementation.

The docs' option examples cover approximate floats, skipping `Equal` methods, equating empty slices, NaNs, sorted slices, and transforming a complex value. The rules above are the contract. The examples were not copied.
