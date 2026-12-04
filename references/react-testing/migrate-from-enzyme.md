# Migrate from Enzyme

> Captured: 2026-12-03 from https://testing-library.com/docs/react-testing-library/migrate-from-enzyme/
> Testing Library. MIT. Structured summary. Not a reproduction.
> The Welcome component listing was not copied.

Read-only after ingest. Re-synthesize `wiki/tier3-working/react-testing/migrate-from-enzyme.md` from this summary.

## Why

Enzyme's contributors are thanked. The damage the page names is tests of implementation details: shallow rendering, finding by component constructor, and reading instances, state, and properties. Those tests break on a refactor that does not change output. React Testing Library tests output and interaction.

## How

Run both libraries in one app. Port one Enzyme test at a time. Install `@testing-library/react` and `@testing-library/jest-dom`. Also install `@testing-library/user-event` and `@testing-library/dom` when simulating events.

Import `render` and `screen`. React Testing Library does not replace the runner. `describe` and `it` still work. The page recommends `test` and links "Avoid Nesting When You're Testing". There is no one-to-one Enzyme API. Leave behind `wrapper`, `wrapper.update()`, and `wrapper.instance()`.

`render` is closer to Enzyme `mount` than to `shallow`. Do not assign the render result just to hold it. Use `screen`. Cleanup is automatic. Query by role. An `<h1>` is `getByRole('heading')`. A form needs a `name` to have the implicit `form` role. Check initial field values with `toHaveFormValues`. Do not use `document.querySelector` as the default. `testing-playground.com` suggests a query.

`act` is already wrapped around the library's calls. There is no `wrapper.update()`.

Prefer `user-event` over `fireEvent`. `userEvent.click` on a label should check the associated checkbox. Call `userEvent.setup()` and use the instance methods. Direct calls exist for migration and simple tests.

`instance()` and `state()` test things a person cannot see. Ask what the person would do to run that code, and do that. Do not shallow-render. If a child must be replaced, use the runner's mock, as the FAQ describes.
