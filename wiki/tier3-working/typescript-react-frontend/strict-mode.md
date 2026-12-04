# React Strict Mode (Tier 3)

> **Tier 3** | Source: React documentation, `<StrictMode>` (https://react.dev/reference/react/StrictMode) | Authority: working

## Summary

`<StrictMode>` enables extra checks in development for the subtree it wraps. It takes no props. You cannot opt a descendant out; move the wrapper or keep it. The checks find impure render, missing Effect cleanup, missing ref-callback cleanup, and deprecated class lifecycles. They do not run in production and do not change the production build. A double render or a double Effect in development is the detector, not a production double invocation.

This page is Tier 3. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction if they conflict. `wiki/tier1-sources/owasp/a03-injection.md` wins on untrusted HTML (`dangerouslySetInnerHTML` is not a waiver). Hiding UI is not authorization; `wiki/tier1-sources/owasp/a01-broken-access-control.md` wins. React's description of these checks wins over a style guide that treats the extra development call as a bug in React or as production behavior.

## Key Concepts

Wrap the root when you call `createRoot`, especially in a new app. If a framework owns `createRoot`, follow its docs. Some frameworks enable Strict Mode by default; this page tells you to check rather than assuming all of them do. A wrapper in the middle of the tree checks only its descendants. If the wrapper is not the root, React turns on only behaviors that can happen in production. In particular it will not run an extra Effect cycle on the initial mount, because child effects would then fire twice without parent effects.

Development-only behaviors inside the wrapper:

| Check | What runs twice in development | What it finds |
| --- | --- | --- |
| Impure render | The component body (not event handlers); functions passed to `useState`, to setters, to `useMemo`, or to `useReducer`; some class methods | Mutations that only show up on the next render |
| Effects | One extra setup, then cleanup, then setup | Missing cleanup that leaks a subscription |
| Callback refs | One extra setup, then cleanup, then setup | A ref list or subscription that never removes what it added |
| Deprecations | Warning | `UNSAFE_` class lifecycles, for example `UNSAFE_componentWillMount` |

The class-method list on this page names `constructor`, `render`, and `shouldComponentUpdate`, and links to a legacy article for the rest. That legacy article was not read. Do not invent further method names.

The story-tray bug pushes into the `stories` prop. It looks fine until another render appends again. Strict Mode's extra development render shows the duplicate immediately. Copy the array, then push. Fixing the Strict Mode failure fixes the later production bug.

A chat Effect that connects and does not disconnect reports two connections under Strict Mode before any room change. Return a cleanup that disconnects. The development order is setup, cleanup, setup.

A callback ref that pushes a node and returns an empty cleanup leaks in production. Strict Mode makes the list grow immediately. Cleanup must remove the item it added. After the fix, development logs show add, remove, add. That sequence is expected. The count stays at the real size.

`console.log` from the second development render is dimmed in React DevTools. A setting, off by default, can hide it. Hiding the log does not fix the impurity.

The deprecation section, as fetched, lists only `UNSAFE_` class lifecycle methods. They are rare in modern function-component code. The page points at the 2018 async-rendering note for migrations.

## Agent Guidance

### Do

- Wrap the app root in `StrictMode` unless a framework already does.
- Treat a development-only double render as evidence of impurity. Make the render safe to run twice.
- Return Effect and ref-callback cleanups that undo setup. Confirm the development setup-cleanup-setup cycle does not leak.
- Keep event-handler work out of the "runs twice" mental model. This page does not double-invoke handlers.
- When Strict Mode covers only part of the tree, do not expect the extra initial Effect cycle unless the wrapper is at the root.

### Do Not

- Do not describe Strict Mode as double-rendering, double-fetching, or double-connecting in production.
- Do not remove `StrictMode` to silence a doubled log or a doubled dev request. Fix the missing cleanup or the mutation. For analytics that intentionally run on display, follow the effects guide's development note rather than deleting Strict Mode.
- Do not assume a non-root wrapper double-fires Effects on first mount.
- Do not opt out one child inside a Strict Mode tree. Move the boundary.
- Do not treat a warning-free tree as an authorization or injection review.

## Checklist

- [ ] The root render is wrapped in `StrictMode`, or the framework docs say it already is
- [ ] Render functions do not mutate props or other preexisting objects
- [ ] Every Effect that subscribes returns a cleanup
- [ ] Every callback ref that stores a node removes it in cleanup
- [ ] No code assumes the extra development cycle happens in production
- [ ] `UNSAFE_` class lifecycles are gone or migrated

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/owasp/a03-injection.md
- wiki/tier1-sources/owasp/a01-broken-access-control.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/typescript-react-frontend/keeping-components-pure.md
- wiki/tier3-working/typescript-react-frontend/rules-of-react.md
- wiki/tier3-working/typescript-react-frontend/you-might-not-need-an-effect.md

## Source

React documentation, "`<StrictMode>`", https://react.dev/reference/react/StrictMode. Captured 2026-12-03. License: CC BY 4.0, https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md. Structured summary: `references/typescript-react-frontend/strict-mode.md`. The legacy class-method list linked from that page was not read.
