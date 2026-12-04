# Keeping Components Pure (Tier 3)

> **Tier 3** | Source: React documentation, Keeping Components Pure (https://react.dev/learn/keeping-components-pure) | Authority: working

## Summary

React assumes every component is a pure function of its inputs. It does not change objects or variables that existed before the call, and the same inputs always return the same JSX. Render may run in any order, more than once, or be abandoned and restarted. Components coordinate through props, not through module variables assigned during render. Side effects belong in event handlers. `useEffect` is the last resort when no handler fits.

This page is Tier 3. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction if they conflict. `wiki/tier1-sources/owasp/a03-injection.md` wins on untrusted HTML (`dangerouslySetInnerHTML` is not a waiver). Hiding UI is not authorization; `wiki/tier1-sources/owasp/a01-broken-access-control.md` wins. The Rules of React page is the normative statement of this lesson. Where a style guide allows a render-time write, React's rule wins.

## Key Concepts

Two properties make a function pure. It minds its own business: it does not change preexisting objects or variables. Same inputs, same output: the same props, state, and context always produce the same JSX. Those three inputs are read-only. To change what the user sees, set state.

A counter stored outside the component, or a `currentPerson` module binding written by one component and read by its children, makes the result depend on call order. Pass the value as a prop instead. React does not promise a render order.

Local mutation is not that bug. An array created in the same render may be filled and returned. A prop array may not be `push`ed into. If the extra item is display-only, render it as its own element and leave the prop alone. If you must append, copy first (`slice`), then push into the copy. Copy items too if you change them. `push`, `pop`, `reverse`, and `sort` mutate. `slice`, `filter`, and `map` return a new array.

Writing the DOM during render, such as setting `className` on a node found by id, is a side effect. Calculate the class and put it on the element you return. Event handlers may have side effects because they do not run during render. `useEffect` runs after render and is explicitly a last resort. Prefer logic that is just the returned JSX.

Strict Mode calls each component function twice in development so impurity shows up (the guest counter lands on even numbers; a mutated prop array gains a duplicate item). The extra call does nothing to a pure function. Strict Mode has no effect in production and does not slow users. Wrap the root in `StrictMode`. Some frameworks do this by default. Details of what else Strict Mode double-invokes are on the Strict Mode page.

Purity is what makes server rendering, skipping unchanged subtrees, and restarting a render safe.

## Agent Guidance

### Do

- Return JSX that depends only on props, state, and context.
- Pass data into children with props, including data those children used to read from a shared variable.
- Build new arrays or objects when a render needs a changed collection. Mutate only values created in that render.
- Put genuine side effects in event handlers. Use `useEffect` only after that option does not fit, and only to synchronize with an external system (see the effects page).
- Turn on Strict Mode in development and fix the impurity it reveals.

### Do Not

- Do not increment or assign bindings declared outside the component during render.
- Do not mutate props. A second render, including Strict Mode's development double render, will repeat the mutation.
- Do not read or write the document to compute what JSX can express.
- Do not rely on one component rendering before another.
- Do not describe Strict Mode's extra call as production behavior.
- Do not inject HTML strings to work around a render you should have expressed as elements.

## Checklist

- [ ] Render does not write preexisting variables, props, state, or context
- [ ] The same inputs return the same JSX if the function runs twice
- [ ] Shared information moves through props, not module bindings
- [ ] Array updates during render use a copy, or a non-mutating operation
- [ ] DOM class and text come from the returned elements
- [ ] Event handlers hold the side effects; Effects are not used to patch up impure render

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/owasp/a03-injection.md
- wiki/tier1-sources/owasp/a01-broken-access-control.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/typescript-react-frontend/rules-of-react.md
- wiki/tier3-working/typescript-react-frontend/strict-mode.md
- wiki/tier3-working/typescript-react-frontend/you-might-not-need-an-effect.md

## Source

React documentation, "Keeping Components Pure", https://react.dev/learn/keeping-components-pure. Captured 2026-12-03. License: CC BY 4.0, https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md. Structured summary: `references/typescript-react-frontend/keeping-components-pure.md`.
