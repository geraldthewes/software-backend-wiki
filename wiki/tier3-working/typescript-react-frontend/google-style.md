# Google TypeScript/JavaScript style (Tier 3)

> **Tier 3** | Source: Google TypeScript Style Guide | Authority: working

## Summary

This page is Tier 3 working guidance for Google's TypeScript and JavaScript style. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction if they conflict. `wiki/tier1-sources/owasp/a03-injection.md` wins on XSS and untrusted HTML. The guide's conformance note names `eval` and assignment to `innerHTML` as examples of patterns those checks restrict. That is a ban on the sink, not a technique.

The guide is Google's style for code intended to import into Google. It says the advice may not apply outside that environment. It is not the TypeScript language and it does not define the `strict` compiler flag. Where this page and the handbook pages in this directory disagree about a type-system fact, follow the handbook. Naming, layout, quotes, semicolons, and the other style-only rules below stay Google's rules when the code is under this guide.

Normative words match the guide. Must, must not, should, should not, and may are RFC 2119. Prefer means should. Avoid means should not. An imperative sentence is a must. Examples are non-normative and must not be enforced as the only legal shape. Features the guide does not discuss may be used with no recommendation.

The captured page has empty anchors for column width and for a formatter. It states no column limit and names no formatter. Do not invent one. A mention that Google autoformats code is not a tool requirement.

## Key Concepts

### Files, imports, exports

Files are UTF-8. The only whitespace character besides the line terminator is ASCII space. Use the named escapes (`\n` and the rest of that set), not legacy octal escapes. Printable non-ASCII characters are written as characters.

Order, when present, is copyright JSDoc, `@fileoverview` and other file-level tags, imports, then the implementation, with one blank line between sections.

Import other TypeScript by path. Prefer a relative path inside the same project. Named imports fit symbols used often. A namespace import (`import * as name`) fits many symbols from a large API. It is not a wildcard import. Default imports are only for external code that requires them. Side-effect imports are only for load-time effects. Do not use default exports. Do not use `export let`. Decide, then export a final binding, or expose a getter. Do not invent a static-only class as a namespace. Export only what other modules use.

`import type` is for a symbol used only as a type. `export type` is for re-exporting a type. Do not write `import()` in a type position. Do not use `namespace` except to talk to external code that requires it. Do not use `require` imports or the old `module Foo` form.

### Language restrictions that are style

Use `const` unless the binding changes, then `let`. Never `var`. One variable per declaration. Do not use a name before its declaration.

Do not call the `Array` or `Object` constructors. Use literals. The guide says to use `from` for an array of a given size. Its example is non-normative. Do not hang non-numeric properties on an array other than `length`. Use a `Map` or an object. Do not use an unfiltered `for-in`. Prefer `for-of`, including over `Object.keys`, `Object.values`, or `Object.entries`. `for-in` is only for dict-style objects and must filter with `hasOwnProperty`.

Object spread is a shallow copy of enumerable own properties. Do not spread a class instance or a function and expect a deep or prototype-preserving copy. Computed names are dict-style keys and must not mix with unquoted keys unless the name is a `symbol`. Parameter destructuring stays one level of shorthand. An optional destructured object defaults to `{}`. An optional destructured array defaults to `[]`.

Do not use `#private` fields. Use TypeScript visibility. Do not write `public` except on a non-readonly public parameter property. Do not use a bracket access to bypass `private`. A property used outside the class body is not `private`, except an Angular template-only property. Mark fields that are not reassigned after construction `readonly`. Initialize fields at the declaration when they do not need a constructor argument. Use a parameter property instead of copying an obvious argument by hand. Do not read a parameter property from a field initializer. Do not add properties after the constructor. Initialize an optional field to `undefined` if it will be filled in later. Getters are pure. Do not add a pass-through accessor only to hide a field. Do not use `this` in a static method. Do not dispatch static methods dynamically. Constructor calls use parentheses. Do not write an empty constructor unless parameter properties, visibility, or parameter decorators require the signature. Do not edit `prototype` in ordinary code. Mixins and patching built-ins are forbidden. The guide names Polymer and Angular as framework exceptions.

Prefer a function declaration for a named function. Do not use a function expression except to rebind `this` or to write a generator. Use an arrow as a callback that forwards only the arguments you mean. A concise arrow body is only for a used return value. Do not store an arrow on a class property unless a template or a removable event handler needs a stable bound reference. Do not `bind` inside the expression that installs a handler. Defaults must not have side effects. Use rest and spread, not `arguments` or `Function.prototype.apply`. There is no hard function-length limit. Past about 40 lines, this guide says to consider a split. That number is this guide's heuristic, not a gate.

