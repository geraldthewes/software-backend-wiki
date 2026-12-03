# Google Go Style Best Practices — Tests

> Captured: 2026-12-03 from https://google.github.io/styleguide/go/best-practices#tests
> The best-practices document is neither normative nor canonical. It is auxiliary to the core style guide.
> Scope: the Tests section. Test-double package naming, earlier in the same document, is summarized because the Tests section uses it.
> © Google. CC BY 3.0 Unported. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-testing/google-style-tests.md` from this summary.

## Test helpers versus assertion helpers

A test helper does setup or cleanup. Failures there are environment failures (no free port). Call `t.Helper`.

An assertion helper checks correctness and fails the test. That is not idiomatic. Fail inside the `Test` function so the message and the logic stay visible.

When the same check is needed many times:

- Inline it, including the failure, when the case is simple.
- Put similar inputs in a table and keep the check in the loop.
- If a table does not fit, because the inputs are not simple or the check sits in a sequence, return a value or an error from the shared function. The test decides whether to fail and writes the message. `cmp` is the model: it compares and diffs and does not know it is inside a test. A shared `cmp.Transformer` or `cmp.Option` is often the right extraction. The best-practices fuzz sketch uses `cmp.Equal` without a diff when inputs are large, and still calls `t.Errorf` in the test.

Library code should not panic except rarely. Code called from a test should not stop the test unless continuing is pointless.

## Acceptance tests for implementers

This is about helping other people test their implementation of your interface, not about testing your own code. The standard library's `fstest.TestFS` is the example: it treats an `fs.FS` as a black box.

Put the validator in a package named by appending `test` (`chesstest`). The function accepts the implementation and returns an error that says which invariant broke. It does not exist to sneak assertions past the decisions page.

Two reporting styles: return on the first broken invariant (fast tests, easy sentinels) or collect failures and return one aggregate error (slow tests, closer to "keep going"). The validator calls `t.Fatal` only for a broken setup, such as failing to allocate a resource, and uses `t.Helper` and `t.Cleanup`. The caller's test prints the returned error with `t.Errorf`.

## Real transports

When components talk over HTTP or RPC, connect the real client to a test double of the server. Do not hand-write the client. Use a testing library the service authors provide when one exists.

## t.Error and t.Fatal

Do not stop at the first problem. `t.Fatal` is for setup, especially in a helper, without which the rest cannot run, and for setup of a whole table before the loop. One bad row: `t.Error` and `continue` when there is no subtest; `t.Fatal` inside `t.Run`.

`t.FailNow` and `t.Fatal` must not be called from a goroutine other than the one running the test or subtest. Goroutines started by the test use `t.Error` and return. `t.Parallel` does not make `t.Fatal` unsafe. Passing `*testing.T` into helpers makes this harder to see. A helper that fails fatally does so on the test goroutine, and it should not depend on the system under test. If unsure, `t.Error` and return.

## Helpers, cleanup, scope

Prefer `t.Fatal` in a setup helper so the caller stays small. The message says what the helper was doing. `t.Cleanup` (Go 1.14) registers teardown and works from helpers. `t.Helper` makes the failure point at the test line, which matters as helpers call helpers. If a helper cannot fail the test, do not take `*testing.T` and do not call `t.Helper`. If it does call `Error` or `Fatal`, the format string carries context.

Call setup from the tests that need it. Do not load a slow or fallible fixture in `TestMain` or a package variable for every test in the file.

In table literals, name the fields when the table is tall (the page says more than about 20–30 lines), when neighboring fields have the same type, or when omitting a zero value.

## Test-double names

From the naming section of the same document, not from `#tests`, included because agents name doubles while writing tests.

A focused double package appends `test` to the production package name (`creditcardtest`). In Bazel it is `testonly`. If the package doubles one type, name the type for the behavior (`Stub`, or `AlwaysCharges` and `AlwaysDeclines`), not `StubCreditCardService`. If it doubles several types, include the type (`StubService`, `StubStoredValue`). Name a local variable so it is not confused with the production value (`spyCC` next to a `Processor`). The page's spy records calls and the test compares the recorded calls with `cmp.Equal`.
