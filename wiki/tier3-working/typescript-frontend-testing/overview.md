# TypeScript and Frontend Testing (Tier 3)

> **Tier 3** | Source: seventeen frontend and TypeScript testing documents in `references/typescript-frontend-testing/` | Authority: working | Derives From: SWEBOK KA5, `wiki/tier2-core/testing-strategies/`

## Summary

This page is the working guide for tests of TypeScript and browser UI. It reconciles seventeen sources captured on 2026-12-03: Testing Library's principles and query guide, four Kent C. Dodds posts, four pages of the web.dev testing course, two Vitest guides, the `tsd` README, Playwright's best practices, Cypress's best practices, Mock Service Worker's best-practice guides, and Storybook's interaction tests.

The sources agree on the shape of a UI test. Render the component. Find elements the way a person would. Act with a user-event helper that waits. Assert what the person can see. Mock the network at the HTTP boundary, and do not mock the component's own children unless those children are slow, flaky, or outside the behavior. A refactor that keeps the rendered behavior keeps the test.

SWEBOK KA5 and the Tier 2 testing pages win on test levels, coverage targets, properties, and mutation score. The testing trophy is advice about where browser-UI effort goes. It does not replace the pyramid for domain logic or for a backend service. Open a source page for that document's rule. Open this page when two of them disagree.

## Key Concepts

### Source map

| Page | Source | Read it for |
|------|--------|-------------|
| `wiki/tier3-working/typescript-frontend-testing/testing-library-principles.md` | Testing Library, guiding principles | DOM nodes, not component instances |
| `wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md` | Testing Library, about queries | `get` / `query` / `find`, role first, `screen` |
| `wiki/tier3-working/typescript-frontend-testing/write-tests.md` | Kent C. Dodds, 2019-07-13 | Write tests, stop before empty coverage, mock less |
| `wiki/tier3-working/typescript-frontend-testing/testing-trophy.md` | Kent C. Dodds, 2021-06-03 | Static, unit, integration, end to end, and their limits |
| `wiki/tier3-working/typescript-frontend-testing/rtl-common-mistakes.md` | Kent C. Dodds, 2020-05-04 | `screen`, `user-event`, `query*` only for absence |
| `wiki/tier3-working/typescript-frontend-testing/testing-implementation-details.md` | Kent C. Dodds, 2020-08-17 | Two users, false failures, no enzyme |
| `wiki/tier3-working/typescript-frontend-testing/webdev-testing-types.md` | web.dev, types of tests | Names are loose. Visual tests and smoke tests |
| `wiki/tier3-working/typescript-frontend-testing/webdev-what-to-test.md` | web.dev, what to test | Use cases, one goal per test, opaque box, bug-first TDD |
| `wiki/tier3-working/typescript-frontend-testing/webdev-component-testing.md` | web.dev, component testing | Vitest file names. The fetch stub is not the rule |
| `wiki/tier3-working/typescript-frontend-testing/webdev-static-analysis.md` | web.dev, static analysis | ESLint, `strict`, `noImplicitAny`, untrusted input |
| `wiki/tier3-working/typescript-frontend-testing/vitest-testing-in-practice.md` | Vitest guide | Contract, one behavior, fast-check, MSW, bug-first |
| `wiki/tier3-working/typescript-frontend-testing/vitest-testing-types.md` | Vitest guide | `*.test-d.ts`, `--typecheck`, `toExtend` |
| `wiki/tier3-working/typescript-frontend-testing/tsd.md` | tsd README | Public `.d.ts` checks. `expectType` is strict |
| `wiki/tier3-working/typescript-frontend-testing/playwright.md` | Playwright best practices | Role locators, web-first assertions, traces, isolation |
| `wiki/tier3-working/typescript-frontend-testing/cypress.md` | Cypress best practices | Secrets, no numeric wait, programmatic login |
| `wiki/tier3-working/typescript-frontend-testing/msw.md` | MSW best-practice guides | Happy-path handlers, `use`, reset, worker script |
| `wiki/tier3-working/typescript-frontend-testing/storybook-interaction-tests.md` | Storybook interaction tests | `play`, `canvas`, Vitest addon |

