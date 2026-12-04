# Declaration file do's and don'ts (Tier 3)

> **Tier 3** | Source: TypeScript handbook, declaration-file Do's and Don'ts | Authority: working

## Summary

This page is Tier 3 working guidance for authoring `.d.ts` files. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction if they conflict. The rules are about the types published to consumers, not about every function in an application. A declaration that uses `any`, a boxed primitive, a useless type parameter, or an overload in the wrong order ships that mistake to every caller.

Where a declaration types HTML or a string that will be interpreted as markup, `wiki/tier1-sources/owasp/a03-injection.md` wins on XSS and untrusted HTML. This page does not define an HTML sink.

## Key Concepts

### Primitive and empty types

Use `number`, `string`, `boolean`, and `symbol`. Do not use `Number`, `String`, `Boolean`, `Symbol`, or `Object`. Those names are the boxed objects. Where a non-primitive is required, use `object` (TypeScript 2.2), not `Object`.

### `any`, `unknown`, and `void`

Do not use `any` in a finished declaration. The compiler treats it as turning checking off for every use, much like `@ts-ignore` on each use. The exception is a JavaScript-to-TypeScript migration, where `any` may mark a region not yet converted. If the declaration accepts a value it will not inspect, or the type is genuinely unknown, use `unknown`.

A callback whose return value the caller ignores is `() => void`, not `() => any`. `void` makes an accidental use of the return value an error.

### Callback parameters

An optional callback parameter means the implementation might be invoked without that argument. It does not mean "callers may ignore it." Callers may always pass a function with fewer parameters. Leave the parameter required unless omission is the real contract.

Do not publish two overloads that differ only by how many arguments the callback takes. Publish the longer callback. A shorter overload listed first accepts functions that should have been rejected.

### Overload order and shape

TypeScript selects the first matching overload. More specific signatures come before more general ones. A general signature first makes the later ones unreachable.

When several overloads differ only by trailing parameters and they share one return type, write one signature with optional parameters. Do not collapse overloads that return different types. Optional parameters also accept an explicit `undefined` under strict null checking. Split overloads often do not.

When overloads differ only by the type of one argument and a union expresses that argument, use the union. Keep a separate overload when the return type differs, as in a zero-argument form that returns a different type. A union lets a caller pass a value that is already the union. Split overloads reject that pass-through.

A generic declaration must use its type parameter. An unused parameter breaks inference. The handbook points at the TypeScript FAQ for the mechanism. That FAQ is not this page.

## Agent Guidance

### Do

- Write declaration types with the lowercase primitive names and with `object` when a non-primitive is intended.
- Use `unknown` for a value the declaration only forwards.
- Type ignored callback results as `void`.
- Order overloads from specific to general.
- Collapse same-return trailing-parameter overloads into optional parameters.
- Use a union for one argument position when the returns match.

### Do Not

- Do not apply this page's `any` ban to every application function. `noImplicitAny` still does not forbid an explicit `any` in implementation code. In a `.d.ts` file, do not leave `any` behind after a migration.
- Do not mark a callback parameter optional so that implementers can skip it.
- Do not put a catch-all overload first.
- Do not copy the page's sample names (`beforeAll`, `Moment`, `Fetcher`) as required APIs.
- Do not invent a formatter, a column limit, or a runtime parser from this page.

## Checklist

- [ ] Boxed names `Number`, `String`, `Boolean`, `Symbol`, and `Object` are absent from the declaration
- [ ] `any` appears only as a temporary migration marker, not in a finished `.d.ts` surface
- [ ] Ignored callback returns are `void`
- [ ] Optional callback parameters mean the argument may actually be omitted
- [ ] Overloads are ordered specific to general and are not redundant with an optional or a union
- [ ] Every type parameter is used

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-frontend-testing/webdev-static-analysis.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/typescript-react-frontend/narrowing.md
- wiki/tier3-working/typescript-react-frontend/google-style.md
- wiki/tier1-sources/owasp/a03-injection.md

## Source

Microsoft, TypeScript handbook, "Do's and Don'ts," https://www.typescriptlang.org/docs/handbook/declaration-files/do-s-and-don-ts.html, last updated Nov 30, 2026, captured 2026-12-03. License: CC BY 4.0, https://github.com/microsoft/TypeScript-Website/blob/v2/LICENSE.

Structured summary: references/typescript-react-frontend/declaration-files.md.
