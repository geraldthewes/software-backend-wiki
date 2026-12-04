# You Might Not Need an Effect (Tier 3)

> **Tier 3** | Source: React documentation, You Might Not Need an Effect (https://react.dev/learn/you-might-not-need-an-effect) | Authority: working

## Summary

An Effect synchronizes the component with a system outside React: a non-React widget, the network, or the browser DOM. It is not how you derive render data, respond to a click, reset a tree, or tell a parent that state changed. If render or an event handler can do the work, an Effect only adds a stale paint and a second pass. This page is the catalog of those mistakes and of the cases that still belong in an Effect.

This page is Tier 3. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction if they conflict. `wiki/tier1-sources/owasp/a03-injection.md` wins on untrusted HTML (`dangerouslySetInnerHTML` is not a waiver). Hiding UI is not authorization; `wiki/tier1-sources/owasp/a01-broken-access-control.md` wins. React's rule wins over a style guide that puts derived state or parent notifications in `useEffect`. Do not add a data library this page does not name. A framework's built-in data API is the efficient path the page prefers; an Effect with cleanup is the documented approach when you do not have one.

## Key Concepts

Two rejects up front. Do not transform data for rendering in an Effect. By the time it sets state, React has already committed a stale tree and will render again. Compute at the top of the component. Do not handle user events in an Effect. The Effect no longer knows which interaction happened. The buy POST and its notification go in the click handler.

Ask why the code runs. If it runs because the user sees the component, it is an Effect. If it runs because of a particular interaction, it is an event.

| Case | What to do instead |
| --- | --- |
| Derived value (`fullName` from two fields, a filtered list) | Calculate during render. Do not store it. |
| Expensive pure calculation | Still calculate during render. Add `useMemo` only when it is actually slow. The React Compiler may memoize this without a manual Hook. |
| Reset all state when an id prop changes | Split outer and inner. Pass the id as `key` on the inner component. State in that subtree resets. Callers still pass a normal prop. |
| Adjust one field when a prop changes | Prefer a key, or store an id and derive the object. The fallback is a guarded setState during render (below). |
| Same logic in several handlers | A plain function called from those handlers, not an Effect watching a flag. |
| POST caused by submit | The submit handler. A visit analytics POST stays in an Effect because display is the reason. |
| Chain of Effects that only set more state | Derive what you can. Apply the whole transition in the handler. State in a handler is a snapshot; bind the next value locally if later steps need it. |
| Chain that loads the next dropdown from the network | An Effect chain is appropriate. You cannot compute that in the handler. |
| Once per app load (storage, auth token) | Not a bare mount Effect: development runs it twice, and components should survive remount. Use a module flag inside the Effect, or run at module init in the browser from a root module or the entry. Do not put that work in arbitrary modules. |
| Tell the parent that internal state changed | Set local state and call `onChange` in the same handler so the updates batch. Better: lift the state and make the child controlled. |
| Child fetches, parent needs the data | Parent fetches and passes the data down. Do not push it up in an Effect. |
| External store (browser API, third-party data) | Prefer `useSyncExternalStore` (subscribe, client read, server read) inside a custom Hook. A manual subscribe Effect is described as common and not ideal. |
| Data that must match the current query while the screen is visible | An Effect, including when the query came from the URL rather than a keystroke. Ignore stale responses in cleanup. Prefer a framework's data API when you have one. |

`useMemo` runs during render, so the calculation must be pure. It does not speed the first render. It is rarely needed below thousands of objects. The page's timing hint is on the order of 1ms or more for the interaction, measured in a production build with CPU throttling, because Strict Mode double-renders in development and skews logs.

The during-render adjustment stores the previous prop and, if it differs, sets that and the adjusted field before returning. React discards the JSX and retries immediately, so children never see the stale value. Only this component's state may be set; another component's state errors. The comparison is required or the retry loops. DOM writes and timers still do not belong there. Most components should not use the pattern.

Fetching races: an older response can resolve last. Cleanup sets a flag the completion handler checks before storing results. Also plan for cache, server rendering, and waterfalls. Those are why a framework data API is more efficient than an Effect. Without a framework, a custom Hook with an ignore flag, plus loading and error state, keeps `useEffect` out of the leaves. The page says ecosystem Hooks exist and does not require a named one. A custom Hook is still less efficient than the framework mechanism and is easier to replace later.

A mount Effect that posts analytics runs twice in development. The page points at the synchronizing-with-effects article for that specific case. That double run is not production behavior.

## Agent Guidance

### Do

- Derive display data during render. Store the selected id, not a copy of the selected object, when the list can change.
- Reset a whole subtree with `key` when a prop means "this is a different thing."
- Put interaction work in the handler. Share it with a function, not an Effect.
- Keep an Effect when the reason is that the component is on screen: a widget subscription, a visit event, or results that must track a query.
- Clean up fetch Effects so a stale response cannot call the setter. Pass a stable subscribe function to `useSyncExternalStore`.
- Batch a child update and the parent notification in one event, or lift the state.

### Do Not

- Do not set state from an Effect to copy props, filter a list, or chain the next piece of state.
- Do not notify a parent from an Effect after render.
- Do not fetch in a child and send the payload up through an Effect.
- Do not use a mount Effect for once-per-process init without a guard. Do not treat the development double call as a production double fetch.
- Do not add React Query, SWR, or another cache library as a requirement. The page does not name them.
- Do not require manual `useMemo` when the calculation is cheap, or when the React Compiler is already memoizing it. Do not memoize an impure function.
- Do not widen setState-during-render past this component, past a real prop change, or into DOM and timers.
- Do not treat a conditional render as authorization.

## Checklist

- [ ] No Effect exists only to copy props or state into other state
- [ ] Filtered and formatted values are computed during render
- [ ] `useMemo` is reserved for a measured expensive pure calculation, or omitted because the compiler covers it
- [ ] A prop that means a new entity resets state with `key`, not with an Effect
- [ ] Clicks, submits, and notifications caused by those clicks run in handlers
- [ ] Parent and child are not kept in sync by an Effect; state is lifted or both updates happen in the event
- [ ] Network Effects ignore stale responses, or a framework data API owns the fetch
- [ ] External subscriptions use `useSyncExternalStore` rather than a hand-rolled store Effect
- [ ] App-wide init runs once per load and tolerates a remount

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/owasp/a03-injection.md
- wiki/tier1-sources/owasp/a01-broken-access-control.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/typescript-react-frontend/choosing-state-structure.md
- wiki/tier3-working/typescript-react-frontend/sharing-state.md
- wiki/tier3-working/typescript-react-frontend/rules-of-react.md
- wiki/tier3-working/typescript-react-frontend/strict-mode.md

## Source

React documentation, "You Might Not Need an Effect", https://react.dev/learn/you-might-not-need-an-effect. Captured 2026-12-03. License: CC BY 4.0, https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md. Structured summary: `references/typescript-react-frontend/you-might-not-need-an-effect.md`.
