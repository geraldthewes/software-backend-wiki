# Google Go Style Decisions — useful test failures and test structure

> Captured: 2026-12-03 from https://google.github.io/styleguide/go/decisions#useful-test-failures
> Scope: "Useful test failures" and the following "Test structure" (subtests, table-driven tests, helpers, test package, use of package testing), plus the non-decision on `cmp.Diff` argument order.
> The decisions document is normative for Google style and subordinate to the core style guide. It is not canonical.
> © Google. The styleguide gh-pages LICENSE is CC BY 3.0 Unported.
> Structured summary. Not a reproduction. Code listings were not copied.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-testing/google-useful-test-failures.md` from this summary.

A failure should be diagnosable without reading the test: what failed, which inputs, the actual result, and what was expected.

## Assertion libraries

Do not create assertion libraries. They combine the check and the message, stop early or omit what succeeded, and fragment the style of failure output. Use Go, `cmp`, and `fmt`. A domain-specific check should return a value or an error that the test prints. It should not take `*testing.T` and fail the test itself. If that helper is non-trivial, test it directly.

The same section points at the Go FAQ on testing frameworks.

## Message shape

- Name the function: `YourFunc(%v) = %v, want %v`, not only `got` and `want`.
- Include short inputs. If inputs are opaque, name the case and print the name.
- Say "got" and "want", not "actual" and "expected". Got comes first.
- For a diff, put the direction in the message. `diff (-want +got)` matches `cmp`, `pretty`, and `diff` when the call is `(want, got)`. If the call is `(got, want)`, the key is `(-got +want)`. `messagediff` uses `diff (want -> got)` for `(want, got)`. Print a newline before a multi-line diff.
- Compare a struct, slice, array, or map as a whole with a deep comparison. Hand-written field comparisons are the wrong default. Skip this when irrelevant fields would hide the point of the test. Approximate equality or an incomparable field (`io.Reader`) is a `cmp` option such as `cmpopts.IgnoreInterfaces`. Multiple return values are compared one by one.
- Do not compare unstable output of a dependency. `json.Marshal` bytes are not a contract. Unmarshal and compare the value.
- Keep going. `t.Error` for each mismatched property. `t.Fatal` when a later check would be meaningless or misleading, such as decoding an encoding that is already wrong, or an unexpected error before inspecting values. In a table, prefer subtests and `t.Fatal` inside the subtest over `t.Error` plus `continue`.
- More detail when the same function is called several times: say which call, and any extra state that matters. Less detail is acceptable for a large struct if the message still shows the important parts, and for setup (`t.Fatalf("Setup: ...")` is enough when the database is down).
- Use `%q` for strings that must show empty or odd values, `%+v` for small structs, and a diff for large values.
- Make the test fail while writing it and read the message.

## Equality

`==` is the language comparison. Pointers compare identity, not the values they point at. Only some structs and interfaces are comparable that way.

`cmp.Equal` and `cmp.Diff` compare slices and other structures `==` cannot. `cmp` is maintained by the Go team, is not in the standard library, and should stay stable. It panics when a comparison looks wrong, which is why it does not belong in production.

Protocol buffers need `protocmp.Transform()`.

Older code may keep `github.com/kylelemons/godebug/pretty` for consistency. `pretty` treats values with the same visual form as equal, misses nil versus empty slices, misses different interface implementations with the same fields, can compare a nested map to a struct, stringifies the whole value before diffing, and by default compares unexported fields. Do not use it on protobufs. Prefer `cmp` for new code.

`reflect.DeepEqual` is sensitive to unexported fields and implementation details. Do not use it to check equality. Update it to `cmp`.

The non-decisions section says `got`/`want` order in `cmp.Diff` has no consensus. Be locally consistent and include the legend.

## Errors

Do not use string comparison, or a vanilla `cmp` of the error text, to decide the kind of error. That becomes a change detector when the message is reworded. Checking that a message from the package under test contains the parameter name is allowed. Test the semantic part, not the display text. If a dependency's error has no semantic handle, file a bug rather than parsing the string.

Often the test only cares that an error is non-nil. To match a specific error, use `errors.Is` or `cmp` with `cmpopts.EquateErrors`. If every `wantErr` is nil or `cmpopts.AnyError`, `cmp` is unnecessary: store a `bool` and compare `err != nil`.

## Subtests

Subtests are available and not mandatory. They must not depend on another case for success or initial state, because `-run` and Bazel `--test_filter` can run one case.

Names should read like identifiers, stay readable after escaping, and be easy to type. Avoid spaces and non-printing characters so logs correlate with source. Put a long description in a separate field and print it with `t.Log` or the failure message. Slashes are separators in filters: a name `America/New_York` makes `--test_filter=Time/New_York` match nothing and `Time//New_York` match awkwardly. Do not use a prose sentence or a slash as the name.

## Tables

Use a table when many cases share logic: output equals an expected value, or every output meets the same invariants. The minimal shape is a slice of structs and a loop that prints the function and the inputs. There is then no need to number the row.

Different logic means different test functions. A simple error check may share the table if it does not fill the loop with conditionals. Two tables, one for success and one for errors, are the clearest split when both exist.

Do not put the variant of the fixture (real versus fake, slow versus fast) into a column that the loop switches on. Duplicate the small loop in two functions so the setup is obvious. The decisions page cites "Data Driven Traps" for that counterexample.

Do not report `case #%d`. Name the row or print the inputs. A subtest name does not remove the duty to identify the input. Row names follow the subtest naming rules.

The best-practices page adds: use field names in struct literals when the table is tall, when adjacent fields share a type, or when zero-value fields are omitted.

## Helpers

A helper does setup or cleanup. Its failures are environment failures, such as no free port, not failures of the code under test. If it takes `*testing.T`, the `t` parameter comes after `context.Context` when there is one, and it calls `t.Helper`. It must run on the test's goroutine. Do not use `t.Helper` to build an assertion library. The same idea applies to benchmark and fuzz helpers.

## Which package

Same package: `foo_test.go` with `package foo`, no import of the package under test. The test can use unexported names. Examples in that package do not show the names a user must write.

Different package: `package foo_test`. Use it when an integration test has no obvious library, or when the same package would be an import cycle. The `_test` suffix is an allowed underscore in a package name.

## Framework

In the Google codebase, package `testing` is the only testing framework. Assertion libraries and third-party frameworks are not allowed. The package provides tests, benchmarks, examples, subtests, logging, and fatal and non-fatal failures, used with composite literals and if-with-initializer.
