# Playwright — Best Practices

> Captured: 2026-12-03 from https://playwright.dev/docs/best-practices
> © Microsoft. Apache-2.0. Structured summary. Not a reproduction.
> Linked pages (locators, trace viewer, CI, sharding) were not ingested.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-frontend-testing/playwright.md` from this summary.

## Philosophy

Test what the end user sees and does. Do not depend on a function name, on whether a value is an array, or on a CSS class.

Each test is isolated: its own storage, cookies, and data. `beforeEach` may open a URL or sign in so tests do not depend on each other. A little duplication is acceptable when it keeps a test readable. A setup project can log in once and reuse that state.

Do not test a third-party site or server. Stub its response with `page.route` and `route.fulfill`. If the suite uses a database, the data is under the test's control, on a staging environment that does not change. Visual tests pin the OS and the browser version.

## Locators and assertions

Prefer user-facing locators. `page.getByRole('button', { name: 'submit' })` is the example of a good locator. A CSS or XPath locator such as `button.buttonIcon.episode-actions-later` breaks when the class changes. Chain and filter: `getByRole('listitem').filter({ hasText: 'Product 2' }).getByRole('button', { name: 'Add to cart' })`.

`codegen` and the VS Code extension suggest locators, preferring role, text, and test id, and narrowing a locator that matches more than one element.

Web-first assertions retry. `await expect(page.getByText('welcome')).toBeVisible()` waits. `expect(await locator.isVisible()).toBe(true)` does not. The `await` belongs to `expect`, not inside it.

`expect.soft` records a failure and continues. The test fails at the end with the list.

## Debugging and CI

Locally, the VS Code extension or `npx playwright test --debug`, including `file.spec.ts:9 --debug`. On CI, use the trace viewer rather than videos and screenshots. The default the page describes is a trace on the first retry, not `trace: 'on'` for every test, because that is expensive. `npx playwright test --trace on` records locally. `show-report` opens the HTML report.

Tooling named on the page: VS Code extension, codegen, trace viewer, UI Mode, TypeScript via a `.ts` test file with no requirement that production code be TypeScript.

Projects in the config run Chromium, Firefox, and WebKit. Keep `@playwright/test` current so the bundled browsers stay current. Run on every commit and pull request. Linux is the CI OS. Shard with `--shard=1/3`. Install only the browsers you run (`npx playwright install chromium --with-deps`).

Lint tests with TypeScript and ESLint. `@typescript-eslint/no-floating-promises` catches a missing `await`. `tsc --noEmit` checks signatures on CI.

Tests in one file run in order in one worker. `test.describe.configure({ mode: 'parallel' })` runs those tests in parallel. The runner already parallelizes across files.
