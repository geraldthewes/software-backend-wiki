# TypeScript strict compiler option (Tier 3)

> **Tier 3** | Source: TypeScript TSConfig reference, option `strict` | Authority: working

## Summary

This page is Tier 3 working guidance for the TypeScript `strict` compiler option. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction if they conflict. The option turns on a family of type checks. A project may turn individual family checks off. Later TypeScript versions may add more checks under the same flag, so an upgrade can produce new type errors. When that happens, a matching flag should exist to turn the new check off.

New TypeScript ships with `strict`, as `wiki/tier3-working/typescript-frontend-testing/webdev-static-analysis.md` already records. This option page's own prose does not state the default. Do not turn the family off to silence an error. Fix the type or, if one family check is intentionally out of scope, disable that check by name.

## Key Concepts

`strict` is equivalent to the strict mode family. The published reference outlines these nine options, and the compiler-options reference marks each true when `strict` is on:

| Flag | What it changes |
| --- | --- |
| `alwaysStrict` | Parse in ECMAScript strict mode and emit `"use strict"`. |
| `strictNullChecks` | `null` and `undefined` count during type checking. |
| `strictBindCallApply` | Arguments to `bind`, `call`, and `apply` must match the function. |
| `strictBuiltinIteratorReturn` | Built-in iterators use `TReturn` of `undefined` rather than `any`. |
| `strictFunctionTypes` | Function assignment checks parameter and return compatibility. |
| `strictPropertyInitialization` | A class property must be set in the constructor if it is declared. |
| `noImplicitAny` | An expression or declaration that would be an implied `any` is an error. |
| `noImplicitThis` | `this` typed as `any` is an error. |
| `useUnknownInCatchVariables` | A `catch` variable defaults to `unknown`, not `any`. |

`noImplicitAny` does not ban an explicit `any`. An annotation of `any` is still a type. It opts that use out of checking. Prefer a real type or `unknown` plus a guard when the value is untrusted, but that preference is not this flag.

These are not part of the family this reference lists: `noImplicitReturns`, `noUnusedLocals`, `noUnusedParameters`, `noFallthroughCasesInSwitch`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitOverride`, `noPropertyAccessFromIndexSignature`. Do not claim `strict` enables them.

The typescript-eslint presets named `strict` and `strict-type-checked` are lint configs. They are not this flag.

## Agent Guidance

### Do

- Leave `strict` on for new TypeScript. It is the family switch, not one check.
- After a TypeScript upgrade, treat new errors under `strict` as the flag growing. Disable only the new family check, by its own flag, when the upgrade note says that is the escape hatch.
- Under `noImplicitAny`, annotate a parameter or variable whose type cannot be inferred. Do not delete the annotation and hope.
- Under `useUnknownInCatchVariables`, narrow a `catch` binding before reading error properties.
- Under `strictNullChecks`, model absence with `null` or `undefined` in the type that is used, and narrow before use. See the narrowing page.

### Do Not

- Do not say `strict` forbids an explicit `any`.
- Do not add flags that are not in the family and call them part of `strict`.
- Do not confuse this flag with `tseslint.configs.strict` or `strictTypeChecked`.
- Do not apply the declaration-file ban on `any` as if it were this compiler option. That ban is about `.d.ts` authoring.
- Do not invent a column limit or a required formatter from this page. It names neither.

## Checklist

- [ ] `strict` is on, or the change does not turn it off
- [ ] Any family check turned off is named and justified, not a blanket `strict: false`
- [ ] No new implied `any` was introduced to silence `noImplicitAny`
- [ ] `catch` bindings are narrowed before their properties are used
- [ ] Class fields that are not optional are assigned in the constructor
- [ ] The change does not claim that unused-locals, unchecked index access, or exact optional properties came from `strict`

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-frontend-testing/webdev-static-analysis.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/typescript-react-frontend/narrowing.md
- wiki/tier3-working/typescript-react-frontend/google-style.md
- wiki/tier3-working/typescript-react-frontend/typed-linting.md

## Source

Microsoft, TypeScript TSConfig reference, `strict`, https://www.typescriptlang.org/tsconfig/strict, captured 2026-12-03. Family names from the website source that renders the outline. License: CC BY 4.0, https://github.com/microsoft/TypeScript-Website/blob/v2/LICENSE.

Structured summary: references/typescript-react-frontend/tsconfig-strict.md.
