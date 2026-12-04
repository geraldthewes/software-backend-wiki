# Fix the "not wrapped in act(...)" warning

> Captured: 2026-12-03 from https://kentcdodds.com/blog/fix-the-not-wrapped-in-act-warning
> Kent C. Dodds, 2020-02-03. © Kent C. Dodds. All rights reserved.
> Structured summary. Not a reproduction. Component listings were not copied.
> The post's sync `act(() => ...)` and its `react-dom/test-utils` import path predate the current React act page.

Read-only after ingest. Re-synthesize `wiki/tier3-working/react-testing/act-warning.md` from this summary.

## What the warning means

"An update to Component inside a test was not wrapped in act(...)." Something updated the component when the test was not expecting an update. The post's example is a submit handler that sets a pending status, awaits `updateUsername`, and then sets fulfilled. A test that only asserts the mock was called still passes if the fulfilled update is deleted, and the saving indicator never goes away. The warning appears for function components. The React team did not turn it on for class components, because existing class tests would have been flooded. The post treats that as a reason to prefer function components.

React wraps updates that happen on its own call stack, such as a click handler it invoked. It does not wrap a resolved promise you manage, or a fake timer. Those need `act`, or a React Testing Library async utility that already uses `act`.

## Preferred fix

Assert the UI that the async work changes. The post uses `await waitForElementToBeRemoved(() => screen.queryByText(/saving/i))`, which requires the saving text to appear and then disappear. The same assertion works for the class version and the function version.

If there is no visual change, the post shows a mock that returns a promise, then `await act(async () => { await promise })`. `act` may be imported from `react-dom/test-utils` or from `@testing-library/react`, which re-exports it. The post says this silences the warning and does not catch the missing `setState`. Prefer an assertion about the screen.

An `act` warning that remains after the async utilities usually means work is still happening after the test ended. Wait for it.

## Fake timers

A component that polls with `setInterval` updates state outside React's call stack. The post wraps `jest.advanceTimersByTime` in `act`. React Testing Library has no fake-timer helper. The post's `beforeAll` / `afterAll` switch to fake timers and back.

## Hooks and imperative handles

Calling a function returned from `renderHook` (`increment`) updates state outside React. Wrap that call in `act`. The post imports `act` from `@testing-library/react` and says that re-export comes from `react-test-renderer`.

`useImperativeHandle` methods called through a ref have the same shape. Wrap those calls in `act`. The post says to reconsider the hook, and still shows the wrapper.

Most tests should not call `act` directly. The async utilities cover the common case.
