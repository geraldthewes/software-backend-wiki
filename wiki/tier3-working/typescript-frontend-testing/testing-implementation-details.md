# Testing Implementation Details (Tier 3)

> **Tier 3** | Source: Kent C. Dodds, 2020-08-17 | Authority: working | Derives From: Testing Library guiding principles

## Summary

An implementation detail is something the users of the code do not use, see, or know about. For a component, those users are the person in the browser and the developer who passes props. A test that calls `setState` through the instance, reads `state`, or finds a child by its component name is a third user. Refactors break that test even when the screen is unchanged, and real breaks slip through when the test never clicked the control.

Enzyme is the tool the post is leaving. Do not add it. The false-positive and false-negative wording below uses the post's polarity so later notes do not flip it.

## Key Concepts

The test asks whether the software works. A pass is a positive result. A failure is a negative result.

| Outcome | Name in the post | What happened |
|---------|------------------|---------------|
| Test fails, software works | False negative | A rename of state or of a method. The usual result of testing internals |
| Test passes, software is broken | False positive | The click handler is no longer wired. A test of the method never noticed |

The test that survives both cases renders with the props a developer would pass, queries the text a person would read, and clicks the control a person would click. The same test stays green across a class component and a function component, which is the migration the post says enzyme could not protect.

How to choose the test:

1. Name the untested behavior that would hurt if it broke.
2. Narrow it to a unit or a few units.
3. Name the users.
4. Write the manual steps those users would perform.
5. Automate that list.

Renaming a child component breaks `find('AccordionContents')`. It does not break a query for the text that child renders.

## Agent Guidance

### Do

- Assert the props in and the DOM out.
- Click the control that is supposed to invoke a callback, then assert the callback's arguments or the DOM that follows.
- Keep a component test able to run unchanged after a state rename.

### Do Not

- Do not call `instance()`, `state()`, or `find` with a component type.
- Do not shallow-render.
- Do not add a test whose only assertion is the shape of internal state.

## Checklist

- [ ] A reader can list the user action the test performs
- [ ] No assertion mentions state keys or child component names
- [ ] A broken event binding fails this test
- [ ] A behavior-preserving rename does not

## See Also

- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/testing-library-principles.md
- wiki/tier3-working/typescript-frontend-testing/rtl-common-mistakes.md
- wiki/tier3-working/typescript-frontend-testing/webdev-what-to-test.md
- wiki/tier2-core/testing-strategies/test-pyramid.md

## Source

Structured summary in `references/typescript-frontend-testing/testing-implementation-details.md`, captured 2026-12-03 from https://kentcdodds.com/blog/testing-implementation-details. © Kent C. Dodds. Summary only. The component listings were not copied.
