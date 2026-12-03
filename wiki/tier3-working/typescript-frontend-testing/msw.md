# Mock Service Worker Best Practices (Tier 3)

> **Tier 3** | Source: MSW best-practice guides | Authority: working | Derives From: test pyramid, Testing Library

## Summary

Mock Service Worker intercepts HTTP and returns the response the test described. Component tests and the browser use the same handlers. The happy path lives in one module. A single test prepends an error or a one-off response and then resets.

The hub URL returned no article body on the day of the ingest. This page records the guide pages under that section, plus the separate docs page "Avoid request assertions". It does not record handler APIs that were not in those captures. Prefer MSW over `vi.stubGlobal('fetch')`.

## Key Concepts

### Handlers

Export an array of handlers for successful responses. `setupServer(...handlers)` in Node tests, `setupWorker(...handlers)` in the browser. `server.use(...)` prepends. Those handlers win. `{ once: true }` consumes an override after one match.

The first handler that returns a response ends the search. Later handlers for the same request do not run. Order is left to right, overrides first. Do not edit the shared array during a test. Call `server.resetHandlers()` in `afterEach`.

Split a large surface by domain (`user`, `checkout`) and compose the arrays. A browser demo can select a scenario from a query parameter and spread those handlers in front of the happy path.

### Worker file

`npx msw init <public-dir> --save` writes `mockServiceWorker.js` and records `msw.workerDirectory` in `package.json`. Commit the script. `--save` regenerates it when the installed `msw` version changes. The client accepts a worker from the same major version. Keep them aligned anyway. `workerDirectory` may be a list in a monorepo.

### What the test asserts

The docs page on request assertions says not to assert that `fetch` was called with a given body as the default style. Encode the valid request in the handler: a missing field returns a 400, and the test asserts the error the UI shows. That is closer to production than a spy on the client.

`server.listen({ onUnhandledRequest: 'error' })` fails a test that calls a URL with no handler. Set that in the test setup so a new request cannot pass silently.

Mocking the network is not the same thing as a pyramid unit test. The component and its real children still run. The Tier 2 page still calls a test with a fake HTTP boundary something other than a pure unit test. Leave pure functions unmocked and unrouted.

## Agent Guidance

### Do

- Put the happy path in `handlers` and override per test with `server.use`.
- Reset handlers after each test.
- Fail on an unhandled request.
- Commit `mockServiceWorker.js` when the app uses MSW in the browser.
- Assert the UI consequence of a bad request.

### Do Not

- Do not stub `fetch` for a new component test.
- Do not mutate the shared handler array to describe one test's error.
- Do not assert the request shape when the handler can reject a bad request and the UI shows it.
- Do not treat an MSW test of a component as the unit tier of the pyramid.

## Checklist

- [ ] Happy-path handlers are shared. The test only adds overrides
- [ ] `resetHandlers` runs after the test
- [ ] Unhandled requests error
- [ ] The assertion is on the rendered result or on a returned domain value
- [ ] The worker script is committed if the browser integration is on

## See Also

- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/webdev-component-testing.md
- wiki/tier3-working/typescript-frontend-testing/testing-trophy.md
- wiki/tier3-working/typescript-frontend-testing/vitest-testing-in-practice.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/typescript-frontend-testing/msw.md`. Hub https://mswjs.io/guides/best-practices/ returned no body on 2026-12-03. Child guides and https://mswjs.io/docs/best-practices/avoid-request-assertions/ were captured as notes, not full copies. MSW is MIT.
