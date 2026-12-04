# TypeScript and React Production Practices (Tier 3)

> **Tier 3** | Source: twenty-three TypeScript, React, accessibility, and performance documents in `references/typescript-react-frontend/` | Authority: working | Derives From: SWEBOK KA4

## Summary

This page is the working guide for production TypeScript and React UI. It reconciles twenty-three sources captured on 2026-12-03: Google's TypeScript style guide, the TypeScript `strict` option, declaration-file do's and don'ts, handbook narrowing, typescript-eslint configs and typed linting, the React docs on rules, thinking in components, purity, effects, state, sharing state, Strict Mode, and TypeScript, the hooks ESLint plugin, Chrome's Modern Web Guidance hub, the web.dev accessibility and performance courses, the WCAG 2.2 quick reference, two MDN accessibility pages, the ARIA Authoring Practices Guide, and the Web Vitals article.

SWEBOK KA4 wins on construction: readable code, coding standards, and less accidental complexity. SWEBOK KA12 wins when a faster paint would drop a quality attribute. OWASP wins on untrusted HTML, on authorization, and on security headers. The WCAG 2.2 Recommendation wins on conformance. Official React and TypeScript documents win over a company style guide on how the language and the library work. Tests stay on `wiki/tier3-working/typescript-frontend-testing/overview.md`.

## Key Concepts

### Source map

| Page | Source | Read it for |
|------|--------|-------------|
| `wiki/tier3-working/typescript-react-frontend/google-style.md` | Google TypeScript/JavaScript style | Style for code meant to import into Google. Not the language spec |
| `wiki/tier3-working/typescript-react-frontend/tsconfig-strict.md` | TSConfig `strict` | The nine family flags. Not the typescript-eslint preset of the same name |
| `wiki/tier3-working/typescript-react-frontend/declaration-files.md` | TypeScript do's and don'ts | `.d.ts` authoring. Not every application function |
| `wiki/tier3-working/typescript-react-frontend/narrowing.md` | Handbook narrowing | `typeof`, equality, `in`, `instanceof`, discriminants, `never` |
| `wiki/tier3-working/typescript-react-frontend/typescript-eslint-configs.md` | Shared configs | `recommended` and `recommended-type-checked`. Do not extend `all` |
| `wiki/tier3-working/typescript-react-frontend/typed-linting.md` | Typed linting | `parserOptions.projectService: true` and a type-checked preset |
| `wiki/tier3-working/typescript-react-frontend/rules-of-react.md` | Rules of React | Idempotent render. Hooks only at the top level |
| `wiki/tier3-working/typescript-react-frontend/thinking-in-react.md` | Thinking in React | Split the UI. Minimal state in the closest common parent |
| `wiki/tier3-working/typescript-react-frontend/keeping-components-pure.md` | Keeping components pure | Same inputs, same JSX. Effects are a last resort |
| `wiki/tier3-working/typescript-react-frontend/you-might-not-need-an-effect.md` | You Might Not Need an Effect | Derive in render. Effects sync with an outside system |
| `wiki/tier3-working/typescript-react-frontend/choosing-state-structure.md` | Choosing the state structure | One status, no derived copies, store an id |
| `wiki/tier3-working/typescript-react-frontend/sharing-state.md` | Sharing state | Lift state. This page does not mention context |
| `wiki/tier3-working/typescript-react-frontend/strict-mode.md` | React Strict Mode | Development-only extra render and effect setup |
| `wiki/tier3-working/typescript-react-frontend/eslint-plugin-react-hooks.md` | eslint-plugin-react-hooks | The plugin enforces the rules. It does not redefine them |
| `wiki/tier3-working/typescript-react-frontend/react-typescript.md` | Using TypeScript with React | Props, events, state, context. No `useRef` lesson on the page |
| `wiki/tier3-working/typescript-react-frontend/modern-web-guidance.md` | Modern Web Guidance | Platform patterns. Samples are not required dependencies |
| `wiki/tier3-working/typescript-react-frontend/webdev-accessibility.md` | web.dev Learn Accessibility | Course habits. Criterion names come from the quick reference |
| `wiki/tier3-working/typescript-react-frontend/wcag-22.md` | WCAG 2.2 quick reference | Number, short name, and level. The Recommendation wins |
| `wiki/tier3-working/typescript-react-frontend/mdn-html-accessibility.md` | MDN HTML accessibility | Semantic elements, labels, buttons, headings |
| `wiki/tier3-working/typescript-react-frontend/mdn-css-javascript-accessibility.md` | MDN CSS and JavaScript accessibility | Focus, color, keyboard with mouse events |
| `wiki/tier3-working/typescript-react-frontend/aria-apg.md` | ARIA APG | Informative patterns. Native HTML first |
| `wiki/tier3-working/typescript-react-frontend/webdev-performance.md` | web.dev Learn Performance | Loading, fonts, compression. No Core Web Vitals bands |
| `wiki/tier3-working/typescript-react-frontend/web-vitals.md` | Web Vitals | LCP, INP, and CLS field bands |

