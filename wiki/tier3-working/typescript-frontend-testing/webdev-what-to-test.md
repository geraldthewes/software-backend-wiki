# web.dev — What to Test (Tier 3)

> **Tier 3** | Source: web.dev, "What to test and your approach" | Authority: working | Derives From: SWEBOK KA5

## Summary

Choose tests from the use case, not from the coverage report. A large pile of unit tests can leave the real failure untested: the page's picture is a drawer that opens in isolation and then hits the next drawer. Each test has one goal. Start from the outside of the unit, the opaque box, so a refactor of the inside does not break the test.

Bug-first TDD on this page matches the Vitest guide and the testing-review checklist. Write the failing reproduction, then the fix.

## Key Concepts

Priorities the page allows:

- The primary path a person takes through the product, including the components that path depends on.
- A legacy area people are afraid to change. Tests there are scaffolding before a refactor, or before the team deliberately leaves the code alone.
- The scale the risk lives at. An algorithm wants unit tests. A gesture-heavy UI wants a visual or end-to-end test. A feature is rarely one function, so its tests are not all one kind.

Smoke and visual tests are techniques, not rungs on the pyramid. A smoke test can be a unit test or an end-to-end test. The pyramid still decides cost and speed.

Opaque-box testing uses the interface callers use. Clear-box testing inspects internals. Start opaque. If the code can only be tested by reading its internals, introduce a dependency or a callback a test can supply, or mock the boundary. That is the same rule as not testing implementation details.

TDD here is not "specify every case before any code". It is a failing test for a goal you already have, and it is the default for a bug: the reproduction becomes the test, the fix turns it green.

## Agent Guidance

### Do

- Name the use case in the test name.
- Write one assertion goal per test. Split a test that checks unrelated outcomes.
- For a bug, add the failing test before the production edit.
- Test through the public function, the props, or the rendered output.

### Do Not

- Do not pick the next test by the uncovered line alone.
- Do not write a catch-all scenario that no one can diagnose from the name.
- Do not start a new component by enumerating hypothetical cases that have no caller.

## Checklist

- [ ] The test maps to a use case or to a reported bug
- [ ] The name is one goal
- [ ] Assertions use the public surface
- [ ] A bug-fix change contains the regression test

## See Also

- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/testing-implementation-details.md
- wiki/tier3-working/typescript-frontend-testing/vitest-testing-in-practice.md
- wiki/tier3-working/typescript-frontend-testing/webdev-testing-types.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier2-core/testing-strategies/test-pyramid.md

## Source

Structured summary in `references/typescript-frontend-testing/webdev-what-to-test.md`, captured 2026-12-03 from https://web.dev/learn/testing/get-started/what-to-test. © Google. Summary only.
