# React Testing Library introduction

> Captured: 2026-12-03 from https://testing-library.com/docs/react-testing-library/intro/
> Testing Library. MIT. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/react-testing/rtl-intro.md` from this summary.

## What it is

React Testing Library builds on DOM Testing Library and adds APIs for React components. Install `@testing-library/react` and its peer `@testing-library/dom`. TypeScript also needs `@types/react` and `@types/react-dom`.

It is not a test runner. The page recommends Jest and points at the setup page for other runners. It is a replacement for Enzyme. Enzyme can be used in the same style, and the extra Enzyme APIs make that style harder to keep.

## The problem it states

Tests should survive a refactor that changes implementation and keeps behavior. They should give confidence. They should not encode implementation details.

## The solution it states

Work with DOM nodes, not rendered component instances. Query the way a person would: label text for form controls, text for links and buttons. `data-testid` is an escape hatch when text and label are not practical. The library is a light layer on `react-dom` and `react-dom/test-utils`. Most query logic lives in DOM Testing Library. The guiding principle quoted on the page: the more tests resemble how the software is used, the more confidence they give.

Tutorials linked from the page (a video and an external article) were not ingested.
