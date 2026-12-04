# React Strict Mode

> Captured: 2026-12-03 from https://react.dev/reference/react/StrictMode
> React documentation (react.dev). No byline or publication date on the page. Docs content is CC BY 4.0, stated in the react.dev repository README and in LICENSE-DOCS.md (https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md). Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-react-frontend/strict-mode.md` from this summary.

The reference was read through the deprecation section. Sandboxes were not copied. One linked legacy page (the full list of class methods that double-invoke) was not fetched.

## What this source is

`<StrictMode>` turns on extra development checks for the tree inside it. It takes no props. There is no opt-out for a descendant. If two teams disagree, they either agree to keep the wrapper or move it down so it covers less of the tree. The page recommends wrapping the whole app, especially a new one. If a framework calls `createRoot` for you, follow that framework's docs for how to turn Strict Mode on. The checks exist to find bugs that are already in the code but are hard to reproduce in production. They run only in development and do not affect the production build.

## Rules, grouped and paraphrased

### What turns on

In development, inside the wrapper:

- Components render an extra time to expose impure rendering.
- Effects run an extra setup-plus-cleanup cycle to expose missing cleanup.
- Ref callbacks run an extra setup-plus-cleanup cycle for the same reason.
- Deprecated APIs are warned about.

All four are development-only.

### Partial trees

You may wrap only part of the app. Components outside the wrapper are not checked. Descendants inside it are checked no matter how deep. If Strict Mode is not at the root, React enables only behaviors that can happen in production. The page's example: it will not re-run Effects an extra time on the initial mount, because child effects would then fire twice without the parent effects, which cannot happen in production.

### Double rendering

React assumes each component is a pure function: same props, state, and context, same JSX. Impure components are unpredictable. In development, Strict Mode calls some functions twice. The list on this page:

- The component function body, top-level logic only. Code inside event handlers is not included.
- Functions passed to `useState`, to state setters, to `useMemo`, or to `useReducer`.
- Some class methods. The page names `constructor`, `render`, and `shouldComponentUpdate`, and links to the legacy strict-mode article for the whole list. That legacy article was not read for this summary.

A pure function is unchanged by the extra call. An impure one, such as mutating the data it received, becomes obvious. The story-tray example pushes "Create Story" onto the `stories` prop. The bug is easy to miss until something causes another render (hover state in the example), which appends the item again. Strict Mode always performs that extra render call in development, so the duplicate shows up immediately. The fix copies the array and pushes into the copy. Fixing the Strict Mode failure also fixes the later production bug that appears once the component re-renders for another reason.

With React DevTools, `console.log` from the second render is slightly dimmed. A setting, off by default, can hide those logs.

### Extra Effect cycle

Normally React runs Effect setup on mount and cleanup on unmount, and cleanup-then-setup when dependencies change. In development, with Strict Mode, it also runs one extra setup-plus-cleanup cycle for every Effect. A chat connection whose Effect never returns a disconnect shows an active-connection count of 2 immediately, instead of waiting until a room switch leaks another connection. The fix returns a cleanup that disconnects. The development sequence is setup, cleanup, setup, not setup alone. The page points at the effects guide for how to handle the development double run. This extra cycle is not described as a production double connection.

### Extra ref-callback cycle

A callback ref's setup runs when the element is created and its cleanup when the element is removed. In development, Strict Mode adds one extra setup-plus-cleanup cycle. The page's list stores nodes in a ref and returns an empty cleanup, so the list grows, scroll targets break, and the leak exists in production even without Strict Mode. The empty cleanup is the bug. With Strict Mode the growth shows up immediately. After the cleanup removes the item it added, development logs show add, then remove back to empty, then add again. The page says that sequence is expected. The count stays at the real size, and the production leak is gone.

### Deprecations

As fetched, the only deprecated API listed is `UNSAFE_` class lifecycle methods, with `UNSAFE_componentWillMount` as the example, plus a link to the 2018 async-rendering migration note. The page says these APIs are mostly used by older class components and rarely appear in modern apps. No other deprecated name was in the fetched list.

## Names the page uses

`StrictMode`, development-only, double rendering, Effect setup and cleanup, callback ref, `createRoot`, `useState`, `useMemo`, `useReducer`, `UNSAFE_componentWillMount`.

## What this source does not say

It does not say production renders, Effects, or ref callbacks run twice. It does not say event handlers run twice. It does not say you should disable Strict Mode to silence a double log; the double call is the bug detector, and the impure work or missing cleanup is the bug. It does not document the full class-method list (that link was not read). It does not mention ESLint. It does not discuss authorization or untrusted HTML. Hiding a row is not an access-control check.

## Conflicts noticed

Keeping Components Pure says Strict Mode has no effect in production and that some frameworks enable it by default. This page agrees on production and tells you to check framework docs rather than claiming every framework turns it on. You Might Not Need an Effect relies on this page when it says a mount Effect runs twice in development and that development timings see two renders. The phrase "Strict Mode always calls your rendering function twice" sits in the development section and is qualified by the note that every check is development-only. The overview must not describe that double call as production behavior. A partial wrapper that is not at the root deliberately does not double-invoke Effects on the initial mount.

## Source citation

React documentation, "`<StrictMode>`", https://react.dev/reference/react/StrictMode, captured 2026-12-03. License: CC BY 4.0, https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md
