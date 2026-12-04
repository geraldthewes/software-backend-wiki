# Next.js testing

> Captured: 2026-12-03 from https://nextjs.org/docs/app/guides/testing
> Next.js documentation. The page says last updated 2026-02-03.
> Structured summary. Not a reproduction.
> The Cypress, Jest, Playwright, and Vitest setup guides linked from this page were not ingested.

Read-only after ingest. Re-synthesize `wiki/tier3-working/react-testing/nextjs-testing.md` from this summary.

The page is an overview of test types and of four tools. It does not contain setup steps.

| Type on this page | What the page says |
|-------------------|--------------------|
| Unit | One unit in isolation. In React, a function, a hook, or a component. |
| Component | A narrower unit test whose subject is a React component: render, props, and user events. |
| Integration | Several units together: components, hooks, and functions. |
| End to end | A user task in a browser-like, production-like environment. The example is a signup flow. |
| Snapshot | Save rendered output and compare later runs. A difference signals an unexpected behavior change. |

Async Server Components are new enough that some tools do not fully support them. Until they do, the page recommends end-to-end tests over unit tests for those components.

Linked guides, not fetched:

| Guide | Role the page assigns |
|-------|------------------------|
| Cypress | End-to-end and component testing |
| Jest | Unit and snapshot testing |
| Playwright | End-to-end testing |
| Vitest | Unit testing |
