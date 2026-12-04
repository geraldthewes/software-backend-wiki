# Test Isolation with React (Tier 3)

> **Tier 3** | Source: Kent C. Dodds, 2018-07-02 | Authority: working | Derives From: `wiki/tier3-working/react-testing/overview.md`

## Summary

Tests that share one mounted component pass only in order. Each test renders its own tree. A single use case may contain several assertions. The post's import of `@testing-library/jest-dom/extend-expect` and its `userEvent.click` without `setup()` or `await` are the 2018 API. The user-event page replaces them.

## Key Concepts

A render at module scope, reused by every `test`, hides a dependency on earlier clicks. Skipping one test breaks the later ones, and a single test cannot be run alone. `@testing-library/react` from version 9 unmounts in a way that makes that style fail on its own. The failure is useful.

`beforeEach` that renders a fresh tree restores isolation. React Testing Library unmounts afterward. The post accepts the extra time and relies on watch mode. It still wants the props visible in the test, so the preferred helper is a function the test calls: `renderCounter({ maxClicks: 4 })`. The helper returns the queries and the elements that test needs.

The last step in the post groups the increment, the disabled control, and the reset into one test named for the use case. Several assertions are the point. Split when the case is actually different, including edge cases. The failure output, including the code frame, identifies the assertion. The historical reason to keep one assertion per test was a poor failure, and the post says that reason is gone.

This does not merge unrelated journeys. Checkout and the account settings page stay in different tests. It also does not share mutable DOM between tests.

The Counter listings were not copied.

## Agent Guidance

### Do

- Render inside the test, or call a setup function at the start of the test.
- Name the test for the use case. Keep the assertions that make that case.

### Do Not

- Do not render at module scope for the whole file.
- Do not hide the props in `beforeEach` when the test is the only reader.
- Do not split one click-path into tests that depend on each other's side effects.

## Checklist

- [ ] Deleting one test leaves the others able to run
- [ ] Props are visible in the test that needs them
- [ ] Assertions in one test belong to one use case

## See Also

- wiki/tier3-working/react-testing/overview.md
- wiki/tier3-working/react-testing/user-event.md
- wiki/tier3-working/typescript-frontend-testing/write-tests.md
- wiki/tier3-working/typescript-frontend-testing/vitest-testing-in-practice.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/react-testing/test-isolation.md`, captured 2026-12-03 from https://kentcdodds.com/blog/test-isolation-with-react. © Kent C. Dodds. Summary only.
