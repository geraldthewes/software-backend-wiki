# React act

> Captured: 2026-12-03 from https://react.dev/reference/react/act
> React documentation. Docs content CC BY 4.0. Structured summary. Not a reproduction.
> The Counter listing was not copied.

Read-only after ingest. Re-synthesize `wiki/tier3-working/react-testing/react-act.md` from this summary.

`act` flushes pending React updates before assertions. Call `await act(async actFn)`. The name is the Act in Arrange-Act-Assert.

Wrap rendering and interactions so every update from that unit is applied to the DOM first. The page recommends `await` and an async function. The sync form works in many cases and not in all of them, because of how React schedules updates. The page says the sync form will be deprecated and removed.

`act` returns nothing. Updates scheduled inside `actFn` join an internal queue and flush together. Because the call is async, React also runs work that crosses an async boundary.

The rendering example uses `react-dom/client` `createRoot`, appends the container to `document.body`, and renders inside `act` before reading `textContent` and `document.title`. The event example dispatches a bubbling `MouseEvent` inside a second `await act`. Dispatching events only works when the container is in the document. The page says a library such as React Testing Library removes that boilerplate, and that its helpers are already wrapped in `act()`.

## Environment

`act` requires `global.IS_REACT_ACT_ENVIRONMENT = true`. Without it, React warns that the environment is not configured to support `act`. React Testing Library sets the flag. Set it in the global setup only when you call `act` without that library.
