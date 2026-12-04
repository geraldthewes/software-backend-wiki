# React Testing Library setup

> Captured: 2026-12-03 from https://testing-library.com/docs/react-testing-library/setup/
> Testing Library. MIT. Structured summary. Not a reproduction.
> The data-cy custom-query example follows a Cypress convention. It is not the query priority.

Read-only after ingest. Re-synthesize `wiki/tier3-working/react-testing/rtl-setup.md` from this summary.

## No required config

The library runs without configuration. The page demonstrates Jest and says other runners work.

## Custom render

Put providers in one module that re-exports `@testing-library/react` and overrides `render`. Pass `wrapper` so the providers wrap `ui`. Spread the caller's options after the default wrapper so a test can replace it. The page shows a theme provider and a translation provider with the default locale strings.

Babel versions before 7 cannot override the named export. The workaround is a CommonJS module that copies the React Testing Library exports and replaces `render`. That workaround is for Babel 6.

To import `test-utils` without a relative path, add the folder to Jest `moduleDirectories` and, for TypeScript, set `compilerOptions.baseUrl` and `paths`. Create React App without TypeScript uses `jsconfig.json` for the same paths.

## Custom queries

The page says you generally should not add custom queries, and a new query should still be user-centric. The worked example builds `*ByDataCy` with `queryHelpers.queryAllByAttribute('data-cy')` and `buildQueries`, then merges them into `queries` and re-exports `render`, `screen` (`within(document.body, allQueries)`), and `within`.

## Jest and the DOM

Jest 28 and later: install `jest-environment-jsdom` yourself. `jsdom` is not the default. Set `testEnvironment: 'jsdom'`, or a docblock `@jest-environment jsdom` on the files that need it.

Jest 27: the same default change. The page's environment string for the global setting is `jest-environment-jsdom`.

Jest 24 and lower, with defaults: the bundled jsdom is too old for React Testing Library. The page recommends `jest-environment-jsdom-fifteen`. Treat that package as historical.

Browser tests bundled with webpack work without jsdom. Node tests without Jest need `jsdom` and `global-jsdom`. Mocha: `--require global-jsdom/register`.

## Cleanup

`cleanup` runs after each test when the runner provides a global `afterEach` (Jest, Jasmine, Mocha). Skip it with `RTL_SKIP_AUTO_CLEANUP=true`, or import `@testing-library/react/dont-cleanup-after-each` before `@testing-library/react` (Jest `setupFiles`, or Mocha `-r`). Importing `@testing-library/react/pure` also skips registering `afterEach`.

Mocha watch mode runs the global cleanup only the first time. Add a root hook that calls `cleanup` in `afterEach`.

Vitest: automatic cleanup needs `test.globals: true`. Without globals, a setup file imports `cleanup` from `@testing-library/react` and `afterEach` from `vitest`, and calls `cleanup` after each test.
