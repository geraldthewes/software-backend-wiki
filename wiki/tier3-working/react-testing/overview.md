# React Testing (Tier 3)

> **Tier 3** | Source: fourteen React testing documents in `references/react-testing/` | Authority: working | Derives From: SWEBOK KA5, `wiki/tier3-working/typescript-frontend-testing/overview.md`

## Summary

This page is the working guide for tests that render React. It reconciles fourteen sources captured on 2026-12-03: the React Testing Library introduction, FAQ, API, setup, and Enzyme migration guide; user-event v14 (introduction, setup, options, and the utility APIs those pages require); the jest-dom README; the eslint-plugin-testing-library README; React's `act` page and the `react-dom/test-utils` deprecation; three Kent C. Dodds posts (test isolation, the `act` warning, and custom hooks); and the Next.js testing overview.

Render the component with `@testing-library/react`. Find it with `screen` and a role. Act with a `userEvent.setup()` instance created before render, and `await` the call. Assert with a jest-dom matcher. Give each test its own render. Query priority, Mock Service Worker, Playwright, and the pyramid stay on the TypeScript and frontend testing pages. Open a source page for that document's rule. Open this page when two of them disagree.

SWEBOK KA5 and the Tier 2 testing pages win on test levels, coverage targets, properties, and mutation score. A 2018 or 2020 code sample loses to the current Testing Library or React page on an API.

## Key Concepts

### Source map

| Page | Source | Read it for |
|------|--------|-------------|
| `wiki/tier3-working/react-testing/rtl-intro.md` | React Testing Library introduction | DOM nodes, not instances. Not a test runner |
| `wiki/tier3-working/react-testing/rtl-api.md` | React Testing Library API | `render`, `renderHook`, `configure`, Strict Mode |
| `wiki/tier3-working/react-testing/rtl-setup.md` | React Testing Library setup | Providers, Vitest cleanup, jsdom |
| `wiki/tier3-working/react-testing/rtl-faq.md` | React Testing Library FAQ | Errors, mocks, which level |
| `wiki/tier3-working/react-testing/migrate-from-enzyme.md` | Migrate from Enzyme | Side-by-side port. No `instance()` |
| `wiki/tier3-working/react-testing/user-event.md` | user-event v14 | `setup()`, `advanceTimers`, `selectOptions` |
| `wiki/tier3-working/react-testing/jest-dom.md` | jest-dom | Matcher choice and the Vitest import |
| `wiki/tier3-working/react-testing/eslint-plugin-testing-library.md` | eslint-plugin-testing-library | The React preset, on test files only |
| `wiki/tier3-working/react-testing/react-act.md` | React `act` | `await act(async () => ...)`. Sync `act` goes away |
| `wiki/tier3-working/react-testing/react-dom-test-utils.md` | `react-dom/test-utils` deprecation | Import `act` from `react`. The other APIs are gone |
| `wiki/tier3-working/react-testing/test-isolation.md` | Kent C. Dodds, 2018-07-02 | One render per test. One use case can hold several assertions |
| `wiki/tier3-working/react-testing/act-warning.md` | Kent C. Dodds, 2020-02-03 | The warning means an update you did not assert |
| `wiki/tier3-working/react-testing/custom-hooks.md` | Kent C. Dodds, 2020-03-22 | Example component first. `renderHook` for a published hook |
| `wiki/tier3-working/react-testing/nextjs-testing.md` | Next.js testing overview | Async Server Components use end-to-end tests |

### Authority resolution

