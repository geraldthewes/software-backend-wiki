# Testing Library Guiding Principles (Tier 3)

> **Tier 3** | Source: Testing Library, Guiding Principles | Authority: working | Derives From: SWEBOK KA5

## Summary

Testing Library's rule for a coding agent is one sentence: the more a test resembles the way the software is used, the more confidence it can give. Utilities that render a component talk to DOM nodes. They do not talk to component instances, and they do not encourage the test to.

This page is the principle. Query order, `screen`, and the `get` / `query` / `find` table live on the queries page. The overview applies the principle when a blog sample disagrees with it.

## Key Concepts

A utility belongs in the library when it helps test the component the way a person would, when its API stays small, and when a rendering helper stays on the DOM. A simulated browser is a known trade-off. The test still drives the intended use, not a private method.

The two users from the implementation-details page are the person in the browser and the developer who passes props. A test written against `state()` or `instance()` invents a third user. That is the case this principle is written to prevent.

## Agent Guidance

### Do

- Render the component and interact with the nodes a person can use.
- Prefer a library API that finds those nodes over one that returns the component instance.
- Keep a custom render helper limited to providers and routes.

### Do Not

- Do not add a helper whose purpose is to read component state or to shallow-render.
- Do not treat a simulated DOM as permission to query by class or by component type.

## Checklist

- [ ] The test renders and uses the DOM
- [ ] No assertion reads a component instance or its state
- [ ] A custom render only supplies context the production tree also supplies

## See Also

- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md
- wiki/tier3-working/typescript-frontend-testing/testing-implementation-details.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier2-core/testing-strategies/test-pyramid.md

## Source

Structured summary in `references/typescript-frontend-testing/testing-library-principles.md`, captured 2026-12-03 from https://testing-library.com/docs/guiding-principles/. Testing Library project. See the project LICENSE.
