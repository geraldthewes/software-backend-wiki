# user-event (Tier 3)

> **Tier 3** | Source: Testing Library, user-event v14 | Authority: working | Derives From: `wiki/tier3-working/react-testing/overview.md`

## Summary

`user-event` turns a description of what a person does into the events and DOM changes a browser would produce. `fireEvent` dispatches the single event you name. New React interaction tests use a `setup()` instance. `fireEvent` covers a gap user-event does not implement yet.

The keyboard, pointer, convenience, and clipboard API pages were not ingested. The utility page was, because `type`, `clear`, `selectOptions`, and `upload` are the calls component tests need.

## Key Concepts

Call `const user = userEvent.setup()` before `render`, inside the test or inside a helper the test calls. One instance shares keyboard state, so a Shift held on that instance applies to the next click. `setup()` stubs `navigator.clipboard`. Do not construct the user in `beforeEach` or `afterEach`. Direct `userEvent.click()` still works in v14 and exists to ease the move from v13. New tests use the instance, and they `await` it.

| Person's action | Call |
|-----------------|------|
| Type into a field | `await user.type(element, text)` |
| Press keys, not insert text | `keyboard` on the convenience page, which was not ingested. `type` is the wrong tool when the test is about the key rather than the value |
| Empty a field | `await user.clear(element)` |
| Choose an option | `await user.selectOptions(element, valueOrTextOrElement)` |
| Clear an option | `await user.deselectOptions`. `<select multiple>` is required for several options |
| Choose a file | `await user.upload(input, file)`. Files that miss `accept` are dropped unless `applyAccept: false` |

`type` clicks the element first and releases keys at the end. `skipClick` and `skipAutoClose` turn those off.

Fake timers need `advanceTimers` set to the runner's advance function, for example `jest.advanceTimersByTime`. From v14.1, `delay: null` is not the way to stop a timeout. The default `delay` is `0`.

`pointerEventsCheck` defaults to checking each API call. `PointerEventsCheckLevel.Never` skips the expensive `pointer-events: none` walk. Skip it only when that cost is the problem you measured.

`writeToClipboard` defaults to `true` on a setup instance and `false` on the direct APIs.

Open issues labeled `accuracy` or `enhancement` are the list of interactions user-event will not simulate yet. `fireEvent` is allowed there, and the test then depends on the event sequence you chose.

## Agent Guidance

### Do

- Create the user before `render`, and `await` every method.
- Pass `advanceTimers` when the test uses fake timers.
- Use `selectOptions` for a listbox or a `<select>`.

### Do Not

- Do not call `userEvent.click` without `setup()` in a new test.
- Do not set `delay: null`.
- Do not use `fireEvent.change` to type.

## Checklist

- [ ] `userEvent.setup()` appears before `render` in the test
- [ ] Clicks, typing, clearing, selecting, and uploads are awaited instance methods
- [ ] A fake-timer suite passes `advanceTimers`

## See Also

- wiki/tier3-working/react-testing/overview.md
- wiki/tier3-working/react-testing/rtl-faq.md
- wiki/tier3-working/react-testing/act-warning.md
- wiki/tier3-working/typescript-frontend-testing/rtl-common-mistakes.md
- wiki/tier3-working/checklists/testing-review.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/react-testing/user-event.md`, captured 2026-12-03 from https://testing-library.com/docs/user-event/intro/ plus the setup, options, and utility pages that introduction requires. user-event@14. MIT. Summary only.
