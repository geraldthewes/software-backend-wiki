# Using TypeScript with React (Tier 3)

> **Tier 3** | Source: React documentation, Using TypeScript (https://react.dev/learn/typescript) | Authority: working

## Summary

Type React props as an object `type` or `interface`, let Hook types infer from the values you pass, and add a type argument when the state is a union. Children are `React.ReactNode` or `React.ReactElement`. Extracted event handlers name a `React.ChangeEvent` (or another event type, or `React.SyntheticEvent`). Context is typed at `createContext`. If the default is `null`, the consuming Hook throws when the provider is missing. This page does not teach `useRef`, DOM refs, or `React.FC`. Do not add those patterns from memory.

This page is Tier 3. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction if they conflict. `wiki/tier1-sources/owasp/a03-injection.md` wins on untrusted HTML (`dangerouslySetInnerHTML` is not a waiver). Hiding UI is not authorization; `wiki/tier1-sources/owasp/a01-broken-access-control.md` wins. A typed prop does not enforce access control. React's typing guide wins over a style guide on these patterns. It does not override the Rules of Hooks or the state-structure rules.

## Key Concepts

Install `@types/react` and `@types/react-dom` as dev dependencies. JSX files use `.tsx`. In `tsconfig`, `lib` includes `dom` (the default when `lib` is omitted) and `jsx` is a valid setting. `preserve` is enough for most apps. Libraries follow the TypeScript `jsx` docs. Frameworks named for their own setup guides: Next.js, Remix, Gatsby, Expo. This page does not choose one. The doc sandboxes do not type-check; use the TypeScript Playground or a real project to see errors.

| Topic | What the page teaches |
| --- | --- |
| Props | An object type, inline on the argument or as an `interface` / `type`. A doc comment on a field is editor documentation. The page does not prefer `interface` over `type`. |
| `useState` | Inferred from the initial value, including the setter's functional updates. Pass a type argument for a union the initial value cannot express, such as a status string union or a discriminated union of request objects. The page's success arm uses `any` for the payload. Do not copy that `any` into new code; the page is showing the union shape. It points at Choosing the State Structure for grouping related state. |
| `useReducer` | Prefer annotating the initial state. Also annotate the reducer arguments and return. Actions are a union of object types. An unknown action throws. A type argument on `useReducer` is the alternative the page shows, not the one it prefers. |
| Context | `createContext<Theme>(default)`. The provider on this page is `<ThemeContext value={theme}>`, not `.Provider`. A Hook may wrap `useContext`. If the only honest default is `null`, the type is `Value \| null`, and the Hook throws when the value is missing so callers see a non-null type. |
| `useMemo` / `useCallback` | Inferred from the function. A type argument is optional. The React Compiler can memoize without these Hooks. It is not required, and the Hooks are not banned. In TypeScript strict mode, `useCallback` needs parameter types. The page types a change handler with `React.ChangeEventHandler<HTMLInputElement>` and reads `currentTarget`. |
| Events | Inferred on a JSX prop. An extracted function needs an explicit type, for example `React.ChangeEvent<HTMLInputElement>`. Hover the prop to see the event type. Use `React.SyntheticEvent` when the event is not in the React event list. |
| Children | `React.ReactNode` accepts anything legal as children, including strings and numbers. `React.ReactElement` is JSX only. TypeScript cannot restrict children to one element type such as only `li`. |
| `style` | `React.CSSProperties` on the style object. This is not a CSS framework. |

`React.FC` is absent. The page neither recommends it nor warns against it. `useRef` and DOM ref types are absent. Utility types such as `PropsWithChildren` and `ComponentProps` are absent. Do not invent them on the authority of this page.

The community React TypeScript Cheatsheet is further reading for edge cases. It is not a rule of this page.

Context here is how you type a value passed without threading props. Sharing State Between Components still says to lift state when two components must stay in sync. Do not treat this page as a requirement to replace lifting with context. Follow this page's `<Context value={...}>` form in new examples rather than rewriting it to `.Provider`.

## Agent Guidance

### Do

- Type props with a named `type` or `interface` once there is more than a field or two. Use `.tsx` for JSX.
- Rely on inference for `useState(false)` and for `useMemo` / `useCallback` return types. Add a type argument for a status union or a discriminated request state.
- Annotate reducer state, actions, and the initial state. Throw on an unknown action.
- Type `createContext` with the real value type. Use `Value | null` and a Hook that throws if there is no default.
- Type extracted handlers with the DOM event type that matches the element, and read `currentTarget`.
- Type `children` as `React.ReactNode` unless the component truly rejects primitives, in which case `React.ReactElement`.
- Type inline style objects as `React.CSSProperties`.

### Do Not

- Do not add `React.FC`, `useRef`, or a ref utility type and attribute it to this page.
- Do not use `.Provider` in new code just because older examples do. This page passes `value` on the context component.
- Do not claim TypeScript can enforce "only `li` children."
- Do not require the React Compiler, and do not delete a correct `useMemo` solely because the page mentions the compiler.
- Do not copy the page's `any` payload. Name the data type.
- Do not treat a props interface as authorization, and do not type an HTML string prop as a way around injection rules.
- Do not require Tailwind or any styling system. `CSSProperties` is only the `style` object.

## Checklist

- [ ] JSX files are `.tsx`, and `@types/react` plus `@types/react-dom` are installed
- [ ] `jsx` is set, and `dom` is in `lib` when `lib` is set
- [ ] Props are an object type, not an untyped argument
- [ ] Union state and reducer actions are explicit; simple state is inferred
- [ ] Context without a default throws from its Hook instead of leaking `null`
- [ ] Extracted event handlers name the event type
- [ ] Children use `React.ReactNode` or `React.ReactElement` on purpose
- [ ] No `React.FC` or ref type was introduced from outside this guide

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/owasp/a03-injection.md
- wiki/tier1-sources/owasp/a01-broken-access-control.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/typescript-react-frontend/rules-of-react.md
- wiki/tier3-working/typescript-react-frontend/choosing-state-structure.md
- wiki/tier3-working/typescript-react-frontend/sharing-state.md

## Source

React documentation, "Using TypeScript", https://react.dev/learn/typescript. Captured 2026-12-03. License: CC BY 4.0, https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md. Structured summary: `references/typescript-react-frontend/react-typescript.md`. The page does not cover `useRef`, DOM refs, or `React.FC`.
