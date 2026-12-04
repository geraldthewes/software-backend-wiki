# Using TypeScript with React

> Captured: 2026-12-03 from https://react.dev/learn/typescript
> React documentation (react.dev). No byline or publication date on the page. The fetched markdown begins with a `re:` line pointing at https://github.com/reactjs/react.dev/issues/5960; that issue was not read. Docs content is CC BY 4.0, stated in the react.dev repository README and in LICENSE-DOCS.md (https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md). Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-react-frontend/react-typescript.md` from this summary.

The page was read through "Further learning." It does not teach `useRef`, DOM ref types, or `React.FC`.

## What this source is

The official short guide for typing React with TypeScript. JSX works in TypeScript without extra syntax. Full React web types come from `@types/react` and `@types/react-dom`. The sandboxes on the page do not run the type checker; the page points at the TypeScript Playground or a fuller sandbox for real errors. Individual React API pages may document more. Community material is listed at the end and is not part of this guide's rules.

## Rules, grouped and paraphrased

### Setup

Production-grade frameworks listed for their own TypeScript install docs: Next.js, Remix, Gatsby, Expo. The page does not pick one.

On an existing project, install `@types/react` and `@types/react-dom` as dev dependencies. In `tsconfig.json`: `lib` must include `dom` (if `lib` is omitted, `dom` is included by default), and `jsx` must be a valid option. `preserve` is enough for most applications. A published library should follow the TypeScript `jsx` documentation for the right value. Every file that contains JSX uses the `.tsx` extension.

### Props

Give the component's props a type. That type is an object type, written as an `interface` or a `type`. An inline object type on the destructured argument is the simplest form and gets unwieldy as fields accumulate. The page uses a doc comment on a field as editor documentation. It points at the TypeScript handbook for object types, union types, and deriving types, and does not work an example of those beyond the Hook sections below.

### useState

`@types/react` types the built-in Hooks. Inference is the common case: `useState(false)` makes the state `boolean`, and the setter accepts a boolean or a function that returns one. Pass a type argument when inference is not enough. The page's case is a union of status strings, with an initial member of that union. It also shows a discriminated union of objects (`idle`, `loading`, `success` with data, `error` with an error) as the state type, and points at Choosing the State Structure for grouping related state. The `success` arm in the example uses `any` for the payload. This summary records that the page wrote it that way; it does not recommend `any`.

### useReducer

Types are inferred from the initial state. The page prefers annotating the initial state over passing a type argument, and shows both. The preferred shape: an interface for state, a union of action objects, the initial value annotated with the state type, and a reducer annotated with state, action, and return type. An unknown action throws. The alternative is a type argument on `useReducer` naming the state type, with an unannotated initial value.

### useContext

The context value type is the type argument to `createContext`, inferred from that call. The page's provider is the context component with a `value` prop (`<ThemeContext value={theme}>`), not a `.Provider` member. A small Hook can wrap `useContext`.

When there is no sensible default, `null` is the default and the type argument must be the value type or `null`, so the default is honest. Consumers then have to remove `null`. The page's recommendation is a Hook that reads the context and throws if the value is missing, with an error that says the Hook must be used inside a provider. After that check, the returned type does not include `null`.

### useMemo and useCallback

Both infer from the function you pass. A type argument is optional if you want to be explicit. The page says the React Compiler memoizes values and functions automatically and reduces how often you need to write these Hooks. It does not say to ban them, and it does not say the compiler is required.

In TypeScript strict mode, `useCallback` needs parameter types, because the callback's type is inferred from the function and cannot be completed without the parameters. One style the page shows is to pass a React event-handler type as the type argument, so the event is typed at the same time. The name it uses is `React.ChangeEventHandler` with a type argument of `HTMLInputElement`. The handler then reads `event.currentTarget.value`.

### DOM events

The event type is often inferred from the JSX handler. A function extracted and then passed needs an explicit event type. The page's example is `React.ChangeEvent` of `HTMLInputElement`, reading `currentTarget.value`. Many event types ship in the React types; the page links to the DefinitelyTyped list and says it tracks common DOM events. Hover the handler to see the event type. If the event is not in that list, use `React.SyntheticEvent`, which the page calls the base type of all events.

### Children

`React.ReactNode` is the broad children type: anything that can be passed as children, including primitives such as strings and numbers. `React.ReactElement` is only JSX elements, not those primitives. TypeScript cannot express "children must be a particular element," such as only `li`. The page links a playground that compares the two types; that playground was not fetched.

### Style

`React.CSSProperties` types the object passed to the `style` prop. The page describes it as a union of CSS properties, used so the object is valid CSS and the editor can complete it.

### Further reading the page names

The TypeScript handbook, the TypeScript release notes, the community React TypeScript Cheatsheet, and the TypeScript Community Discord. Those are recommendations, not rules of this page. The cheatsheet is where the page sends you for edge cases and more breadth.

## Names the page uses

`@types/react`, `@types/react-dom`, `.tsx`, `jsx`, `lib`, `dom`, `preserve`, `interface`, `type`, `useState`, `useReducer`, `useContext`, `createContext`, `useMemo`, `useCallback`, `React.ChangeEvent`, `React.ChangeEventHandler`, `React.SyntheticEvent`, `React.ReactNode`, `React.ReactElement`, `React.CSSProperties`, React Compiler.

## What this source does not say

It does not mention `React.FC` or `React.FunctionComponent`, so it does not warn against them and does not recommend them. It does not show `useRef`, `forwardRef`, or a DOM ref type. It does not show `PropsWithChildren`, `ComponentProps`, or other utility types. It does not say `interface` is better than `type`. It does not require the React Compiler. It does not teach Rules of Hooks, state ownership, or Effects, except by linking the state-structure principles from the `useState` section. It does not say context replaces lifting state; it only shows context as a typed channel that avoids threading props, and it shows the provider and a throwing consumer Hook. It does not discuss authorization. A typed `children` prop is not an access check. It does not discuss `dangerouslySetInnerHTML` or untrusted HTML. `React.CSSProperties` is not a styling framework and is not Tailwind.

## Conflicts noticed

The provider element on this page is `<Context value={...}>`. Older code uses `<Context.Provider>`. This page does not mention the older form. The overview should follow this page for new examples and not "correct" it back to `.Provider`.

Context here is a typing example for passing data without prop drilling. Sharing State Between Components never mentions context and specifies lifting. Do not merge those into one rule. Discriminated status unions match Choosing the State Structure; no conflict. Nothing on this page overrides the Rules of Hooks or the purity rules.

## Source citation

React documentation, "Using TypeScript", https://react.dev/learn/typescript, captured 2026-12-03. License: CC BY 4.0, https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md
