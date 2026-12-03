# Add a Test (Tier 3)

> **Tier 3** | Source: Go tutorial, "Add a test" | Authority: working | Derives From: `wiki/tier3-working/golang-testing/testing-package.md`

## Summary

The module tutorial's test page is the smallest working test: a `_test.go` file, a `Test` function, and `go test`. It is the entry point for someone who has not written a Go test before. Failure style, tables, `cmp`, fuzzing, and the race detector live on the other pages in this directory. The tutorial's `greetings` examples are compatible with a got/want message. They are not the style bar.

Only this page of the multi-part tutorial was ingested.

## Key Concepts

A file whose name ends in `_test.go` is a test file. `go test` runs it. An ordinary build omits it.

The tutorial puts the test in the same package as the code (`package greetings`), so the test can call unexported names. It does not demonstrate `package greetings_test`. Use the external test package for a public-API test and for examples, as the `testing` package page describes. Stay in `package greetings` when the behavior under test is unexported.

A test function starts with `Test`, continues with a name that says what is specific about the case, and takes `*testing.T`. The tutorial writes two functions. `TestHelloName` expects a message that matches a regexp and a nil error. `TestHelloEmpty` expects an empty message and a non-nil error. Both call `t.Errorf` with the function, the results, and what was wanted. The success check is a regexp because `Hello` picks a random format. That is a reason to avoid comparing an unstable string, which the overview already forbids for encodings such as `json.Marshal`.

`go test` runs functions whose names start with `Test`. Without `-v`, the output is the failures. With `-v`, each test is listed. The page shows a pass, and a deliberate break of `Hello` in which `TestHelloName` fails while `TestHelloEmpty` still passes.

## Agent Guidance

### Do

- Name the file `*_test.go` and the function `Test` plus the behavior.
- Run `go test` and, when the failure is hard to see, `go test -v`.
- Report with `t.Errorf` and include the call, the result, and the expected value.

### Do Not

- Do not treat the tutorial's same-package tests as the rule for examples or for public-API tests.
- Do not stop at these two functions when the cases share one check. Move them into a table.
- Do not copy the tutorial as permission to skip `cmp`, `-race`, or synctest when the code needs them.

## Checklist

- [ ] The file name ends in `_test.go`
- [ ] The function is `TestXxx(*testing.T)` and `Xxx` does not start with a lowercase letter
- [ ] `go test` in the module directory runs the function
- [ ] The failure message names the call and both results
- [ ] Further structure comes from the overview, not from this tutorial alone

## See Also

- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang-testing/testing-package.md
- wiki/tier3-working/golang-testing/test-comments.md
- wiki/tier3-working/golang-testing/table-driven-tests.md
- wiki/tier3-working/golang/toolchain.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

The Go Authors, "Add a test", https://go.dev/doc/tutorial/add-a-test, captured 2026-12-03. Part of the tutorial that starts at "Create a Go module". © The Go Authors, BSD-3-Clause. Structured summary in `references/golang-testing/add-a-test.md`.
