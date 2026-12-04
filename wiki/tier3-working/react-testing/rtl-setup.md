# React Testing Library Setup (Tier 3)

> **Tier 3** | Source: Testing Library, React Testing Library setup | Authority: working | Derives From: `wiki/tier3-working/react-testing/overview.md`

## Summary

The library needs no configuration. A project still wants one custom `render` for providers, a DOM environment, and cleanup that matches the runner. The setup page's `data-cy` query factory is an example of the extension point. It is not a selector this wiki adopts.

## Key Concepts

### Custom render

Re-export `@testing-library/react` from `test-utils` and override `render` so a `wrapper` supplies the theme, the default-locale messages, the router, and the query client. Spread the caller's options after that default so one test can pass a different wrapper. Tests import `render` and `screen` from `test-utils`.

Babel 6 cannot override the named export. The page's CommonJS copy is for that compiler. A current toolchain does not need it.

Jest can resolve `test-utils` without a relative path through `moduleDirectories`. TypeScript uses `baseUrl` and `paths`. Create React App without TypeScript uses `jsconfig.json` for the same map. A new Vitest project can keep the relative import. Do not add a path alias only for one file.

### Custom queries

Add a query only when it stays user-centric. The page's `*ByDataCy` builder uses `buildQueries` and `queryAllByAttribute('data-cy')`, then replaces `render`, `screen`, and `within`. That attribute is the Cypress convention. Query priority already rejected it as the default. Do not copy the factory into `test-utils`.

### DOM environment

| Runner | What the page requires |
|--------|------------------------|
| Jest 28+ | Install `jest-environment-jsdom`. Set `testEnvironment: 'jsdom'`, or a `@jest-environment jsdom` docblock on the files that need a DOM. |
| Jest 27 | `jsdom` is not the default. The global value on the page is `jest-environment-jsdom`. |
| Jest 24 and lower | `jest-environment-jsdom-fifteen`, because the bundled jsdom is too old. Historical. Do not add it to a current project. |
| Node without Jest | `jsdom` and `global-jsdom`. Mocha uses `--require global-jsdom/register`. |
| Browser bundle | No jsdom. |

### Cleanup

Jest, Jasmine, and Mocha register `cleanup` through global `afterEach`. Vitest does too when `test.globals` is `true`. Otherwise a Vitest setup file imports `afterEach` from `vitest` and calls `cleanup` from `@testing-library/react`.

Skip automatic cleanup with `RTL_SKIP_AUTO_CLEANUP=true`, with `@testing-library/react/dont-cleanup-after-each` imported first, or by importing `@testing-library/react/pure`. Mocha watch mode only runs the injected cleanup once. Add a root hook that calls `cleanup` in `afterEach`.

The ESLint React preset forbids a manual `cleanup` when automatic cleanup is already on. Turn the env var on before you call `cleanup` yourself.

## Agent Guidance

### Do

- Centralize providers in `test-utils`.
- Give component tests a DOM environment.
- Call `cleanup` from a Vitest setup file when globals are off.

### Do Not

- Do not install `jest-environment-jsdom-fifteen` for a current Jest.
- Do not add `*ByDataCy` because the setup page shows it.
- Do not call `cleanup` in every test file when the runner already does.

## Checklist

- [ ] Providers are in one `render` wrapper
- [ ] Vitest either enables globals or cleans up in the setup file
- [ ] Jest 27+ sets `testEnvironment` to jsdom for component tests

## See Also

- wiki/tier3-working/react-testing/overview.md
- wiki/tier3-working/react-testing/rtl-api.md
- wiki/tier3-working/react-testing/jest-dom.md
- wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md
- wiki/tier3-working/typescript-frontend-testing/vitest-testing-in-practice.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/react-testing/rtl-setup.md`, captured 2026-12-03 from https://testing-library.com/docs/react-testing-library/setup/. MIT. Summary only.
