# Common mistakes with React Testing Library

> Captured: 2026-12-03 from https://kentcdodds.com/blog/common-mistakes-with-react-testing-library
> Kent C. Dodds, 2020-05-04. © Kent C. Dodds. All rights reserved.
> Structured summary. Not a reproduction. Importance labels are the post's.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-frontend-testing/rtl-common-mistakes.md` from this summary.

## Mistakes

| Mistake | Importance in the post | Rule |
|---------|------------------------|------|
| No Testing Library ESLint plugins | medium | Use `eslint-plugin-testing-library` and `eslint-plugin-jest-dom`. create-react-app already depended on the first. |
| Name the render result `wrapper` | low | That name is from enzyme. Destructure what you need, or call the result `view`. |
| Call `cleanup` in `afterEach` | medium | Cleanup is automatic for major frameworks. |
| Destructure queries from `render` instead of using `screen` | medium | `screen` has been available since DOM Testing Library 6.11.0 and `@testing-library/react` 9. Use `screen` for queries and `screen.debug`. Avoid `container` and `baseElement`. |
| Assert a DOM property (`button.disabled`) | high | Use `@testing-library/jest-dom` (`toBeDisabled`). The failure prints the element. |
| Wrap `render` and `fireEvent` in `act` | medium | Both are already wrapped. An `act` warning means something unexpected is still happening. |
| `getByTestId` or `container.querySelector` when a role or label exists | high | Follow "Which Query Should I Use". Query the default locale's text so a translation that drops is visible. A copy change you care about should fail the test. The post notes that not everyone agrees. |
| Add `role` or `aria-*` that repeat the native semantics | high | A `<button>` is already a button. Add ARIA only when semantic HTML is not enough, and follow WAI-ARIA practices. Set `type` on inputs so the role is right. |
| `fireEvent.change` to type | medium | Prefer `@testing-library/user-event` `type`, which fires the key events. The post says user-event was not yet finished, which is why it was not inside DOM Testing Library, and still recommends it over `fireEvent`. |
| `query*` to assert presence | high | `query*` exists to return `null`. Use it only for absence. `get*` and `find*` print the document when they miss. |
| `waitFor(() => getBy...)` | high | Use `find*`. The error is better. |
| Empty `waitFor` callback | high | Put the assertion that must become true inside `waitFor`. |
| Several assertions in one `waitFor` | low | One assertion in the callback. The others run after, so a failure does not wait out the timeout. |
| Side effects inside `waitFor` | high | The callback runs on an interval and on DOM mutations. Clicks and snapshots do not belong there. Wait, then snapshot. |
| `get*` with no assertion | low | A throwing `get*` already fails the test. The post still writes `expect(...).toBeInTheDocument()` so the assertion is obvious. |

`*ByRole` is the default. The `name` option is the accessible name, so text split across elements still matches. A missed role prints the roles that do exist. Implicit roles count. A button does not need `role="button"`.
