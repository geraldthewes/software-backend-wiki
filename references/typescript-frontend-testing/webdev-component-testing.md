# web.dev — Component testing in practice

> Captured: 2026-12-03 from https://web.dev/learn/testing/get-started/component-testing
> © Google. Structured summary. Not a reproduction.
> The page says it is not a full tutorial. The component listing was not copied.
> Its fetch stub and queryBy-for-presence sketch lose to MSW and to Testing Library where they conflict.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-frontend-testing/webdev-component-testing.md` from this summary.

## What the page demonstrates

A React `UserList` loads users with `fetch` inside `useEffect`, renders rows through a child, and reports a choice through context. The interesting parts are the network, the child, and the context, not a counter. The runner is Vitest with JSDOM, so the test runs in Node. The file is `UserList.test.tsx`. Vitest's default include matches `.test.js` and similar names, including `.tsx`.

The page warns that a test which only checks that a heading rendered can be harmful. A later reader may think the component was tested.

## Techniques the page shows

- `vi.fn` plus `vi.stubGlobal('fetch', ...)` returns a resolved `json()` payload. `afterAll` calls `vi.unstubAllGlobals`. Without that, or the config equivalent, the stub leaks. The page says this breaks down once there are several requests or the code reads `Response.ok`, and it points at `vitest-fetch-mock` or Mock Service Worker.
- `vi.mock` of the child module replaces it with a function of the prop. The page says mocking every dependency does not scale. Prefer testable code.
- Render inside `UserContext.Provider` and pass a `vi.fn` as the choice callback. Assert `mock.calls`. Clicking without a provider can throw, or can hit a default the test does not control.
- The sketch uses `queryByText` and then `assert.isNotNull`, `waitFor` around another `queryByText`, and `element.click()`. Those details are the page's sketch, not the Testing Library query rules.

A test harness is the page's term for the substitute environment that stands in for production so the code can still be tested.

The checks the page wants from this component: the DOM reflects the network data, and a click invokes the callback with the id.
