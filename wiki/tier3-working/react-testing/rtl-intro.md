# React Testing Library Introduction (Tier 3)

> **Tier 3** | Source: Testing Library, React Testing Library introduction | Authority: working | Derives From: `wiki/tier3-working/react-testing/overview.md`

## Summary

React Testing Library is the React adapter over DOM Testing Library. It is the library this wiki uses to render a component and read the DOM a person would see. It is not a test runner, and it is not Enzyme.

The introduction's recommendation of Jest loses to the frontend testing pages: a new suite uses Vitest. The queries it points at are specified on the query page, not restated here.

## Key Concepts

Install `@testing-library/react` and the peer `@testing-library/dom`. TypeScript also needs `@types/react` and `@types/react-dom`.

The library is a thin layer on `react-dom` and `react-dom/test-utils`. Tests receive DOM nodes. They find form controls by label and buttons and links by their text. `data-testid` is the escape hatch when text and label are not practical. That hatch does not outrank the query priority.

Enzyme can be written in this style. Its extra APIs make the style easy to leave. New tests do not add Enzyme. A file that already uses Enzyme is ported with the migration page, one test at a time.

The linked video and the external tutorial were not ingested.

## Agent Guidance

### Do

- Render with `@testing-library/react` and query the DOM.
- Keep the runner the repository already has. Choose Vitest when the repository has none.

### Do Not

- Do not treat this package as the test runner.
- Do not add Enzyme to a new test.

## Checklist

- [ ] The test imports `render` and `screen` from `@testing-library/react` or from the project's `test-utils`
- [ ] Assertions talk about the DOM the person sees

## See Also

- wiki/tier3-working/react-testing/overview.md
- wiki/tier3-working/react-testing/rtl-api.md
- wiki/tier3-working/react-testing/migrate-from-enzyme.md
- wiki/tier3-working/typescript-frontend-testing/testing-library-principles.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/react-testing/rtl-intro.md`, captured 2026-12-03 from https://testing-library.com/docs/react-testing-library/intro/. MIT. Summary only.
