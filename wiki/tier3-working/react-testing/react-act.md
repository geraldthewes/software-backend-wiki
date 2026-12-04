# React act (Tier 3)

> **Tier 3** | Source: React documentation, `act` | Authority: working | Derives From: `wiki/tier3-working/react-testing/overview.md`

## Summary

`act` applies the updates scheduled during one unit of interaction before the assertion reads the DOM. The current call is `await act(async () => { ... })`. React Testing Library already does this for `render`, `renderHook`, `fireEvent`, and `user-event`. Call `act` yourself only for an update that starts outside those helpers.

## Key Concepts

The sync form still runs in many cases. React's page says it does not run in all cases, because of internal scheduling, and that the sync form will be removed. New tests use the async form. `act` returns nothing.

The page's own examples use `createRoot`, append the container to `document.body`, and dispatch a bubbling `MouseEvent`. Those examples are the low-level path. The page points at React Testing Library to avoid that boilerplate, and it says the library's helpers are already wrapped. A container that is not in the document will not deliver a DOM event. `render` appends for you.

`global.IS_REACT_ACT_ENVIRONMENT` must be `true` or React warns that the environment cannot support `act`. React Testing Library sets the flag. Set it in global setup only for a suite that calls `act` without that library.

Importing `act` from `react` is the documented source. In a file that already uses React Testing Library, import it from `@testing-library/react`. That function forwards to React's `act`. The deprecation page forbids `react-dom/test-utils`.

## Agent Guidance

### Do

- Use `await act(async () => { ... })` when you call a hook setter, an imperative-handle method, or advance fake timers outside user-event.
- Let `render` and `user-event` wrap their own work.

### Do Not

- Do not wrap `render` or `user.click` in `act`.
- Do not call the sync form in a new test.
- Do not set `IS_REACT_ACT_ENVIRONMENT` in a React Testing Library suite.

## Checklist

- [ ] Direct `act` calls are async and awaited
- [ ] The import is `react` or `@testing-library/react`
- [ ] Library helpers are left unwrapped

## See Also

- wiki/tier3-working/react-testing/overview.md
- wiki/tier3-working/react-testing/react-dom-test-utils.md
- wiki/tier3-working/react-testing/act-warning.md
- wiki/tier3-working/react-testing/rtl-api.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/react-testing/react-act.md`, captured 2026-12-03 from https://react.dev/reference/react/act. React docs content CC BY 4.0. Summary only.
