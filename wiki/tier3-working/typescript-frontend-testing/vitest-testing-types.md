# Vitest Type Tests (Tier 3)

> **Tier 3** | Source: Vitest guide, Testing Types | Authority: working | Derives From: web.dev static analysis

## Summary

Vitest can test types. `expectTypeOf` and `assertType` do nothing at runtime. `vitest --typecheck` runs `tsc --noEmit` or `vue-tsc --noEmit` on `*.test-d.ts` files and treats a type error as a failed test. Use this when the project already runs Vitest. Use `tsd` when the published `.d.ts` is the product and the package is not otherwise on Vitest.

`toMatchTypeOf` is deprecated. The current guide uses `toExtend`.

## Key Concepts

Default include is `*.test-d.ts`. `typecheck.include` changes it. Since Vitest 2.1, a pattern that also matches runtime tests reports the type test and the runtime test as separate entries. Before 2.1, setting `typecheck.include` replaced `include`, so runtime tests were only type-checked. Do not rely on that old behavior.

The files are not executed. `test.each` and `test.for` do not expand. A test is collected only when the first argument is a string, a template string, a number, a variable, a property such as `MyClass.name`, or a condition of those. `test(getName(), ...)` is ignored. A non-literal name is printed as source text, so `-t` cannot match a computed name. `--allowOnly` and `-t` otherwise work.

`expectTypeOf(value).toEqualTypeOf<Expected>()` and `.toExtend<Expected>()` fail by attaching a `MismatchInfo` on the expected side. Read the property name and the text `Expected: ..., Actual: ...`. Prefer a type argument over a value argument. `toEqualTypeOf<typeof other>()` compares two values. Matchers such as `toBeString` fail as "not callable" (`ExpectString<number>`), which means the actual type was not a string.

`assertType<number>(value)` is the shorter form. A negative case is `// @ts-expect-error` above an `assertType` that must not compile. A typo in that line is a false pass, because some error was expected. Add the type-test files to `test.include` when that class of mistake matters. Execution then throws `ReferenceError` on the missing name.

A project script of `vitest --typecheck` replaces a separate `tsc --noEmit` step only when that command actually covers the same program. Source type errors are printed unless `typecheck.ignoreSourceErrors` is set. Leave them visible.

## Agent Guidance

### Do

- Put type assertions in `*.test-d.ts` and run them with `--typecheck` in CI.
- Use `toEqualTypeOf` for an exact type and `toExtend` for assignability.
- Guard a negative case so a typo cannot satisfy `@ts-expect-error`.

### Do Not

- Do not call `expectTypeOf` in a normal `*.test.ts` and expect it to fail the suite. It will not, without `--typecheck`.
- Do not use `toMatchTypeOf`.
- Do not set `typecheck.include` in a way that drops runtime tests on a Vitest older than 2.1.

## Checklist

- [ ] Type tests live in `*.test-d.ts`
- [ ] CI passes `--typecheck`
- [ ] Exact checks use `toEqualTypeOf` or `assertType`. Loose checks use `toExtend`
- [ ] `@ts-expect-error` lines still name a real symbol
- [ ] Runtime tests still run

## See Also

- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/tsd.md
- wiki/tier3-working/typescript-frontend-testing/webdev-static-analysis.md
- wiki/tier3-working/typescript-frontend-testing/vitest-testing-in-practice.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summary in `references/typescript-frontend-testing/vitest-testing-types.md`, from the Vitest docs source markdown read 2026-12-03. The rendered URL returned no article body.
