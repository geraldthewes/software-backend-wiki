# Vitest — Testing in Practice

> Captured: 2026-12-03 from the source markdown
> https://github.com/vitest-dev/vitest/blob/main/docs/guide/learn/testing-in-practice.md
> The rendered page https://vitest.dev/guide/learn/testing-in-practice returned no article body.
> Vitest is MIT. Structured summary. Not a reproduction. The TodoList listing was not copied.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-frontend-testing/vitest-testing-in-practice.md` from this summary.

## Contract, not internals

Test the contract: inputs, return values, side effects, and errors. The guide's price formatter is checked by the string it returns for USD, EUR, zero, a negative amount, and rounding. It does not assert which `Intl.NumberFormat` options were passed. If a refactor keeps the output and breaks the test, the test is about an implementation detail.

## Shape

Arrange, act, assert. Comments labeling the three parts are optional. One behavior per test. A name with "and" should be split. The name describes the behavior. On failure, the name should say what broke without the body. Names like "works correctly" do not.

Cover the happy path, the boundaries, the error paths, and inputs a real caller can send. Do not enumerate every input. The guide's age parser checks 0, 150, 151, -1, a decimal that floors, a non-numeric string, and an empty string.

Property-based testing describes a property and generates inputs. The guide names fast-check as a library that fits Vitest. It calls the technique advanced.

## Mocks

Mock when the real dependency is slow, flaky, or has a side effect the test cannot allow: network, filesystem, database, clock, random, UUID. For HTTP, prefer Mock Service Worker over stubbing `fetch`. Vitest's `vi.useFakeTimers` and `vi.setSystemTime` control time.

Do not mock the unit under test. Mock its dependencies and run it. Keep a fast, reliable dependency real, including an in-memory structure or a pure function.

## Bugs

Write a failing test that reproduces the bug, then change production code. The guide applies the same rule to an agent: do not "fix" the bug by editing the test.

## Files

Default layout is a test file beside the source (`utils.ts` and `utils.test.ts`). A `__tests__` or `test` directory is also matched by Vitest's default `include`. Pick one layout per project.

`describe` groups tests for one export. Do not nest more than one or two levels. Split a file of more than a few hundred lines by theme.

Each test builds its own subject. Shared setup belongs in `beforeEach` or a `test.extend` fixture. A module-level counter shared across tests must not be asserted as a specific value, because order changes it. Assert a relative property, such as two ids differing.

The guide points at Vitest browser component testing for UI. That page was not ingested.
