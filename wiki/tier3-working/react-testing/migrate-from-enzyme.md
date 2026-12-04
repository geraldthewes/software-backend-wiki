# Migrate from Enzyme (Tier 3)

> **Tier 3** | Source: Testing Library, Migrate from Enzyme | Authority: working | Derives From: `wiki/tier3-working/react-testing/overview.md`

## Summary

Enzyme stays in the suite only while a file is being ported. The two libraries run side by side. Each ported test renders output and talks to it the way a person would. Shallow rendering, `instance()`, `state()`, and `wrapper.update()` do not come across.

## Key Concepts

Install `@testing-library/react`, `@testing-library/jest-dom`, `@testing-library/user-event`, and `@testing-library/dom`. Import `render` and `screen`. The runner stays. `describe` and `it` still run. The page prefers `test`, because a flat test is easier to read than a nested one. Nesting is not forbidden.

`render` corresponds to Enzyme's `mount`, not `shallow`. Cleanup is automatic, so delete the Enzyme `afterEach` that unmounted a wrapper. Query the heading with `getByRole('heading')` and the fields with `toHaveFormValues`. A `<form>` has the `form` role only when it has a `name`.

`userEvent.setup()` then `await user.click` on a label checks the labeled checkbox. That replaces `Simulate` and, for ordinary clicks, `fireEvent`.

There is no API to call a class method from the test. Find the thing the person does that runs the method, and do that. If a child has to be replaced, use the runner's mock as the FAQ describes. Do not keep a shallow renderer for the port.

`testing-playground.com` can suggest a query. The suggestion still has to follow query priority.

The Welcome component listing on the page was not copied.

## Agent Guidance

### Do

- Port one Enzyme test at a time in the file you are already changing.
- Replace `wrapper.find('h1')` with `screen.getByRole('heading')`.
- Replace a click with `await user.click`.

### Do Not

- Do not rewrite the whole Enzyme suite in a drive-by change.
- Do not keep `wrapper.update()`, `instance()`, or `state()` in the ported test.
- Do not introduce Enzyme into a file that does not have it.

## Checklist

- [ ] The ported test uses `screen` and a role or label
- [ ] Enzyme is gone from that test
- [ ] Neighboring Enzyme tests in other files were left alone

## See Also

- wiki/tier3-working/react-testing/overview.md
- wiki/tier3-working/react-testing/rtl-intro.md
- wiki/tier3-working/react-testing/user-event.md
- wiki/tier3-working/typescript-frontend-testing/testing-implementation-details.md
- wiki/tier3-working/typescript-frontend-testing/rtl-common-mistakes.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/react-testing/migrate-from-enzyme.md`, captured 2026-12-03 from https://testing-library.com/docs/react-testing-library/migrate-from-enzyme/. MIT. Summary only.
