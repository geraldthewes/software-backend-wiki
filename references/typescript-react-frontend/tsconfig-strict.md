# TypeScript TSConfig option: strict

> Captured: 2026-12-03 from https://www.typescriptlang.org/tsconfig/strict
> Microsoft, TypeScript website. The option page states no date and no license of its own. The TypeScript website repository license is CC BY 4.0: https://github.com/microsoft/TypeScript-Website/blob/v2/LICENSE (https://creativecommons.org/licenses/by/4.0/). Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize wiki/tier3-working/typescript-react-frontend/tsconfig-strict.md from this summary.

## What this source is

The TSConfig reference page for the `strict` compiler option. Its prose says turning the flag on is equivalent to enabling every option in the strict mode family, which the page says is outlined below. A reader may then turn individual family checks off. The markdown body of the option does not repeat the names. The published page injects that outline. The website source that builds the outline (`relatedTo` in `packages/tsconfig-reference/scripts/tsconfigRules.ts` on the `v2` branch) lists the nine options below as related to `strict`. The same site's compiler-options reference marks each of those nine as true when `strict` is on and false otherwise. This summary uses that list and those one-line descriptions. It does not add flags that are merely "strict-sounding."

## Rules

- `strict` enables a wide set of type checks that give stronger guarantees of program correctness.
- It is equivalent to enabling all of the strict mode family. Individual family checks may be turned off.
- Future TypeScript versions may add further checks under this flag. An upgrade can therefore produce new type errors. When appropriate and possible, a matching flag will exist to turn that new behavior off.
- Family options the published outline relates to `strict`, with the one-line meaning from the compiler-options reference:
  - `alwaysStrict`: parse in ECMAScript strict mode and emit `"use strict"`.
  - `strictNullChecks`: take `null` and `undefined` into account while type checking.
  - `strictBindCallApply`: check that arguments to `bind`, `call`, and `apply` match the original function.
  - `strictBuiltinIteratorReturn`: built-in iterators use a `TReturn` of `undefined` rather than `any`.
  - `strictFunctionTypes`: when assigning functions, check that parameters and return values are subtype-compatible.
  - `strictPropertyInitialization`: error when a class property is declared and not set in the constructor.
  - `noImplicitAny`: error when an expression or declaration would have an implied `any`.
  - `noImplicitThis`: error when `this` is given the type `any`.
  - `useUnknownInCatchVariables`: type a `catch` variable as `unknown` rather than `any`.

## Names the page actually uses

`strict`, strict mode family, `alwaysStrict`, `strictNullChecks`, `strictBindCallApply`, `strictBuiltinIteratorReturn`, `strictFunctionTypes`, `strictPropertyInitialization`, `noImplicitAny`, `noImplicitThis`, `useUnknownInCatchVariables`.

## What this source does not say

- The option prose does not enumerate the family. The nine names come from the site's related-options list, not from a sentence that says "strict bans."
- It does not say an explicit `any` is illegal. `noImplicitAny` is about an implied `any`.
- It does not set a line-length or column limit, and it does not name a formatter.
- It does not include `noImplicitReturns`, `noUnusedLocals`, `noUnusedParameters`, `noFallthroughCasesInSwitch`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitOverride`, or `noPropertyAccessFromIndexSignature` in the family list above. Do not treat those as turned on by `strict` because of this page.
- The option prose does not state the default of `strict`. A separate testing page in this wiki already says new TypeScript ships with `strict`. This page does not contradict that, and it does not itself say "the default is true."
- It does not describe assertion functions, narrowing forms, `.d.ts` authoring, or ESLint configs.

## Conflicts

- Google's TypeScript style guide says to consider not using `any`. That is a style preference. This page's `noImplicitAny` does not ban an explicit `any`. Follow this page for what the flag does.
- The declaration-files do's and don'ts say not to use `any` except while migrating JavaScript. That page is about `.d.ts` authoring, not a claim that `strict` rejects an explicit `any` in application code.
- typescript-eslint configs named `strict` and `strict-type-checked` are lint presets. They are not this compiler flag.
- The handbook narrowing page relies on `strictNullChecks` for some optional-property errors. That is consistent with this family, not a second definition of `strict`.

## Source

Microsoft, TypeScript TSConfig reference, option `strict`, https://www.typescriptlang.org/tsconfig/strict, captured 2026-12-03. Family names from the TypeScript website source `relatedTo` entry for `strict` (https://github.com/microsoft/TypeScript-Website/blob/v2/packages/tsconfig-reference/scripts/tsconfigRules.ts). One-line meanings from the compiler-options reference on the same site, which marks those options true if `strict`. License: CC BY 4.0, https://github.com/microsoft/TypeScript-Website/blob/v2/LICENSE.
