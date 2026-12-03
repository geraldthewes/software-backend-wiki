# Write tests. Not too many. Mostly integration.

> Captured: 2026-12-03 from https://kentcdodds.com/blog/write-tests
> Kent C. Dodds, 2019-07-13. The sentence is from Guillermo Rauch, 2016-12-10.
> © Kent C. Dodds. All rights reserved. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-frontend-testing/write-tests.md` from this summary.

## Write tests

Automated tests catch bugs locally. Static types and a linter (the post names TypeScript, Flow, and ESLint) add confidence and do not replace tests. They cannot show that business logic is right.

## Not too many

A mandate of 100% coverage for an application is a bad idea. The post says returns diminish much beyond 70%, and it says that number was made up. Chasing the last lines tests code with no logic, which a linter and a type checker already cover, and it pushes tests of implementation details. Those tests give little confidence and must change when the code is refactored. A refactor should rarely require a test change.

The author keeps 100% coverage on small open-source libraries because a break affects many consumers and the suites are small enough to cover completely. That is not the application rule.

## Mostly integration

The post draws the pyramid as unit, then integration, then end to end, from Martin Fowler and from the Google Testing Blog. Higher levels are slower and more expensive, which is why the pyramid spends more time on unit tests. Higher levels also raise confidence. End-to-end tests cost more and tell you more.

The post says modern tools weaken the assumption behind the pyramid, and it points at the testing trophy. A component that renders another component is not shown to work by a unit test of either piece alone. Integration tests are the balance of confidence against speed, so most effort goes there, not all of it.

Writing more integration tests means mocking less. A mock removes confidence in the integration with the thing that was mocked. Do not send real email or charge a real card. For React, do not shallow-render.

The goal is confidence that the software works, not the false confidence of an implementation-detail test.
