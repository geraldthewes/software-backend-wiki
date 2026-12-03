# Cypress Best Practices (Tier 3)

> **Tier 3** | Source: Cypress documentation, Best practices | Authority: working | Derives From: SWEBOK KA5, test pyramid

## Summary

Use this page when the repository already runs Cypress. A new browser suite uses Playwright. The rules that still apply inside a Cypress suite are isolation, programmatic login, no numeric waits, no secrets in the browser, and a `baseUrl`.

The page ranks `data-cy` above role and text. That ranking loses to Testing Library and to Playwright when those tools are the runner. Inside Cypress, use `data-cy` or `data-test` when the wording is not part of the contract, and use `cy.contains` or `cy.getByRole` when a change to that text or accessible name should fail the test.

The fetched document was truncated after `baseUrl`. Later sections of the same URL are not recorded here. Cypress Cloud is a product on the page. This wiki does not require it.

## Key Concepts

### Secrets

`cy.env(['apiKey'])` reads a secret inside the command chain and does not place it on `window`. `Cypress.expose` is for a public flag or a version string. Set values from the process environment and from the CI secret store (`CYPRESS_API_KEY`). Do not commit `cypress.env.json`. Do not hard-code a token in a spec.

### Independence

A spec is organized by the user flow, not by a page object per screen. Change `it` to `it.only`. If the test fails alone, it depended on an earlier test. Move the setup to `beforeEach`, or combine steps that are one behavior.

Do not log in through the UI except in the test that is about login. The page points at recipes for programmatic login and `cy.session`. Do not visit a site you do not control. Social login is specifically discouraged: captchas, throttles, and bans. Call your own server with `cy.request`, or stub the identity provider. Check mail through an API or a local catcher, not through a mailbox UI.

### Selectors, commands, and waits

Do not assign `cy.get(...)` to a `const`. Alias with `.as()` and read it back with `cy.get('@name')`. Commands retry. `cy.wait(4000)` does not belong after `cy.visit`, `cy.request`, or `cy.get`. Wait for an aliased intercept: `cy.wait('@getUsers')`.

Clean state before the test. An `after` hook does not run if the runner reloads mid-test, so it is the wrong place for a logout the next test needs.

Set `baseUrl`. Visit a path, not an absolute localhost URL. Start the web server before Cypress. `cy.task` cannot host a server, because a task has to finish.

### Size

One assertion per `it` repeats a slow reset and reads like a unit test. Several assertions in one command chain are normal. A test that walks an entire checkout hides the step that failed. Split until the title names the step, and reach the start state with `cy.request` rather than by clicking through earlier steps.

The Real World App's full coverage is that application's result. It is not KA5's unit-level gate, and it does not replace branch coverage.

## Agent Guidance

### Do

- Keep each `it` able to pass with `.only`.
- Read secrets with `cy.env`. Set `baseUrl`.
- Wait on an alias or an assertion.
- Choose `data-*` or a role query based on whether the text is part of the contract.

### Do Not

- Do not add Cypress to a repository that has no browser suite yet. Use Playwright.
- Do not copy `data-cy` into Testing Library or Playwright tests as the default.
- Do not call `cy.wait` with a number.
- Do not put a password in `Cypress.expose` or in the spec.
- Do not require Cypress Cloud.

## Checklist

- [ ] The spec passes in isolation
- [ ] Login is programmatic unless the test is the login test
- [ ] No `cy.wait(<number>)` and no assigned command return values
- [ ] Secrets come from the environment
- [ ] `baseUrl` is set and the server is started outside Cypress
- [ ] The title names one step of the journey

## See Also

- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/playwright.md
- wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md
- wiki/tier3-working/typescript-frontend-testing/testing-trophy.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier1-sources/owasp/a02-cryptographic-failures.md

## Source

Structured summary in `references/typescript-frontend-testing/cypress.md`, captured 2026-12-03 from https://docs.cypress.io/app/core-concepts/best-practices. The fetch was truncated after the `baseUrl` section.