Use `this` only in constructors, methods, functions with an explicit `this` type, and arrows in those scopes. Never for the global object, `eval`'s context, or an event target.

Strings use single quotes unless the string contains a single quote. No backslash line continuations. Templates are preferred for complex concatenation. Numeric prefixes are `0x`, `0o`, and `0b`. End statements with semicolons. Do not rely on ASI.

Braces are required on control-flow bodies except a one-line `if`. Every `switch` has a final `default`. Non-empty cases do not fall through. Equality is `===` and `!==`. The exception is `== null` and `!= null`, which cover both `null` and `undefined`. That exception matches the handbook's equality narrowing. It is not a license for other `==`.

Throw only `Error` or a subclass, using `new`. `Promise.reject` and abort methods that throw their argument follow the same restriction. Catch handlers should assume `Error` and must not add defenses for other throws unless the API is known to throw them. Then comment the source. An empty `catch` needs a comment. `cause` must be an `Error`. Do not use `eval`, the `Function` constructor (except code loaders), `with`, `const enum`, or `debugger` in production code. Do not modify built-ins. Do not use ECMAScript or web features that are not in the current standards, unless the project targets one runtime that has them. Do not define new decorators. Only framework decorators, immediately above the symbol. The guide names Angular and Polymer.

`as` and `!` only silence the checker. Do not use them without a reason. Prefer a runtime check. When a double assertion is required, go through `unknown`, not `any` or `{}`. Assertions use `as`, not angle brackets. Object literals take a type annotation, not `as`.

Coercion may use `String()`, `Boolean()` without `new`, templates, or `!!`. Do not coerce an enum to boolean, implicitly or with `Boolean()` or `!!`. Compare it. Do not use unary plus or `parseFloat` to parse a string. Prefer `Number`, and handle `NaN`. `parseInt` is only for a non-decimal radix, after a digit check, and still check `NaN`. Do not write `Boolean()` or `!!` inside an `if`, `for`, or `while` condition.

Do not construct `String`, `Boolean`, or `Number`. `new Boolean(false)` is truthy.

### Naming

ASCII letters, digits, underscores, and rarely `$`. `UpperCamelCase` for classes, interfaces, types, enums, decorators, type parameters, and component functions. A type parameter may be a single uppercase letter. `lowerCamelCase` for values, functions, methods, properties, and module aliases. `CONSTANT_CASE` (the prose also says `CONST_CASE`) only for module-level constants, static fields of module-level classes, and module-level enum values, including values that are not deeply frozen but must not be mutated. File names are `snake_case`. Do not put type information in the name. No `opt_` prefix. No `I` prefix or `Interface` suffix unless the environment already does that. No underscore prefix or suffix for privacy. A leading `_` means the binding is unused. Do not suffix `_`. Omit unused trailing parameters except on a method meant to be overridden. Names in scope for 10 lines or fewer may be short. That bound is this guide's exception. Acronyms are words (`loadHttpUrl`) unless the platform name is fixed (`XMLHttpRequest`). jQuery's `$` prefix and three.js's `THREE` prefix are the named import-case exceptions. `$` on Observables is a team convention, applied consistently or not at all. Overrides keep the original name. Local aliases use `const` or `readonly` and the source's spelling.

### Types, as style, without overriding the language

Inference is allowed. Omit a trivial annotation on an unexported `string`, `number`, or `boolean` literal. Do not omit an annotation an exported symbol needs for `isolatedDeclarations`. Return types are the author's choice unless the project has a local policy or a reviewer asks. That is not a general must.

`null` and `undefined` are both allowed. Match the API you call. Under this guide, a type alias must not contain `|null` or `|undefined`. Add that union at the use site, and handle absence near its source. The language allows those unions on an alias. `strictNullChecks` is what makes them real types. Do not report a nullable alias as a compiler error. Do report it as a Google style break when this guide applies.

The type system is structural. Write the interface on the value's declaration. For an object type, this guide chooses an interface rather than a type alias of an object literal. Aliases remain appropriate for primitives, unions, and tuples. That choice does not make a type alias illegal TypeScript.

Simple arrays are `T[]` or `readonly T[]`. More complex element types use `Array<T>`. Prefer `Map` and `Set` over an index signature. Label the key. `Record` is for a known key set, not a dict. Mapped and conditional types may be used. Prefer the simplest type that works. `Pick` and similar operators hide names from rename tools.

Consider not using `any`. Prefer a specific type or `unknown`, then narrow. A legitimate `any`, such as a test mock, suppresses the lint with a comment that says why. This is style. `noImplicitAny` does not ban an explicit `any`. The declaration-file page's ban on `any` is about `.d.ts` files, not this rule.

