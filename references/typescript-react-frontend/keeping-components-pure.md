# Keeping Components Pure

> Captured: 2026-12-03 from https://react.dev/learn/keeping-components-pure
> React documentation (react.dev). No byline or publication date on the page. Docs content is CC BY 4.0, stated in the react.dev repository README and in LICENSE-DOCS.md (https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md). Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-react-frontend/keeping-components-pure.md` from this summary.

## What this source is

The conceptual lesson behind the purity rule. It defines a pure function, shows impure components, and says where side effects are allowed. The challenges are exercises of the same rules (a clock that writes the DOM, a shared module variable, a prop array mutated during render). The page was read through those solutions.

## Rules, grouped and paraphrased

A pure function does not change objects or variables that existed before the call, and it returns the same result for the same inputs. React assumes every component is a pure function: same inputs, same JSX. Inputs while rendering are props, state, and context, and they are read-only. To change the screen, set state. Do not write preexisting variables or objects during render.

An impure example increments a `guest` binding declared outside the component. Each call then returns different JSX, and any other reader of that binding depends on render order. The fix is to pass `guest` as a prop. Do not expect a particular render order. Components should not coordinate with each other during render. The profile challenge makes the same point: writing the current person into a module variable, then reading it from nested functions, makes every participant impure. Pass the person through props. React does not promise an execution order, so components cannot talk by assigning variables.

Local mutation is allowed. Building an array during render and pushing elements into it is fine when that array was created in the same render. If the array existed before the call, the push is a bug. The story-tray challenge mutates the `stories` prop with `push`, so "Create Story" appears once per render. Strict Mode, which calls the function twice in development, makes the duplicate obvious. The simplest fix is to render the extra item as its own element and not touch the array. The alternative is to copy first (`slice`) and push into the copy. That copy is local, so the render stays pure. If an existing item must change, that item has to be copied too. `push`, `pop`, `reverse`, and `sort` mutate the original array. `slice`, `filter`, and `map` return a new one.

Side effects (updating the screen, starting an animation, changing data) do not belong in render. They usually belong in event handlers. Handlers are defined in the component but do not run during render, so they do not have to be pure. If no handler fits, `useEffect` can run the effect after render. The page calls that a last resort. Prefer to express the logic as the JSX you return. The clock challenge writes `className` onto a DOM node during render. The fix calculates the class and returns it on the element. The DOM write was unnecessary.

Strict Mode calls each component function twice in development so impure components show up. The impure guest counter displayed even numbers; the pure version is unchanged by the extra call. Strict Mode has no effect in production and does not slow the app for users. Opt in by wrapping the root in `StrictMode`. Some frameworks do that by default.

Purity is what makes server rendering safe (same inputs, same result, one component serving many requests), makes it safe to skip rendering when inputs are unchanged, and makes it safe to abandon an in-progress render and start again. Later React features rely on that.

## Names the page uses

Pure function, side effect, local mutation, props, state, context, event handler, `useEffect`, Strict Mode, `StrictMode`, render.

## What this source does not say

It does not list every case where an Effect is still appropriate; that is the You Might Not Need an Effect page. It does not say the development double call happens in production. It does not mention a store, a data library, or styling. It does not treat a module-level variable as an acceptable way to share state. It does not discuss untrusted HTML or authorization.

## Conflicts noticed

Agrees with the Rules of React purity page, which tells you to read this lesson first. Agrees that Strict Mode's extra render is development-only (see also the Strict Mode reference). The "last resort" wording for `useEffect` does not ban Effects used to synchronize with an external system; the effects lesson specifies those cases. This page does not allow setState during render; the effects lesson documents a narrow exception.

## Source citation

React documentation, "Keeping Components Pure", https://react.dev/learn/keeping-components-pure, captured 2026-12-03. License: CC BY 4.0, https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md
