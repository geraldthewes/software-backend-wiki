# Vitest — Testing in Practice (Tier 3)

> **Tier 3** | Source: Vitest guide, Testing in Practice | Authority: working | Derives From: SWEBOK KA5, property-based testing

## Summary

Vitest's practice guide tells an agent what to assert and how to lay the files out. Test the contract: arguments, return values, side effects, and thrown errors. Do not assert which internal options a library received. One test, one behavior, and a name that says what broke.

HTTP mocks go through Mock Service Worker. Properties of a pure function can use fast-check. That does not replace Hypothesis or rapid. A bug is reproduced with a failing test before the production change, including when an agent makes the fix.

## Key Concepts

### Contract

A price formatter is tested by the strings it returns for a few currencies, zero, a negative amount, and rounding. It is not tested by spying on `Intl.NumberFormat`. The guide's question: if the internals change and the output does not, should this test fail? If yes, the test is on an implementation detail.

Structure is arrange, act, assert. The comments are optional. Split a name that contains "and". After the happy path, test boundaries and inputs a real caller can send. The age example tests 0, the upper bound, one past the bound, a negative, a decimal that floors, a non-numeric string, and an empty string. It does not test every integer.

### Mocks and time

Mock a dependency that is slow, flaky, or has a side effect the test must not perform: network, filesystem, database, clock, random numbers, UUIDs. `vi.useFakeTimers` and `vi.setSystemTime` are Vitest's clock controls. Do not mock the function under test. Leave an in-memory collaborator or a pure function real.

### Files and state

Put `formatPrice.test.ts` next to `formatPrice.ts`, or use one `__tests__` or `test` directory for the whole project. Vitest's default `include` matches both. Do not mix the two layouts in one repository.

`describe` groups one export. Nest at most one or two levels. Split a file that runs past a few hundred lines. Build the subject inside each test. Shared setup is `beforeEach` or a `test.extend` fixture.

A module-level counter is shared across tests. Assert that two ids differ. Do not assert that the first id is `1`, because another file may have run first.

### Bugs and properties

The failing test is the specification of the bug. Run it red, then change production code. Do not edit the test to go green.

fast-check generates inputs for a property such as "every accepted age string becomes a non-negative integer". The Tier 2 property page owns what a property is. This page only names the TypeScript library.

## Agent Guidance

### Do

- Name the behavior. Assert the output.
- Reproduce a bug with a red test first.
- Use MSW for HTTP and fake timers for the clock.
- Keep one file layout per repository.

### Do Not

- Do not spy on the internals of a function whose return value is the contract.
- Do not mock the unit under test.
- Do not assert a specific value of shared module state.
- Do not replace a Hypothesis or rapid property with fast-check in Python or Go.

## Checklist

- [ ] The name is one behavior and would explain a CI failure
- [ ] Assertions are on return values, thrown errors, or visible side effects
- [ ] The subject is constructed in the test or in `beforeEach`
- [ ] A bug fix includes the regression test that failed before the fix
- [ ] HTTP and time are controlled without a real network or a real sleep

## See Also

- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/msw.md
- wiki/tier3-working/typescript-frontend-testing/webdev-what-to-test.md
- wiki/tier2-core/testing-strategies/property-based-testing.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/typescript-frontend-testing/vitest-testing-in-practice.md`, from the Vitest docs source markdown read 2026-12-03. The rendered URL returned no article body. The TodoList listing was not copied.
