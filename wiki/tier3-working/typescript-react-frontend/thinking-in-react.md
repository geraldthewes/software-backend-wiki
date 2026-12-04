# Thinking in React (Tier 3)

> **Tier 3** | Source: React documentation, Thinking in React (https://react.dev/learn/thinking-in-react) | Authority: working

## Summary

Build a React UI in five steps: split the mockup into a component hierarchy that matches the data, render a static tree with props only, find the smallest set of state, put that state in the closest common parent (or above it), then pass update functions down so children can request changes. Data flows down. There is no two-way binding. Anything you can compute from props or state is not state.

This page is Tier 3. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction if they conflict. `wiki/tier1-sources/owasp/a03-injection.md` wins on untrusted HTML (`dangerouslySetInnerHTML` is not a waiver). Hiding UI is not authorization; `wiki/tier1-sources/owasp/a01-broken-access-control.md` wins. Filtering a product row because it is out of stock is display logic, not an access check. React's description of props, state, and one-way flow wins over a style guide.

## Key Concepts

The example screen is a product table with a text filter and an in-stock checkbox. The hierarchy is `FilterableProductTable`, then `SearchBar` and `ProductTable`, then `ProductCategoryRow` and `ProductRow`. A table header that is only labels stays inside `ProductTable`. If it grew complex, sorting is the page's example, it would become its own component. Split by concern, the way you would split a function. Components are usually coarser than CSS classes. Well-shaped JSON often has the same shape as the tree.

| Step | Decision |
| --- | --- |
| 1. Hierarchy | Name a component per piece of the mockup and of the data model. Nest the way the mockup nests. |
| 2. Static render | Props only. No state. Top-down on a small screen, bottom-up on a large one. The root receives the data model. |
| 3. Minimal state | Not state if it never changes, if it arrives as props, or if it can be computed. The filtered list is computed. Search text and the checkbox are state. |
| 4. Ownership | For each state value, find every component that renders from it, then their closest common parent. Store it there, or higher, or in a new parent created only to hold it. |
| 5. Inverse flow | Pass the current values down and pass the setters down under `on*` names. A controlled input needs both `value` and `onChange`. Without `onChange`, React keeps the field read-only. |

Props are arguments that customize a child. State is the component's memory. A parent often holds state and passes it as props. That is still one-way data flow. The child does not write the parent's variables; it calls a function the parent provided.

## Agent Guidance

### Do

- Identify components from the mockup and the data shape before writing state.
- Ship a static props-only tree first. Add `useState` only for values that change over time and cannot be computed.
- Keep the search text and the checkbox (or any pair that is always used together) in the common parent that both the field and the list need.
- Pass `onFilterTextChange` / `onInStockOnlyChange` style callbacks so the input and checkbox update that parent. Read `event.target.value` and `event.target.checked` in the handler.
- Compute the filtered rows during render of the table.

### Do Not

- Do not put the product list in state when it is already a prop, or put the filtered list in state when the filter inputs are enough to compute it.
- Do not add state while the screen is still static.
- Do not expect two-way binding. A `value` without a handler will not track typing.
- Do not invent a global store or context for this screen. This page's mechanism is the common parent.
- Do not treat "in stock" filtering as authorization. The server still has to enforce who may see or change a product.

## Checklist

- [ ] Each component has one concern, and the tree matches the data
- [ ] The first version renders from props and contains no state
- [ ] Every state field fails all three "not state" tests: unchanged, passed in, or computable
- [ ] Each state value has one owner: the common parent, a component above it, or a new parent
- [ ] Children that must change that state receive an event handler, not the setter's variable
- [ ] Controlled fields set both `value` and `onChange`

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/owasp/a03-injection.md
- wiki/tier1-sources/owasp/a01-broken-access-control.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/typescript-react-frontend/choosing-state-structure.md
- wiki/tier3-working/typescript-react-frontend/sharing-state.md
- wiki/tier3-working/typescript-react-frontend/you-might-not-need-an-effect.md

## Source

React documentation, "Thinking in React", https://react.dev/learn/thinking-in-react. Captured 2026-12-03. License: CC BY 4.0, https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md. Structured summary: `references/typescript-react-frontend/thinking-in-react.md`.
