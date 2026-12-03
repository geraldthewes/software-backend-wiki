# tsd (Tier 3)

> **Tier 3** | Source: tsd README | Authority: working | Derives From: web.dev static analysis

## Summary

`tsd` checks a package's public type definitions. Tests are `.test-d.ts` or `.test-d.tsx` files full of assertions. They are not executed. The CLI asks the TypeScript compiler whether each assertion holds. Use `tsd` for a library whose product is the `.d.ts`. A Vitest application uses `vitest --typecheck` instead, so the project does not carry two type-test runners.

`expectType` is strict. A `string` does not pass `expectType<string | number>`. `expectAssignable` is the loose check.

## Key Concepts

`npx tsd` looks for `package.json`, then the types (`--typings`, `"types"`, a file named like `"main"`, or `index.d.ts`), then tests in the root, in `test-d`, or in `tsd.directory`. It fails if any of those are missing.

| Assertion | Holds when |
|-----------|------------|
| `expectType<T>(expr)` | The type of `expr` is identical to `T` |
| `expectNotType<T>` | It is not identical |
| `expectAssignable<T>` | `expr` is assignable to `T` |
| `expectNotAssignable<T>` | It is not assignable |
| `expectError` | The expression is a type error. Syntax errors still count |
| `expectDeprecated` / `expectNotDeprecated` | JSDoc `@deprecated` is or is not present |
| `expectNever` | The type and the return type are `never` |
| `expectDocCommentIncludes<T>` | The doc comment contains the string-literal type `T` |
| `printType` | Prints the type as a warning, for a type too large to write by hand |

Top-level `await` unwraps a `Promise` in a test file.

Defaults turn `strict` on. A nearby `tsconfig.json`, or `tsd.compilerOptions` in `package.json`, overrides them. `moduleResolution` and `skipLibCheck` cannot be overridden. `skipLibCheck` stays off, so the types under test are actually checked.

The programmatic API returns diagnostics for a runner that wants to report them itself. `formatter` prints the CLI text.

## Agent Guidance

### Do

- Add `tsd` as a dev dependency of a package that publishes types, and run it in CI.
- Use `expectType` for the exact return of an overload, and `expectAssignable` only when a wider type is the contract.
- Use `expectError` for a call that must not compile.

### Do Not

- Do not add `tsd` beside `vitest --typecheck` on the same files unless the change asks for both.
- Do not weaken `skipLibCheck` through `tsd`. The option is fixed.
- Do not expect these files to catch a runtime bug. They do not run.

## Checklist

- [ ] The package has `package.json` and a `.d.ts` the CLI can find
- [ ] Tests are `.test-d.ts` and use `expectType` or `expectAssignable` on purpose
- [ ] A call that must be rejected uses `expectError`
- [ ] CI runs `tsd`
- [ ] The project is not also type-checking those files with Vitest

## See Also

- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/vitest-testing-types.md
- wiki/tier3-working/typescript-frontend-testing/webdev-static-analysis.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier2-core/testing-strategies/overview.md

## Source

Structured summary in `references/typescript-frontend-testing/tsd.md`, from the tsd README on main, read 2026-12-03. https://github.com/tsdjs/tsd
