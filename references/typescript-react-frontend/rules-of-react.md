# Rules of React

> Captured: 2026-12-03 from https://react.dev/reference/rules
> React documentation (react.dev). No byline or publication date on the page. Docs content is CC BY 4.0, stated in the react.dev repository README and in LICENSE-DOCS.md (https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md). Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-react-frontend/rules-of-react.md` from this summary.

The index page is a short map. The operative rules were read from the three reference pages it links. All three were read in full.

## What this source is

The Rules of React are constraints, not style tips. Breaking them tends to produce bugs and code that tools and other developers cannot reason about. The index tells you to use Strict Mode together with `eslint-plugin-react-hooks`. It points at Thinking in React for how to express a UI. The three groups are purity, who is allowed to call components and Hooks, and the Rules of Hooks.

## Rules, grouped and paraphrased

### Components and Hooks must be pure

Source page: https://react.dev/reference/rules/components-and-hooks-must-be-pure. It assumes the Keeping Components Pure lesson.

A pure component or Hook is idempotent, has no side effects during render, and does not mutate non-local values. Idempotent here means the same inputs always produce the same result: props, state, and context for a component; arguments for a Hook. Render is the calculation of the next UI. After that, React commits the minimum DOM changes, then flushes Effects. Top-level code in the component body is the usual sign that it runs during render. Event handlers and Effects do not.

Because render stays pure, React may run it more than once, pause work that is less urgent, and resume later. An untracked side effect, such as writing a global during render, then runs again in a way that does not match the intended UI.

`new Date()` and `Math.random()` are not idempotent. Do not call them during render. A clock that calls `new Date()` during render sticks on the time of that render. Move the non-idempotent read into an Effect (the page's clock keeps time in state, seeds it with a `useState` initializer that runs once, and updates it on an interval with cleanup) or into an event handler when the value is only needed because the user did something.

"Side effect" is broader than an Effect. An Effect is code passed to `useEffect`. A side effect is any observable result besides returning a value. Side effects belong in event handlers, or in Effects as a last resort, never during render. Directly visible DOM changes during render are forbidden: calling the component must not itself change the screen. Setting `document.title` during render is the page's example; synchronize that outside render.

Local mutation is allowed. An array created inside the render may be filled in a loop. That mutation is not remembered on the next render because the array is recreated. The same array created outside the component is not local: each render appends again. The page says there is no need to avoid local mutation; `map` is only a shorter alternative.

Lazy initialization that does not affect other components is allowed even though it is not strictly pure. The page's example is a one-time calculator init at the start of render. Idempotency matters more than purity in the strict functional-programming sense, as long as calling the component more than once is safe and does not change how other components render.

Props and state are immutable snapshots for that render. Do not mutate props; copy and derive a new value. Do not assign to the state variable. `useState` returns the value and a setter; only the setter tells React to render again. In-place mutation leaves a stale UI.

Arguments passed into a Hook, and values returned from a Hook, are immutable once passed or returned. They may have been memoized. Mutating an argument can make that memoization lie. Copy, then change the copy. The same rule applies after a value has been passed to JSX: React may evaluate the JSX element before the function finishes, so a later mutation can show a stale UI. Mutate first, or build a separate object for the later element.

### React calls components and Hooks

Source page: https://react.dev/reference/rules/react-calls-components-and-hooks.

Do not call a component as a plain function. Render it only as JSX so React chooses when the function runs. Calling it yourself makes it easy to break the Rules of Hooks in a loop or a condition. Letting React call it is what attaches local state to the component's identity in the tree, lets types participate in reconciliation (switching from one component type to another does not reuse them), lets the browser work between calls so a large tree does not block the main thread, enables developer tools, and lets React skip components that do not need to render.

Do not pass Hooks around as ordinary values. Call them. Do not build a higher-order Hook by wrapping a Hook at the call site, and do not pass a Hook as a prop so a child can call whatever it was given. Write a static Hook and call it in the component that needs it. Conditional behavior belongs inside that Hook. Dynamic use blocks local reasoning, blocks React's automatic optimization, and makes conditional Hook calls likely. If tests need stand-in data, mock the server response rather than the component, and prefer end-to-end tests when that fits.

### Rules of Hooks

Source page: https://react.dev/reference/rules/rules-of-hooks.

A function whose name starts with `use` is a Hook. Call Hooks only at the top level of a function component or a custom Hook, before any early return, and only while React is rendering that function. Do not call them in loops, conditions, nested functions, or `try` / `catch` / `finally`. Do not call them after a conditional return, in an event handler, in a class component, or inside the function passed to `useMemo`, `useReducer`, or `useEffect`. Custom Hooks may call other Hooks, because a custom Hook is itself only called while a function component is rendering. Do not call Hooks from an ordinary JavaScript function. The point of the second rule is that all stateful logic stays visible in the component's source. The page says `eslint-plugin-react-hooks` catches these mistakes.

## Names the page uses

Rules of React, Rules of Hooks, idempotent, render, commit, Effect, side effect, local mutation, lazy initialization, snapshot, local reasoning, custom Hook, higher-order Hook, Strict Mode, `eslint-plugin-react-hooks`, `useState`, `useEffect`, `useMemo`, `useReducer`, `useContext`.

## What this source does not say

It does not teach data fetching, state shape, or TypeScript. It does not name a state library or a styling system. It does not say Strict Mode double-invocation happens in production; that behavior is specified on the Strict Mode page as development-only. It does not define the ESLint rule names; it only points at the plugin. It does not say a Hook may be called conditionally if the condition is "always true" or if an early return is commented. It does not discuss `dangerouslySetInnerHTML` or authorization.

## Conflicts noticed

The purity page allows a lazy init during render that is not strictly pure, and says idempotency plus "does not affect other components" outranks strict functional purity. That is narrower than "no work during render." The You Might Not Need an Effect page allows a guarded `setState` of the same component during render to adjust state when a prop changes. This rules page says side effects must not run during render, and that any other side effects (DOM, timeouts) stay in handlers or Effects. The overview should treat the during-render state adjustment as the exception that page documents, not as permission for other render-time work. This page and Keeping Components Pure agree that `useEffect` is a last resort for side effects, not the place to derive render output.

## Source citation

- Index: React documentation, "Rules of React", https://react.dev/reference/rules, captured 2026-12-03.
- "Components and Hooks must be pure", https://react.dev/reference/rules/components-and-hooks-must-be-pure
- "React calls Components and Hooks", https://react.dev/reference/rules/react-calls-components-and-hooks
- "Rules of Hooks", https://react.dev/reference/rules/rules-of-hooks
- License: CC BY 4.0, https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md
