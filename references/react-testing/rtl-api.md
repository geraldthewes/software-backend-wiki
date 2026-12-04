# React Testing Library API

> Captured: 2026-12-03 from https://testing-library.com/docs/react-testing-library/api/
> Testing Library. MIT. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/react-testing/rtl-api.md` from this summary.

The package re-exports DOM Testing Library and adds the APIs below.

## render

`render(ui, options?)` renders into a `div` appended to `document.body`. Options are uncommon.

| Option | Behavior |
|--------|----------|
| `container` | Your element. It is not appended for you. Use it when the node cannot sit in a `div`, such as `tbody` inside a `table` you append yourself. |
| `baseElement` | Query root and `debug` root. Defaults to `container` when `container` is set, otherwise `document.body`. |
| `hydrate` | `true` uses `ReactDOM.hydrate`. For a server-rendered mount. |
| `legacyRoot` | React 18 and earlier only. `true` uses `ReactDOM.render` instead of `createRoot`. For an app that still renders the React 17 way. |
| `onCaughtError` | Same callback as `createRoot`. Error-boundary catches. |
| `onRecoverableError` | Same callback as `createRoot`. React recovered. |
| `wrapper` | Component rendered around `ui`. The setup page uses this for providers. |
| `queries` | Replaces the default query set unless you spread the defaults and add. |
| `reactStrictMode` | Wraps `ui` in `<StrictMode>`. Overrides the `configure` value for this call. |

The result binds the queries to `baseElement`, plus:

| Field | Use |
|-------|-----|
| `container` | The `div`. `container.firstChild` is the root element, or the first child of a fragment. The page says not to query through `container`. |
| `baseElement` | `document.body` by default. Portals render outside the container div and are still visible to the bound queries. |
| `debug` | `prettyDOM(baseElement)`. The page says to use `screen.debug` instead. |
| `rerender` | Same component, new props. The page would rather you test the parent that changes the props. |
| `unmount` | Remove the tree. For leaks and leftover listeners. |
| `asFragment` | A `DocumentFragment` without live bindings. The sample stores it, clicks, and snapshot-diffs. |

## cleanup

Unmounts trees from `render`. Automatic when the runner injects global `afterEach` (the page names mocha, Jest, and Jasmine). Otherwise call it yourself. The ava example uses `test.afterEach(cleanup)`. Skipping it leaks and makes tests order-dependent.

## act

Forwards to React's `act` when that React version has it. Import it from `@testing-library/react` rather than from `react`, for consistency.

## renderHook

Renders a tiny test component around the callback. The page says this is mostly for libraries that publish hooks, and that you should prefer `render` because the hook is not hidden behind the helper.

`result.current` is the latest committed return value. `rerender(newProps)` renders again. Calling `rerender()` with no props does not pass `initialProps`. `initialProps` are not forwarded to `wrapper`. Build a wrapper closure when the provider needs props. `unmount` unmounts the test component. `wrapper`, `reactStrictMode`, `onCaughtError`, and `onRecoverableError` match `render`.

## configure

`configure({reactStrictMode: true})` turns Strict Mode on for later renders. The default is `false`. A `render` or `renderHook` option overrides it for that call. Other keys are the DOM Testing Library configuration options. That page was not ingested.
