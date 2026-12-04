# react-dom/test-utils Deprecation (Tier 3)

> **Tier 3** | Source: React documentation, react-dom/test-utils warnings | Authority: working | Derives From: `wiki/tier3-working/react-testing/overview.md`

## Summary

`react-dom/test-utils` is not an API for new tests. `act` moved to `react`. Every other export on this page has been removed. The replacement the page names is `@testing-library/react`.

## Key Concepts

| Removed call | What replaces it |
|--------------|------------------|
| `act` from `react-dom/test-utils` | `act` from `react`, or the re-export from `@testing-library/react` |
| `renderIntoDocument` | `render` from `@testing-library/react` |
| `Simulate` | The page says `fireEvent`. This wiki then prefers `user-event` when the interaction exists there. `fireEvent` dispatches a real event. `Simulate` called the handler synthetically |

Also removed, with no separate replacement text: `mockComponent`, `isElement`, `isElementOfType`, `isDOMComponent`, `isCompositeComponent`, `isCompositeComponentWithType`, `findAllInRenderedTree`, `scryRenderedDOMComponentsWithClass`, `findRenderedDOMComponentWithClass`, `scryRenderedDOMComponentsWithTag`, `findRenderedDOMComponentWithTag`, `scryRenderedComponentsWithType`, `findRenderedComponentWithType`.

Finding a component by type or class is the Enzyme habit the migration page drops. There is no new helper for it. Query the DOM.

## Agent Guidance

### Do

- Replace a `react-dom/test-utils` import in a file you are already editing.
- Render with React Testing Library.

### Do Not

- Do not add `react-dom/test-utils` to a new test.
- Do not reimplement `scryRenderedComponentsWithType` or `findRenderedDOMComponentWithClass`.

## Checklist

- [ ] The test file does not import `react-dom/test-utils`
- [ ] A ported `Simulate` click is `await user.click`

## See Also

- wiki/tier3-working/react-testing/overview.md
- wiki/tier3-working/react-testing/react-act.md
- wiki/tier3-working/react-testing/migrate-from-enzyme.md
- wiki/tier3-working/react-testing/user-event.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/react-testing/react-dom-test-utils.md`, captured 2026-12-03 from https://react.dev/warnings/react-dom-test-utils. Summary only.
