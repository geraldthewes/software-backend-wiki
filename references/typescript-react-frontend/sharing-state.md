# Sharing State Between Components

> Captured: 2026-12-03 from https://react.dev/learn/sharing-state-between-components
> React documentation (react.dev). No byline or publication date on the page. Docs content is CC BY 4.0, stated in the react.dev repository README and in LICENSE-DOCS.md (https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md). Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-react-frontend/sharing-state.md` from this summary.

## What this source is

How to make two components change together. The mechanism is lifting state up: remove the state from both, put it in their closest common parent, and pass it down through props. The example is an accordion of two panels that should not be open at the same time. Challenges repeat the same move for two synced inputs and for a list filtered by a search box. The page points at Thinking in React for a larger example.

## Rules, grouped and paraphrased

### Lifting state in three steps

Each panel starts with its own `isActive` state. Opening one does not affect the other, because the states are independent.

To coordinate them:

1. Remove the state from the children. The parent passes `isActive` as a prop. The child no longer decides that value.
2. Find the closest common parent (`Accordion` in the example) and pass a hardcoded prop from it so you can see the control before wiring state. That parent is the source of truth because it sits above both and can set their props.
3. Add state to that parent and pass event handlers down. The stored value often changes shape when it moves. Two booleans would not enforce "only one open." The page stores `activeIndex` instead. Each panel receives `isActive` derived from the index, and an `onShow` handler that sets the index to that panel. The button calls `onShow`. The child cannot set the parent's state unless the parent passes a function that does.

Data still flows down. The handlers are how the child asks for a change. The page calls this explicit, as opposed to two-way binding.

### Controlled and uncontrolled

A component with the important information in local state is uncontrolled: the original panel, whose parent cannot force it open or closed. A component whose important information comes from props is controlled: the final panel, which the accordion fully specifies. Uncontrolled components need less configuration and are easier to drop in. They are less flexible when several must move together. Controlled components are maximally flexible and require the parent to pass the props that define their behavior. The labels are not strict. Most components mix local state and props. Decide which facts are controlled and which are not. The choice can be refactored later.

### Single source of truth

Many components have their own state. Some state lives near the leaves (the page names inputs). Some lives near the top. The page notes that client-side routing libraries usually store the current route in React state and pass it down by props. That is an observation about those libraries, not an instruction to add a router.

For each piece of state, one component owns it. That is the single source of truth. It does not mean all state lives in one component. Do not duplicate shared state in several components. Lift it to the common parent and pass it down to the children that need it. While the design is still moving, it is normal to move state down or back up.

### What the challenges add

Synced inputs: one text state and one change handler live in the parent and are passed to both fields. Filtering: the query state moves from the search box to the list's parent; the parent filters, then passes the filtered items down. The filter function itself is already given.

## Names the page uses

Lifting state up, closest common parent, source of truth, single source of truth, controlled component, uncontrolled component, `isActive`, `activeIndex`, `onShow`, props, event handler.

## What this source does not say

It does not mention context, and it does not mention Redux, Zustand, MobX, or any other store. Context is not an option on this page. It does not say every piece of state belongs in the root. It does not say uncontrolled components are wrong; they are the simpler default until coordination is required. It does not discuss Effects, fetching, or URL state except the routing aside above. Showing or hiding panel content is UI state. The page does not treat that as authorization, and it does not discuss untrusted HTML.

## Conflicts noticed

Agrees with Thinking in React step 4 and step 5 (common parent, props down, handlers down) and with the effects page's advice to lift when two states are being synchronized. The TypeScript guide shows `createContext` as a way to pass data without threading props. This page does not. The overview should not import context into this procedure, and should not read this page as a ban on context taught elsewhere. No global store is specified here.

## Source citation

React documentation, "Sharing State Between Components", https://react.dev/learn/sharing-state-between-components, captured 2026-12-03. License: CC BY 4.0, https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md
