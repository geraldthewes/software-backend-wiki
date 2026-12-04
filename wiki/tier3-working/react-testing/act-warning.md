# The act(...) Warning (Tier 3)

> **Tier 3** | Source: Kent C. Dodds, 2020-02-03 | Authority: working | Derives From: `wiki/tier3-working/react-testing/react-act.md`

## Summary

The warning "an update was not wrapped in act(...)" means the component updated when the test had stopped expecting updates. The usual fix is to assert the UI the async work changes. Wrapping a promise in `act` can hide the warning and still miss a deleted state update.

The post's sync `act` and its `react-dom/test-utils` import lose to React's current `act` page. Use `await act(async () => { ... })` from `@testing-library/react` when you must call it.

## Key Concepts

React wraps updates that start on its call stack, such as a click handler it invoked. It does not wrap a promise you awaited yourself, or a fake timer. Function components warn. Class components were left alone so existing tests would not all warn at once. The post treats that as a reason to write function components. New components in this wiki are functions for the reasons on the React production pages. The warning is a bonus, not the reason.

The post's submit example sets a pending status, awaits a prop, and sets fulfilled. A test that only checks the mock still passes if the fulfilled update is removed, and the saving text stays forever. `await waitForElementToBeRemoved(() => screen.queryByText(/saving/i))` requires the text to show up and then leave. `query*` is correct there because the element becomes absent. That assertion is the same for a class component and a function component.

When the async work has no visible result, the post returns a promise from the mock and awaits it inside `act`. Prefer a screen assertion whenever one exists. A warning that survives the async utilities means something is still updating after the test. Wait for that work.

| Source of the update | What to do |
|----------------------|------------|
| `user.click` / `user.type` | Nothing extra. They are wrapped. `await` them. |
| Text that appears or disappears | `find*` or `waitForElementToBeRemoved` |
| `jest.advanceTimersByTime` with no user-event | `await act(async () => { jest.advanceTimersByTime(ms) })` |
| user-event plus fake timers | `userEvent.setup({ advanceTimers })`. Do not also set `delay: null` |
| `result.current.increment()` from `renderHook` | `await act(async () => { result.current.increment() })` |
| A method from `useImperativeHandle` | The same `await act`. Reconsider the imperative handle |

The post switches fake timers in `beforeAll` and restores them in `afterAll`. The polling example's interval callback calls `setState` outside React's stack, which is why the advance needs `act`.

`useImperativeHandle` is a rare hook. The post says to doubt the choice and still shows how to wrap the call if the handle is the public API.

## Agent Guidance

### Do

- Treat the warning as a missing assertion.
- Wait until the saving state, the result text, or the error text is what the person sees.
- Wrap timer advances, hook setters, and imperative methods that React Testing Library did not call.

### Do Not

- Do not silence the warning with an `act` around a promise and skip the screen.
- Do not import `act` from `react-dom/test-utils`.
- Do not wrap `render` in `act` to make the warning go away. That is not where it comes from.

## Checklist

- [ ] An async UI test waits for the state the person can see
- [ ] Fake timers used with `user-event` pass `advanceTimers`
- [ ] A remaining `act` call is async, awaited, and outside the helpers

## See Also

- wiki/tier3-working/react-testing/overview.md
- wiki/tier3-working/react-testing/react-act.md
- wiki/tier3-working/react-testing/user-event.md
- wiki/tier3-working/react-testing/custom-hooks.md
- wiki/tier3-working/typescript-frontend-testing/rtl-common-mistakes.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/react-testing/act-warning.md`, captured 2026-12-03 from https://kentcdodds.com/blog/fix-the-not-wrapped-in-act-warning. © Kent C. Dodds. Summary only.
