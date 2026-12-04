# TypeScript handbook: Do's and Don'ts (declaration files)

> Captured: 2026-12-03 from https://www.typescriptlang.org/docs/handbook/declaration-files/do-s-and-don-ts.html
> Microsoft TypeScript documentation. The page says it was last updated Nov 30, 2026, and names contributors. It states no license of its own. The TypeScript website repository license is CC BY 4.0: https://github.com/microsoft/TypeScript-Website/blob/v2/LICENSE (https://creativecommons.org/licenses/by/4.0/). Structured summary. Not a reproduction.
> The page was read in full. It is guidance for writing declaration files, not a style guide for every application function.

Read-only after ingest. Re-synthesize wiki/tier3-working/typescript-react-frontend/declaration-files.md from this summary.

## What this source is

A handbook page of do and don't rules for `.d.ts` authoring: general types, callback types, and function overload shape. Each don't is paired with a do. A few items include a short why. Examples on the page are illustrations. They are not required patterns to copy.

## Rules

### General types

- Do not use the types `Number`, `String`, `Boolean`, `Symbol`, or `Object`. Those names mean the boxed objects, which are almost never the right type in JavaScript. Use `number`, `string`, `boolean`, and `symbol`. Instead of `Object`, use the non-primitive `object` type (added in TypeScript 2.2).
- Do not declare a generic type that never uses its type parameter. The page points at the TypeScript FAQ for why inference then fails. That FAQ was not ingested.
- Do not use `any` unless you are migrating a JavaScript project to TypeScript. The compiler treats `any` as turning off checking for that thing, similar to an `@ts-ignore` around every use. During a migration, `any` can mark code not yet converted. In a finished TypeScript project it disables checking for every use of that value.
- When the type is unknown, or the value is only passed through and not inspected, use `unknown` rather than `any`.

### Callback types

- Do not type a callback as returning `any` when the caller ignores the return value. Type that callback as returning `void`. `void` makes an accidental use of the return value a type error. `any` would allow that use unchecked.
- Do not mark callback parameters optional unless that is the real contract. An optional parameter means the callback might be called with that argument omitted. If the author only meant that an implementation may ignore the argument, leave the parameter required. It is always legal to pass a callback that accepts fewer arguments.
- Do not write separate overloads that differ only by callback arity. Write one signature that uses the maximum arity. A shorter overload listed first lets an incorrectly typed function match that first overload. A callback may always ignore a parameter, so the short overload is unnecessary.

### Function overloads

- Do not put a more general overload before a more specific one. TypeScript picks the first matching overload. A general signature first hides the later specific ones.
- Do not write several overloads that differ only by trailing parameters when every overload has the same return type. Use optional parameters. The page gives two reasons. Signature compatibility allows extra arguments, so a too-specific first overload can hide a mismatch that optional parameters report. Under strict null checking, an explicit `undefined` is appropriate for an optional parameter and is wrongly rejected when the same position is a required `string` on a later overload.
- Collapse overloads into optionals only when the return type is the same on every overload.
- Do not write overloads that differ only by the type in one argument position when a union can express that argument. Use the union. The page's case keeps a separate zero-argument overload because its return type differs, and it does not make the argument optional for that reason. A union also lets a caller pass a value that is already the union through to the function. Separate overloads reject that pass-through.

## Names the page actually uses

`Number`, `String`, `Boolean`, `Symbol`, `Object`, `number`, `string`, `boolean`, `symbol`, `object`, `any`, `unknown`, `void`, optional callback parameters, overload ordering, first matching overload, optional parameters, strict null checking, union types, `.d.ts` (the page links a deep dive that was not ingested).

## What this source does not say

- It does not apply these don'ts to every function in an application. The page lives under declaration files.
- It does not say `strict` or `noImplicitAny` forbids an explicit `any`. The `any` rule here is authorship guidance, with an exception for a JavaScript migration.
- It does not require a validation library, a formatter, or a column limit.
- It does not define narrowing, assertion functions, or ESLint configs.
- It does not list overload rules for differing return types beyond "do not collapse those into one optional-parameter signature" and the union example that keeps a distinct zero-argument return.
- The linked FAQ and the `.d.ts` deep dive were not read.

## Conflicts

- Google style also says not to use the boxed names and not to construct `String`, `Boolean`, or `Number`. Google's rule is for Google TS/JS source. This page is about the types written in declarations. They agree on the names. Neither page is the `strict` flag.
- Google style says to consider avoiding `any` in program code. This page's `any` ban is for declarations, with a migration exception. `noImplicitAny` still does not ban an explicit `any`. Do not promote this page into a compiler error for application code.
- The narrowing handbook shows non-null assertions as a weak encoding, not as a declaration-file rule. This page does not discuss `!`.
- Do not copy the page's `beforeAll` or `Moment` sketches as required API shapes.

## Source

Microsoft, TypeScript handbook, "Do's and Don'ts," https://www.typescriptlang.org/docs/handbook/declaration-files/do-s-and-don-ts.html, last updated Nov 30, 2026, captured 2026-12-03. License: CC BY 4.0, https://github.com/microsoft/TypeScript-Website/blob/v2/LICENSE.
