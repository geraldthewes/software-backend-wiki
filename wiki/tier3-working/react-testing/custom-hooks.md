# Testing Custom React Hooks (Tier 3)

> **Tier 3** | Source: Kent C. Dodds, 2020-03-22 | Authority: working | Derives From: `wiki/tier3-working/react-testing/overview.md`

## Summary

A custom hook is tested by rendering something that calls it. A hook that only shortens a component is covered by that component's tests. A reusable or published hook gets an example component first and `renderHook` when the example cannot reach the case.

Calling the hook from the test, or mocking `useState` so that call works, is a broken test. The current `act` form is the async one on the React `act` page. The post's sync `act` is historical.

## Key Concepts

A direct call throws `Invalid hook call`. The three causes React names are a renderer version mismatch, a rules-of-hooks break, and two copies of React. A test file that imports a second React is a packaging bug, not a reason to mock the built-in hooks.

The post's order:

| Approach | When |
|----------|------|
| Render the example component and use `user-event` | The default, including `useUndo` in the post. The example is also a Storybook story. |
| A component that renders `null` and copies the hook result onto an object | The post's intermediate step. `renderHook` replaces it. |
| `renderHook(() => useHook(props))` | The example's UI is what fails, or one component cannot cover the hook's inputs. Also the API page's case: a library publishing the hook. |

`result.current` is the committed value. Updates go through `await act(async () => { result.current.set(value) })`. `rerender` checks a dependency change. `unmount` checks cleanup. The callback may call several hooks. `initialProps` behave as the API page describes.

A failure in the example component is a real failure. Fix the example or move that case to `renderHook`. Do not mock React to get a green test.

The `useUndo` reducer was not copied. The behavior the post tests is: undo and redo start disabled, setting a value pushes the past, undo and redo move along that history, and a new value after an undo drops the future.

## Agent Guidance

### Do

- Render an example component for an application hook.
- Use `renderHook` for a published hook and for a case the example cannot express.
- Await `act` around a returned setter.

### Do Not

- Do not call the hook in the test body.
- Do not mock `useState`, `useEffect`, or `useReducer`.
- Do not add a hook test for a hook that has no caller besides one component. Test the component.

## Checklist

- [ ] The hook runs inside a component or `renderHook`
- [ ] Setters and dispatched updates are inside `await act(async () => ...)`
- [ ] The assertion is the returned state or the example's visible text

## See Also

- wiki/tier3-working/react-testing/overview.md
- wiki/tier3-working/react-testing/rtl-api.md
- wiki/tier3-working/react-testing/react-act.md
- wiki/tier3-working/react-testing/act-warning.md
- wiki/tier3-working/typescript-react-frontend/rules-of-react.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/react-testing/custom-hooks.md`, captured 2026-12-03 from https://kentcdodds.com/blog/how-to-test-custom-react-hooks. © Kent C. Dodds. Summary only.
