# TypeScript narrowing (Tier 3)

> **Tier 3** | Source: TypeScript handbook, Narrowing | Authority: working

## Summary

This page is Tier 3 working guidance for how TypeScript refines a wide type along ordinary JavaScript control flow. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction if they conflict. Narrowing is a static reading of checks the program already makes. It does not validate bytes from a user or the network. A type guard that lies, or a truthiness check that drops `""`, still typechecks. Where a narrowed string is later treated as HTML, `wiki/tier1-sources/owasp/a03-injection.md` wins on XSS and untrusted HTML.

The handbook examples are illustrations. Do not copy them as required helpers.

## Key Concepts

Narrowing takes a declared type and, after a type guard or an assignment, uses a more specific type at that point. Assignability stays against the declared type. A later assignment may use any constituent of that declared type.

Control flow analysis follows reachability. A `return` or throw removes a constituent from the code after that branch. Branches re-merge, and the type widens again.

| Mechanism | What the checker uses |
| --- | --- |
| `typeof` | Comparison to `"string"`, `"number"`, `"bigint"`, `"boolean"`, `"symbol"`, `"undefined"`, `"object"`, or `"function"`. `typeof null` is `"object"`, so this check does not remove `null`. |
| Truthiness | `if`, `&&`, `||`, and `!`. Falsy values named by the handbook: `0`, `NaN`, `""`, `0n`, `null`, `undefined`. `Boolean(x)` infers `boolean`. `!!` on a truthy constant infers the literal `true`. |
| Equality | `switch`, `===`, `!==`, `==`, `!=`. `== null` and `== undefined` both mean null or undefined. |
| `in` | A literal property name. Optional properties remain on both sides of the check. |
| `instanceof` | Prototype chain contains `Ctor.prototype`. |
| Assignment | The left-hand side's observed type becomes the right-hand side's type until another assignment. |
| Type predicate | Return type `parameterName is Type`, where `parameterName` is a parameter of that function. The else branch removes that type. `filter` can use the predicate. A class may use `this is Type`. The classes page was not ingested. |
| Assertion functions | Named on this handbook page only as another mechanism, with a link to the TypeScript 3.7 notes. Those notes were not ingested. Do not invent an `asserts` form from this page. |
| Discriminant | A property present on every union member with a literal type. Checking it, including in `switch`, selects the member. |
| `never` | The type left when no constituent remains. Only `never` is assignable to `never`. Assigning the leftover value to `never` in a `default` is an exhaustiveness check. |

A single interface with a tag and optional payloads is not a discriminated union. The checker cannot tie `radius` to `kind`. A non-null assertion silences that and breaks if the code moves. Separate types with a shared literal property error on a bad property access whether or not `strictNullChecks` is enabled. Optional properties on one interface may not error when `strictNullChecks` is off, because reads treat them as present.

A truthiness test is a normal way to exclude `null` before using an object. It is the wrong test when `""`, `0`, or `NaN` are real data. The handbook says TypeScript will not force a branch you skip, and that a linter can.

## Agent Guidance

### Do

- Narrow with a check TypeScript understands before using a member that only one constituent has.
- Remember `typeof null === "object"` and do not treat that test as a non-null array check.
- Prefer a discriminated union of separate types over one interface of optional fields when variants carry different data.
- Use a `never` assignment in the leftover branch when a union should be exhaustive.
- Write a type predicate as `parameterName is Type` and keep the predicate honest. The checker trusts it.
- Narrow `unknown`, including a `catch` variable under `useUnknownInCatchVariables`, before property access.

### Do Not

- Do not drop empty strings or zero by accident with a truthiness check.
- Do not use `!` to paper over a variant that should have been a discriminated union. The handbook shows that assertion as error-prone, not as the pattern.
- Do not treat narrowing as validation of JSON, form posts, or HTML.
- Do not invent assertion-function syntax from this page. It only names them.
- Do not copy `padLeft`, `printAll`, or the shape sketch as required utilities.
- Do not ban `== null`. The handbook describes it as the check that removes both `null` and `undefined`. Google's style guide allows that same exception. Other `==` uses are a style question, not a narrowing ban.

## Checklist

- [ ] A union member's fields are used only after a guard the checker understands
- [ ] `typeof === "object"` is not used as a substitute for a null check
- [ ] Variant data is a discriminated union, not optional fields on one type, when the tag decides which fields exist
- [ ] A growing union is exhaustiveness-checked with `never` where a missed case would be a bug
- [ ] User-written predicates match their runtime test
- [ ] Falsy but legal values are not discarded by truthiness

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-frontend-testing/webdev-static-analysis.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/typescript-react-frontend/tsconfig-strict.md
- wiki/tier3-working/typescript-react-frontend/declaration-files.md
- wiki/tier1-sources/owasp/a03-injection.md

## Source

Microsoft, TypeScript handbook, "Narrowing," https://www.typescriptlang.org/docs/handbook/2/narrowing.html, last updated Nov 30, 2026, captured 2026-12-03. License: CC BY 4.0, https://github.com/microsoft/TypeScript-Website/blob/v2/LICENSE.

Structured summary: references/typescript-react-frontend/narrowing.md.
