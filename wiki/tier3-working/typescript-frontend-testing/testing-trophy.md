# The Testing Trophy (Tier 3)

> **Tier 3** | Source: Kent C. Dodds, 2021-06-03 | Authority: working | Derives From: SWEBOK KA5, test pyramid

## Summary

The testing trophy is a picture of where to spend effort on a JavaScript application: a wide static base, a thin unit band, a wide integration band, and a thin end-to-end band. Moving up costs more, runs slower, and catches bugs that the band below cannot see.

Tier 2 still owns the proportions for a backend service and for domain logic. Use the trophy when the code under test is a browser UI and the question is which kind of UI test to write. The overview states that split. The post says the names matter less than confidence that the change meets the requirement.

## Key Concepts

| Band | Use it for | It cannot show |
|------|------------|----------------|
| Static | Typos and type errors, with TypeScript and ESLint | Business logic |
| Unit | A pure function, or one component given fixed props | That a dependency was used correctly, once that dependency is mocked |
| Integration | Several units rendered together. Mock HTTP with MSW. Mock animation if it only adds delay | That the real backend stored the right body and that its errors were parsed |
| End to end | A critical journey in a real browser, written so a person could have done the same steps | Production itself. The suite usually runs in a production-like environment |

An edge case of a coupon function is a unit test, not a full browser journey. An edge case of a form and the URL it builds is an integration test. Passing a string to a function typed as number is a type error, not a unit test.

The post's integration example mocks two things: network responses, and components whose only job is animation. The render helper installs the same providers the app uses and can set the initial route. Mocks reset between tests. One end-to-end test may walk registration. Later tests call the endpoint the app uses so they do not repeat that walk.

The post's runner in the examples is Jest, and the browser tool is Cypress. A new suite follows the overview: Vitest, and Playwright unless the repository already uses Cypress.

## Agent Guidance

### Do

- Pick the lowest band that can see the bug.
- Render collaborating components together and mock the network with MSW.
- Keep one end-to-end test on the journey that must not break, and keep the rest of that setup programmatic.

### Do Not

- Do not use an end-to-end test to pin a pure function's boundary.
- Do not mock a fast, deterministic collaborator only to make the test a "unit".
- Do not treat the trophy as permission to drop unit tests of domain logic.

## Checklist

- [ ] The test sits at the lowest band that would fail for this bug
- [ ] UI integration tests mock HTTP and leave the component tree real
- [ ] End-to-end coverage is a short list of journeys, not the branch inventory
- [ ] Static checks are present and are not described as the test suite

## See Also

- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/write-tests.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier3-working/typescript-frontend-testing/msw.md
- wiki/tier3-working/typescript-frontend-testing/webdev-static-analysis.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/typescript-frontend-testing/testing-trophy.md`, captured 2026-12-03 from https://kentcdodds.com/blog/static-vs-unit-vs-integration-vs-e2e-tests. © Kent C. Dodds. Summary only.
