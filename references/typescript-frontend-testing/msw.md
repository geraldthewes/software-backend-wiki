# Mock Service Worker — best practices

> Captured: 2026-12-03.
> Hub: https://mswjs.io/guides/best-practices/
> The hub returned no article body (client-rendered index).
> This summary uses search snippets of the guide pages under that section:
> structuring handlers, network behavior overrides, managing the worker, dynamic mock scenarios.
> Also included, and labeled as a different URL: https://mswjs.io/docs/best-practices/avoid-request-assertions/
> Full mdx was not copied. MSW is MIT. Structured summary. Not a reproduction.
> Anything not in those snippets is not recorded here.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-frontend-testing/msw.md` from this summary.

## Happy path, then overrides

Keep one handlers module for the successful responses. Tests then override.

`server.use(...)` prepends handlers. They win over the handlers passed to `setupServer` or `setupWorker`. Call it after mocking has started, per test. `{ once: true }` on a handler applies once.

Do not mutate the initial handler list to describe a one-off case. Mutation makes the network harder to predict. The snippets say it can still be useful while developing in the browser.

`afterEach` calls `server.resetHandlers()` so the next test sees the happy path again.

Handlers may be split by domain (`user`, `checkout`) and composed. One request can match several handlers. The first that returns a response handles it. Later handlers for that request do not run. Order is left to right, and overrides are in front.

## Worker script

`npx msw init <PUBLIC_DIR> --save` writes `mockServiceWorker.js` and stores the directory in `package.json` under `msw.workerDirectory`. Commit that script. `--save` regenerates it when the `msw` dependency changes. The same major version of the client can use an older worker script. Keeping them together is still the recommendation. `workerDirectory` may be an array in a monorepo.

## Scenarios in the browser

A map of handler lists, chosen by a query parameter such as `?scenario=error`, is the snippet's way to switch mocks during a demo. Spread the scenario handlers before the happy-path handlers so they take precedence.

## Request assertions

The docs page "Avoid request assertions" (not the hub body) says the default is not to assert that a request happened. Describe the valid request in the handler. If the body is missing a field, return an error status. The UI assertion then fails. `server.listen({ onUnhandledRequest: 'error' })` throws when a request has no handler. Set that in the test setup.
