# Write Tests, Not Too Many, Mostly Integration (Tier 3)

> **Tier 3** | Source: Kent C. Dodds, 2019-07-13 | Authority: working | Derives From: SWEBOK KA5, test pyramid

## Summary

Guillermo Rauch's sentence, as Kent C. Dodds expands it: write automated tests, do not chase coverage into code that has no logic, and spend most UI effort on tests that exercise several units together. Static types and ESLint raise confidence and do not prove business logic.

The post's "much beyond 70%" is a number the author says he made up. It is not a gate. KA5's unit-level targets still apply to owned unit-level code. The trophy, which this post points at, does not replace the pyramid for a service. Both limits are on the overview.

## Key Concepts

Write tests because a failure on a laptop is cheaper than a failure in production. TypeScript and ESLint catch a class of mistakes before any test runs. They still leave behavior untested.

Stop when the next test only exists to touch a line. That test tends to pin an implementation detail, and a refactor then breaks it. A refactor of behavior-preserving code should rarely require a test edit. The author's 100% coverage on small libraries is a choice for code that many consumers import. It is not the rule for an application.

The pyramid in the post stacks unit, integration, and end to end, and it says cost rises as you go up. Confidence rises too. The practical advice that survives the conflict with Tier 2 is: a unit test of component A and a unit test of component B do not show that A actually renders B with the props B requires. For UI, add the test that renders them together. Mock less. A mock deletes confidence in the boundary it replaces. Keep real email and real charges out of the suite. Do not shallow-render.

## Agent Guidance

### Do

- Add a test for behavior a user or a caller can observe.
- Prefer a test that leaves collaborating UI mounted over a test that replaces those collaborators with mocks.
- Keep types and lint in the same change as the tests.

### Do Not

- Do not cite 70% as the coverage target.
- Do not add a test whose only job is to execute a branch with no logic.
- Do not shallow-render to avoid rendering a child.

## Checklist

- [ ] The new test would fail if the visible behavior broke
- [ ] A refactor that preserves output does not need this test edited
- [ ] Mocks are limited to side effects the suite must not perform
- [ ] Coverage targets cited in the change are KA5's, not 70% or 100%

## See Also

- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/testing-trophy.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier2-core/testing-strategies/mutation-testing.md

## Source

Structured summary in `references/typescript-frontend-testing/write-tests.md`, captured 2026-12-03 from https://kentcdodds.com/blog/write-tests. © Kent C. Dodds. Summary only.