Avoid `{}` in Google-internal code. It means any non-nullish value. Prefer `unknown`, `Record<string, T>`, or `object`. Do not use the boxed type names `String`, `Boolean`, `Number`, or `Object`. The declaration-file page also rejects `Symbol` in `.d.ts` types. This guide's construction ban names `String`, `Boolean`, and `Number`.

Avoid APIs whose only generic is a return type. At an existing one, pass the type argument.

Do not use `@ts-ignore`, `@ts-expect-error`, or `@ts-nocheck`. `@ts-expect-error` may appear in a unit test and generally should not. Prefer a commented cast of one expression. All files must typecheck. Google-style code must follow applicable tsetse and tsec rules. Those catalogs are not this page.

### Comments and change policy

Documentation is `/** */`. Implementation notes are `//`, one line each, not a `/* */` block and not a box. JSDoc is Markdown. Tags sit on their own lines. The allowed tag subset is not listed on the page. Do not repeat types in `@param` or `@return`. Do not duplicate `implements`, `enum`, `private`, or `override` as tags. Document exported symbols and anything else whose purpose is not obvious. Tooling-only exports such as `@NgModule` classes are exempt. Method text is third person and may be omitted when the signature is enough. Parameter properties are documented with `@param`. Call-site name comments go before the argument and end with `=`. JSDoc comes before decorators. `@deprecated` includes how to fix the call.

A new file must use this guide. Match the file, then the directory, when the guide is silent. Do not violate the guide to match a bad neighbor. Reformat a file you are already changing substantially. Do not hide a behavior change in a style sweep. Generated code is exempt except names that hand-written code uses. Those follow the naming rules and may contain underscores.

## Agent Guidance

### Do

- Treat must and imperative sentences as requirements when the change is under Google style, and should or prefer as the default unless the local code has a stated reason.
- Use named exports, relative imports inside a project, `const` and `let`, semicolons, single quotes, `===`, and braced control flow.
- Use `== null` only for the null-and-undefined check.
- Narrow instead of asserting. If you assert, use `as` and say why.
- Keep Google's naming table. Keep the about-40-line note as a prompt to split, not as a failure threshold.
- Follow `wiki/tier3-working/typescript-react-frontend/tsconfig-strict.md` for what `strict` enables. This guide does not list those flags.

### Do Not

- Do not apply this guide as the TypeScript spec or as an override of compiler `strict`.
- Do not say this guide bans an explicit `any` in the compiler. Say Google style asks you not to use it without a documented reason.
- Do not forbid `|null` on a type alias as a language error. Forbid it only as this guide's placement rule.
- Do not invent an 80-column gate, clang-format, Prettier, or gts from this page. None is specified. The typescript-eslint page's Prettier recommendation is a different source.
- Do not enable `const enum`, `namespace`, default exports, `#private`, `var`, `with`, or `eval` to match an example.
- Do not assign untrusted HTML. `innerHTML` is named as a conformance restriction. `wiki/tier1-sources/owasp/a03-injection.md` wins.
- Do not copy the guide's samples as required helpers.

## Checklist

- [ ] The change is identified as Google-style or not. If not, this page's musts are not applied as language law
- [ ] Exports are named and final. Imports of local TypeScript are paths
- [ ] `var`, default exports, `namespace`, `const enum`, `#private`, and ASI-dependent statements are absent
- [ ] Equality is `===` except `== null` / `!= null`
- [ ] Names match the casing table. No `opt_` or interface `I` prefix was added
- [ ] `any`, `as`, and `!` are either absent or commented. Explicit `any` was not called a `strict` error
- [ ] Nullable aliases were not introduced under this guide. Null is handled at the use
- [ ] No column limit or formatter was enforced from this page
- [ ] `eval` and untrusted HTML sinks were not added

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-frontend-testing/webdev-static-analysis.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/typescript-react-frontend/tsconfig-strict.md
- wiki/tier3-working/typescript-react-frontend/declaration-files.md
- wiki/tier3-working/typescript-react-frontend/narrowing.md
- wiki/tier1-sources/owasp/a03-injection.md

## Source

Google, "Google TypeScript Style Guide," https://google.github.io/styleguide/tsguide.html, captured 2026-12-03. Style-guide license stated by the repository README: CC BY 3.0, https://creativecommons.org/licenses/by/3.0/. Code samples were not copied. Their license is Apache 2.0, https://www.apache.org/licenses/LICENSE-2.0.

Structured summary: references/typescript-react-frontend/google-style.md.
