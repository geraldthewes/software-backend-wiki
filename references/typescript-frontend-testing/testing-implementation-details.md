# Testing Implementation Details

> Captured: 2026-12-03 from https://kentcdodds.com/blog/testing-implementation-details
> Kent C. Dodds, 2020-08-17. © Kent C. Dodds. All rights reserved.
> Structured summary. Not a reproduction. Enzyme listings were not copied.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-frontend-testing/testing-implementation-details.md` from this summary.

## Definition

Implementation details are things users of the code will not typically use, see, or know about.

A React component has two users. The person in the browser sees and uses what `render` produces. The developer sees and uses the props they pass. The test should use those same surfaces. Enzyme APIs the post refuses: shallow rendering, `instance()`, `state()`, and `find('ComponentName')`.

The post's polarity: the test asks "does the software work". A pass is a positive. A fail is a negative.

- False negative: the test fails and the software still works. Typical cause is a refactor that renames state or a method. The test breaks because it was a third user of the component.
- False positive: the test passes and the software is broken. Typical cause is a handler that is no longer wired to the control the person clicks. A test of `setOpenIndex` never noticed.

React Testing Library avoids that by rendering with props, querying visible text, and clicking the rendered control. The same test survives a class component becoming a function component. The post says enzyme had trouble with hooks, so those tests could not protect a migration.

## What to test

1. Which untested part would be bad if it broke.
2. Narrow it to a unit or a few units.
3. Name the users (the developer who renders it, the person who clicks).
4. Write the manual steps for that user.
5. Turn the steps into a test.

The codesandbox linked from the post was not fetched. The exercise in the post: renaming the child component breaks an enzyme `find('AccordionContents')` and does not break a text query.
