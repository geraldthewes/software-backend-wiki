# Sharing State Between Components (Tier 3)

> **Tier 3** | Source: React documentation, Sharing State Between Components (https://react.dev/learn/sharing-state-between-components) | Authority: working

## Summary

When two components must change together, delete the state from both, put one copy in their closest common parent, and pass the value and the event handlers down as props. That is lifting state up. The parent is the source of truth for that piece of state. The child that used to own the value becomes controlled. This page does not describe context or a global store. Those are not options here.

This page is Tier 3. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction if they conflict. `wiki/tier1-sources/owasp/a03-injection.md` wins on untrusted HTML (`dangerouslySetInnerHTML` is not a waiver). Hiding UI is not authorization; `wiki/tier1-sources/owasp/a01-broken-access-control.md` wins. An accordion panel that hides its paragraph is UI state, not an access check. React's lifting procedure wins over a style guide that reaches for a store to share two siblings.

## Key Concepts

Independent local state cannot coordinate. Two panels that each store `isActive` open and close alone. To keep only one open:

1. Remove the child's state. The parent passes `isActive`. The child no longer decides it.
2. Find the closest common parent and pass a hardcoded value first, so the control is visible before the state is wired. That parent can see both children, so it can be the source of truth.
3. Give the parent state and pass handlers down. The stored shape often changes. Two booleans do not enforce a single open panel. Store `activeIndex` instead. Each child receives a boolean derived from the index and an `onShow` that sets the index. The button calls `onShow`. The child cannot touch the parent's state except through a function the parent passed.

Data still flows down. The handlers are the inverse direction, and they are explicit. React does not two-way bind.

A component is uncontrolled when the important fact lives in its own state: the parent cannot force it. It is controlled when that fact comes from props: the parent fully specifies the behavior. Uncontrolled components need less configuration and are harder to coordinate. Controlled components are flexible and require the parent to pass the props. The words are not a type system. Most components mix both. Choose which facts are which. You can refactor later.

Each piece of state has one owning component. That is a single source of truth. It does not mean one store for the app. State may live near a leaf, such as an input, or near the root. The page notes that client routing libraries usually keep the current route in React state and pass it down. That is a description of those libraries, not an instruction to add one. Duplicated shared state gets lifted instead. Moving a value down or back up while you learn where it lives is normal.

The same three steps sync two text fields (one `text` and one handler in the parent) and connect a search box to a list (the query moves to the parent, which filters and passes the rows down).

The TypeScript guide shows how to type a context if you use one. It is not this procedure. Do not replace lifting with context because both move data. Lift when siblings must stay in agreement. Do not invent a global store.

## Agent Guidance

### Do

- Lift state to the closest common parent when two children must agree.
- Change the shape as you lift. Prefer one `activeIndex` over two flags that can both be true.
- Pass the current value and an event handler. Derive each child's boolean from the shared value.
- Leave a component uncontrolled when nothing else needs to coordinate that fact.
- Keep one owner per piece of state. Pass the value to whichever children render it.

### Do Not

- Do not duplicate the same fact in two components and try to sync them.
- Do not let the child set the parent's state except by calling a handler the parent passed.
- Do not introduce context, Redux, Zustand, or MobX from this page. It does not mention them.
- Do not lift every input to the root. Ownership stays at the lowest common parent that actually coordinates the value.
- Do not treat a collapsed panel as permission or as a security boundary.

## Checklist

- [ ] Coordinated children do not each own a copy of the shared fact
- [ ] The owner is the closest common parent, not an unrelated ancestor
- [ ] The lifted state cannot represent an illegal combination the UI forbids
- [ ] Children receive data and handlers as props
- [ ] Controlled versus uncontrolled is a choice about who specifies the important fact
- [ ] No store and no context were added only because two siblings share state

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/owasp/a03-injection.md
- wiki/tier1-sources/owasp/a01-broken-access-control.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/typescript-react-frontend/thinking-in-react.md
- wiki/tier3-working/typescript-react-frontend/choosing-state-structure.md
- wiki/tier3-working/typescript-react-frontend/you-might-not-need-an-effect.md
- wiki/tier3-working/typescript-react-frontend/react-typescript.md

## Source

React documentation, "Sharing State Between Components", https://react.dev/learn/sharing-state-between-components. Captured 2026-12-03. License: CC BY 4.0, https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md. Structured summary: `references/typescript-react-frontend/sharing-state.md`.
