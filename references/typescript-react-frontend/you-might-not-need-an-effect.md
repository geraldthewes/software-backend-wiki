# You Might Not Need an Effect

> Captured: 2026-12-03 from https://react.dev/learn/you-might-not-need-an-effect
> React documentation (react.dev). No byline or publication date on the page. Docs content is CC BY 4.0, stated in the react.dev repository README and in LICENSE-DOCS.md (https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md). Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-react-frontend/you-might-not-need-an-effect.md` from this summary.

The article body and recap were read in full. The four challenges (transform data, cache a calculation, reset state, submit a form) restate those sections. Their solution text was checked for the submit challenge; the other challenge sandboxes were not transcribed line by line. They do not add a fifth rule.

## What this source is

Guidance for deleting Effects that only redo work React already does during render or in an event. An Effect is an escape hatch to synchronize with something outside React: a non-React widget, the network, or the browser DOM. If no external system is involved, an Effect is the wrong tool. Removing those Effects makes the code easier to follow, faster, and less likely to get state out of sync.

## Rules, grouped and paraphrased

### Two cases that never need an Effect

Do not use an Effect to transform data for rendering. An Effect that immediately sets state runs only after render and commit, then starts another render. Transform at the top level of the component so the calculation re-runs when props or state change.

Do not use an Effect to handle a user event. By the time the Effect runs, the code no longer knows which interaction happened. The buy-button example (a POST and a notification) belongs in that button's event handler.

Effects are for synchronization with an external system. The page's examples are a jQuery widget kept in sync with React state, and search results kept in sync with the current query. It says modern frameworks provide more efficient built-in data fetching than writing Effects in components. It does not name a client cache library and does not say an Effect is forbidden for fetching.

### Deriving state from props or state

Do not store `fullName` and set it from an Effect when `firstName` or `lastName` change. That renders once with a stale name, then again. Compute `fullName` during render. The page points at Choosing the State Structure and at Thinking in React step 3: if it can be calculated, it is not state. Benefits claimed: no cascading update, less code, no variables drifting apart.

### Caching an expensive calculation

Same mistake: storing `visibleTodos` and setting them from an Effect when `todos` or `filter` change. Compute during render. If `getFilteredTodos` is slow or the list is large, and unrelated state such as a draft todo would otherwise redo the work, wrap the pure calculation in `useMemo` with those dependencies. `useMemo` remembers the previous result when the dependencies are unchanged and recomputes when they change. It does not make the first render faster. The function runs during render, so it must be pure.

The page says the React Compiler can memoize expensive calculations automatically and often removes the need to write `useMemo` by hand. It does not say to delete `useMemo` from code the compiler is not running.

A calculation is probably not expensive unless it creates or loops over thousands of objects. To check, time it around the interaction. The page's rule of thumb is that about 1ms or more of logged time may be worth memoizing, then compare with `useMemo`. The developer's machine is faster than users' machines; throttle CPU. Development timings are skewed, including by Strict Mode rendering twice, so measure a production build on a device like the users'.

### Resetting all state when a prop changes

An Effect that clears `comment` when `userId` changes renders the stale comment first, and it has to be repeated for every nested stateful component. Instead, split an outer and an inner component and pass `userId` as the `key` of the inner one. React normally keeps state when the same component renders in the same place. A new key tells React these are different components that must not share state: it recreates the DOM and resets state for that subtree. Callers of the outer component still pass `userId` as a normal prop. The key is an implementation detail of the outer component.

### Adjusting some state when a prop changes

An Effect that nulls `selection` whenever `items` changes has the same stale-render cost. Prefer deleting the Effect. The page shows a pattern that stores the previous `items` in state and, during render, if the prop differs, updates both the previous value and the selection. React then throws away the returned JSX and retries immediately, before rendering children or touching the DOM, so children never see the stale selection. Only the same component's state may be updated during render; updating another component errors. The inequality check is required to avoid a loop. Other side effects (DOM, timeouts) still belong in handlers or Effects.

The page says most components should not use this pattern. Adjusting state from other state or props is hard to follow. First try a key reset, or calculate during render. The preferred selection model stores the selected id and finds the item during render, so a missing id simply yields no selection and there is nothing to reset. That behavior differs: edits that keep the id selected stay selected. The page calls that better.

### Events, including shared handlers and POST requests

A notification that runs from an Effect because `product.isInCart` became true also runs on load if the cart was already saved, and on every refresh. Ask why the code runs. Effects are for code that runs because the component was displayed. The notification runs because a button was pressed, so it belongs in a function called from both the buy and checkout handlers.

A form that posts an analytics visit on mount keeps that in an Effect: the reason is that the form was shown. The page notes this fires twice in development and points at the synchronizing-with-effects page for that case. A POST to register that is staged through state and sent from an Effect is the wrong shape. Send it from the submit handler. The user's test is: a particular interaction goes in the handler; the user seeing the component goes in the Effect.

The submit challenge repeats this. Showing a thank-you view is not the reason to send the message. Send from the submit handler. The page notes that the Effect version would also send if the thank-you view were the initial state.

### Chains of Effects

Do not chain Effects that only set the next piece of state so the following Effect can run. Each set re-renders the tree. The chain also refires if you later restore an old value, which fights a history view. Calculate what you can during render (the page derives "game over" from the round). Apply the rest of the transition in the event handler. Inside a handler, state is a snapshot: after scheduling an update, the variable still holds the value from the click. Compute the next value in a local binding if later steps need it.

A chain of Effects is appropriate when you are synchronizing with the network and cannot compute the next state in the handler. The example is dropdowns whose options come from the network based on the previous selection.

### Initializing the application

An empty-deps Effect in the root that loads storage and checks an auth token is the wrong place for logic that must run once per app load. In development it runs twice. Components, including `App`, should survive remounting. Even if production never remounts the root, the same constraint makes the code movable.

For once per app load, the page shows a module-level flag checked inside the Effect so the body runs only the first time. It also shows running that work at module initialization, guarded so it runs in the browser, before the app renders. Top-level module code runs once on import even if the component never renders. Do not use that pattern widely; keep app-wide init in a root module or the entry point so imports stay cheap and unsurprising.

### Notifying a parent

Do not call a parent's `onChange` from an Effect after internal state updates. The child paints, then the Effect updates the parent, which is a second pass, and the parent hears the change late. Update the child's state and call `onChange` in the same handler so React can batch them into one render. A still better option is to delete the internal state and let the parent own the value (a controlled component). The page points at lifting state. Whenever two state variables are being kept in sync, prefer lifting.

### Passing fetched data to a parent

Do not fetch in the child and push the result to the parent in an Effect. Data then flows upward and is hard to trace. If both need the data, the parent fetches and passes it down.

### Subscribing to an external store

Browser or third-party data can change without React knowing, so the component must subscribe. An Effect that listens, copies the value into state, and unsubscribes on cleanup is described as common but not ideal. The page says to delete that Effect and use `useSyncExternalStore` with three pieces: a subscribe function that returns an unsubscribe, a client read, and a server read for the initial HTML when the API does not exist on the server. React will not resubscribe while the same subscribe function is passed. Wrap that in a custom Hook. The page does not name a client state library.

### Fetching data

A search Effect that loads results for the current query and page should stay an Effect. It is not the keystroke that matters: the query may come from the URL, and Back/Forward can change it without an input event. While the component is visible, results should stay synchronized with the network for that query and page. The page says you do not move this fetch into an event handler.

The naive Effect has a race: slower responses for older queries can arrive last and overwrite newer results. Cleanup must ignore stale responses. The page's pattern is a local `ignore` flag set in the cleanup, checked before `setState`.

Fetching still needs caching so Back is instant, server fetching so the first HTML is not a spinner, and avoidance of waterfalls so a child does not wait for every parent. The page says these problems are not React-specific and are why modern frameworks' built-in data fetching is more efficient than Effects. If there is no framework and you do not want to build one, extract the Effect into a custom Hook so components stop calling `useEffect` directly. Add loading and error handling. A custom Hook alone is still less efficient than a framework mechanism, but it is easier to replace later. The page says many ecosystem solutions exist. It does not require any named library. Fewer raw `useEffect` calls is the maintainability goal.

### Recap lines that are rules

Calculate during render instead of an Effect. Cache expensive work with `useMemo`, not an Effect. Reset a whole tree with a different `key`. Reset one piece of state on a prop change by setting state during rendering, after you have rejected a key or a calculation. Code that runs because the component was displayed belongs in an Effect; the rest belongs in events. Update several components during one event. If two components' state must stay in sync, lift it. Fetching with an Effect requires cleanup so stale responses are ignored.

## Names the page uses

Effect, `useEffect`, `useMemo`, `useSyncExternalStore`, `key`, race condition, ignore flag, React Compiler, controlled component, lifting state up, custom Hook, snapshot, framework data fetching.

## What this source does not say

It does not require React Query, SWR, or any other named data library. It does not say an Effect must not fetch. It does not say `useMemo` is mandatory, or that the compiler is mandatory. It does not say the development double-invocation of an Effect is a production double fetch. It does not teach Rules of Hooks call-site restrictions. It does not say to put derived state in a store. It does not discuss untrusted HTML. Hiding UI in these examples is not authorization.

## Conflicts noticed

The guarded setState-during-render pattern conflicts in tone with "no side effects during render" on the Rules of React and Keeping Components Pure pages. This page limits it: same component only, guarded so it cannot loop, no DOM or timers, and usually worse than a key or a calculation. The overview should keep that limit.

"useEffect is a last resort" (purity lesson) and "fetching belongs in an Effect when there is no framework data API" both appear in the React docs. They fit if last resort means "not for derived state or events," not "never fetch." The overview should not turn the framework sentence into a required library, and should not ban an Effect-based fetch when the page documents that approach.

Strict Mode double-rendering is cited here as a development measurement hazard and as the reason a mount Effect runs twice in development. It is not described as production behavior.

## Source citation

React documentation, "You Might Not Need an Effect", https://react.dev/learn/you-might-not-need-an-effect, captured 2026-12-03. License: CC BY 4.0, https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md
