# Choosing the State Structure

> Captured: 2026-12-03 from https://react.dev/learn/choosing-the-state-structure
> React documentation (react.dev). No byline or publication date on the page. Docs content is CC BY 4.0, stated in the react.dev repository README and in LICENSE-DOCS.md (https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md). Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-react-frontend/choosing-state-structure.md` from this summary.

The principles, the five sections, the memory deep dive, and the recap were read. Challenge sandboxes repeat those rules (a color prop mirrored into state, redundant list fields, a selection stored as an object, multiple selection). They were not transcribed line by line.

## What this source is

Advice on how many state variables to use and what shape they should have. The goal is to make updates hard to get wrong. The page compares this to normalizing a database so pieces cannot disagree. A correct program is possible with a worse shape; these principles still apply.

## Rules, grouped and paraphrased

Five principles:

1. Group related state. If two or more variables always update together, consider one variable.
2. Avoid contradictions. Do not keep pieces that can disagree and represent an impossible combination.
3. Avoid redundant state. If props or existing state can produce the value during render, do not also store it.
4. Avoid duplication. The same data in several variables or in nested objects is hard to keep in sync.
5. Avoid deeply nested state. Deep trees are awkward to update. Prefer a flat shape when you can.

The page's paraphrase of the simplicity idea: make state as simple as it can be, but no simpler.

### Group related state

Separate coordinates and one position object are both valid. If the two values always change together, one object avoids updating only one of them. Also group into an object or array when you do not know how many pieces you will need, such as a form with custom fields.

If the state is an object, replacing it with a partial object drops the fields you did not copy. The page says you cannot update a single field without copying the others. Either copy the previous fields and override one, or split into separate variables. There is no "update one field in place" on the state object.

### Avoid contradictions

Two booleans, "sending" and "sent", can both be true if one update is forgotten. Replace them with one status that has three legal values: typing (the initial value), sending, and sent. Booleans derived from that status during render are ordinary constants, not more state, so they cannot drift.

### Avoid redundant state

A full name computed by also setting it inside both change handlers is redundant. Compute it during render from the two name fields. The handlers only set their own field. The next render sees the new full name.

Do not mirror a prop into state. `useState(messageColor)` copies the prop only on the first render. A later prop from the parent does not update that state. Read the prop. A local constant is fine if you only want a shorter name.

Mirroring is appropriate only when later prop updates must be ignored on purpose. Name that prop `initial` or `default` so the ignore is visible. The state then holds the first value only.

### Avoid duplication

Storing the selected item object and the items array duplicates the item. Editing the array entry does not change the object already stored as the selection, so the summary goes stale. You could also update the selection, but the page's fix is to stop duplicating: store the selected id, and find the item in the array during render. After the list updates, the find sees the new title. Only the id was essential state.

### Avoid deeply nested state

A tree of places, each holding its child places, forces a copy of every ancestor to delete one nested place. The page calls that verbose. Flatten it: each place holds child ids, and a map from id to place holds the records. That shape is what the page means by flat or normalized. A delete then updates two levels: the parent's child-id list without the removed id, and the root map with the updated parent. You may nest as deeply as you want; flat state is easier to update and avoids duplicated nested copies.

A further deep dive removes the deleted place and its descendants from the map so they do not stay in memory. That version uses Immer (`useImmer`) so the update can edit a draft. Immer is presented as a way to make the update shorter, not as a requirement. The page also says some nested state can move into the child instead. That fits ephemeral UI such as whether an item is hovered, which does not need to live in the parent.

### Recap

Merge variables that always update together. Choose values so impossible states cannot be represented. Shape state to make a mistaken update unlikely. Do not store redundant or duplicate data that you would have to synchronize. Do not put props into state unless you mean to ignore later updates. For selection, store an id or an index, not the object. If a nested update is painful, flatten.

## Names the page uses

Group related state, contradiction, redundant state, duplication, deeply nested state, normalized / flat state, `useState`, `initial` / `default` prop names, selected id, Immer, `useImmer`.

## What this source does not say

It does not require Immer or any state library. It does not say one state variable is always better than several; grouping is for values that change together or for an unknown count. It does not teach Effects, context, or fetching. It does not say a mirrored `initial` prop is wrong; it says the name must show that later values are ignored. It does not discuss authorization or untrusted HTML. Challenges were not fully transcribed; they illustrate the same principles.

## Conflicts noticed

Agrees with Thinking in React step 3 and with You Might Not Need an Effect: computable values are not state, and selection should store an id. The during-render adjustment on the effects page is a fallback this page would rather avoid by storing an id. No conflict with lifting state. This page does not mention context.

## Source citation

React documentation, "Choosing the State Structure", https://react.dev/learn/choosing-the-state-structure, captured 2026-12-03. License: CC BY 4.0, https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md
