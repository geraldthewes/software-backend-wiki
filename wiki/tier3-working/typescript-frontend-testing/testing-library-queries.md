# Testing Library Queries (Tier 3)

> **Tier 3** | Source: Testing Library, About Queries | Authority: working | Derives From: SWEBOK KA5

## Summary

Queries are how a Testing Library test finds a node. The prefix decides what happens when nothing matches, when several nodes match, and whether the query waits. The recommended order follows the guiding principles: role and accessible name first, test id last.

Cypress's best-practices page ranks a `data-*` attribute above role and text. For a Testing Library test, this page wins. The overview records that split.

## Key Concepts

### Variants

| Query | Nothing matches | One match | Several matches | Waits |
|-------|-----------------|-----------|-----------------|-------|
| `getBy` | throw | element | throw | no |
| `queryBy` | `null` | element | throw | no |
| `findBy` | throw after the timeout | element | throw | yes, default 1000 ms |
| `getAllBy` | throw | array | array | no |
| `queryAllBy` | `[]` | array | array | no |
| `findAllBy` | throw after the timeout | array | array | yes |

`findBy` is `getBy` plus `waitFor`. Use an `All` query when several matches are the point. Use `queryBy` only to assert absence. A `getBy` or `findBy` that misses prints the document. A `queryBy` that misses returns `null`, and the assertion can only say that null is absent.

### Priority

1. `getByRole`, with the accessible name. A button does not need an explicit `role` attribute. If no role query can see the control, treat the UI as inaccessible and fix the markup.
2. `getByLabelText` for form fields.
3. `getByPlaceholderText` only when there is no label. A placeholder is not a label.
4. `getByText` for non-interactive text.
5. `getByDisplayValue` for a filled control.
6. `getByAltText`, then `getByTitle`. Title is poorly supported.
7. `getByTestId` when the text is dynamic or role and text cannot express the node.

### screen and matching

Prefer `screen` from the framework package (`@testing-library/react` and the others re-export it). It queries `document.body`. Pass a container only when the search must be narrower, or use `within`.

A matcher is a string, a regular expression, or a function `(content, element) => boolean`. Strings are exact and case-sensitive unless `exact: false`. Prefer a regex when the match is partial. Text is trimmed and internal whitespace is collapsed before matching. A custom `normalizer` replaces that step. `getDefaultNormalizer` keeps trim or collapse on their own.

`container.querySelector` by class or id is an escape hatch, not the default. If the test must leave semantic queries, use a test id so the fallback is visible in the HTML.

## Agent Guidance

### Do

- Start with `screen.getByRole` and a name regex.
- Use `findByRole` for a node that appears after an action.
- Use `queryByRole` with `not.toBeInTheDocument()` for absence.
- Query the default locale's text when a missing translation should fail the test.

### Do Not

- Do not use `query*` to prove an element exists.
- Do not query by class, id, or component display name.
- Do not add `role="button"` to a `<button>`.
- Do not destructure queries from `render` when `screen` is available.

## Checklist

- [ ] The query is the highest priority that can see the element
- [ ] Presence uses `get*` or `find*`. Absence uses `query*`
- [ ] The test uses `screen` or `within`, not a stored wrapper
- [ ] A test id is explained by the text being dynamic or the role being unavailable

## See Also

- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/testing-library-principles.md
- wiki/tier3-working/typescript-frontend-testing/rtl-common-mistakes.md
- wiki/tier3-working/typescript-frontend-testing/playwright.md
- wiki/tier3-working/typescript-frontend-testing/cypress.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/typescript-frontend-testing/testing-library-queries.md`, captured 2026-12-03 from https://testing-library.com/docs/queries/about/. Per-query API pages were not ingested.
