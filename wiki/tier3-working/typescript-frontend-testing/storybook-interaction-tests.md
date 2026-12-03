# Storybook Interaction Tests (Tier 3)

> **Tier 3** | Source: Storybook, Interaction tests | Authority: working | Derives From: Testing Library queries

## Summary

A Storybook interaction test is a story plus a `play` function. The story sets props and context. `play` types, clicks, and asserts. The Interactions panel records the steps. The Vitest addon runs the same function in the terminal and in CI when Storybook is on Vite.

Queries are Testing Library's, on the story `canvas`, in the same priority order. The page's login sample uses `getByTestId`. The priority note on that page wins: role and label first, test id last. `await` both `userEvent` and `expect`.

A story with no `play` only checks that the component rendered. That is a smoke check for a static component, not coverage of a form.

## Key Concepts

### play

`canvas` is the root of the story. `userEvent` is an argument of `play`. Methods include `click`, `dblClick`, `hover`, `unhover`, `tab`, `type`, `keyboard`, `selectOptions`, `deselectOptions`, and `clear`. `expect` is imported from `storybook/test` and includes Vitest's matchers and `jest-dom`. `fn()` spies on an arg such as `onSubmit`. Storybook restores those spies before the next story.

`step('label', async () => {})` groups lines in the panel.

`mount` delays rendering until `play` has prepared data or a fake clock. Destructuring `mount` from the context is what opts into that delay, and the builder must keep the destructure (ES2017 or newer). `mount()` with no arguments uses the story's render. `mount(<Component {...args} extra={value} />)` ignores the story render, so `args` have to be passed through. Disable the control for a prop that `play` always sets.

### Setup and reset

Component `beforeEach` runs before each story in the file. A function it returns runs after the story, which is the right place to reset a mocked `Date`. Project setup goes in `.storybook/preview`: `beforeAll` once, `beforeEach` before every story. `afterEach` is for a log or a final check. Resetting state there hides the end state the panel is supposed to show.

Do not use `afterEach` as the cleanup that the next story depends on. Cypress gives the same advice for a different reason: an `after` hook can be skipped. Here the reason is that the finished story should stay on screen.

### Where it runs

The Vitest addon runs tests from the Storybook UI, the editor, the CLI, and CI. It requires Vite. Interaction tests are not visual tests and not a substitute for a Playwright journey. They are a component test in a real browser, next to the story, which avoids a jsdom dump when a browser API matters. Publishing Storybook on the pull request gives a URL for a failing `play`.

Applying `play` to every component is expensive. Use it where the interaction is the risk. Use a visual test for appearance.

## Agent Guidance

### Do

- Query `canvas` by role and accessible name.
- `await` `userEvent` and `expect`.
- Spy on callback args with `fn()`.
- Reset clocks and module state in `beforeEach` or its returned cleanup.
- Run the Vitest addon in CI for a Vite Storybook.

### Do Not

- Do not copy the sample's `getByTestId` when the field has a label.
- Do not reset state in `afterEach`.
- Do not treat a render-only story as a test of a submit handler.
- Do not add the Vitest addon to a Webpack Storybook without a Vite build.

## Checklist

- [ ] `play` uses role or label queries
- [ ] `userEvent` and `expect` are awaited
- [ ] State is reset before the next story, not in `afterEach`
- [ ] Callback spies use `fn()`
- [ ] CI runs the Vitest addon when the builder is Vite
- [ ] A story without `play` is not described as an interaction test

## See Also

- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md
- wiki/tier3-working/typescript-frontend-testing/rtl-common-mistakes.md
- wiki/tier3-working/typescript-frontend-testing/playwright.md
- wiki/tier3-working/typescript-frontend-testing/webdev-testing-types.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/typescript-frontend-testing/storybook-interaction-tests.md`, captured 2026-12-03 from https://storybook.js.org/docs/writing-tests/interaction-testing. © Storybook. MIT. Summary only.