### Authority resolution

| Conflict | Winner | Rule an agent applies |
|----------|--------|------------------------|
| The trophy says spend most UI effort on integration and goodbye to the pyramid. The pyramid says about 70% unit, 20% integration, 10% end to end | Tier 2 pyramid for service and domain code. Trophy only for where browser-UI effort goes | Pure logic, parsers, and backend modules stay on the pyramid. A rendered component test is not a pyramid unit test. End-to-end stays a few critical journeys. Do not invert a service suite into browser tests |
| Kent says returns diminish much beyond 70% coverage, and he says he made that number up. web.dev says do not aim for 100%. Cypress's example app reports full coverage from end-to-end tests | KA5 | Owned unit-level code stays above 90% statement and above 80% branch. Do not add tests only to move a percentage. A heading-only render check is not that coverage. The 70% figure is not a gate |
| Cypress ranks `data-cy` as always best and role or text as "depends" | Testing Library, Playwright, and Storybook's priority note | Role, then label, then text, then the rest, then a test id. Use a data attribute in Cypress when the wording is not part of the contract. Do not add `data-cy` as the default in Testing Library or Playwright |
| web.dev's component sketch stubs `fetch`, uses `queryBy` to assert presence, and calls `element.click()` | Testing Library mistakes page, Vitest guide, MSW | Mock HTTP with MSW. `query*` only for absence. `find*` when the element appears later. `user-event` for clicks and typing |
| Enzyme `state`, `instance`, `find('ComponentName')`, and shallow rendering | Testing Library principles and the implementation-details post | New component tests render the DOM the user sees. Do not add enzyme |
| Kent's 2021 examples use Jest. web.dev, Vitest, and Storybook use Vitest | The runner the repository already has | A new UI suite uses Vitest. Do not migrate a Jest suite because this page exists. `jest-dom` matchers work under Vitest |
| Playwright's sample signs in through the form in `beforeEach`. Cypress says do not log in through the UI | Both, split by what is under test | One end-to-end test may walk the login form. Every other test restores a session programmatically or with Playwright storage state |
| Cypress allows many assertions in one end-to-end test. Vitest says one behavior per test | The layer | A unit or component test has one behavior. An end-to-end test covers one step of a journey and may contain several assertions. It does not walk checkout, payment, and confirmation in one test |
| `toMatchTypeOf` appears in older Vitest pages | Current Vitest type guide | Use `toExtend`. `expectType` in tsd and `toEqualTypeOf` are strict equality of types |
| Storybook's login sample uses `getByTestId` | The same page's priority list | Role and label first. The sample does not override the list |
| fast-check, Hypothesis, and rapid | All three | A TypeScript property uses fast-check. Hypothesis stays the Python tool. rapid stays the Go tool. None replaces the others |

### What one component test contains

Arrange props and providers in the test. Render. Query with `screen` in a Testing Library test, or with the story `canvas`. Prefer `getByRole('button', { name: /submit/i })`. Act with `userEvent`, and `await` it. Assert with a DOM matcher: `toBeDisabled`, `toHaveTextContent`, `toBeInTheDocument`. Use `queryByRole` only in `expect(...).not.toBeInTheDocument()`. Use `findByRole` when the element is not there yet.

`getByRole` already fails the test when the element is missing. An extra `toBeInTheDocument()` makes that assertion visible to a reader. Keep it.

A failure should name the behavior in the test name. The body does not need `// Arrange` comments.

### Layout

```text
src/formatPrice.ts
src/formatPrice.test.ts          # beside the source, or a single project-wide test directory
src/UserList.tsx
src/UserList.test.tsx            # component test, jsdom or Vitest browser mode
src/types.test-d.ts              # Vitest --typecheck, or tsd when the public .d.ts is the product
e2e/checkout.spec.ts             # Playwright, or Cypress if the repo already uses Cypress
src/mocks/handlers.ts            # MSW happy path
```

