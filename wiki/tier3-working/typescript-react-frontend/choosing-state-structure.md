# Choosing the State Structure (Tier 3)

> **Tier 3** | Source: React documentation, Choosing the State Structure (https://react.dev/learn/choosing-the-state-structure) | Authority: working

## Summary

State should be the smallest set of values that cannot disagree with each other. Group fields that always change together, represent status as one variable with legal states instead of booleans that can both be true, compute anything props or state already imply, store an id instead of a second copy of an object, and flatten trees that are painful to update. A worse shape can still be correct. These principles exist to make the wrong update hard to write.

This page is Tier 3. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction if they conflict. `wiki/tier1-sources/owasp/a03-injection.md` wins on untrusted HTML (`dangerouslySetInnerHTML` is not a waiver). Hiding UI is not authorization; `wiki/tier1-sources/owasp/a01-broken-access-control.md` wins. React's rules for what belongs in state win over a style guide. This page does not require a state library.

## Key Concepts

| Principle | Practical test |
| --- | --- |
| Group related state | If two variables are always updated in the same event, one object or array is safer. Also group when the count is not known in advance, such as custom form fields. Separate variables remain valid when they change independently. |
| No contradictions | `isSending` and `isSent` can both be true. One `status` of `typing`, `sending`, or `sent` cannot. Derive booleans from it during render if the JSX reads more clearly. |
| No redundant state | A full name is `first + last` during render. Do not set it again in both change handlers. |
| Do not mirror props | `useState(someProp)` copies the first render only. Later parent updates are ignored. Read the prop, or alias it with a constant. |
| Intentional initial value | Mirroring is allowed only when later updates must be ignored. Name the prop `initial` or `default` so that is obvious. |
| No duplication | Store `selectedId` and find the item during render. A stored object goes stale when the list item is edited. |
| Flat over deep | A nested place tree forces a copy of every ancestor to delete one node. Prefer a map from id to place, with `childIds` on each place. A delete updates the parent's id list and that parent entry in the map. |

Replacing an object in state with a partial object drops the missing fields. Copy the previous fields and override one, or split the fields into their own state variables. There is no in-place field update on the state object. That follows the purity rule: state is a snapshot.

You may keep a nested shape. Flat (the page also says normalized) is for when updates get verbose and when copies would duplicate data. Deleting a place can also remove it and its descendants from the map so they do not stay in memory. The page shows Immer (`useImmer`) as a shorter way to write that draft update. Immer is optional. Ephemeral UI, such as hover, can live in the child instead of the parent map.

## Agent Guidance

### Do

- Merge coordinates, or any pair that always moves together, into one state value. Split them if you often change one and the object update is the larger hazard.
- Use one status variable for a sequence of mutually exclusive phases. Compute labels from it during render.
- Keep selection as an id or an index. Find the record during render.
- Flatten a tree you must update often: id to record, child ids on the record, update the parent list and the map entry.
- Name a prop `initial` or `default` when state should capture only the first value.
- Leave hover and similar ephemeral flags in the component that displays them.

### Do Not

- Do not store a value you can calculate from props or other state. Do not mirror a live prop into `useState`.
- Do not keep two booleans that can form an impossible pair.
- Do not update one field of object state by passing a partial object.
- Do not require Immer, Redux, Zustand, or MobX. This page's mechanism is `useState` plus shape.
- Do not put an Effect in charge of keeping the duplicate copy in sync. Remove the duplicate.
- Do not treat a status flag that hides a form as an authorization decision.

## Checklist

- [ ] Variables that always update together are one piece of state, or the split is deliberate
- [ ] Impossible combinations cannot be represented
- [ ] No state field is derivable from props or other state
- [ ] Props are not copied into state unless the prop is an `initial` or `default` value
- [ ] Selections store an id or index, and the object is found during render
- [ ] Deep updates either flatten the map or are rare enough that nesting is still clear
- [ ] Object updates copy the untouched fields

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/owasp/a03-injection.md
- wiki/tier1-sources/owasp/a01-broken-access-control.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/typescript-react-frontend/thinking-in-react.md
- wiki/tier3-working/typescript-react-frontend/you-might-not-need-an-effect.md
- wiki/tier3-working/typescript-react-frontend/sharing-state.md
- wiki/tier3-working/typescript-react-frontend/react-typescript.md

## Source

React documentation, "Choosing the State Structure", https://react.dev/learn/choosing-the-state-structure. Captured 2026-12-03. License: CC BY 4.0, https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md. Structured summary: `references/typescript-react-frontend/choosing-state-structure.md`.
