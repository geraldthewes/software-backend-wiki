# jest-dom (Tier 3)

> **Tier 3** | Source: `@testing-library/jest-dom` README, via the ecosystem page | Authority: working | Derives From: `wiki/tier3-working/react-testing/overview.md`

## Summary

jest-dom replaces `expect(button.disabled).toBe(true)` with a matcher whose failure prints the element. Register it once in the runner setup. The ecosystem page is the install pointer. The matcher rules are the README.

The README fetch stopped inside `toHaveAccessibleDescription`. Matcher names after that point are from the table of contents. Their precise failure behavior was not read. `eslint-plugin-jest-dom` is recommended there and its rules were not ingested.

## Key Concepts

| Runner | Import |
|--------|--------|
| Jest | `import '@testing-library/jest-dom'` in `setupFilesAfterEnv`. Use a `.ts` setup file and list it in `include`. |
| Jest with `@jest/globals` and `injectGlobals: false` | `@testing-library/jest-dom/jest-globals` |
| Vitest 5, jest-dom v8 | `@testing-library/jest-dom/vitest` in `setupFiles`. Add `@testing-library/jest-dom` to `compilerOptions.types` when the setup needs it. |
| Vitest 4 | Stay on jest-dom v7. v8 does not support it. |
| Another Jest-like `expect` | `expect.extend` from `@testing-library/jest-dom/matchers`. |

`get*` throws before a negative matcher can run. Absence uses `query*` and `not.toBeInTheDocument()`.

| Matcher | Use it for |
|---------|------------|
| `toBeDisabled` / `toBeEnabled` | The `disabled` attribute, including a disableable control inside a disabled `fieldset`. Ignores `aria-disabled`. An anchor with a `disabled` attribute is not disabled. |
| `toBeInTheDocument` | Attached to the document. A detached node fails. Use `toContainElement` to search a detached tree. |
| `toBeVisible` | Shown: not `display: none`, not `visibility: hidden` or `collapse`, not `opacity: 0`, no hidden ancestor, no `hidden` attribute, and a `<details>` is `open`. |
| `toBeEmptyDOMElement` | No visible content. Whitespace counts as content. Comments do not. |
| `toBeInvalid` / `toBeValid` | `aria-invalid`, and `checkValidity()` on a form control. |
| `toBeRequired` | `required` or `aria-required="true"`. `required` wins a conflict. |
| `toHaveFormValues` | The fields in a named form. |
| `toContainElement` | Structure you rendered. |
| `toContainHTML` | HTML that arrived from outside the component. The README advises against it for DOM you control. |

Names whose bodies were not read, from the same table of contents: `toHaveAccessibleErrorMessage`, `toHaveAccessibleName`, `toHaveAttribute`, `toHaveClass`, `toHaveFocus`, `toHaveStyle`, `toHaveTextContent`, `toHaveValue`, `toHaveDisplayValue`, `toBeChecked`, `toBePartiallyChecked`, `toHaveRole`, `toHaveErrorMessage`, `toHaveSelection`, `toBePressed`, `toBePartiallyPressed`, `toAppearBefore`, `toAppearAfter`, and the `toContainAnyBy*` / `toContainOneBy*` family.

`toHaveClass` and `toHaveStyle` assert a class or a style when that class or style is the behavior. A class that is only an implementation detail stays off the assertion. The implementation-details page wins that call.

Deprecated: `toBeEmpty`, `toBeInTheDOM`, `toHaveDescription`. Use `toBeEmptyDOMElement` for emptiness.

`toHaveAccessibleDescription` accepts a string, a `RegExp`, `expect.stringContaining`, or `expect.stringMatching`. The computation is the W3C accessible name and description computation.

## Agent Guidance

### Do

- Register jest-dom in the runner setup that matches the table.
- Assert disability, visibility, text, value, and form values with matchers.

### Do Not

- Do not call `toBeEmpty`, `toBeInTheDOM`, or `toHaveDescription`.
- Do not use `get*` for an element you expect to be absent.
- Do not assert `toContainHTML` for markup the component owns.

## Checklist

- [ ] The setup file imports the runner-specific jest-dom entry
- [ ] Disabled, checked, text, and value assertions use matchers
- [ ] Absence uses `query*` and `not.toBeInTheDocument()`

## See Also

- wiki/tier3-working/react-testing/overview.md
- wiki/tier3-working/react-testing/rtl-setup.md
- wiki/tier3-working/react-testing/eslint-plugin-testing-library.md
- wiki/tier3-working/typescript-frontend-testing/rtl-common-mistakes.md
- wiki/tier3-working/typescript-frontend-testing/vitest-testing-in-practice.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/react-testing/jest-dom.md`, captured 2026-12-03 from https://testing-library.com/docs/ecosystem-jest-dom/ and the jest-dom README on main. MIT. Summary only. Matcher sections after `toHaveAccessibleDescription` were not read in full.
