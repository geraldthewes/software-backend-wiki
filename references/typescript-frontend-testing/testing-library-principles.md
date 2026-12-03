# Testing Library — Guiding Principles

> Captured: 2026-12-03 from https://testing-library.com/docs/guiding-principles/
> Testing Library project. See the project LICENSE (MIT). Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-frontend-testing/testing-library-principles.md` from this summary.

## Principle

The more tests resemble the way the software is used, the more confidence they can give. The page attributes that sentence to Kent C. Dodds.

The library exposes methods that encourage tests of web pages as they are used. A utility is included when:

1. If it renders components, it deals with DOM nodes, not component instances, and it does not encourage dealing with instances.
2. It is generally useful for testing application components the way a user would. A computer and a simulated browser are a trade-off. Utilities should still encourage the intended use.
3. The implementation and the API stay simple and flexible.

The library is meant to stay light, simple, and understandable.
