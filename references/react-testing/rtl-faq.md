# React Testing Library FAQ

> Captured: 2026-12-03 from https://testing-library.com/docs/react-testing-library/faq/
> Testing Library. MIT. Structured summary. Not a reproduction.
> The DOM Testing Library FAQ linked from this page was not ingested.

Read-only after ingest. Re-synthesize `wiki/tier3-working/react-testing/rtl-faq.md` from this summary.

## Input changes

Assigning `input.value` and then firing a change event does not work. React tracks assignments to `value`, so the change event looks like a no-op. Pass the value on the event. The page's samples use `fireEvent` and `container.firstChild`.

| Control | Sample on this page |
|---------|---------------------|
| Text input | `fireEvent.change(input, {target: {value: 'a'}})` |
| `<select>` | The page says drop-downs must use `fireEvent.change` |
| Checkbox and radio | `fireEvent.click` |

## Errors

Assert the error-boundary fallback. If the boundary does not catch, `render` throws and the test fails. React 18 logs `console.error` with an extended message. React 19 logs `console.warn`. To silence the React 19 warning, pass `onCaughtError: () => {}` to `render`. `onCaughtError` is not supported on React 18.

A component or hook that throws during render: `expect(() => render(<Thrower />)).toThrow('I throw')`, and the same with `renderHook`. `render`, `renderHook`, and `fireEvent` are already wrapped in `act`. React 19 warns unless the state update is wrapped in `act`.

## Unit tests and mocks

The page says unit and integration tests are both in scope. There is no shallow rendering. Mock a dependency with the runner's mock when a child is slow or flaky. The example is an animation library (`react-transition-group`) replaced so the test does not wait for the animation. The mock should still resemble the real child. The page says to avoid mocking components in general and points at the guiding principles.

## Snapshots

`snapshot-diff` sees one mutable DOM node and skips the diff. Clone with `container.cloneNode(true)` before and after the change.

## act warning

An update after the test finished. Prefer waiting with `waitFor` or a `find*` query. Mocking the async work so it does not update state is the second choice. The page prefers waiting.

## What level to test

Organize tests around what a person does, not around each component. A reusable library component has the developer as a user, so test that component. Otherwise the tree shape is an implementation detail, and testing every node causes the problems in "Avoid the Test User". Test high enough for a realistic interaction. Extra levels are a cost tradeoff. The linked video and the two Kent posts named here were not ingested.
