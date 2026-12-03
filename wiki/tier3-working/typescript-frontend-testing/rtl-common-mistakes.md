# Common Mistakes with React Testing Library (Tier 3)

> **Tier 3** | Source: Kent C. Dodds, 2020-05-04 | Authority: working | Derives From: Testing Library queries

## Summary

This page is the list of Testing Library habits that produce weak failures or false confidence. The query priority itself is on the queries page. Where the 2020 post is unsure about `user-event`, current Testing Library and Storybook still say to prefer it over `fireEvent`, and this wiki follows that.

The post labels some items low. The overview treats the high items as rules and the low items as the default style for new tests.

## Key Concepts

| Habit | What to do instead |
|-------|--------------------|
| No Testing Library ESLint plugins | `eslint-plugin-testing-library` and `eslint-plugin-jest-dom` |
| `const wrapper = render(...)` | Destructure `rerender`, or use `screen` and leave the return value unused |
| `afterEach(cleanup)` | Rely on the automatic cleanup of current Testing Library releases |
| Queries taken from `render` | `screen.getByRole`. `screen.debug` for the document |
| `expect(button.disabled).toBe(true)` | `expect(button).toBeDisabled()` from `@testing-library/jest-dom` |
| `act(() => render(...))` and `act` around `fireEvent` | Nothing. Both are already wrapped. An `act` warning means the test is unfinished |
| `getByTestId` or `querySelector('.btn')` | `getByRole` with the accessible name |
| `role="button"` on a `<button>` | The native element. Add ARIA only for a widget HTML cannot express, using a WAI-ARIA pattern |
| `fireEvent.change` to simulate typing | `await userEvent.type(input, 'hello')` |
| `query*` used as "is it there?" | `get*` or `find*`. `query*` only for `not.toBeInTheDocument()` |
| `await waitFor(() => screen.getByRole(...))` | `await screen.findByRole(...)` |
| `await waitFor(() => {})` then an assertion | The assertion that must become true goes inside `waitFor` |
| Several assertions in one `waitFor` | One assertion inside. The rest after, so a failure does not burn the timeout |
| `fireEvent` or a snapshot inside `waitFor` | The callback runs more than once. Act outside. Wait, then snapshot |
| A bare `getByRole` with no `expect` | Allowed by the tool. Prefer `expect(...).toBeInTheDocument()` so a reader sees the assertion |

`getByRole('button', { name: /hello world/i })` matches text split across child elements. `getByText` of that same string does not. A missed role prints the roles that exist. Set `type` on an `input` so the role is `textbox` or `checkbox` rather than a generic input.

Query the default locale's visible text. A copy change that the product cares about should fail the test. A string that is not part of the contract can be a test id. That exception does not make test ids the default.

## Agent Guidance

### Do

- Turn on the two Testing Library ESLint plugins in the same change that adds component tests.
- Use `screen`, `user-event`, and `jest-dom` matchers.
- Put a single assertion in `waitFor`, and no clicks.

### Do Not

- Do not import `cleanup` to call it yourself.
- Do not wrap `render` or `userEvent` in `act`.
- Do not use `query*` except for absence.
- Do not add redundant ARIA to native controls.

## Checklist

- [ ] `screen` and a role query
- [ ] `userEvent` for typing and clicking
- [ ] A DOM matcher, not a raw boolean property
- [ ] `find*` or a single-assertion `waitFor` for async UI
- [ ] ESLint testing plugins cover the file

## See Also

- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md
- wiki/tier3-working/typescript-frontend-testing/testing-implementation-details.md
- wiki/tier3-working/typescript-frontend-testing/storybook-interaction-tests.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/typescript-frontend-testing/rtl-common-mistakes.md`, captured 2026-12-03 from https://kentcdodds.com/blog/common-mistakes-with-react-testing-library. © Kent C. Dodds. Summary only.