Integration and end-to-end tests are marked or live where the fast unit run can skip them. The unit tier does no real network and no real clock. A repository test against a real database stays an integration test, as `test-pyramid.md` already says.

## Agent Guidance

### Do

- Test the use case a person or a calling developer can see: rendered output, props, and the return value of a pure function.
- Query by role and accessible name. Set the native HTML so the role exists. Add ARIA only when the native element cannot express the widget.
- Mock HTTP with MSW. Keep happy-path handlers in one module. Override with `server.use` and call `server.resetHandlers()` after each test. Listen with `onUnhandledRequest: 'error'` in the test setup.
- Write the failing test that reproduces a bug before changing production code.
- Run TypeScript in `strict` mode and ESLint, including `eslint-plugin-testing-library` and `eslint-plugin-jest-dom`, with the suite.
- For a new browser journey, use Playwright: `getByRole`, `await expect(locator)`, a trace on the first CI retry, Linux CI, and only the browsers the config runs.
- Put type assertions in `*.test-d.ts` and run `vitest --typecheck`, or use `tsd` when the published `.d.ts` is what the package sells.
- Use fast-check for a TypeScript property of a pure function. Keep the property on the Tier 2 page's terms.

### Do Not

- Do not read component state, call instance methods, shallow-render, or find by component type name.
- Do not use `query*` to assert that something is present, and do not put a click or a snapshot inside `waitFor`.
- Do not stub `fetch` with `vi.stubGlobal` in a new test. Do not mock the unit under test.
- Do not drive a third-party site's UI. Do not put a secret in source or in `Cypress.expose`.
- Do not call `cy.wait` with a number, and do not assign a Cypress command to a `const`.
- Do not treat Kent's 70% figure, or a heading-only render test, as the coverage gate.
- Do not add `data-cy` as the default selector for Testing Library or Playwright.
- Do not lower the pyramid's unit share for domain logic because the trophy is wider in the middle.

## Checklist

- [ ] The test name states one behavior. A component test renders and queries by role or label
- [ ] `query*` is used only for absence. Async appearance uses `find*`
- [ ] Interactions use `user-event` or a Playwright locator action. Assertions use a DOM matcher or a web-first `expect`
- [ ] HTTP is mocked with MSW. Handlers reset between tests. An unhandled request fails the test
- [ ] The test does not read state, CSS classes, or component type names
- [ ] A bug fix started from a failing test
- [ ] End-to-end tests are isolated, do not log in through the UI unless login is the behavior, and do not wait a fixed number of milliseconds
- [ ] Secrets are read from the environment
- [ ] Type tests, if any, are `*.test-d.ts` and run under `vitest --typecheck` or `tsd`
- [ ] Owned unit-level coverage meets KA5. Tests were not added only to move the percentage
- [ ] ESLint testing plugins are on for Testing Library tests

## See Also

- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier2-core/testing-strategies/overview.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier2-core/testing-strategies/property-based-testing.md
- wiki/tier3-working/property-based-testing/libraries.md
- wiki/tier2-core/testing-strategies/mutation-testing.md
- wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md
- wiki/tier3-working/typescript-frontend-testing/playwright.md
- wiki/tier3-working/typescript-frontend-testing/msw.md
- wiki/tier3-working/checklists/testing-review.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/react-testing/overview.md

## Source

Structured summaries in `references/typescript-frontend-testing/` of the seventeen documents listed in `references/typescript-frontend-testing/SOURCE.txt`, captured 2026-12-03. Testing Library, Vitest, tsd, Cypress, MSW, and Storybook are used under their project licenses. Kent C. Dodds's posts are © Kent C. Dodds, summarized only. web.dev course pages are © Google, summarized only. Playwright documentation is © Microsoft, Apache-2.0.
