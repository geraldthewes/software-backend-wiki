# Playwright Best Practices (Tier 3)

> **Tier 3** | Source: Playwright documentation, Best Practices | Authority: working | Derives From: SWEBOK KA5, test pyramid

## Summary

Playwright is the default end-to-end runner for a new browser suite in this wiki. Tests use the same user-facing locators as Testing Library, assertions that retry, and a browser context that does not leak cookies or storage into the next test. Traces on the first CI retry are the debugging artifact. Videos of every test are not.

A repository that already runs Cypress stays on Cypress. Do not migrate it because this page exists. Login through the form only in the test whose behavior is login. Other tests reuse storage state.

## Key Concepts

### Locators

`page.getByRole('button', { name: 'submit' })` is the locator to write. Chain and filter to narrow it: a list item that has text, then the button inside it. CSS and XPath locators break when a class changes. `codegen` and the VS Code extension suggest a locator and tighten it when several nodes match. They may suggest a test id. Prefer the role they also suggest.

### Assertions

`await expect(locator).toBeVisible()` retries until the condition holds or the timeout fires. `expect(await locator.isVisible()).toBe(true)` checks once. The `await` is on `expect`. `expect.soft` collects failures and fails the test at the end. Use it when one journey must report several independent checks. Do not use it to hide a broken step.

### Isolation and other people's servers

Each test gets its own storage. `beforeEach` may navigate or sign in. A setup project may sign in once and reuse the state. That is the form to use when login is not under test. Duplicate a short setup when sharing it would obscure the test.

Do not open a third-party site. Fulfill its URL with `page.route`. A database under test is a staging database the suite controls. Visual snapshots pin the operating system and the browser.

### CI

Configure Chromium, Firefox, and WebKit when the product claims those browsers. Install only those browsers on CI. Run Linux in CI. Shard with `--shard`. Run on each commit. Lint with `@typescript-eslint/no-floating-promises` so a missing `await` fails, and run `tsc --noEmit` on the tests.

Traces: the documented CI setting is the first retry, not every attempt. `npx playwright test --trace on` is for a local run. Debug locally with the VS Code extension or `--debug`, including `file.spec.ts:line`.

Tests in one file share a worker and run in order. `test.describe.configure({ mode: 'parallel' })` opts that file into parallel tests. Files already run in parallel.

Keep `@playwright/test` current so the bundled browsers match what people actually run.

## Agent Guidance

### Do

- Locate by role and name. Assert with `await expect(locator)`.
- Isolate storage. Reuse a signed-in state for tests that are not about signing in.
- Record a trace on the first CI retry. Install only the browsers the config uses.

### Do Not

- Do not use a CSS class as the locator.
- Do not assert `isVisible()` inside a one-shot `expect`.
- Do not drive a site the team does not control.
- Do not set traces to always-on in CI.
- Do not log in through the UI in every test.

## Checklist

- [ ] Locators are `getByRole` or another user-facing locator
- [ ] Assertions are web-first and awaited
- [ ] The test passes alone, with its own storage
- [ ] Third-party HTTP is fulfilled with `page.route` or is out of the test
- [ ] CI runs Linux, the declared browsers, and a trace on first retry
- [ ] Login through the form is limited to the login test

## See Also

- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md
- wiki/tier3-working/typescript-frontend-testing/cypress.md
- wiki/tier3-working/typescript-frontend-testing/testing-trophy.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/typescript-frontend-testing/playwright.md`, captured 2026-12-03 from https://playwright.dev/docs/best-practices. © Microsoft. Apache-2.0. Linked detail pages were not ingested.
