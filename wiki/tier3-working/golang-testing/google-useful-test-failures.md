# Google Go Style — Useful Test Failures (Tier 3)

> **Tier 3** | Source: Google Go Style Decisions, useful test failures and test structure | Authority: working | Derives From: `wiki/tier3-working/golang-testing/test-comments.md`

## Summary

Google's style decisions restate the Go Wiki's test comments and then specify test structure: subtest names, when a table should be split, what a helper is, and which package a test uses. The decisions document is normative inside Google's style set and subordinate to Google's core Go style guide. It does not override SWEBOK or the Go language docs. On failure text it matches the wiki. This page records the extra rules.

The best-practices document is a separate, non-normative companion. It is summarized on its own page.

## Key Concepts

### Same failure bar as the wiki

Diagnose the failure without opening the test. Name the function. Print short inputs. Say got, then want. Compare a whole composite with `cmp`. Keep going with `t.Error`. Use `t.Fatal` when the next check would mislead, including inside a subtest so the other rows still run. Diffs need a legend and a leading newline. `%q` for tricky strings, `%+v` for small structs, a diff for large values. Read the failure once while writing the test.

`cmp` is for tests. It panics when a comparison looks wrong, so production code does not call it. Protobuf messages need `protocmp.Transform()`. `pretty` and `reflect.DeepEqual` stay in old code only. `got`/`want` order in `cmp.Diff` is a documented non-decision. This wiki standardizes on `cmp.Diff(want, got)` and `(-want +got)`.

### Errors

Do not classify an error by its string. That test breaks when the wording changes, which is a change detector. `errors.Is`, `errors.As`, or `cmpopts.EquateErrors` carry the semantic check. If every expected error is only "nil or not", store a `bool`. A message check is limited to a property the package promises, such as including the parameter name.

### Structure

Subtests are optional. They must be runnable alone, because `-run` will select one. Names look like identifiers: no spaces, no slashes, no sentences. A long description is a field that the failure prints.

A table is for one check applied to many inputs, or for one set of invariants. Numbering rows is not identification. Do not put "use the fake" and "use the real fixture" in a column the loop switches on. Write two functions so the setup is visible. Success and error cases split when the loop would otherwise fork.

A helper does setup or cleanup. Its `*testing.T` comes after `context.Context` when the helper takes a context, and it calls `t.Helper`. It runs on the test goroutine. It does not judge the system under test.

`package foo` in `foo_test.go` sees unexported names. Examples written there do not show the import a user needs. `package foo_test` is the external test, and it is also the form to use when the same package would import-cycle. The `_test` suffix is an allowed underscore.

Inside Google, no testing framework other than `testing` is permitted. This wiki applies that to new tests.

## Agent Guidance

### Do

- Split a table when a column exists only to change control flow.
- Put public examples in `package foo_test`.
- Match errors with `errors.Is`.

### Do Not

- Do not use `cmp` on the error string to detect the error's kind.
- Do not use `pretty` for a new comparison.
- Do not make a subtest depend on an earlier subtest's side effects.

## Checklist

- [ ] The failure can be diagnosed from the log alone
- [ ] Diff legend matches `cmp.Diff(want, got)`
- [ ] Error checks use `errors.Is` or a nil check
- [ ] Each subtest can run by itself
- [ ] Subtest names have no spaces and no slashes
- [ ] A conditional table was split into functions
- [ ] The test package is `foo` only when unexported access is required

## See Also

- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang-testing/test-comments.md
- wiki/tier3-working/golang-testing/google-style-tests.md
- wiki/tier3-working/golang-testing/go-cmp.md
- wiki/tier3-working/golang-testing/table-driven-tests.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Google, "Go Style Decisions", sections "Useful test failures" and "Test structure", https://google.github.io/styleguide/go/decisions#useful-test-failures. © Google, CC BY 3.0. Structured summary in `references/golang-testing/google-useful-test-failures.md`.
