# How to test custom React hooks

> Captured: 2026-12-03 from https://kentcdodds.com/blog/how-to-test-custom-react-hooks
> Kent C. Dodds, 2020-03-22. © Kent C. Dodds. All rights reserved.
> Structured summary. Not a reproduction. The useUndo reducer was not copied.

Read-only after ingest. Re-synthesize `wiki/tier3-working/react-testing/custom-hooks.md` from this summary.

## Which hooks

A hook extracted only to shorten a component is covered by that component's tests. This post is about a reusable hook, including one published to a registry.

## Do not call it as a plain function

A hook is not a pure function. Calling it from the test breaks the rules of hooks (`Invalid hook call`). Mocking `useState` or `useEffect` to make that call work throws away the confidence the test was for.

## Prefer a real component

Build the component a person would use, often the Storybook example. Render it. Click and type. Assert the text on the screen. The post's `useUndo` example does undo, redo, and a new value that clears the future. One test walks that use case. The post would choose this for `useUndo`.

The cost: a failure can be the example component rather than the hook, and one example may not cover every option, so you grow several examples. Examples are still useful in Storybook.

## A headless test component

The post's second step assigns the hook's return value onto an object from a component that renders `null`, then calls `set` and `undo` inside `act`. This reaches cases that are awkward to put in UI. It is more domain-specific as the hook grows (HTTP, rerender with new props).

## renderHook

`renderHook` from `@testing-library/react` is that helper, plus `rerender`, `unmount`, and async utilities. Read `result.current`. Wrap updates in `act`. The callback may call more than one hook. The post says the helper is worth it when the example component becomes the expensive part. For `useUndo` it still prefers the example component.
