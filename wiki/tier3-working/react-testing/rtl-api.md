# React Testing Library API (Tier 3)

> **Tier 3** | Source: Testing Library, React Testing Library API | Authority: working | Derives From: `wiki/tier3-working/react-testing/overview.md`

## Summary

`render` mounts into a `div` on `document.body` and returns queries bound to `baseElement`. Most tests pass no options and ignore the return value in favor of `screen`. The options that matter are `wrapper`, `reactStrictMode`, a custom `container` when the HTML parent cannot be a `div`, and `renderHook` for a published hook.

## Key Concepts

| Call | When |
|------|------|
| `render(ui)` | Default. Concurrent root (`createRoot`). |
| `render(ui, { wrapper })` | Providers. Build this once in `test-utils`. |
| `render(ui, { reactStrictMode: true })` | One test overrides the configured Strict Mode flag. |
| `render(ui, { container })` | The element cannot be a child of `div`, such as `tbody`. You append the container yourself. The library does not. |
| `render(ui, { hydrate: true })` | The test is the server-rendered hydrate path. |
| `render(ui, { legacyRoot: true })` | React 18 and earlier, and the app still uses `ReactDOM.render`. Not for a React 19 tree. |
| `rerender(next)` | Props change and the parent that would change them is outside this test. Prefer testing that parent when it is in the suite. |
| `unmount()` | The assertion is about leaving the page: a listener, a timer, a subscription. |
| `asFragment()` | A `DocumentFragment` with no live bindings, for a diff. A behavior matcher comes first. |
| `renderHook(fn)` | A library hook, or a case an example component cannot reach. Read `result.current`. |
| `configure({ reactStrictMode: true })` | Suite default. The library default is `false`. A new suite turns it on. |

`onCaughtError` and `onRecoverableError` match `createRoot`. React 19's extra boundary warning is silenced with `onCaughtError: () => {}`. That option does not exist on React 18.

`initialProps` are the hook's first props. `rerender()` with no arguments does not reuse them. They are not passed to `wrapper`. Close over provider props when the provider needs them.

`container.firstChild` is the root, or only the first child of a fragment. The API page tells you not to query from `container`. Portals render outside the container `div` and are still found by the bound queries and by `screen`. Use `screen.debug`, not the result's `debug`.

`cleanup` is automatic when the runner has a global `afterEach`. The API page names mocha, Jest, and Jasmine. Vitest is on the setup page. Skipping cleanup leaks and makes the next test see the previous tree.

`act` from this package forwards to React's `act`. Import it from here in a React Testing Library file.

## Agent Guidance

### Do

- Pass `wrapper` for context. Pass `container` only for an illegal `div` parent.
- Call `unmount` when the behavior under test is removal.

### Do Not

- Do not query with `container.querySelector` when `screen` can see the node.
- Do not set `legacyRoot` on a React 19 render.
- Do not reach for `renderHook` for a hook that only exists to shorten a component.

## Checklist

- [ ] Options are limited to a provider wrapper, Strict Mode, or a required parent element
- [ ] `renderHook` is reserved for a published hook or a case with no honest component

## See Also

- wiki/tier3-working/react-testing/overview.md
- wiki/tier3-working/react-testing/rtl-setup.md
- wiki/tier3-working/react-testing/custom-hooks.md
- wiki/tier3-working/react-testing/react-act.md
- wiki/tier3-working/typescript-react-frontend/strict-mode.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/react-testing/rtl-api.md`, captured 2026-12-03 from https://testing-library.com/docs/react-testing-library/api/. MIT. Summary only.
