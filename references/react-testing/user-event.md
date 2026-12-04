# user-event

> Captured: 2026-12-03 from https://testing-library.com/docs/user-event/intro/
> user-event@14. Testing Library. MIT. Structured summary. Not a reproduction.
> Setup, options, and the utility APIs were read because the intro points at them.
> https://testing-library.com/docs/user-event/setup/
> https://testing-library.com/docs/user-event/options/
> https://testing-library.com/docs/user-event/utility/
> Keyboard, pointer, convenience, and clipboard pages were not ingested. v13 docs were not ingested.

Read-only after ingest. Re-synthesize `wiki/tier3-working/react-testing/user-event.md` from this summary.

## fireEvent versus user-event

`fireEvent` dispatches one DOM event through `dispatchEvent`. `user-event` simulates the interaction: focus, several keyboard and input events, and the selection and value changes the browser would make. It also checks that the element is visible and interactable. A browser will not click a hidden element or type into a disabled box. Use `user-event` for that reason.

`fireEvent` remains for interactions user-event does not implement yet. Open issues labeled `accuracy` or `enhancement` are the gap list. A `fireEvent` test then depends on your model of the event sequence.

The library is not React-specific. Any DOM works.

## Session

Call `userEvent.setup()` before render, in the test or in a setup function. Do not render or call `user-event` in a `before` or `after` hook. The intro cites "Avoid Nesting When You're Testing".

Methods on one instance share keyboard state. Pressing Shift and then clicking yields `shiftKey: true`. `setup()` also replaces `navigator.clipboard` with a stub, because the Clipboard API is often missing outside a secure context.

Direct `userEvent.click()` still calls `setup` internally in v14. That path is for migration from v13 and for simple tests. Prefer the instance.

A second `.setup()` on the instance makes another instance that shares the same device state.

## Options that change practice

Passed to `setup(options)`.

| Option | Rule |
|--------|------|
| `advanceTimers` | Required with fake timers. Example: `userEvent.setup({advanceTimers: jest.advanceTimersByTime})`. Since v14.1, do not set `delay: null` to avoid timeouts. That suggestion causes surprising behavior. |
| `delay` | Milliseconds between some inputs, via `setTimeout`, so other async work can run. Default `0`. `null` skips `setTimeout`. |
| `applyAccept` | `upload` drops files that miss `accept`. Default `true`. |
| `writeToClipboard` | On a `setup()` instance, cut and copy write the stub clipboard. Default `true` for the instance and `false` for direct APIs. |
| `pointerEventsCheck` | How often pointer APIs check `pointer-events: none`. Default `EachApiCall`. `Never` skips the expensive check. |
| `skipClick` | `type` clicks the element first unless this is true. |
| `skipHover` | `click` moves the pointer first unless this is true. |
| `skipAutoClose` | `type` releases keys it is still holding unless this is true. |
| `keyboardMap`, `pointerMap`, `document` | Layout and document. Defaults are a US keyboard, a mouse plus a touchscreen, and the element's owner document. |

## Utility APIs read with this page

These are interpretations, not one browser event.

| API | Behavior |
|-----|----------|
| `clear(element)` | Focus, select all, delete. Rejects if it cannot focus or select. |
| `selectOptions(element, values)` | Select by value, text content, or element. Arrays select several. Multiple selection on `<select>` requires the `multiple` attribute. Also accepts a listbox. Subject to `pointerEventsCheck`. |
| `deselectOptions` | The reverse. Same `multiple` rule. |
| `type(element, text, options?)` | Click, optionally set a selection, type, release keys. Use `keyboard` when you mean key presses rather than inserting text. |
| `upload(element, fileOrFiles)` | As if the person chose files. `accept` is applied unless `applyAccept` is false. |

`type` options include `skipClick`, `skipAutoClose`, `initialSelectionStart`, and `initialSelectionEnd`.
