# Vitest — Testing Types

> Captured: 2026-12-03 from the source markdown
> https://github.com/vitest-dev/vitest/blob/main/docs/guide/testing-types.md
> The rendered page https://vitest.dev/guide/testing-types returned no article body.
> Vitest is MIT. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-frontend-testing/vitest-testing-types.md` from this summary.

## What runs

`expectTypeOf` and `assertType` test types. By default, `*.test-d.ts` files are type tests. `typecheck.include` changes that.

Vitest shells out to `tsc` or `vue-tsc` and parses the diagnostics. It also prints type errors in source files unless `typecheck.ignoreSourceErrors` is set. The test files are not executed. A dynamic name, `test.each`, or `test.for` is not evaluated. A call is collected only when the first argument is a string, a template string, a number, a variable, a property such as `MyClass.name`, or a condition of those. `test(getName(), ...)` is not collected. A non-literal name is shown as source text, so a name filter cannot match it.

Before Vitest 2.1, setting `typecheck.include` replaced `include`, so runtime tests were only type-checked. Since 2.1, overlapping patterns report type tests and runtime tests as separate entries.

`--allowOnly` and `-t` work for type tests. Enable with `vitest --typecheck`. That invocation uses `tsc --noEmit` or `vue-tsc --noEmit`, so a separate no-emit script can leave the pipeline.

Any type error in the test file fails the test. The matcher list lives on the `expectTypeOf` API page, which was not ingested. The guide's own example uses `toBeFunction`, `parameter(0).toExtend`, and `assertType` under `// @ts-expect-error`.

## Reading failures

`toEqualTypeOf` and `toExtend` fail on the expected side and attach a `MismatchInfo` string such as `Expected: string, Actual: number`. Read the property name and that message. `toBeString` and similar matchers fail as "not callable" (`ExpectString<number> has no call signatures`), which means the actual type was not a string.

Prefer a type argument over a value: `toEqualTypeOf<{ a: string }>()`. A value argument infers a weaker error. `toEqualTypeOf<typeof other>()` compares two concrete values.

`assertType<T>(value)` is the simpler form. Pair a negative case with `// @ts-expect-error`. A typo in that line is a false pass, because an error was expected. Include the type-test files in `test.include` as well when that mistake matters. Vitest will then execute them and throw `ReferenceError` on the typo.

`expectTypeOf` does nothing at runtime unless `--typecheck` is on. The same is true of `assertType`.
