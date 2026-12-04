# web.dev Static Analysis (Tier 3)

> **Tier 3** | Source: web.dev, "Static analysis" | Authority: working | Derives From: SWEBOK KA5

## Summary

Static analysis finds defects without running the program and without a test written for that case. TypeScript and ESLint are the tools this page covers. They sit at the base of the testing trophy. They do not replace a test of business logic, and they do not validate bytes that arrived from a user or from the network.

Google's review note on simplicity, which this course cites, is already on `wiki/tier2-core/google-eng-practices/what-to-look-for.md`. This page does not restate it.

## Key Concepts

ESLint flags patterns that type-check and are still wrong. The page's case is `no-unsafe-finally`: a `return` inside `finally` discards the error the `try` threw. A disable comment is for one line. A rule that is disabled everywhere should be turned off, not worked around. Turn a large ruleset on early in a project. Turning it on in a mature codebase produces noise and a drive-by refactor.

`eslint-plugin-compat` warns on APIs outside the browsers the project targets. `eslint-plugin-testing-library` and `eslint-plugin-jest-dom` belong on test files. Those two are specified on the common-mistakes page.

TypeScript is how this course closes the gap where a value of the wrong type travels through several calls and fails as a late `TypeError`. The callback example is an `age` parameter typed `string` passed where `number` is required.

`tsconfig.json` is read by `tsc`, by editors, and by Vitest. A file that "has no errors" may be excluded from the program. Check `include` before trusting a clean run.

`noImplicitAny` is on under `strict`. An unannotated parameter is then an error instead of silent `any`. The flag does not ban an explicit `any`. Annotate parameters and return values. Prefer named types in `.d.ts` when tests need to build a fake. An inferred structural type is harder to counterfeit on purpose.

Types describe what the program constructed. They do not describe a form post or a JSON body. Keep a test at that boundary for malformed input even when the TypeScript type looks narrow.

## Agent Guidance

### Do

- Ship `strict` (and therefore `noImplicitAny`) on new TypeScript.
- Run ESLint with the test plugins on `*.test.ts` and `*.test.tsx`.
- Confirm a clean `tsc` actually includes the files the change touched.
- Test malformed user and network input even when the handler is typed.

### Do Not

- Do not disable a rule inline as the way to land a feature.
- Do not treat a green type-check as a test of business rules.
- Do not add `any` to silence a test fixture when a narrow type can be written.

## Checklist

- [ ] `strict` is on, or the change does not loosen it
- [ ] New test files are linted with the Testing Library plugins
- [ ] The changed sources are inside the TypeScript program
- [ ] A boundary that accepts external data has a test for a bad payload

## See Also

- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/typescript-frontend-testing/testing-trophy.md
- wiki/tier3-working/typescript-frontend-testing/vitest-testing-types.md
- wiki/tier3-working/typescript-frontend-testing/rtl-common-mistakes.md
- wiki/tier2-core/google-eng-practices/what-to-look-for.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier3-working/typescript-react-frontend/tsconfig-strict.md
- wiki/tier3-working/typescript-react-frontend/typescript-eslint-configs.md

## Source

Structured summary in `references/typescript-frontend-testing/webdev-static-analysis.md`, captured 2026-12-03 from https://web.dev/learn/testing/get-started/static-analysis. © Google. Summary only. The linked TypeScript handbook was not ingested.