| Conflict | Winner | Rule an agent applies |
|----------|--------|------------------------|
| React's `act` page renders with `createRoot` and `querySelector`. The same page says React Testing Library's helpers are already wrapped | React Testing Library for component tests | `render` from `@testing-library/react`. Call `act` only for an update those helpers do not wrap |
| `react-dom/test-utils` replaces `Simulate` with `fireEvent`. The FAQ's samples use `fireEvent` and `container.firstChild` | user-event v14, the migration page, and `screen` | `user.type`, `user.click`, `user.clear`, `user.upload`, and `user.selectOptions`. `fireEvent` only when user-event has no API for that interaction. Do not walk the DOM with `firstChild` |
| Kent's 2018 and 2020 samples call `userEvent.click` with no `setup()` and no `await`, and import `@testing-library/jest-dom/extend-expect` | user-event v14 and the current jest-dom README | `const user = userEvent.setup()` before `render`. `await` every interaction. Jest registers `@testing-library/jest-dom`. Vitest 5 registers `@testing-library/jest-dom/vitest` |
| Kent wraps `jest.advanceTimersByTime` in sync `act`. user-event's options page says to pass `advanceTimers` and not to set `delay: null` | Both, split by who owns the clock | A `user-event` session under fake timers gets `advanceTimers`. Since v14.1, leave `delay` at its default. An interval the test advances with no user-event call uses `await act(async () => { jest.advanceTimersByTime(ms) })` |
| Kent's posts use sync `act(() => ...)` and mention `react-dom/test-utils` | React's `act` page and the deprecation warning | `await act(async () => { ... })`. In a React Testing Library file, import `act` from `@testing-library/react`. That re-export forwards to `react`. Do not import from `react-dom/test-utils` |
| The API page says prefer `render` over `renderHook`. Kent prefers an example component and uses `renderHook` when the example is the problem | Both | An application hook is tested through a component. `renderHook` is for a published hook, or for a case the example component cannot reach. Do not call a hook as a plain function, and do not mock `useState` |
| Kent puts several assertions in one use-case test. The Vitest page says one behavior per test | The use case | One test, one use case, its own `render`. Several assertions inside that use case are allowed. An edge case is another test. Do not share one render across `test` calls. Do not walk unrelated product areas in one test |
| The setup page builds `*ByDataCy` queries. The intro says `data-testid` is an escape hatch | Query priority on the frontend testing pages | Do not add `data-cy` queries. Role, then label, then text |
| The React preset omits `prefer-user-event` and `prefer-user-event-setup` | The user-event introduction | Enable `plugin:testing-library/react` on test files, and turn those two rules on. Do not also extend the DOM preset |
| `configure({ reactStrictMode })` defaults to `false`. The React Strict Mode page says wrap the root | The Strict Mode page for a new suite | A new React test suite sets `reactStrictMode: true` so tests see the development checks. The library default stays false until that call |
| The introduction recommends Jest. The frontend testing pages say a new UI suite uses Vitest | The frontend testing pages | React Testing Library is runner-agnostic. A new suite uses Vitest. Leave a Jest suite on Jest |
| Next.js calls a component test a unit test and lists Jest, Cypress, Playwright, and Vitest as peers | The pyramid, and the frontend runner rules | Client components use Vitest and React Testing Library. End-to-end journeys, and async Server Components, use Playwright. Cypress stays where the repository already uses it. A snapshot is not the behavior assertion |
| The FAQ says a `<select>` must use `fireEvent.change` | `user.selectOptions` on the utility page the introduction's interaction model requires | `await user.selectOptions(screen.getByRole('listbox'), value)`. Multiple selection needs the `multiple` attribute |

### What one React component test contains

Create the user with `userEvent.setup()` before `render`. Pass providers through a custom `render` whose `wrapper` is the theme, router, and query client the screen needs. Query with `screen.getByRole`. `await user.click` or `await user.type`. Assert with `toBeDisabled`, `toHaveTextContent`, `toHaveValue`, or `toHaveFormValues`. A form needs a `name` before `getByRole('form')` matches.

`getByRole` already throws when the element is missing. Keep `expect(...).toBeInTheDocument()` when a reader should see the assertion. Use `query*` only with `not.toBeInTheDocument()`. Use `find*` when the element appears later.

A failure should name the use case in the test title.

### Layout

