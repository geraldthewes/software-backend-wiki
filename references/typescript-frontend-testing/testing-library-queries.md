# Testing Library — About Queries

> Captured: 2026-12-03 from https://testing-library.com/docs/queries/about/
> Query types, priority, screen, TextMatch, and the manual-query escape hatch.
> Per-query API pages were not ingested. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md` from this summary.

## Query variants

Queries find elements. The prefix decides the empty case, the many-match case, and whether the query retries.

| Query | 0 matches | 1 match | more than 1 | retries |
|-------|-----------|---------|-------------|---------|
| `getBy` | throw | element | throw | no |
| `queryBy` | `null` | element | throw | no |
| `findBy` | throw after timeout | element | throw | yes, default 1000 ms |
| `getAllBy` | throw | array | array | no |
| `queryAllBy` | `[]` | array | array | no |
| `findAllBy` | throw after timeout | array | array | yes, default 1000 ms |

`findBy` is `getBy` plus `waitFor`. It accepts `waitFor` options as the last argument. Use `getAllBy` or `queryAllBy` or `findAllBy` when more than one match is expected.

After a query, events come from the Events API or from `user-event`. Assertions often use Jest and `jest-dom`. `within` limits a query to the children of one element. Appearance and disappearance use `waitFor` or `findBy`.

## Priority

The order follows the guiding principles. Prefer queries that match how people find the element, including people who use assistive technology.

1. Queries accessible to everyone.
   - `getByRole`, usually with the accessible name: `getByRole('button', {name: /submit/i})`. This is the first choice. If a role query cannot see the element, the UI may be inaccessible.
   - `getByLabelText` for form fields.
   - `getByPlaceholderText` only when there is no label. A placeholder is not a label.
   - `getByText` for non-interactive text.
   - `getByDisplayValue` for the current value of a filled form control.
2. Semantic queries. Support varies across browsers and assistive technology.
   - `getByAltText` for elements that have `alt` (`img`, `area`, `input`, custom elements).
   - `getByTitle`. The title attribute is not consistently read and is not visible by default.
3. Test IDs.
   - `getByTestId` last. The user cannot see or hear it. Use it when role or text cannot work, for example when the text is dynamic.

## screen and TextMatch

Framework wrappers bind queries to the render container. `screen` binds them to `document.body`. Prefer `screen`. It needs a global DOM, such as Jest's `jsdom` environment. A script-tag test must load after `body`.

DOM Testing Library's unbound queries take the container as the first argument. Use `within` when the search must not see the whole document.

A `TextMatch` is a string, a regular expression, or `(content?, element?) => boolean`.

- `exact` defaults to `true`: full string, case-sensitive. `exact: false` matches a substring and ignores case. It has no effect on a regex or a function. Prefer a regex over `{exact: false}` when the match needs to be controlled.
- Text is normalized before matching: trim the ends, and collapse adjacent whitespace to one space.
- A `normalizer` option replaces that behavior. `getDefaultNormalizer({trim, collapseWhitespace})` keeps part of it. Both flags default to `true`.

## Manual queries

`container.querySelector` is an escape hatch. Querying by class or id is not recommended, because those are invisible to the user. If a non-semantic query is required, use a test id so the fallback is obvious and the HTML contract stays stable.

Testing Playground (the site and the Chrome extension) suggests a query for an element in the browser.
