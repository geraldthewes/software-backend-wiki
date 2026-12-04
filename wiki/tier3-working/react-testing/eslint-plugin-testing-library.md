# eslint-plugin-testing-library (Tier 3)

> **Tier 3** | Source: eslint-plugin-testing-library README | Authority: working | Derives From: `wiki/tier3-working/react-testing/overview.md`

## Summary

The plugin encodes the Testing Library mistakes as lint rules. React tests enable the React preset and no other Testing Library preset. Two user-event rules sit outside that preset and this wiki turns them on, because user-event v14 requires `setup()`.

Per-rule documents were not ingested. The names and the preset column are the README table.

## Key Concepts

Node is `^18.18.0`, `^20.9.0`, or `>=21.1.0`. Install ESLint and `eslint-plugin-testing-library`. Limit the plugin to test files. The README's glob matches Jest's default: `**/__tests__/**/*.[jt]s?(x)` and `**/?(*.)+(spec|test).[jt]s?(x)`. Legacy ESLint uses `overrides`. Flat config spreads `testingLibrary.configs['flat/react']` into an object that sets `files`.

`plugin:testing-library/react` is the whole preset. Adding `plugin:testing-library/dom` beside it is the combination the README forbids.

React preset, error:

`await-async-events`, `await-async-queries`, `await-async-utils`, `no-await-sync-events`, `no-await-sync-queries`, `no-container`, `no-dom-import`, `no-global-regexp-flag-in-query`, `no-manual-cleanup`, `no-node-access`, `no-promise-in-fire-event`, `no-render-in-lifecycle`, `no-unnecessary-act`, `no-wait-for-multiple-assertions`, `no-wait-for-side-effects`, `no-wait-for-snapshot`, `prefer-find-by`, `prefer-presence-queries`, `prefer-query-by-disappearance`, `prefer-screen-queries`, `render-result-naming-convention`.

React preset, warn: `no-debugging-utils`.

Off in the React preset: `consistent-data-testid`, `no-test-id-queries`, `prefer-explicit-assert`, `prefer-implicit-assert`, `prefer-query-matchers`, `prefer-user-event`, `prefer-user-event-setup`.

Turn `prefer-user-event` and `prefer-user-event-setup` on for React tests. Leave `no-test-id-queries` off. A test id remains the escape hatch on the query page. Leave `consistent-data-testid` off unless the repository already has a test-id grammar.

`no-dom-import` is on in the React preset, so tests import `@testing-library/react` rather than `@testing-library/dom`. The README's tiny hand-written example sets `no-dom-import` off. That example is not the preset.

`no-manual-cleanup` matches the setup page: do not call `cleanup` when the runner already does. `no-unnecessary-act` matches the rule against wrapping `render` and `user.click`. `prefer-find-by`, `no-wait-for-multiple-assertions`, `no-wait-for-side-effects`, and `no-wait-for-snapshot` match the common-mistakes page.

Migration guides for plugin versions 4, 5, 6, and 7 were not ingested.

## Agent Guidance

### Do

- Enable the React preset only on test files.
- Enable `prefer-user-event` and `prefer-user-event-setup` at error.
- Install `eslint-plugin-jest-dom` as well. Its rules are a separate README.

### Do Not

- Do not extend `plugin:testing-library/dom` and `plugin:testing-library/react` together.
- Do not enable `no-test-id-queries` as a ban on the escape hatch.
- Do not apply the plugin to production source.

## Checklist

- [ ] Test files extend `plugin:testing-library/react` or `flat/react`
- [ ] `prefer-user-event` and `prefer-user-event-setup` are errors
- [ ] Production files are outside the override

## See Also

- wiki/tier3-working/react-testing/overview.md
- wiki/tier3-working/react-testing/jest-dom.md
- wiki/tier3-working/react-testing/user-event.md
- wiki/tier3-working/typescript-frontend-testing/rtl-common-mistakes.md
- wiki/tier3-working/typescript-react-frontend/typescript-eslint-configs.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/react-testing/eslint-plugin-testing-library.md`, captured 2026-12-03 from https://github.com/testing-library/eslint-plugin-testing-library. MIT. Summary only. Per-rule docs were not ingested.
