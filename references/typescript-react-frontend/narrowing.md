# TypeScript handbook: Narrowing

> Captured: 2026-12-03 from https://www.typescriptlang.org/docs/handbook/2/narrowing.html
> Microsoft TypeScript documentation. The page says it was last updated Nov 30, 2026. It states no license of its own. The TypeScript website repository license is CC BY 4.0: https://github.com/microsoft/TypeScript-Website/blob/v2/LICENSE (https://creativecommons.org/licenses/by/4.0/). Structured summary. Not a reproduction.
> The public HTML fetch was truncated mid-page. The rest was read from the handbook source `packages/documentation/copy/en/handbook-v2/Narrowing.md` on the TypeScript website `v2` branch, which matches the published page through exhaustiveness checking. No section of that source was skipped.

Read-only after ingest. Re-synthesize wiki/tier3-working/typescript-react-frontend/narrowing.md from this summary.

## What this source is

Handbook chapter on narrowing: taking a value whose declared type is a union (or another wide type) and refining it to a more specific type at a point in the program. TypeScript overlays that analysis on ordinary JavaScript control flow. The checks it understands are called type guards. The chapter's examples are illustrations of those checks. They are not required implementations.

## Rules

### What narrowing is

- A union cannot be used as a member type until a check shows which member is present.
- Type guards plus assignments refine the type at a position. Editors can show the refined type. Assignability is still checked against the declared type, not against the last observed refinement.

### `typeof` type guards

- Comparing the result of `typeof` to one of these strings is a type guard: `"string"`, `"number"`, `"bigint"`, `"boolean"`, `"symbol"`, `"undefined"`, `"object"`, `"function"`.
- `typeof` does not produce `"null"`. In JavaScript, `typeof null` is `"object"`. A `typeof x === "object"` check therefore leaves `null` in the type when `null` was part of the union. Arrays are objects, so that check also does not by itself prove a value is a non-null array.

### Truthiness narrowing

- Conditions, `&&`, `||`, `if`, and `!` coerce the condition to boolean. The page lists these as coercing to false: `0`, `NaN`, `""`, `0n`, `null`, `undefined`. Other values coerce to true.
- `Boolean(value)` is inferred as `boolean`. `!!value` is inferred as the literal `true` when the value is a truthy constant in the page's illustration.
- A truthiness check is a common way to exclude `null` or `undefined` before treating a value as an object. It can also drop a legitimate falsy member such as `""`. The page marks a truthy check that wraps an entire function and then branches on `typeof` as something not to do, because the empty string is no longer handled. TypeScript does not force you to handle a value you ignore. A linter can. Negating with `!` filters the negated branch the other way.

### Equality narrowing

- `switch` and the operators `===`, `!==`, `==`, and `!=` narrow.
- If two unions are compared with `===` and they share only one constituent, both sides narrow to that constituent in the true branch.
- Comparing to a literal (`!== null`) removes that literal.
- `== null` and `!= null` check both `null` and `undefined`. The same is true of `== undefined` and `!= undefined`.

### `in` and `instanceof`

- `"value" in x` on a union: the true branch keeps constituents that have a required or optional property of that name. The false branch keeps constituents where the property is optional or absent. An optional property therefore stays on both sides.
- `x instanceof Foo` tests whether `Foo.prototype` is on the prototype chain of `x`. TypeScript narrows in those branches. The page defers a full account of classes.

### Assignments

- An assignment narrows the left-hand side to the type of the right-hand side at later uses.
- A later assignment may still use any constituent of the declared type. A value outside the declared type is an error.

### Control flow analysis

- Narrowing follows reachability, not only the guard written on the nearest `if`. A `return` inside a branch makes the rest of the function unreachable for that constituent, so the constituent is removed afterward.
- Flow splits and re-merges. The observed type can differ at each point and widen again where branches join.

### Type predicates

- A user-defined type guard is a function whose return type is a type predicate of the form `parameterName is Type`. `parameterName` must be a parameter of that function.
- In the true branch the argument narrows to that type when the original type is compatible. In the else branch the type is removed, so the remaining constituents stay.
- The same predicate can be passed to `filter` to produce an array of the narrowed element type. A more complex callback may need its own predicate annotation. The page says classes can use `this is Type` and links the classes page. That page was not ingested.

### Assertion functions

- The page says types can also be narrowed with assertion functions and links the TypeScript 3.7 release notes. This chapter does not define the syntax. Those notes were not ingested. Do not invent `asserts` forms from this summary.

### Discriminated unions

- A union is a discriminated union when every member has a common property whose type is a literal type. That property is the discriminant. Checking it (including with `switch`) removes members whose literal does not match.
- Putting optional fields for every variant on one type does not give the checker that relationship. A check of the tag still leaves the payload optional. A non-null assertion (`!`) can silence that, and the page says it is error-prone if the code moves. Outside `strictNullChecks`, optional properties are treated as present on read, so the single-interface encoding may not error at all. The union of separate types errors whether or not `strictNullChecks` is on, because the other members do not have the property.
- The page notes that omitting a `return` can expose accidental `switch` fall-through, and that discriminated unions suit message schemes and state-update encodings. It does not require a particular library or message format.

### `never` and exhaustiveness

- When every constituent has been removed, the remaining type is `never`: a state that should not exist.
- `never` is assignable to every type. No type except `never` is assignable to `never`.
- A `default` that assigns the leftover value to a `never` binding is an exhaustiveness check. It is accepted when every member was handled. Adding a member makes that assignment an error until the new member is handled.

## Names the page actually uses

narrowing, type guard, `typeof` type guards, truthiness narrowing, equality narrowing, `in` operator narrowing, `instanceof` narrowing, assignments, declared type, control flow analysis, type predicate, `parameterName is Type`, `this is Type`, assertion functions, discriminated union, discriminant, non-null assertion, `strictNullChecks`, `never`, exhaustiveness checking.

## What this source does not say

- It does not require a schema library, a validator, or a particular `switch` macro.
- It does not ban `any`, and it does not say `strict` forbids an explicit `any`.
- It does not define assertion-function syntax. The link was not ingested.
- It does not state a column limit or name a formatter.
- It does not say truthiness checks are always wrong. It says they are error-prone for primitives because falsy values such as `""` disappear.
- It does not say `==` is forbidden. It describes how `== null` narrows. Google's style guide, separately, allows `== null` as the exception to `===`.
- The classes-page section on `this is Type` was not read.

## Conflicts

- Google style says not to use a type or non-null assertion without a reason, and to prefer a runtime check. This chapter shows `!` as a worse encoding for a badly shaped variant, not as the recommended pattern. Follow this chapter for how narrowing works. Follow Google only as style when the code is under that guide.
- Google style forbids `|null` and `|undefined` on a type alias. This chapter uses unions that include `null` and treats `strictNullChecks` as the mode where optional properties are not assumed present. The language allows nullable unions. Google's alias rule is style, not a narrowing rule.
- Google style says not to rely on implicit boolean coercion for enums. This chapter's falsy list is about JavaScript coercion in general, not a permission to coerce enums.
- Do not copy `padLeft`, `printAll`, or the shape example as a required utility.

## Source

Microsoft, TypeScript handbook (v2), "Narrowing," https://www.typescriptlang.org/docs/handbook/2/narrowing.html, last updated Nov 30, 2026, captured 2026-12-03. Source file: https://github.com/microsoft/TypeScript-Website/blob/v2/packages/documentation/copy/en/handbook-v2/Narrowing.md. License: CC BY 4.0, https://github.com/microsoft/TypeScript-Website/blob/v2/LICENSE.