```text
src/test-utils.tsx                 # re-exports @testing-library/react, overrides render with providers
src/vitest-setup.ts                # jest-dom/vitest, and cleanup when globals are off
src/Counter.tsx
src/Counter.test.tsx               # one render inside each test
src/hooks/useUndo.ts
src/hooks/useUndo.example.tsx      # the component a person uses; the hook test renders this
e2e/signup.spec.ts                 # Playwright, including an async Server Component flow
```

The Vitest config uses a DOM environment for component tests. Jest 28 and later set `testEnvironment: 'jsdom'` and depend on `jest-environment-jsdom`.

## Agent Guidance

### Do

- Install `@testing-library/react`, `@testing-library/dom`, `@testing-library/user-event`, and `@testing-library/jest-dom`. Add `@types/react` and `@types/react-dom` for TypeScript.
- Call `userEvent.setup()` before `render`, in the test. `await` the interaction.
- Put shared providers in a custom `render`. Spread the caller's options after the default `wrapper`.
- Enable `reactStrictMode` for a new suite. Set `global` only if you are not using React Testing Library and you call `act` yourself.
- On Vitest without `globals: true`, call `cleanup()` from a setup `afterEach`.
- Enable `eslint-plugin-testing-library`'s React preset on test files only, plus `prefer-user-event` and `prefer-user-event-setup`. Install `eslint-plugin-jest-dom` as the jest-dom README asks. Its rule list is not on this page.
- For a published hook, use `renderHook` and `await act(async () => { result.current.update() })`. Read `result.current`.
- For an async Server Component in Next.js, write the end-to-end test. The setup guides linked from that overview were not ingested.
- Port Enzyme one test at a time, with both runners alive until the file is gone.

### Do Not

- Do not import `act`, `Simulate`, or `renderIntoDocument` from `react-dom/test-utils`.
- Do not wrap `render` or `user.click` in `act`.
- Do not render once for the whole file, and do not render in `beforeEach` when a setup function called inside the test can show the props.
- Do not call `cleanup` yourself when automatic cleanup is on.
- Do not query through `container`, `firstChild`, or `querySelector` when a role or label exists.
- Do not shallow-render, call `instance()` or `state()`, or find by component type.
- Do not set `delay: null` to silence fake timers.
- Do not add a `data-cy` query helper from the setup example.
- Do not unit-render an async Server Component that the tool cannot render. Use the end-to-end test.
- Do not treat Next.js's "a component is a unit" wording as a change to the pyramid.

## Checklist

- [ ] `userEvent.setup()` runs before `render`, and the interaction is awaited
- [ ] Each test renders its own tree. The title is one use case
- [ ] Queries come from `screen` and use a role or an accessible name
- [ ] Assertions use a current jest-dom matcher. `toBeEmpty`, `toBeInTheDOM`, and `toHaveDescription` are absent
- [ ] `act` is `await act(async () => ...)` and only where React Testing Library does not already wrap the update
- [ ] The React ESLint preset covers the test file. `prefer-user-event` and `prefer-user-event-setup` are on
- [ ] Providers live in the custom `render`. A new suite enables `reactStrictMode`
- [ ] A published hook uses `renderHook` or an example component. It is not called as a plain function
- [ ] An async Server Component is covered by an end-to-end test
- [ ] Enzyme APIs are not added. An existing Enzyme test is ported in place rather than copied

## See Also

- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md
- wiki/tier3-working/typescript-frontend-testing/rtl-common-mistakes.md
- wiki/tier3-working/react-testing/user-event.md
- wiki/tier3-working/react-testing/react-act.md
- wiki/tier3-working/typescript-react-frontend/strict-mode.md
- wiki/tier3-working/checklists/testing-review.md

## Source

Structured summaries in `references/react-testing/` of the fourteen documents listed in `references/react-testing/SOURCE.txt`, captured 2026-12-03. Testing Library packages are MIT. React documentation is CC BY 4.0. Kent C. Dodds's posts are © Kent C. Dodds, summarized only. The Next.js overview's linked setup guides were not ingested. user-event's keyboard, pointer, convenience, and clipboard pages were not ingested. Per-rule docs for `eslint-plugin-testing-library` were not ingested.
