# Static vs Unit vs Integration vs E2E

> Captured: 2026-12-03 from https://kentcdodds.com/blog/static-vs-unit-vs-integration-vs-e2e-tests
> Kent C. Dodds, 2021-06-03. Describes the testing trophy.
> © Kent C. Dodds. All rights reserved. Structured summary. Not a reproduction.
> Examples use Cypress, Jest, MSW, and Testing Library. Jest is the runner in the post.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-frontend-testing/testing-trophy.md` from this summary.

## Trophy, top to bottom

The size of each band is the attention that form should get for a JavaScript application.

| Band | What it is |
|------|------------|
| End to end | A robot uses the app as a person would. The post writes these with Cypress and usually keeps one test that walks registration. Later tests hit the same endpoint the app uses so they skip that flow. |
| Integration | Several units working together. The post's example renders the app with the app's providers, mocks HTTP with MSW, and may mock animation components. It does not mock the rest. |
| Unit | An isolated part. The post includes a rendered component with a fixed prop list, and a pure function. A small inline snapshot is allowed only when the snapshot is small. |
| Static | Types and lint catch typos and type errors while writing. The post names Flow and ESLint, and TypeScript elsewhere. |

The post says the line between unit and integration is fuzzy, and that the name matters less than confidence that the change meets the business requirement.

## Trade-offs, moving up the trophy

- Cost rises: CI money, authoring time, and more points of failure to diagnose.
- Speed falls: more code runs. A unit test often has no dependencies, or replaces them.
- Confidence rises. The sentence repeated from the guiding principles: tests that resemble use give more confidence. Above the trophy is a person using the product, which is slower and more expensive.

Lower bands cannot see some bugs. Static analysis cannot check business logic. A unit test that mocks a dependency cannot show the dependency was called correctly. A UI integration test cannot show the backend received the right data and that errors were parsed. End-to-end tests usually run in a production-like environment, not production.

Use the lowest band that can see the bug. An edge case of a form and a URL builder is an integration test, not an end-to-end test of the whole stack. An edge case of a coupon calculator is a unit test. Passing a string to a function that takes a number is a job for TypeScript, not a unit test.

## What the integration example mocks

Network requests, with MSW (`setupServer`, `listen`, `resetHandlers`, `close`). Animation components. The custom `render` supplies providers and can set the initial route. Mocks reset between tests.
