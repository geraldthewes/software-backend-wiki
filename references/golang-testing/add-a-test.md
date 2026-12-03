# Go tutorial — Add a test

> Captured: 2026-12-03 from https://go.dev/doc/tutorial/add-a-test
> Part of the multi-part tutorial that starts at Create a Go module. Only this page was ingested.
> © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction of the tutorial listings.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-testing/add-a-test.md` from this summary.

The page is the minimum mechanics, not the style bar in Test Comments.

- A file whose name ends in `_test.go` is a test file. `go test` runs it. Ordinary builds omit it.
- The tutorial puts the test in the same package as the code (`package greetings`), so it can call unexported names. It does not demonstrate `package greetings_test`.
- A test function is `Test` plus a name that says what is specific about the case, and it takes `*testing.T`.
- The tutorial writes two functions: one for a successful name (the message matches a regexp and the error is nil) and one for an empty name (the message is empty and the error is non-nil). Both report with `t.Errorf` and a message that includes the call, the results, and what was wanted.
- `go test` runs functions whose names start with `Test`. Without `-v`, output is the failures. With `-v`, each test is listed. The page shows both a pass and a deliberate break of `Hello` so `TestHelloName` fails while `TestHelloEmpty` still passes.
- The success check is a regexp match for the name inside the message, not a full string compare, because the function picks a random format.

This page does not mention tables, subtests, `cmp`, fuzzing, or the race detector. Use it to remember file names, signatures, and `go test` / `go test -v`. Use Test Comments for how the failure should read.
