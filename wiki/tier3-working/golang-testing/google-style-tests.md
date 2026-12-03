# Google Go Style — Test Best Practices (Tier 3)

> **Tier 3** | Source: Google Go Style Best Practices, Tests | Authority: working | Derives From: `wiki/tier3-working/golang-testing/google-useful-test-failures.md`

## Summary

The best-practices document is neither normative nor canonical. Its Tests section tells an agent where a failure is allowed to be raised, how to share a check without writing an assert helper, when to use the real client, and how `t.Fatal` interacts with extra goroutines. The decisions page wins if they ever disagree. They do not disagree on assertions.

Test-double package names from the same document's naming section are included here because the Tests section assumes them.

## Key Concepts

### Where the test fails

Fail in the `Test` function. A helper may set up or tear down and may call `t.Fatal` when the environment is unusable, for example when it cannot bind a port. A helper may not be an assertion. If many tests need the same judgment, inline it, fold the inputs into a table, or return a value or an error and let the test print it. `cmp` is the model: a shared `cmp.Option` does not take `*testing.T`.

An acceptance helper for other people's implementations, in the style of `fstest.TestFS`, lives in a `…test` package and returns an error that names the broken invariant. The caller's test prints that error. The helper calls `t.Fatal` only when its own setup fails. Returning on the first broken invariant suits a fast check. Collecting errors suits a slow one.

### Real client, fake server

For HTTP and RPC, construct the production client and point it at a double of the server. Do not reimplement the client in the test. Use a test library the service owner ships when one exists. The double is still a boundary double. The pyramid page still decides whether this test is integration or unit.

### Goroutines

`t.Fatal` and `t.FailNow` run only on the goroutine that is executing the test or subtest. Workers the test starts call `t.Error` and return. `t.Parallel` does not relax this. A setup helper that calls `t.Fatal` does so before it returns to the test, on that same goroutine.

### Scope and names

Call a slow loader from the tests that need the data. Do not load it from a package `init` or from `TestMain` for tests that never read it. Name fields in a tall struct literal, when adjacent fields share a type, or when a zero value is omitted. The page's rule of thumb for "tall" is more than about 20 to 30 lines.

A double package appends `test` (`creditcardtest`). One double type can be named for its behavior (`AlwaysDeclines`). Several types in one package include the production name (`StubService`). A local variable next to production values can carry a short role prefix (`spyCC`) so the two are not confused. That prefix is a Google naming suggestion for locals. It does not license an assert library.

`t.Cleanup` registers teardown, including from a helper. A helper that cannot fail does not take `*testing.T`.

## Agent Guidance

### Do

- Return an error from shared validation. Print it with `t.Errorf` in the test.
- Point a real client at a fake server when the protocol itself is part of the behavior.
- Keep `t.Fatal` on the test goroutine.

### Do Not

- Do not pass `*testing.T` into a function whose job is to decide correctness.
- Do not hand-roll an HTTP client in the test when the production client can be constructed.
- Do not start every test in the file with a fixture only two tests use.

## Checklist

- [ ] Outcome checks are inline, in the table loop, or returned as values
- [ ] Setup helpers call `t.Helper` and fail only on environment errors
- [ ] Extra goroutines use `t.Error`, not `t.Fatal`
- [ ] Expensive fixtures are loaded by the tests that use them
- [ ] Table literals name their fields when rows are tall or types repeat
- [ ] A published double lives in a `…test` package and is named for its behavior

## See Also

- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang-testing/google-useful-test-failures.md
- wiki/tier3-working/golang-testing/test-comments.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier3-working/golang-testing/testing-package.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Google, "Go Style Best Practices", section "Tests", and the test-double naming section, https://google.github.io/styleguide/go/best-practices#tests. © Google, CC BY 3.0. The document is not normative. Structured summary in `references/golang-testing/google-style-tests.md`.
