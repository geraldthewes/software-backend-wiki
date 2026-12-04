# Thinking in React

> Captured: 2026-12-03 from https://react.dev/learn/thinking-in-react
> React documentation (react.dev). No byline or publication date on the page. Docs content is CC BY 4.0, stated in the react.dev repository README and in LICENSE-DOCS.md (https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md). Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-react-frontend/thinking-in-react.md` from this summary.

## What this source is

A tutorial that walks through one searchable product table and the order of decisions for building a React UI. The data is a JSON list of products (category, price, stocked, name). The screen is a search box, an in-stock checkbox, and a table grouped by category. The page says the same five steps are the usual process, then points at project setup and the Describing the UI section for syntax.

## Rules, grouped and paraphrased

### Step 1: Break the UI into a hierarchy

Draw boxes on the mockup and name them. Designers may already have names. Split the way you would split functions or objects: one concern per component, and split again if it grows (separation of concerns). A CSS-minded split asks what would deserve a class, knowing components are usually coarser. A design-minded split follows layers. If the JSON is well shaped, the UI often matches that shape: one component per piece of the data model.

The example names five components: `FilterableProductTable` (the whole app), `SearchBar` (input), `ProductTable` (filtered list), `ProductCategoryRow` (category heading), `ProductRow` (one product). The table header is left inside `ProductTable` because it sits in that list and is simple. If it grew (sorting is the example), it would become its own component. Nesting follows the mockup: `FilterableProductTable` contains `SearchBar` and `ProductTable`; `ProductTable` contains `ProductCategoryRow` and `ProductRow`.

### Step 2: Build a static version

Render the data model with components and props before adding interactivity. The static version is mostly typing; interactivity is mostly thinking. Do not use state here. State is only for data that changes over time. Either start at the top (`FilterableProductTable`) or at the bottom (`ProductRow`). Top-down is easier for small examples; bottom-up is easier on large projects. The top component receives the data model as a prop. Data flows down only. That is one-way data flow. The page's pitfall repeats: no state values yet.

### Step 3: Minimal but complete UI state

State is the smallest set of changing data the app must remember. Keep it DRY: store that set and compute the rest on demand. The shopping-list example stores the items, not a separate count; the count is the array length.

Four pieces of data appear in the example. Three tests decide what is not state: it stays unchanged over time; it arrives from a parent via props; or it can be computed from existing state or props (that last case is definitely not state). Applied here: the product list is a prop, so not state; the search text is state; the checkbox is state; the filtered list is computed from the list, the text, and the checkbox, so not state.

Props are arguments a parent passes to customize a child. State is the component's memory, changed in response to interaction. A parent often holds state and passes it down as props. They work together; they are not the same thing.

### Step 4: Where the state lives

For each piece of state: list every component that renders something from it; find their closest common parent; put the state in that parent, or in a component above it, or, if no existing component should own it, in a new component created only to hold the state and placed above the common parent. One-way data flow means ownership is not obvious until you do this.

Search text and the checkbox are used together, so they live together. `ProductTable` uses them to filter. `SearchBar` uses them to display the fields. Their common parent is `FilterableProductTable`, and that is where the page puts both `useState` values (text starts empty, checkbox starts false). Those values are passed to both children as props. Changing the initial text in `useState` updates both the field and the table, which shows the wiring. The form still does not accept typing: a `value` without `onChange` is read-only, and the page quotes the console error that says so.

### Step 5: Inverse data flow

Children deep in the tree must be able to change state owned by `FilterableProductTable`. React does not use two-way binding; the parent passes the update functions down. The page passes `setFilterText` and `setInStockOnly` as `onFilterTextChange` and `onInStockOnlyChange`. `SearchBar` calls them from the input and checkbox `onChange` handlers, reading `event.target.value` and `event.target.checked`. Until those handlers exist, the controlled `value` stays stuck on state that nothing sets. The page then points at the Adding Interactivity section for events and state updates.

## Names the page uses

`FilterableProductTable`, `SearchBar`, `ProductTable`, `ProductCategoryRow`, `ProductRow`, one-way data flow, inverse data flow, props, state, DRY, `useState`, controlled field (`value` plus `onChange`).

## What this source does not say

It does not mention context, a global store, Effects, or a data-fetch library. The JSON API is assumed to already exist; the page does not show how to load it. It does not say every header must be its own component, or that top-down is always right. It does not discuss authorization: hiding a row because `stocked` is false is display filtering, not access control. It does not discuss HTML injection.

## Conflicts noticed

Step 3 matches Choosing the State Structure (do not store what you can compute) and You Might Not Need an Effect (do not keep derived data in state). Step 4 matches Sharing State Between Components (lift to the common parent, pass data down, pass handlers down). No contradiction with those pages. This page does not offer context as an alternative to lifting.

## Source citation

React documentation, "Thinking in React", https://react.dev/learn/thinking-in-react, captured 2026-12-03. License: CC BY 4.0, https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md
