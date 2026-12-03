# Uber Go Style — Test Tables (Tier 3)

> **Tier 3** | Source: Uber Go Style Guide, Test Tables | Authority: working | Derives From: `wiki/tier3-working/golang-testing/table-driven-tests.md`

## Summary

Uber's test-table page is a style rule for the shape of a table, not a second testing framework. Use it for names and for the decision to split a conditional table. Do not use it for `assert` or `require`. Those calls lose to the Go Wiki, the Go FAQ, and Google's decisions. Do not use it for the loop-variable capture. That advice loses to Go 1.22.

The guide is Apache-2.0. This page is a summary.

## Key Concepts

### Names

The slice is `tests`. The element is `tt`. An input field starts with `give`. An output field starts with `want`. The subtest name is the input when the input is a short readable string. Otherwise name the row.

The page shows `testify` in both the bad and the good listings. Translate the checks to `t.Errorf` and `cmp.Diff` while keeping the table shape.

### Split the table

A table is for one behavior across many inputs. It is not for rows that install different mocks, skip different calls, or take different branches. The page calls the amount of dependent assertions "test depth" and wants it small.

Smells: a `shouldCallX` bool, an `expectCall` flag, a `setupMocks` function field, an `if` that arms a mock only for some rows. Every field should be read by every row, and the same statements should run for every row.

One narrow exception is a single success-versus-failure branch, such as `wantErr bool`, when the body stays short. Google's decisions allow the same exception and still prefer two functions once the error check grows. Prefer the split when in doubt.

When the only change between rows is the input and the output, keep one table so the change is visible.

The page's good example is two ordinary test functions with the mock setup written out, instead of one table that encodes both setups. Keep that split.

### Parallel

The prose says a parallel subtest must redeclare the loop variable. The Go wiki dates that requirement to Go before 1.22. On a current module, omit the redeclaration.

## Agent Guidance

### Do

- Use `tests`, `tt`, `give`, and `want`.
- Split a table whose rows disagree about which collaborators are called.

### Do Not

- Do not import `testify` because this page's source listings do.
- Do not add `tt := tt` on Go 1.22 or newer.
- Do not encode a second scenario as a bool column.

## Checklist

- [ ] The slice is `tests` and the row is `tt`
- [ ] Input fields use `give` and output fields use `want`
- [ ] Every field is used by every row
- [ ] The loop body does not branch on which mock to arm
- [ ] Checks use `testing` and `cmp`, not `assert` or `require`
- [ ] No pre-1.22 loop capture was added for a Go 1.22+ module

## See Also

- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang-testing/table-driven-tests.md
- wiki/tier3-working/golang-testing/test-comments.md
- wiki/tier3-working/golang-testing/google-useful-test-failures.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Uber Go Style Guide, "Test Tables", https://github.com/uber-go/guide/blob/master/src/test-table.md. © Uber Technologies, Inc., Apache-2.0. Structured summary in `references/golang-testing/uber-test-tables.md`.
