# Cypress — Best practices

> Captured: 2026-12-03 from https://docs.cypress.io/app/core-concepts/best-practices
> The fetch was truncated after the baseUrl section. Later sections of that URL were not captured.
> Structured summary. Not a reproduction.
> Cypress Cloud is a product. This summary does not require it.
> The data-* ranking on this page loses to Testing Library and Playwright when those tools are in use.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-frontend-testing/cypress.md` from this summary.

## Secrets

Do not hard-code secrets, and do not put them in `Cypress.expose()`. `cy.env(['apiKey'])` reads a sensitive value inside the command chain without placing it in page JavaScript. `Cypress.expose` is for public values: a feature flag, an API version, a label. Set secrets from the environment in `cypress.config` (`env: { apiKey: process.env.API_KEY }`) and from the CI secret store (`CYPRESS_API_KEY`). Do not commit `cypress.env.json` or `.env`. Request only the names the test uses.

## Isolation and login

Specs are independent and organized by feature and user flow, not by page files. Do not share page objects as the way to structure the suite. Do not log in through the UI for every test. Log in programmatically and control application state. The page points at Cypress logging-in recipes. One way to see a coupled test is to change `it` to `it.only`. If it fails alone, the setup belongs in `before` or `beforeEach`, or the steps belong in one test.

Do not visit or drive a site you do not control. `cy.request` may call a third-party API. `cy.session` caches a login. Social login is called out as a bad target: A/B tests, throttling, captchas, bot walls, and account bans. Prefer an identity provider you control via `cy.origin`, a stub, a programmatic token API, or `cy.request` against your own server's session. Email is checked through a local SMTP catcher, a test inbox API, or a server endpoint that reports the queued mail, not by opening a mailbox UI you do not control.

## Selectors

The page ranks selectors for a button that has id, class, name, role, text, and `data-cy`:

| Selector | Page's rank |
|----------|-------------|
| `cy.get('button')` | never |
| class | never |
| id | sparingly |
| `name` | sparingly |
| `cy.contains('Submit')` | depends |
| `cy.getByRole('button', { name: 'Submit' })` | depends |
| `cy.get('[data-cy=submit]')` | always, on this page |

`data-cy` (the Real World App uses `data-test` with `getBySel` and `getBySelLike`) is isolated from CSS and JS changes. Use `cy.contains` or a role query when a change to that text or accessible name should fail the test. Use a data attribute when the text may change and the test should not.

The page says Cypress uses Testing Library internally and endorses it when the test should fail if content or an accessible role is missing. `@testing-library/cypress` provides `findByRole` and the rest. `cy.getByRole` is built in. None of these is a complete accessibility test.

`eslint-plugin-cypress` includes `require-data-selectors` and `no-assigning-return-values`.

## Commands, waits, and hooks

Do not assign `cy.get` to a `const`. Commands are asynchronous. Store a subject with `.as('links')` and `cy.get('@links')`.

`cy.wait(number)` is an anti-pattern. `cy.request` and `cy.visit` already wait for their own completion. `cy.get` retries until an assertion passes. Wait on an aliased intercept: `cy.intercept(...).as('getUsers')` then `cy.wait('@getUsers')`. `no-unnecessary-waiting` flags a numeric wait.

Clean state in `before` or `beforeEach`, not in `after` or `afterEach`. An `after` hook does not run if the runner is refreshed mid-test. The page's phrase is that dangling state is useful for debugging.

Do not start the web server with `cy.task`. A task must exit. Start the server before Cypress, including in CI. Set `baseUrl` so `cy.visit('index.html')` is prefixed and tests can change host without editing every URL.

## How big an end-to-end test is

One assertion per `it` repeats the reset cost and reads like a unit test. Several assertions in one chain are normal. A test of thirty commands is common because commands themselves can fail. A single test that walks an entire checkout hides which step broke. Split by the signal the title should send, and reach each start state programmatically instead of through the UI.

The Real World App is Cypress's example of coverage across browsers, viewports, visual checks, API tests, and unit tests. That suite's coverage is the app's, not a target copied from this page.