### Authority resolution

| Conflict | Winner | Rule an agent applies |
|----------|--------|------------------------|
| A style guide, a course, or a Chrome guide disagrees with SWEBOK KA4 on readability or accidental complexity | KA4 | Follow KA4 |
| A metric improvement would send untrusted HTML through `innerHTML` or `dangerouslySetInnerHTML`, or would drop CSP or Trusted Types | OWASP A03 and A05 | Keep escaping and the security headers. The metric pages do not waive them |
| UI that hides a control is treated as authorization | OWASP A01 | The server still checks access |
| A framework example fails a WCAG 2.2 success criterion | The Recommendation, https://www.w3.org/TR/WCAG22/ | The quick reference supplies the number, the short name, and the level. It does not replace the Recommendation |
| A page says "always meet AA", or a 44px or 48px target is labeled as AA | The quick reference | Do not invent a level. 2.5.8 Target Size (Minimum) is AA. 2.5.5 Target Size (Enhanced) is AAA. A larger hit target is allowed. It is not a renamed criterion |
| Chrome's 3:1 focus bar, or the accessibility course's "Focus Appearance (Minimum)" | The quick reference names | 2.4.13 Focus Appearance is AAA. 2.4.11 Focus Not Obscured (Minimum) is AA. 2.4.7 Focus Visible is AA. Do not swap those names |
| The accessibility course counts 78 criteria | The quick reference captured the same day | 87 headings: 32 A, 24 AA, 31 AAA. 4.1.1 Parsing is marked 2.0 and 2.1 only. Do not file 2.2 bugs against it |
| Custom ARIA versus a native element | MDN, the APG introduction, and Modern Web Guidance | Use `button`, `a`, `dialog`, `details`, and real labels. The APG is an informative guide, not a specification and not a component library. Open a pattern only when the native element cannot express the widget |
| Google style versus the TypeScript handbook or `strict` | The handbook and `tsconfig-strict.md` | Google style is for code meant to import into Google. The page says the advice may not apply outside that environment. Do not impose named-export-only, `snake_case` filenames, single quotes, or a ban on `\|null` inside a type alias on a repository that is not under that guide |
| Google style versus React component file names | The repository, unless it is under Google style | Do not rename `UserList.tsx` to `snake_case` because the Google guide exists |
| An explicit `any`, and `noImplicitAny` | `tsconfig-strict.md` | `noImplicitAny` does not ban an explicit `any`. Google style asks for a reason comment. The declaration-file ban on `any` is about `.d.ts` files |
| `tseslint.configs.strict` versus compiler `strict` | Different switches | New TypeScript leaves compiler `strict` on. Lint starts at `recommended` or `recommended-type-checked`, plus a stylistic preset. The `strict` lint presets are opinionated and are not semver-stable. Do not extend `all` |
| Prettier | The typescript-eslint configs page, and only as a formatter recommendation | Presets do not format. That page recommends Prettier or an equivalent. Google's guide names no formatter and states no column limit. Do not add Prettier to a repository that already formats another way, and do not invent an 80-column gate |
| `== null` | Google style and the narrowing page, for a nullish check only | Other comparisons stay `===`. A repository that is not under Google style may forbid `== null` with its own lint rule. Do not call that a language error |
| Where an Effect belongs | `you-might-not-need-an-effect.md`, inside the Rules of React | Derive during render. Handle the interaction in the event. Reset with `key`. An Effect synchronizes with an outside system, including fetch with stale-response cleanup when the app has no framework data API. Do not require React Query or SWR. Do not ban an Effect fetch |
| setState while rendering | The effects page only | A guarded update of this component's own state, during render, is the documented fallback. It is not permission to set another component's state or to write the DOM |
| The hooks plugin flags `set-state-in-render` or `set-state-in-effect` without explaining the case | The React docs | The plugin enforces. The rules pages define. An unexplained rule id does not override the effects page |
| React Strict Mode ran an effect twice | `strict-mode.md` | That extra setup and cleanup is development-only. It is not production double-invocation |
| How components share state | `sharing-state.md` and `thinking-in-react.md` | Lift the smallest state to the closest common parent and pass value plus handler down. The sharing page does not mention context. The TypeScript page shows how to type a context. Do not add context, Redux, Zustand, or MobX because one of those pages exists |
| Field LCP, INP, and CLS versus a Lighthouse score or the 50/250 millisecond main-thread split | `web-vitals.md` for the bands | Good, at the 75th percentile, mobile and desktop, all three: LCP within 2.5 seconds, INP 200 milliseconds or less, CLS 0.1 or less. The 50/250 millisecond split is a main-thread heuristic on the Chrome hub. It is not the INP band. This set states no Lighthouse score gate |
| What a component test queries | `wiki/tier3-working/typescript-frontend-testing/overview.md` | Role and accessible name. This directory does not restate that query order |

