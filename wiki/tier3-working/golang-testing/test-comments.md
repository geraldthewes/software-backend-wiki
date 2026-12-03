# Go Test Comments (Tier 3)

> **Tier 3** | Source: Go Wiki, Test Comments | Authority: working | Derives From: SWEBOK KA5, `wiki/tier3-working/golang-testing/overview.md`

## Summary

The Go Wiki's test-comment page is the language project's review bar for test code. It is the source that tells an agent to skip assertion libraries, to print `Name(input) = got, want want`, to compare whole values with `cmp`, and to keep checking after the first mismatch.

Google's style decisions restate this page and add error-semantic detail. When they agree, follow either. The overview records the one ordering convention this wiki uses for diffs.

## Key Concepts

### Failure message

A reader who does not have the test open should see the function, the input, the value returned, and the value wanted. Got is printed before want. A row is identified by its inputs or by a name, never by its index in the slice.

Subtest names stay readable after the runner turns spaces into underscores and escapes other characters. Put a long input in the message or in `t.Log`.

### Comparisons

Build the expected struct, slice, or map and compare it once. Hand-comparing fields hides which fields were right. Multiple ordinary return values are compared one by one.

Use `cmp.Equal` and `cmp.Diff`. Pass `(want, got)` and label the diff `(-want +got)`, with a newline before the diff text. `==` is for numbers, strings, booleans, and other language-comparable values. Two pointers are equal only when they are the same pointer.

Do not golden-test the bytes of `json.Marshal` or of any formatter the module does not own. Unmarshal, or parse, and compare the value.

`reflect.DeepEqual` follows unexported fields. Leave it in old tests only when changing them is outside the task. New tests use `cmp`.

### Keep going, helpers, tables

`t.Error` for each mismatched property. `t.Fatal` when setup failed or when a later check would be nonsense. Inside `t.Run`, `t.Fatal` ends that subtest and the loop continues. Without `t.Run`, a row that cannot continue uses `t.Error` and `continue`.

A helper that takes `*testing.T` calls `t.Helper`. Do not build an assert function out of `t.Helper`.

One table per kind of check. Success rows and error rows are two functions when mixing them fills the loop with branches.

### Errors

Classify with the error value, not with its string. A string check is allowed when the contract is that the message contains a particular token, such as the parameter name. If the API does not distinguish errors, the test asserts non-nil.

## Agent Guidance

### Do

- Write `t.Errorf("Withdraw(%v) = %v, want %v", give, got, want)`.
- Compare composites with `cmp.Diff(want, got)`.
- Continue after a mismatch unless the next line would be misleading.

### Do Not

- Do not import an assert package to express these checks.
- Do not print `case #%d` as the only identification.
- Do not lock a test to unstable serialization.

## Checklist

- [ ] The failure names the function and the input
- [ ] Got is printed before want, and a diff carries the legend `(-want +got)`
- [ ] A composite is compared in one `cmp` call
- [ ] The test reports every independent mismatch in one run
- [ ] Helpers call `t.Helper` and do not assert the outcome
- [ ] Error kind is not decided by string equality

## See Also

- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang-testing/faq-assertions.md
- wiki/tier3-working/golang-testing/google-useful-test-failures.md
- wiki/tier3-working/golang-testing/go-cmp.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Go Wiki, "Go Test Comments", https://go.dev/wiki/TestComments. © The Go Authors, BSD-3-Clause. Structured summary in `references/golang-testing/test-comments.md`.
