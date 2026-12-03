# web.dev — What to test and your approach

> Captured: 2026-12-03 from https://web.dev/learn/testing/get-started/what-to-test
> © Google. Structured summary. Not a reproduction.
> Linked articles, including Kent C. Dodds's "How to know what to test", were not fetched.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-frontend-testing/webdev-what-to-test.md` from this summary.

## Priorities

Many small unit tests can show a high coverage number and still miss the risk. The page's picture is a drawer that opens in a unit test and then hits the next drawer. Start from the primary use cases, and from the components those cases depend on.

Another starting point is a dangerous or legacy area that the team is afraid to change. Tests there are scaffolding before a refactor or before leaving the code alone.

Shapes such as the pyramid are one dimension: small scope to wide scope. Other names are goals or techniques. A smoke test can be a unit test or an end-to-end test. Visual testing can target one component or the whole site. A feature is rarely one component, so the tests for it sit at more than one scale. A technical algorithm wants unit tests. A highly interactive tool wants visual or end-to-end tests.

## Approach

Test the use case, at whatever scale it lives. If the test cannot interact with the code cleanly, the abstraction may be wrong. Each case has one goal. A catch-all test is as unwieldy as catch-all production code.

## TDD

TDD is orthogonal to scale. Write a test that fails, then make it pass. Do not specify every hypothetical case before any code exists. It earns its place as the code grows, and when fixing a bug: the reproduction is a failing test, and the fix is the test going green.

## Opaque versus clear box

Opaque: use the public interface and do not inspect internals. Clear box: look inside. Start opaque so a refactor of the inside does not force the test to change, and so the test still notices a behavior change. To make a clear-box design opaque, inject dependencies or observe through a callback, or mock the boundary with another system.
