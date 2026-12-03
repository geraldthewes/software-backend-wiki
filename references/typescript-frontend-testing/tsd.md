# tsd

> Captured: 2026-12-03 from https://github.com/tsdjs/tsd (README on main).
> "Check TypeScript type definitions." Structured summary. Not a reproduction.
> See the repository LICENSE.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-frontend-testing/tsd.md` from this summary.

## What it checks

`tsd` tests `.d.ts` files. Tests live in `.test-d.ts` or `.test-d.tsx`. They are not executed and not compiled as a normal program. The CLI parses assertions such as `expectType` and asks the TypeScript compiler whether they hold.

Install as a dev dependency. `npx tsd [path]` tests a project, not one file, unless `--files` is passed.

## How files are found

1. `package.json` in the given directory or the current directory. Fail if it is missing.
2. The `.d.ts` under test: `--typings`, or `package.json` `"types"`, or a file named like `"main"`, or `index.d.ts`. Fail if none exist.
3. Tests in the project root, in `test-d` (or `tsd.directory`), or in the files given to the CLI or the API. Fail if none exist.
4. Run them through the compiler and compare diagnostics with the assertions.

## Assertions

| Assertion | Meaning |
|-----------|---------|
| `expectType<T>(expression)` | The expression's type is identical to `T`. A `string` does not satisfy `string \| number`. |
| `expectNotType<T>` | Not identical to `T`. |
| `expectAssignable<T>` | Assignable to `T`. This is the loose check. |
| `expectNotAssignable<T>` | Not assignable to `T`. |
| `expectError` | The expression is an error. Syntax errors are not ignored. |
| `expectDeprecated` / `expectNotDeprecated` | JSDoc `@deprecated` is or is not present. |
| `printType` | Prints the type as a warning. |
| `expectNever` | The type and the return type are `never`. |
| `expectDocCommentIncludes<T>` | The doc comment includes the string-literal type `T`. |

Top-level `await` may unwrap a `Promise` instead of an async IIFE.

## Configuration

`package.json` `"tsd"` may set `directory` and `compilerOptions`. Defaults include `strict: true`, `jsx: react`, `target` and `lib` at ES2020 plus DOM, `module: commonjs`, `esModuleInterop: true`, `noUnusedLocals: false`. `moduleResolution` follows `module` (`nodenext`, `node16`, or `node`) and cannot be overridden. `skipLibCheck` stays `false` and cannot be overridden. A nearby `tsconfig.json` overrides the defaults. Unspecified defaults still apply.

The programmatic API is `tsd(options?)`, returning diagnostics. `formatter` prints them like the CLI. Options: `cwd`, `typingsFile`, `testFiles`.
