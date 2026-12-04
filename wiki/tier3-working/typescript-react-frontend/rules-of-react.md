# Rules of React (Tier 3)

> **Tier 3** | Source: React documentation, Rules of React (https://react.dev/reference/rules and the three reference pages it links) | Authority: working

## Summary

These are the constraints React uses to decide when a component or Hook may run. They are rules: breaking them tends to produce bugs, not merely a style nit. A component or Hook must be idempotent for its inputs, must not perform side effects during render, and must not mutate props, state, Hook arguments, Hook return values, or objects already passed to JSX. React calls components and Hooks. Application code renders components as JSX and calls Hooks at the top level of a function component or a custom Hook.

This page is Tier 3. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction if they conflict. `wiki/tier1-sources/owasp/a03-injection.md` wins on untrusted HTML (`dangerouslySetInnerHTML` is not a waiver). Hiding UI is not authorization; `wiki/tier1-sources/owasp/a01-broken-access-control.md` wins. React's own rules win over a style guide on how components, state, and Hooks work. The ESLint plugin enforces these rules; it does not define them.

## Key Concepts

| Rule | What it requires |
| --- | --- |
| Idempotent | Same props, state, and context (or the same Hook arguments) always produce the same result. `new Date()` and `Math.random()` during render are not idempotent. |
| No side effects in render | Render calculates the next UI. Commit updates the DOM. Effects run after that. Event handlers and Effects are outside render. Setting `document.title` or writing a preexisting variable during render is a side effect. |
| Local mutation | An array or object created in this render may be updated in this render. One created outside the component may not. |
| Immutable inputs | Props and state are snapshots. Copy, do not mutate. Use the `useState` setter. Mutating the state variable does not re-render. |
| Immutable Hook values | Do not mutate arguments after they are passed to a Hook, or values a Hook returned. They may be memoized. |
| Immutable after JSX | Do not change an object after it has been passed into an element. React may have read it already. Build a separate object, or mutate before the element is created. |
| React calls components | Do not call a component function to produce an element. JSX is how React schedules the call, attaches state to the tree position, and reconciles types. |
| React calls Hooks | Do not pass a Hook as a value, wrap it in a higher-order Hook at the call site, or inject it as a prop. Call a static Hook. Put conditional behavior inside the Hook. |
| Rules of Hooks | A `use*` function is a Hook. Call it only at the top level of a function component or custom Hook, before any early return. |

Render inputs are props, state, and context, and they are read-only. Lazy initialization that does not affect other components is allowed even though it is not strictly pure. Idempotency, and not disturbing other components, matters more than purity in the functional-programming sense.

Forbidden Hook call sites: loops, conditions, nested functions, `try` / `catch` / `finally`, after a conditional return, event handlers, class components, and the function passed to `useMemo`, `useReducer`, or `useEffect`. Custom Hooks may call Hooks because they run only while a function component is rendering. Ordinary JavaScript functions may not call Hooks. Stateful logic should be visible in the component source.

Side effects go in event handlers. `useEffect` is a last resort for synchronizing with something outside React, not a place to derive JSX. A side effect is any observable result besides the return value. An Effect is specifically the function passed to `useEffect`.

The docs tell you to run Strict Mode and `eslint-plugin-react-hooks` so violations surface early. Strict Mode's extra invocations are development-only; see the Strict Mode page.

## Agent Guidance

### Do

- Render components only as JSX. Call Hooks only at the top level of a function component or a custom Hook, before any return.
- Treat props, state, context, Hook arguments, and Hook results as immutable. Copy, then change the copy. Update state through the setter.
- Keep non-idempotent reads (`new Date()`, `Math.random()`) in an event handler or an Effect, not in render. A `useState` initializer function runs once; that is the documented place to seed the first time value.
- Mutate only values created in the current render.
- If a test needs canned data, substitute the server response. Do not pass a Hook in as a dependency to mock.

### Do Not

- Do not call Hooks conditionally, in a loop, after a conditional return, in an event handler, in a class, or inside `useMemo` / `useReducer` / `useEffect`.
- Do not call a component as a function, and do not pass Hooks around as props or wrap them dynamically at the call site.
- Do not write DOM, globals, or preexisting objects during render.
- Do not use an Effect to compute what render can compute. That prohibition is on the effects page; this page is why render must stay pure.
- Do not treat a lint rule id that this plugin does not define as a change to these rules. If `set-state-in-render` fires on the narrow during-render adjustment the effects page allows, follow the effects page for the React behavior and do not widen that exception.
- Do not treat a hidden element as an authorization check.

## Checklist

- [ ] Hooks run unconditionally at the top level of a component or custom Hook
- [ ] Components are rendered as JSX, not called as functions
- [ ] Render does not write preexisting objects, the DOM, or non-idempotent reads
- [ ] Props, state, and Hook arguments are replaced by copies, not mutated
- [ ] Objects passed into JSX are not mutated afterward
- [ ] Side effects sit in event handlers, or in Effects only to synchronize with an external system

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/owasp/a03-injection.md
- wiki/tier1-sources/owasp/a01-broken-access-control.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/typescript-react-frontend/keeping-components-pure.md
- wiki/tier3-working/typescript-react-frontend/eslint-plugin-react-hooks.md
- wiki/tier3-working/typescript-react-frontend/strict-mode.md
- wiki/tier3-working/typescript-react-frontend/you-might-not-need-an-effect.md

## Source

React documentation, "Rules of React", https://react.dev/reference/rules, plus https://react.dev/reference/rules/components-and-hooks-must-be-pure, https://react.dev/reference/rules/react-calls-components-and-hooks, and https://react.dev/reference/rules/rules-of-hooks. Captured 2026-12-03. License: CC BY 4.0, https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md. Structured summary: `references/typescript-react-frontend/rules-of-react.md`.
