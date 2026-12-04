# eslint-plugin-testing-library

> Captured: 2026-12-03 from https://github.com/testing-library/eslint-plugin-testing-library
> README on main. MIT. Structured summary. Not a reproduction.
> Per-rule documents under `docs/rules/` were not ingested.
> Preset membership is the README table.

Read-only after ingest. Re-synthesize `wiki/tier3-working/react-testing/eslint-plugin-testing-library.md` from this summary.

## Install

Node `^18.18.0`, `^20.9.0`, or `>=21.1.0`. ESLint, then `eslint-plugin-testing-library` as a dev dependency. A global ESLint needs a global plugin. Migration guides for v4, v5, v6, and v7 are linked and were not ingested.

## Scope

Do not enable the plugin for the whole project. Put it on test files. The README's Jest-shaped glob is `**/__tests__/**/*.[jt]s?(x)` and `**/?(*.)+(spec|test).[jt]s?(x)`. Legacy config uses `overrides`. A folder of tests can use a nested ESLint config instead.

## One preset

Presets are per library and are not combined. React tests use `plugin:testing-library/react` only, not also `plugin:testing-library/dom`. Flat config uses `testingLibrary.configs['flat/react']` spread into an object whose `files` glob matches tests. The same `flat/` prefix exists for `dom`, `angular`, `vue`, `svelte`, and `marko`.

## React preset

Error column (React badge):

`await-async-events`, `await-async-queries`, `await-async-utils`, `no-await-sync-events`, `no-await-sync-queries`, `no-container`, `no-dom-import`, `no-global-regexp-flag-in-query`, `no-manual-cleanup`, `no-node-access`, `no-promise-in-fire-event`, `no-render-in-lifecycle`, `no-unnecessary-act`, `no-wait-for-multiple-assertions`, `no-wait-for-side-effects`, `no-wait-for-snapshot`, `prefer-find-by`, `prefer-presence-queries`, `prefer-query-by-disappearance`, `prefer-screen-queries`, `render-result-naming-convention`.

Warn column: `no-debugging-utils`.

Not in the React preset: `consistent-data-testid`, `no-test-id-queries`, `prefer-explicit-assert`, `prefer-implicit-assert`, `prefer-query-matchers`, `prefer-user-event`, `prefer-user-event-setup`.

The sample manual config sets `await-async-queries` and `no-await-sync-queries` to error, `no-debugging-utils` to warn, and `no-dom-import` to off. That sample is not the React preset. React tests keep `no-dom-import` because the preset turns it on: import from `@testing-library/react`, not from DOM Testing Library.

Rule descriptions in the table, shortened:

| Rule | Description in the README |
|------|----------------------------|
| `await-async-events` | Handle promises from async event methods |
| `await-async-queries` | Handle promises from async queries |
| `await-async-utils` | Await promises from async utils |
| `no-await-sync-events` | No `await` on a sync event |
| `no-await-sync-queries` | No `await` on a sync query |
| `no-container` | No `container` methods |
| `no-debugging-utils` | No `debug` left in |
| `no-dom-import` | Do not import DOM Testing Library |
| `no-global-regexp-flag-in-query` | No `/g` flag in a query |
| `no-manual-cleanup` | Do not call `cleanup` |
| `no-node-access` | No node traversal such as `firstChild` |
| `no-promise-in-fire-event` | No promise handed to `fireEvent` |
| `no-render-in-lifecycle` | Do not `render` in a lifecycle hook |
| `no-unnecessary-act` | Do not wrap APIs that already use `act` |
| `no-wait-for-multiple-assertions` | One assertion in `waitFor` |
| `no-wait-for-side-effects` | No side effects in `waitFor` |
| `no-wait-for-snapshot` | No snapshot in `waitFor` |
| `prefer-find-by` | `find*` instead of `waitFor` plus `get*` |
| `prefer-presence-queries` | Presence queries where the element should exist |
| `prefer-query-by-disappearance` | `query*` when waiting for disappearance |
| `prefer-screen-queries` | `screen` |
| `render-result-naming-convention` | Name the render result without the enzyme `wrapper` habit |

`prefer-user-event` and `prefer-user-event-setup` exist and are off in the React preset.
