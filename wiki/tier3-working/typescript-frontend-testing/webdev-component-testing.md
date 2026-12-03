# web.dev Component Testing (Tier 3)

> **Tier 3** | Source: web.dev, "Component testing in practice" | Authority: working | Derives From: Vitest, Testing Library, MSW

## Summary

The page shows a React list that fetches users, renders a child row, and reports a choice through context. The useful lesson is which dependencies make a component test lie: a live network, a child with its own behavior, and a context the test did not provide.

The page's own sketch stubs `fetch`, asserts with `queryByText` and `assert.isNotNull`, and calls `element.click()`. Those details lose to the queries page, the common-mistakes page, and the MSW page. Keep the lesson. Do not copy the sketch into a new test.

## Key Concepts

Vitest runs the file in Node with JSDOM. Name the file `*.test.ts` or `*.test.tsx`. That matches Vitest's default include.

A test that only finds the heading is the page's own warning. It stays green while the fetch fails, and a later reader thinks the component was tested.

What the page says to control:

| Dependency | Page's sketch | Rule this wiki uses |
|------------|---------------|---------------------|
| `fetch` | `vi.stubGlobal` and `vi.unstubAllGlobals` in `afterAll` | MSW handlers. A global stub leaks, and it breaks once the code reads `response.ok` or makes a second request |
| Child component | `vi.mock` of the module | Leave the child real unless it is slow, flaky, or outside the behavior. Mocking every child does not scale |
| Context | A provider whose callback is `vi.fn` | Provide the same context production uses. Assert the callback arguments or the DOM that follows. Rendering without it either throws or hits a default the test does not own |

The page calls the substitute environment a test harness. Provide it in the test, not in a hidden module state another test can see.

Clicking a node through the DOM `click()` method skips the key and pointer events `user-event` fires. Use `user-event`.

## Agent Guidance

### Do

- Render with the providers the component requires.
- Assert the row that came from the mocked HTTP response, and the effect of choosing one.
- Reset network handlers after the test.

### Do Not

- Do not copy the sketch's `queryBy` presence check or its `fetch` stub.
- Do not treat a heading assertion as coverage of the component.
- Do not leave a `vi.stubGlobal` in place for the next file.

## Checklist

- [ ] The file name matches Vitest's include
- [ ] Network access goes through MSW
- [ ] Context the component reads is provided by the test
- [ ] The assertion is about the rows or the choice, not only the heading
- [ ] Clicks go through `user-event`

## See Also

- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/msw.md
- wiki/tier3-working/typescript-frontend-testing/rtl-common-mistakes.md
- wiki/tier3-working/typescript-frontend-testing/vitest-testing-in-practice.md
- wiki/tier2-core/testing-strategies/test-pyramid.md

## Source

Structured summary in `references/typescript-frontend-testing/webdev-component-testing.md`, captured 2026-12-03 from https://web.dev/learn/testing/get-started/component-testing. © Google. Summary only.
