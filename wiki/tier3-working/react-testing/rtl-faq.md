# React Testing Library FAQ (Tier 3)

> **Tier 3** | Source: Testing Library, React Testing Library FAQ | Authority: working | Derives From: `wiki/tier3-working/react-testing/overview.md`

## Summary

The FAQ answers the traps that show up once `render` is in place: React's tracking of `input.value`, error boundaries, the missing shallow renderer, snapshot diffs of a mutable node, the `act` warning, and how high in the tree to test. Its event samples use `fireEvent` and `container.firstChild`. Those samples lose to `screen` and `user-event` wherever user-event can express the interaction.

## Key Concepts

Setting `input.value = 'a'` and then dispatching `change` does nothing useful. React recorded the assignment, so the event looks unchanged. The value has to travel on the event. `user.type` and `user.clear` do that. The FAQ's text and checkbox samples are the older `fireEvent` form.

The FAQ says a `<select>` must use `fireEvent.change`. user-event's `selectOptions` is the interaction API that replaces that sentence. Pass the option's value or its text. A multi-select needs the `multiple` attribute.

| Situation | What to assert |
|-----------|----------------|
| Error boundary | The fallback is on the screen. If the boundary misses, `render` throws. |
| React 19 boundary log | `console.warn`. Pass `onCaughtError: () => {}` when the fallback is the assertion and the log is noise. |
| React 18 boundary log | `console.error`. `onCaughtError` is absent. Do not assert on the console string as the behavior. |
| Throw during render | `expect(() => render(<Thrower />)).toThrow(...)`. The same shape works with `renderHook`. |

Unit and integration tests are both in scope. There is no shallow render. Mock a child when it is slow or flaky, and keep the mock shaped like the real child. The page's case is an animation library. Mocking every child recreates shallow rendering. The guiding principles still say not to.

`snapshot-diff` ignores a mutation of the same DOM node. Clone with `cloneNode(true)` first. A jest-dom matcher is the assertion. The clone is only for a diff you already decided to keep.

An `act` warning after the test is an update you did not wait for. Wait with `find*` or `waitFor`. Mocking the async work so it never updates is the weaker option.

Test at the height a person actually uses. A component in a published library has the integrating developer as its user, so it gets its own test. The internal split of an application tree is not a reason to test every child. Extra levels are a cost, not a default.

The DOM Testing Library FAQ, the linked video, and the two posts named at the end of the level answer were not ingested.

## Agent Guidance

### Do

- Drive inputs with `user-event`.
- Assert the boundary fallback, not the console text.
- Test the screen a person uses. Test a library component on its own.

### Do Not

- Do not assign `.value` and synthesize `change`.
- Do not mock a child to avoid rendering it.
- Do not add a test per component only because the file exists.

## Checklist

- [ ] Text entry uses `user.type` or `user.clear`
- [ ] A select uses `user.selectOptions`
- [ ] An error boundary test expects the fallback
- [ ] A mock replaces a slow or flaky dependency and still behaves like it

## See Also

- wiki/tier3-working/react-testing/overview.md
- wiki/tier3-working/react-testing/user-event.md
- wiki/tier3-working/react-testing/act-warning.md
- wiki/tier3-working/typescript-frontend-testing/testing-implementation-details.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/react-testing/rtl-faq.md`, captured 2026-12-03 from https://testing-library.com/docs/react-testing-library/faq/. MIT. Summary only.