### What new UI code does

Leave compiler `strict` on. Lint with typescript-eslint `recommended` or `recommended-type-checked`, and do not extend `all`. Components stay pure. State is the smallest set of facts, lifted to the parent that shares them. Hooks run at the top level. Effects synchronize with something outside React. Interactive elements are native controls with accessible names. Untrusted HTML stays out of HTML sinks. A performance change does not remove CSP.

## Agent Guidance

### Do

- Read the source page for that document's rule. Read this page when two of them disagree.
- Keep compiler `strict` on. Fix the type, or disable one named family flag when an upgrade note says that is the hatch.
- Prefer the platform element and the React data flow on the pages above.
- Name the product's WCAG level before citing a failure. Record the criterion number, short name, and level from the quick reference.
- Judge Core Web Vitals from field data at the 75th percentile.

### Do Not

- Do not apply Google style musts to a repository that is not under that guide.
- Do not treat `tseslint` `strict` as compiler `strict`, or an explicit `any` as a `noImplicitAny` error.
- Do not store derived data in state or notify a parent from an Effect when the event handler can do it.
- Do not describe Strict Mode's extra effect run as production behavior.
- Do not write "always meet AA", and do not cite 4.1.1 against a WCAG 2.2 HTML page.
- Do not replace a native control with a custom ARIA widget so the markup looks like an APG example.
- Do not add a Lighthouse score gate, a global store, or a data library this set does not require.
- Do not weaken escaping, Trusted Types, or CSP to improve LCP or INP.
- Do not move test rules onto these pages. They stay on the frontend testing overview.

## Checklist

- [ ] Compiler `strict` is on, or the change does not loosen it. A `tseslint` preset was not described as that flag
- [ ] Lint does not extend `all`. Typed rules use `projectService` when a type-checked preset is on
- [ ] Google style musts were applied only if the repository is under that guide. No column gate was invented
- [ ] Render stays pure. Effects are outside-system sync, with cleanup when a response can arrive late
- [ ] Shared state is lifted. No store or context was added that the change does not need
- [ ] Controls are native elements with names. ARIA was added only for a widget HTML cannot express
- [ ] Any cited WCAG failure has a number, a short name, a level, and the product's chosen target
- [ ] Untrusted HTML is not assigned to an HTML sink. CSP stays
- [ ] A performance claim uses the Web Vitals bands or says it is a lab heuristic. No Lighthouse score was invented
- [ ] Tests, if any, follow the TypeScript and frontend testing overview

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/swebok-v4/ka12-quality.md
- wiki/tier1-sources/owasp/a03-injection.md
- wiki/tier3-working/typescript-react-frontend/rules-of-react.md
- wiki/tier3-working/typescript-react-frontend/wcag-22.md
- wiki/tier3-working/typescript-react-frontend/web-vitals.md
- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/react-testing/overview.md
- wiki/tier3-working/checklists/pre-commit.md

## Source

Structured summaries in `references/typescript-react-frontend/` of the twenty-three documents listed in `references/typescript-react-frontend/SOURCE.txt`, captured 2026-12-03. Licenses are recorded per file. Summaries, not reproductions. The WCAG 2.2 Recommendation remains https://www.w3.org/TR/WCAG22/.
