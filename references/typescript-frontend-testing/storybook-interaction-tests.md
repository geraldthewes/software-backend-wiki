# Storybook — Interaction tests

> Captured: 2026-12-03 from https://storybook.js.org/docs/writing-tests/interaction-testing
> Docs samples are CSF 4. The nav mentioned a Storybook 11 event. Summary describes the page as fetched.
> © Storybook. MIT. Structured summary. Not a reproduction.
> The page's own query-priority note outranks the sample that uses getByTestId.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-frontend-testing/storybook-interaction-tests.md` from this summary.

## What an interaction test is

A story renders one state. A `play` function clicks, types, and asserts. A story with no `play` is a render test: the component rendered in that state. That is enough for a static button and not enough for a form.

The Interactions panel shows the steps. The Vitest addon runs the same tests in Storybook, an editor, the CLI, and CI. The addon needs a Vite-based framework. A Webpack Storybook has to move to Vite first. Publishing Storybook on a pull request gives a URL that reproduces a failure.

Interaction tests are not visual tests. The page says applying interaction tests to every component is expensive, and visual tests cover appearance with less maintenance. They also differ from a standalone Vitest plus Testing Library file because the component is in a real browser, next to the story, instead of a jsdom dump.

## Queries, events, assertions

`canvas` is the story root. Queries are Testing Library's, in the same priority order the Testing Library page documents. The page repeats that order and says `data-testid` is last. The login sample on the same page uses `getByTestId` for email and password. Follow the priority note.

`userEvent` is a `play` argument. `await` every call so the panel can record it. Methods named: `click`, `dblClick`, `hover`, `unhover`, `tab`, `type`, `keyboard`, `selectOptions`, `deselectOptions`, `clear`.

`expect` from `storybook/test` is Vitest's `expect` plus `@testing-library/jest-dom`. `await` it inside `play`. Matchers the page highlights: `toBeInTheDocument`, `toBeVisible`, `toHaveAttribute`, `toHaveBeenCalled`, `toHaveBeenCalledWith`.

`fn` from `storybook/test` spies on an arg such as `onSubmit`. Storybook restores `fn()` mocks before the next story. `parameters.test.restoreMocks` is the API for that. The page points at it and was not copied further.

`step('label', async () => {})` groups interactions in the panel.

## When code runs

`play` receives `mount`. Destructuring `mount` stops Storybook from rendering before `play` starts. The framework must emit ES2017 or newer so the destructure and `await` survive the build. Call `mount()` with no arguments to use the story render. Call `mount(<Component {...args} />)` to pass data created inside `play`. That path ignores the story render, so `args` must be forwarded. Disable controls for props that `play` always overrides.

`beforeEach` on the component meta runs before each story in the file. A returned function runs after the story, when it remounts or the user navigates away. Project-wide setup belongs in `.storybook/preview` `beforeAll` (once, plus a cleanup on teardown) or `beforeEach` (every story).

`afterEach` runs after render and `play`. Use it for a check or a log, not to reset state. Resetting there hides the end state. Reset in the `beforeEach` cleanup.

Mocked modules are covered on a different Storybook page, which was not ingested. The interaction page shows importing the automock and asserting it was called.
