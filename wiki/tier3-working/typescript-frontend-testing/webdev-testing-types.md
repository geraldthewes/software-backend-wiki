# web.dev Test Types (Tier 3)

> **Tier 3** | Source: web.dev, Learn Testing, "Types of automated testing" | Authority: working | Derives From: SWEBOK KA5, test pyramid

## Summary

web.dev's course treats test names as loose. A unit test, a component test, and an integration test are not defined tightly enough to override the Tier 2 pyramid. Use this page for the kinds of test the course adds around that pyramid: smoke, regression, visual, API, and the warning that a 100% coverage target produces shallow tests.

The page shows several shapes, including the pyramid and the trophy. Proportions stay on `test-pyramid.md`. The overview says how the trophy applies to browser UI only.

## Key Concepts

| Kind | Agent use |
|------|-----------|
| Unit | A pure function or a stateless transformation with no hidden I/O. Fast, and easy to over-use on code whose risk lives in its collaborators. |
| Component | One component with dependencies replaced or supplied. Ownership is clear. Fakes must stay honest. |
| Integration | A small group, sometimes against a real test database. One action, several observable effects. |
| Smoke | A very short check that the product is usable, such as login. Suitable for the default `test` script only when it stays fast. |
| Regression | The test that reproduced a bug, kept after the fix. |
| Visual | A screenshot of a component harness at more than one size, in a real browser. Failures from unrelated layout or from emoji rendering are expected to be noisy. A test that changes on every edit is too prescriptive. |
| End to end | A journey in a browser. Shrink it. Do not leave a new database row per run without a cleanup plan. Skip login with a test-only session when login is not the feature. |
| API | The contract across a boundary without booting both systems. Live third-party APIs are flaky. |
| Acceptance, chaos, failure, build | Manual acceptance of a user need. Random or hostile input. A simulated dependency failure. A check that build artifacts exist. |

Load testing is a production-capacity concern. It is not part of the unit suite this page describes.

Coverage on this page is a map of which lines one test executed, especially while writing an integration test. The page does not set a percentage. KA5 does, for owned unit-level code. Do not adopt "avoid 100%" as a reason to stop below the KA5 unit-level floor, and do not adopt 100% as a goal that adds empty tests.

## Agent Guidance

### Do

- Name the kind of test using the pyramid's definitions when the two conflict.
- Add a regression test for a fixed bug.
- Use a component harness for visual checks, not a full-site screenshot, unless the journey is the thing under test.

### Do Not

- Do not treat a visual diff as proof of behavior.
- Do not point an end-to-end test at a live third party.
- Do not quote this course's refusal of 100% coverage as the unit-level target.

## Checklist

- [ ] The test's level matches the pyramid, not a looser local name
- [ ] A bug fix added a regression test
- [ ] Visual tests target a harness and have an owner for unrelated diffs
- [ ] Coverage comments cite KA5 for unit-level code

## See Also

- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier3-working/typescript-frontend-testing/testing-trophy.md
- wiki/tier3-working/typescript-frontend-testing/webdev-what-to-test.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier2-core/testing-strategies/mutation-testing.md

## Source

Structured summary in `references/typescript-frontend-testing/webdev-testing-types.md`, captured 2026-12-03 from https://web.dev/learn/testing. © Google. Summary only. Later course modules were not fetched.
