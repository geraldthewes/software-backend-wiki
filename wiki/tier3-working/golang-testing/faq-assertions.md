# Go FAQ on Assertions (Tier 3)

> **Tier 3** | Source: Go FAQ, assertions and testing frameworks | Authority: working | Derives From: `wiki/tier3-working/golang-testing/test-comments.md`

## Summary

The Go FAQ gives two related answers. The language has no assertions, because they were used as a substitute for handling and reporting errors. The `testing` package has no assert helpers for the same reason: a stopped test hides later failures, and a testing framework becomes a second language.

The production answer and the test answer are both in force. Do not add `assert` to library code, and do not add an assert package to tests. The wiki page for Test Comments is the practical form of the testing answer.

## Key Concepts

### Production code

An assertion crashes the process. The FAQ's experience is that programmers then skip thinking about a non-fatal error. A server should keep running, and the error a stranger reads should be direct rather than a stack to decode. Go reports errors as values. The FAQ notes that this choice is contentious.

### Tests

A useful failure says that `isPrime` is wrong for 2, 3, 5, and 7, or for 2, 4, 8, and 16. Stopping at the first input hides the pattern. The person who sees the red test may not know the code. The message is written for that person.

Go already has conditionals, loops, and formatting. An assert library reimplements them. Tests stay in Go so a reader learns one language.

The FAQ dump used for this ingest was truncated after the start of a further paragraph. This page does not invent that paragraph. The two reasons above are the guidance.

## Agent Guidance

### Do

- Return an `error` from production code and check it at the caller.
- In a test, branch with `if` and call `t.Errorf` with the values.

### Do Not

- Do not add a production `assert` helper that panics.
- Do not add `testify`, `assert`, or a local `mustEqual` that stops the test.

## Checklist

- [ ] Production failures are `error` values, not panics used as asserts
- [ ] Test failures are `t.Errorf` or `t.Fatalf` with the inputs and both values
- [ ] A mismatch does not prevent the next independent case from running

## See Also

- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang-testing/test-comments.md
- wiki/tier3-working/golang-testing/google-useful-test-failures.md
- wiki/tier3-working/golang/idioms.md
- wiki/tier1-sources/swebok-v4/ka04-construction.md

## Source

Go FAQ, "Why does Go not have assertions?" and "Where is my favorite helper function for testing?", https://go.dev/doc/faq#assertions and https://go.dev/doc/faq#testing_framework. © The Go Authors, BSD-3-Clause. Structured summary in `references/golang-testing/faq-assertions.md`.
