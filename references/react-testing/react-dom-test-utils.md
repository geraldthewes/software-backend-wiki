# react-dom/test-utils deprecation

> Captured: 2026-12-03 from https://react.dev/warnings/react-dom-test-utils
> React documentation. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/react-testing/react-dom-test-utils.md` from this summary.

`act` from `react-dom/test-utils` is deprecated. Import `act` from `react`.

Every other `ReactDOMTestUtils` API has been removed. The page recommends migrating tests to `@testing-library/react`.

| Removed | Replacement on this page |
|---------|--------------------------|
| `renderIntoDocument` | `render` from `@testing-library/react` |
| `Simulate` | `fireEvent` from `@testing-library/react`. `fireEvent` dispatches a real event. It does not call the handler synthetically. |

Removed, with no separate replacement paragraph: `mockComponent`, `isElement`, `isElementOfType`, `isDOMComponent`, `isCompositeComponent`, `isCompositeComponentWithType`, `findAllInRenderedTree`, `scryRenderedDOMComponentsWithClass`, `findRenderedDOMComponentWithClass`, `scryRenderedDOMComponentsWithTag`, `findRenderedDOMComponentWithTag`, `scryRenderedComponentsWithType`, `findRenderedComponentWithType`, `renderIntoDocument`, `Simulate`.
