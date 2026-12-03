# web.dev — Static analysis

> Captured: 2026-12-03 from https://web.dev/learn/testing/get-started/static-analysis
> © Google. Structured summary. Not a reproduction.
> The TypeScript handbook pages linked from this page were not ingested.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-frontend-testing/webdev-static-analysis.md` from this summary.

## What it is

Static analysis checks code without running it and without a test the author wrote for that case. TypeScript in an editor is one example.

## ESLint

ESLint flags problems that can still be type-safe. The page's example is `no-unsafe-finally`: a `return` in `finally` overrides a thrown error. A review should also catch that. ESLint does not replace review or a style guide.

`eslint-disable-next-line` allows one break. If a rule is disabled constantly, turn the rule off. Enabling a large ruleset on a large existing codebase creates noise. Enable it early.

`eslint-plugin-compat` flags APIs outside the target browsers.

The page cites Google's engineering practices on keeping code simple. That guide is already ingested separately.

## TypeScript

JavaScript will accept a value of the wrong type and fail later with a confusing `TypeError`. TypeScript reports the mismatch before the code runs. The page's example is a callback whose `age` parameter is `string` where the callee requires `number`.

Every project needs a `tsconfig.json`, read by `tsc`, by editors, and by tools including Vitest. The page links the TypeScript handbook, `tsconfig/bases`, and a note on checking JavaScript with TypeScript. Those were not ingested.

Tips on the page:

- A file with no errors may be excluded from the program. Confirm the include.
- Explicit types and interfaces in `.d.ts` files make fakes easier to write than types inferred only at each function.

`noImplicitAny` is on when `strict` is on. Without it, an unannotated parameter becomes `any`, and callers may pass anything. The flag does not forbid an explicit `any`. Annotate the parameter and the return.

TypeScript does not check data a user or a network response actually sent. Tests of malformed input still matter at that boundary. They matter less for data the program itself constructed under a correct type.
