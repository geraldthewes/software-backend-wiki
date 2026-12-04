# jest-dom

> Captured: 2026-12-03.
> Ecosystem page: https://testing-library.com/docs/ecosystem-jest-dom/
> That page is an install pointer and one example. The matcher list is the README it links.
> README: https://github.com/testing-library/jest-dom (main, read 2026-12-03).
> MIT. Structured summary. Not a reproduction.
> The README fetch truncated inside `toHaveAccessibleDescription`. Later matcher bodies were not read.
> Names below the truncation come from that README's table of contents.
> `eslint-plugin-jest-dom` is recommended by the README. Its rules were not ingested.

Read-only after ingest. Re-synthesize `wiki/tier3-working/react-testing/jest-dom.md` from this summary.

## Install and register

`npm install --save-dev @testing-library/jest-dom`.

| Runner | Setup import |
|--------|----------------|
| Jest | `import '@testing-library/jest-dom'` in a setup file listed in `setupFilesAfterEnv`. The setup file should be `.ts` under TypeScript, and that file belongs in `tsconfig.json` `include`. |
| `@jest/globals` with `injectGlobals: false` | `import '@testing-library/jest-dom/jest-globals'` |
| Vitest 5 or later, with jest-dom v8 | `import '@testing-library/jest-dom/vitest'` in a `setupFiles` file. v8 does not support Vitest 4 and earlier. Stay on jest-dom v7 until both upgrade. The README also shows `compilerOptions.types` including `vitest/globals` and `@testing-library/jest-dom`. |
| Another Jest-like `expect` | `expect.extend` the export of `@testing-library/jest-dom/matchers`. |

The README also recommends `eslint-plugin-jest-dom` so the matcher matches the assertion.

The ecosystem page notes that `query*` is required when the assertion is absence. `get*` throws before the matcher runs.

## Matchers whose behavior was read

| Matcher | What it checks |
|---------|----------------|
| `toBeDisabled` | A disableable element (`button`, `input`, `select`, `textarea`, `optgroup`, `option`, `fieldset`, custom elements) with the `disabled` attribute, or inside a disableable form ancestor that is disabled. Ignores `aria-disabled`. A link with `disabled` is not disabled. |
| `toBeEnabled` | `not.toBeDisabled()`, to avoid a double negative. Same `aria-disabled` limit. |
| `toBeEmptyDOMElement` | No visible content. Comments are ignored. Whitespace fails the matcher. |
| `toBeInTheDocument` | Present in the document. A detached node fails. Search a detached tree with `toContainElement`. |
| `toBeInvalid` | `aria-invalid` present or `"true"`, or `checkValidity()` is false. `aria-invalid="false"` is not invalid. |
| `toBeRequired` | `required` or `aria-required="true"`. `required` wins over `aria-required="false"`. An `input type="image"` is not supported. A `role="tree"` needs `aria-required`, not the `required` attribute. |
| `toBeValid` | No invalid `aria-invalid`, and `checkValidity()` is true for a form element. |
| `toBeVisible` | In the document, and not `display: none`, `visibility: hidden` or `collapse`, `opacity: 0`, a hidden ancestor, the `hidden` attribute, or a `<details>` without `open`. |
| `toContainElement` | Descendant element. |
| `toContainHTML` | The string is a complete HTML fragment. The README says you probably do not want this for DOM you control. Use it for HTML that came from outside. Prefer `toContainElement` for your own structure. |

## Names from the contents after the truncation

`toHaveAccessibleErrorMessage`, `toHaveAccessibleName`, `toHaveAttribute`, `toHaveClass`, `toHaveFocus`, `toHaveFormValues`, `toHaveStyle`, `toHaveTextContent`, `toHaveValue`, `toHaveDisplayValue`, `toBeChecked`, `toBePartiallyChecked`, `toHaveRole`, `toHaveErrorMessage`, `toHaveSelection`, `toBePressed`, `toBePartiallyPressed`, `toAppearBefore`, `toAppearAfter`, and `toContainAnyBy*` / `toContainOneBy*`.

`toHaveAccessibleDescription` was partially read: exact string, `RegExp`, `expect.stringContaining`, or `expect.stringMatching`. The accessible-name computation is the W3C accname spec. The examples were cut off.

## Deprecated

`toBeEmpty`, `toBeInTheDOM`, `toHaveDescription`. Their replacement text was below the truncation and was not read. `toBeEmptyDOMElement` is the current empty-element matcher.
