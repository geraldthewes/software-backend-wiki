# Next.js Testing (Tier 3)

> **Tier 3** | Source: Next.js documentation, Testing | Authority: working | Derives From: `wiki/tier3-working/react-testing/overview.md`

## Summary

The Next.js testing page names the test types and four tools. It does not contain setup. The instruction that changes a React suite is about async Server Components: when the unit-level tool cannot render them, test them end to end.

The Cypress, Jest, Playwright, and Vitest guides linked from the page were not ingested. Runner choice stays on the frontend testing pages.

## Key Concepts

| Term on the page | How this wiki reads it |
|------------------|------------------------|
| Unit, including a component or a hook | A loose name. Pyramid levels stay on the Tier 2 page. A rendered component test is still a component test. |
| Component | Render, props, and user events. That is React Testing Library. |
| Integration | Several units together. Still not a reason to invert a service suite into browser tests. |
| End to end | A task in a production-like browser. Playwright for a new suite. |
| Snapshot | A saved render compared later. A jest-dom assertion of the behavior comes first. A snapshot does not replace it. |

Async Server Components are new enough that some tools do not fully support them. The page says to prefer an end-to-end test over a unit test for those components until the tool catches up. A client component keeps the React Testing Library test.

The page assigns Cypress to end-to-end and component testing, Jest to unit and snapshot testing, Playwright to end-to-end testing, and Vitest to unit testing. A new client suite still uses Vitest. A new browser journey still uses Playwright. Cypress remains where the repository already uses it. Jest remains where the repository already uses it. Those choices are the frontend testing overview, and this page does not reopen them.

## Agent Guidance

### Do

- Cover an async Server Component with a Playwright journey.
- Cover a client component with Vitest and React Testing Library.

### Do Not

- Do not force an async Server Component through `render` when the runner cannot support it.
- Do not add Jest or Cypress because this overview lists them.
- Do not treat the page's unit-test wording as a new coverage gate.

## Checklist

- [ ] Async Server Components in the change have an end-to-end test
- [ ] Client components use `render`, `screen`, and `user-event`
- [ ] No new runner was added from this page's tool list

## See Also

- wiki/tier3-working/react-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/playwright.md
- wiki/tier3-working/typescript-frontend-testing/vitest-testing-in-practice.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/react-testing/nextjs-testing.md`, captured 2026-12-03 from https://nextjs.org/docs/app/guides/testing. The page reports last updated 2026-02-03. Summary only. Linked setup guides were not ingested.
