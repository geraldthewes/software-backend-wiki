# Google TypeScript/JavaScript Style Guide

> Captured: 2026-12-03 from https://google.github.io/styleguide/tsguide.html
> Google. The page states no publication date. It says this public text is based on the internal Google TypeScript style guide, with Google-internal sections removed, and that there is no automatic deployment; volunteers push it on demand. The styleguide repository README licenses the style guides under CC BY 3.0 (https://creativecommons.org/licenses/by/3.0/) and licenses code samples under Apache 2.0 (https://www.apache.org/licenses/LICENSE-2.0). The guide page itself does not print a license line. Structured summary. Not a reproduction.
> The published HTML was read in full as prose. Code listings were not copied. Historical formatting anchors (`formatting-column-limit`, `appendices-clang-format`, and the other `formatting-*` ids) are present and have no rule text. No column limit and no formatter name were stated.

Read-only after ingest. Re-synthesize wiki/tier3-working/typescript-react-frontend/google-style.md from this summary.

## What this source is

Google's style guide for TypeScript and JavaScript that Google authors, especially code meant to be imported into Google. The page says Google's internal environment has different constraints than an external one, and that the advice may not apply outside that goal. It is a company style guide. It is not the TypeScript language specification and it does not define the `strict` compiler flag.

Normative language follows RFC 2119 for must, must not, should, should not, and may. Prefer means should. Avoid means should not. An imperative or declarative sentence is a must. Examples are non-normative. An optional formatting choice in an example must not be enforced as a rule. Language features the guide does not discuss may be used with no recommendation.

## Rules

### Source file basics

- Source files are UTF-8.
- Aside from the line terminator, the only whitespace character is ASCII space (0x20). Other whitespace in string literals is escaped.
- A character that has a special escape (`\'`, `\"`, `\\`, `\b`, `\f`, `\n`, `\r`, `\t`, `\v`) uses that escape, not a numeric escape. Legacy octal escapes are never used.
- Other non-ASCII characters use the Unicode character. Non-printable characters may use a hex or Unicode escape with an explanatory comment.

### Source file structure

- Order, when present: copyright information, file-level JSDoc (`@fileoverview` and other file-level tags), imports, then the implementation. Exactly one blank line between sections that are present.
- License or copyright text, if needed, goes in a JSDoc at the top.
- A file may have a top-level `@fileoverview` describing content, uses, or dependencies. Wrapped lines are not indented.

### Imports

- Four import forms and their uses: namespace `import * as foo from '...'` for TypeScript; named `import {SomeThing} from '...'` for TypeScript; default import only for external code that requires it; side-effect `import '...'` only to load a library for its side effects (such as custom elements).
- TypeScript must import other TypeScript by path. Paths may be relative (`.` or `..`) or rooted at the base directory. Code should use relative imports for files in the same logical project so the project can move. Limit long `../` chains. They make structure hard to follow.
- Both namespace and named imports may be used. Prefer named imports for symbols used often or whose names are already clear (the page cites Jasmine's `describe` and `it`). Alias with `as` when that makes the name clearer. Prefer a namespace import when taking many symbols from a large API. A namespace import is not a wildcard import. It names the module, and each export is a property. That helps when exported names are generic (`Model`, `Controller`).
- Special case, stated as a must: Apps JSPB protos use named imports even when the line is long, so the build can depend on individual messages.
- Fix collisions by a namespace import or by renaming the export. Renaming the import is allowed when needed: collisions, generated names, or unclear names (the page's RxJS example renames `from` to `observableFrom`).

### Exports

- Use named exports. Do not use default exports, so imports stay uniform. The page's reasons: a default has no canonical name; a named import errors when the symbol was not exported; a default import can silently bind the module object; default exports encourage a redundant container. Prefer the file as the namespace.
- Export only symbols used outside the module. Minimize the exported surface. TypeScript does not support visibility limits on exports.
- `export let` is not allowed. Mutable exports, especially re-exported across modules, are hard to debug. Expose an explicit getter if a binding must change. For a conditional choice of two values, decide first, then export. Exports are final after the module body runs.
- Do not create a class of static methods or properties only to namespace them. Export the constants and functions.

### Import and export type

- `import type` may be used when the symbol is used only as a type. Values use a normal import. The page's why: fast transpile-without-full-types builds sometimes need `import type`, and production checking then checks that it was used correctly. The compiler does not emit a runtime load for a type-only reference. A side-effect load is a bare `import '...'`.
- Use `export type` when re-exporting a type, including for file-by-file transpilation (`isolatedModules`). `export type` does not guarantee that no value import exists along another path. To separate type and value, split the symbols (the page's example names are `UserService` and `AjaxUserService`).
- Do not write `import()` inside a type annotation. Use `import type` when the import must be elided from the emit.
- Namespaces are disallowed. Cross-file references must use ES module import and export. `namespace` is allowed only to interface with external third-party code. Do not use `import x = require(...)`. Do not use the old internal-module form `module Foo { ... }`.

### Local variables, arrays, objects

- Declare locals with `const` by default and `let` when the binding must be reassigned. Never use `var`. Do not use a variable before its declaration. Each declaration declares one variable.
- Do not use the `Array` constructor, with or without `new`. Its one-argument and multi-argument forms do different things. Use bracket notation. The page says to use `from` when an array of a certain size is needed. The non-normative example shows both assigning `length` on an empty literal and calling `Array.from`. Do not treat either sketch as the only allowed size pattern.
- Do not put non-numeric properties on an array, other than `length`. Use a `Map` or an object.
- Array destructuring on the left of an assignment is allowed, including a final rest element with no space between `...` and the name. Omit unused elements. For an optional destructured array parameter, default the parameter to `[]` and put element defaults on the left. Prefer object destructuring over array destructuring when packing several values into a parameter or return, so each element has a name and its own type.
- Do not use the `Object` constructor. Use an object literal.
- Do not use an unfiltered `for-in`. It sees enumerable prototype properties. Filter with `hasOwnProperty`, or use `Object.keys` / `Object.values` / `Object.entries`.
- Object spread is a shallow copy. Later keys replace earlier keys. Avoid spreading objects whose prototype is not `Object.prototype` (class definitions, instances, functions). Only enumerable own properties are copied, which is surprising.
- Computed property names are allowed. They count as dict-style quoted keys and must not be mixed with non-quoted keys, unless the computed name is a `symbol`.
- Object destructuring is allowed. As a parameter it should stay one level of unquoted shorthand. Nested patterns and computed properties may not appear in parameter destructuring. Defaults go on the left-hand side. If the destructured object is optional, it must default to `{}`.

### Classes

- A class declaration is not terminated with a semicolon. A statement that contains a class expression is. Blank lines between the braces and the body are neither required nor forbidden.
- A member used only in the constructor should be a constructor-local variable. The same for state that exists only to support methods called only from the constructor.
- Method declarations are not separated by semicolons. Separate a method from surrounding code by one blank line. `toString` may be overridden and must always succeed with no visible side effects. Do not call other methods from `toString` in a way that can loop.
- Prefer a module-local function over a private static method when readability allows. Do not rely on dynamic dispatch of static methods. Call a static method on the class that defines it. Do not call it on a value that might be a subclass constructor unless it is defined with `@nocollapse`, and do not call it on a subclass that does not define it. Must not use `this` in a static context. Static fields are inherited and reachable through `this`, which surprises readers and encourages static state that is hard to test.
- Constructor calls must use parentheses even with no arguments. Do not write an empty constructor or one that only calls `super`. Keep a constructor that has parameter properties, visibility modifiers, or parameter decorators even if the body is empty. Separate the constructor from surrounding code with a blank line above and below.
- Do not use `#private` fields. Use TypeScript visibility. The page's why: downlevel emit size and performance, and no support before ES2015, while the type checker already enforces visibility.
- Mark properties that are never reassigned outside the constructor with `readonly`. They need not be deeply immutable.
- Use a parameter property instead of assigning an obvious constructor argument by hand. Document it with `@param`.
- Initialize a field at the declaration when the initializer does not need a constructor parameter. Do not read a parameter property from a field initializer. That pattern matches today's downlevel emit and is expected to become a compiler error as emit matches JavaScript semantics.
- Do not add or remove properties after the constructor. Optional fields that are filled in later should be initialized to `undefined` so the instance shape stays stable.
- A property used outside the class's lexical scope must not be `private`. Exception: an Angular component property used only from the template may be `private`. Otherwise use `protected` or `public`. Do not use `obj['foo']` to bypass visibility.
- Accessors may be used. A getter must be pure: same result, no observable state change. A hidden backing property may use a whole-word prefix or suffix such as `internal` or `wrapped`. Read it through the accessor when possible. Do not add a pass-through accessor only to hide a property. Make the property public, or `readonly` if there is no setter. Do not define accessors with `Object.defineProperty`.
- Computed class properties are allowed only for `symbol` keys. Quoted or computed non-symbol keys are not. A logically iterable class should define `[Symbol.iterator]`. Use other built-in symbols sparingly. They are not polyfilled and fail on older browsers.
- Limit visibility. Consider moving a private method to a non-exported function in the file, and private state to a non-exported class. Symbols are public by default. Do not write the `public` modifier except on a non-readonly public parameter property.
- Do not manipulate `prototype` in ordinary code. Mixins and modifying built-in prototypes are forbidden. Framework code (the page names Polymer and Angular) may use prototypes rather than a worse workaround.

### Functions

- Terminology matches MDN: function declaration, function expression, arrow function, block body, concise body. Methods and constructors are outside this section.
- Prefer a function declaration for a named function. An arrow function may be used when an explicit type annotation is required.
- Nested functions may be declarations or arrows. In a method, prefer an arrow so it sees the outer `this`.
- Do not use function expressions. Use arrows. Exception: dynamic rebinding of `this` (discouraged) or a generator, which has no arrow form.
- Use a concise body only when the return value is used. A block body makes the return type `void` and avoids using an unused result. The `void` operator can force an expression-body arrow to return `undefined` when the result is unused.
- Function expressions and declarations must not use `this` unless they exist to rebind it. Prefer arrows over `f.bind(this)`, `goog.bind(f, this)`, or `const self = this`.
- Do not pass a named function as a callback to a higher-order function unless both signatures are stable. Optional parameters that callers rarely pass are a known trap. Prefer an arrow that forwards the parameters you mean.
- A class should not usually store an arrow function in a property. Call sites then depend on non-local knowledge that `this` is already bound. Call instance methods from an arrow at the call site. Do not pass `this.listener` unbound. Exception for judgement: binding a function in a template, where an arrow property can be clearer. See event handlers.
- Event handlers may be arrows when they never need to be removed (for example the class emits the event). If the handler must be removed, an arrow property is appropriate because it captures `this` and is a stable reference. Do not call `bind` in the expression that installs the handler. The temporary cannot be uninstalled.
- Optional parameters may have default initializers. Initializers must not have observable side effects and should stay simple. Use defaults sparingly. If many optional parameters have no natural order, prefer a destructured object.
- Use a rest parameter instead of `arguments`. Never name a local or parameter `arguments`. Use spread instead of `Function.prototype.apply`.
- No blank line at the start or end of a function body. A single blank line inside the body may group statements, sparingly. Write generators as `function*` and `yield*`, not `function *` or `yield *`. Parentheses on a single-argument arrow are recommended, not required. No space after `...` in rest or spread.
- Write small, focused functions and methods. There is no hard length limit. If a function exceeds about 40 lines, consider splitting it without harming structure. Signs the page lists: several nesting levels, several blocks that each need a comment, different exception handling in different places, or not fitting on one screen. A private helper used once is allowed.

### `this`

- Use `this` only in constructors and methods, in functions with an explicit `this` type, or in arrows defined where `this` is already allowed.
- Never use `this` for the global object, the `eval` context, an event target, or a function that was `call`ed or `apply`ed without need.

### Primitive literals and coercion

- Ordinary string literals use single quotes. A string that contains a single quote may use double quotes to avoid an escape. Do not continue a line inside an ordinary or template literal with a trailing backslash.
- Prefer template literals over complex concatenation, including across lines. A multi-line template need not follow the enclosing indent if the extra whitespace does not matter.
- Numeric literals may be decimal, hex, octal, or binary. Prefixes are exactly `0x`, `0o`, and `0b` with lowercase letters. No leading zero unless the next character is `x`, `o`, or `b`.
- Coercion may use `String()` and `Boolean()` called as functions (not `new`), template literals, or `!!`.
- Enum values, including a union of an enum and another type, must not be converted to boolean with `Boolean()` or `!!`, and must not be implicitly coerced in a condition. Compare them with comparison operators. The page's why: the first enum member is `0` by default and is falsy, which surprises readers who think in names.
- String concatenation as a cast to string is discouraged because operands of `+` are checked for matching types.
- Numeric coercion must check the result and handle non-throwing failure, including `NaN`. Parsing at the wrong layer is called a code smell. Must not use unary plus or `parseFloat` to coerce a string. Prefer `Number`. Must not use `parseInt` unless a non-decimal radix is required. Then validate that every character is a legal digit, and still check for `NaN`.
- Do not write an explicit boolean coercion in the condition of `if`, `for`, or `while`, which already coerce. Other non-enum values may be coerced implicitly or compared explicitly.

### Control structures

- `if`, `else`, `for`, `do`, `while`, and similar statements always use a braced block, even for one statement. The first statement of a non-empty block starts on its own line. Exception: an `if` that fits on one line may omit the block.
- Avoid assignment inside a control condition. If you do it, wrap the assignment in extra parentheses.
- Prefer `for-of` to iterate arrays. `forEach` and an index `for` are allowed. `for-in` is only for dict-style objects, never for arrays (it yields index strings). In `for-in`, use `Object.prototype.hasOwnProperty` to skip prototype properties. Prefer `for-of` over `Object.keys`, `Object.values`, or `Object.entries` when possible.
- Omit optional parentheses only when author and reviewer agree they do not prevent a misread and would not make the code easier. Do not assume the reader has memorized precedence. Do not parenthesize the whole expression after `delete`, `typeof`, `void`, `return`, `throw`, `case`, `in`, `of`, or `yield`.
- Throw exceptions for exceptional cases. Define a custom exception when `Error` is not enough. Prefer throwing over an error-container parameter or a return value with an error property.
- Instantiate with `new Error()`, not a bare `Error()` call.
- Throw only `Error` or a subclass. Do not throw primitives or other objects. The same restriction applies to APIs that throw their argument, including `Promise.reject` and `AbortSignal` abort methods. `AbortController#abort` and `AbortSignal.abort` with no arguments are valid because the platform creates an `AbortError` `DOMException` as the reason.
- Catch handlers should assume the thrown value is an `Error`. They must not defensively handle non-`Error` throws unless the called API is known to throw them, and then a comment must say where those values come from. Empty `catch` blocks are rarely right. If one is right, a comment explains why. A test that expects a throw should use `assertThrows()` rather than a catch that also swallows the assertion failure.
- `Error` options' `cause` must be an `Error` subtype. If `cause` is the `catch` variable and that variable is `unknown`, a type check may be omitted because this codebase assumes only `Error` is thrown. `Error` is assignable to `ErrorOptions`, so passing the error object itself where the options object was required is a likely bug.
- Every `switch` must have a `default` group, last, even if it is empty. Every group ends with `break`, `return`, or a throw. Non-empty groups must not fall through. The page says the compiler enforces that. Empty groups may fall through.
- Always use `===` and `!==`. Exception: comparison to the literal `null` may use `==` or `!=` to cover both `null` and `undefined`.
- Type assertions (`x as SomeType`) and non-null assertions (`y!`) only silence the compiler. They should not be used without an obvious or explicit reason. Prefer a runtime check. If the assertion is safe for a local reason, comment that reason unless it is already obvious (the page's example is generated proto fields that are typed nullable but known to be present). Assertions must use `as`, not angle brackets. A double assertion, when the types do not overlap, goes through `unknown`, not `any` or `{}`. Specify an object literal's type with an annotation (`: Foo`), not `as Foo`, so field renames are caught.
- Keep `try` blocks small when that does not hurt readability, so the throwing call is obvious. Widening a `try` to a whole loop is allowed when a `try` inside the loop is a performance problem.

### Decorators

- Do not define new decorators. Only use framework decorators. The page names Angular (`@Component`, `@NgModule`, and similar) and Polymer (`@property`). The page's why: the experimental decorator implementation diverged from the later TC39 proposal and has bugs that will not be fixed. A decorator must immediately precede the decorated symbol, with no blank line between.

### Disallowed features

- Must not instantiate the wrapper classes `String`, `Boolean`, or `Number`. `new Boolean(false)` is an object and is truthy. Calling the wrappers as functions for coercion, or to create symbols, is allowed.
- Do not rely on automatic semicolon insertion. End statements with semicolons.
- Must not use `const enum`. Use a normal `enum`. `const enum` is an optimization that hides the enum from JavaScript callers. TypeScript enums are already not mutable.
- Debugger statements must not appear in production code.
- Do not use `with`. It has been banned in strict mode since ES5 and makes code harder to understand.
- Do not use `eval` or the `Function` constructor, except in code loaders. They are dangerous and fail under a strict Content Security Policy.
- Do not use non-standard ECMAScript or Web Platform features: removed or deprecated features, ECMAScript that is not yet in the current ECMA-262 specification, in-progress TC39 proposals, unfinished WHATWG proposals, or transpiler extensions. A project aimed at a specific runtime (the page names latest-Chrome-only, Chrome extensions, Node.js, Electron) may use that runtime's APIs. Be cautious with a proprietary API implemented in only some browsers. Consider a library that abstracts it.
- Never modify built-in constructors or prototypes, and avoid libraries that do. Do not add globals unless a third-party API requires it.

### Naming

- Identifiers use only ASCII letters, digits, underscores (constants and structured test names), and rarely `$`.
- Do not decorate a name with facts the type already carries. Do not use leading or trailing underscores for private members. Do not prefix optional parameters with `opt_`. Do not mark interfaces with `I` or a `Interface` suffix (`IMyInterface`, `MyFooInterface`) unless that is idiomatic in the environment. Name an interface for why it exists (`TodoItem` and `TodoItemStorage` when the interface is the stored form). A `$` suffix on `Observable`s is a common external convention. Teams may adopt it and must apply it consistently inside a project.
- Names must be descriptive. Do not use ambiguous abbreviations or delete letters inside a word. Exception: a name in scope for 10 lines or fewer, including a non-exported parameter, may be short, including a single letter. That 10-line bound is this guide's exception, not a column limit.
- Acronyms are words: `loadHttpUrl`, not `loadHTTPURL`, unless a platform name requires the caps (`XMLHttpRequest`).
- `$` is generally not used except where a third-party framework requires it, or the Observable convention above.
- Casing: `UpperCamelCase` for class, interface, type, enum, decorator, type parameters, component functions in TSX, and a JSX element type parameter. `lowerCamelCase` for variable, parameter, function, method, property, and module alias. `CONSTANT_CASE` for global constant values, including enum values. `#ident` private identifiers are never used.
- A type parameter may be a single uppercase letter (`T`) or `UpperCamelCase`.
- xUnit-style test names may use `_`, for example `testX_whenY_doesZ()`.
- A leading `_` means a required binding is unused. A meaningful name after the underscore is encouraged. A bare `_` is allowed. Do not mark a trailing unused parameter this way. Omit it. Trailing unused parameters are allowed on methods that exist to be overridden. Do not use `_` as a suffix. Extra commas in a destructuring pattern can skip tuple or array elements.
- Namespace imports are `lowerCamelCase`. File names are `snake_case`, so the import name will not match the file name's case. Two libraries are named exceptions: jQuery may use a `$` prefix, and three.js may use a `THREE` prefix.
- `CONSTANT_CASE` means callers must not modify the value. It may be used for a value that is not deeply frozen, including a `static readonly` field. The prose also writes `CONST_CASE` for the same idea. Only module-level symbols, static fields of module-level classes, and module-level enum values may use it. A value that can be created more than once (a function local, or a static field on a class nested in a function) must use `lowerCamelCase`. A local alias uses the source's form. An arrow function that implements an interface may be `lowerCamelCase`.
- A local alias uses `const`. A class-field alias uses `readonly`. The alias matches the source name's form. A template alias still needs the right access modifier.
- An override, an implementation, a narrowing member, or a contextually typed object literal must match the original name and casing. Casing rules apply at the original declaration unless an external contract forbids changing it. Fix the original name when you can.

### Type system

- Code may rely on inference for variables, fields, return types, and other type expressions. Omit an annotation when the type is trivial: an unexported variable or parameter initialized from a `string`, `number`, or `boolean` literal. An annotation is not trivial on an exported symbol where `isolatedDeclarations` requires it. Also omit a redundant explicit type argument. For more complex expressions an annotation may help. The reviewer decides whether it is required.
- Return-type annotations on functions and methods are the author's choice. A reviewer may ask for one when the inferred type is hard to read. A project may locally require them. That is not a general requirement of this guide. Benefits the page names: documentation, and seeing a changed return type sooner.
- Either `undefined` or `null` may mean absence. There is no general preference. Match the API (`Map.get` uses `undefined`; many DOM and Google APIs, such as `Element.getAttribute`, use `null`).
- A type alias must not include `|null` or `|undefined`. Add nullability only where the alias is used. Deal with null close to where it appears. The page's why: a nullable alias hides which layer introduced the null and which fields can be absent.
- The type system is structural. When a value is a structural implementation, write the type on the declaration so extra fields and mismatches are reported there rather than at a distant call.
- Define structural object types with interfaces, not classes.
- Type aliases may name primitives, unions, tuples, and other type expressions. For an object type, use an interface rather than a type alias of an object literal. The page quotes a preference for interfaces on display and performance grounds. That is this guide choosing one of two legal forms.
- Simple array element types (alphanumeric and dot) use `T[]` or `readonly T[]`, not `Array<T>` or `ReadonlyArray<T>`. Multi-dimensional non-readonly arrays of simple types use `T[][]` and so on. Anything more complex uses `Array<T>`. Apply that at each nesting level.
- An index signature types a dict-like object. Give the key a meaningful label. It is documentation only. Prefer `Map` and `Set`. They can use keys other than `string`, and objects have surprising behavior. `Record<Keys, ValueType>` is for a statically known set of keys, which is not the same as an associative array.
- Mapped and conditional types, and operators such as `Record`, `Partial`, `Readonly`, and `Pick`, may be used. The page's costs: the reader must evaluate the type, inference plus these operators is underspecified and changes between compiler versions, they are hardest to maintain when derived from complex inferred types, and IDE rename or find-references and Code Search do not see properties inside `Pick`. Prefer the simplest construct. A little duplication is often cheaper. Interface extension or a nested field is often clearer than `Pick`.
- `any` is both a supertype and a subtype of other types and allows any property read. It can hide serious errors. Consider not using it. Prefer a more specific type (interface, inline object type, or alias), or `unknown`. `unknown` does not allow arbitrary property access. Narrow it with a type guard before use. If `any` is legitimate, such as a test mock, suppress the lint warning with a comment that says why.
- Do not use `{}` for most Google-internal code. It accepts any non-nullish value. Prefer `unknown` for an opaque value (it also allows `null` and `undefined`), `Record<string, T>` for a dictionary, or `object` for a non-nullish non-primitive with no known properties.
- Prefer a tuple to a dedicated pair type, and often prefer a named object type or an inline object type when names matter.
- Do not use the wrapper types `String`, `Boolean`, `Number`, or `Object` as types. Use `string`, `boolean`, `number`. `Object` is looser than both `{}` and `object`. The page says use `{}` for "everything except `null` and `undefined`" and `object` to also exclude the other primitives (`symbol` and `bigint` as well as `string`, `boolean`, and `number`). That `{}` description is the wrapper-types section. The later `{}` section says Google3 code should still avoid `{}` for most uses. Never construct the wrapper types with `new`.
- Avoid APIs whose only generic is a return type. When calling an existing API of that shape, always pass the type argument explicitly.

### Toolchain

- All TypeScript files must typecheck with the standard toolchain.
- Do not use `@ts-ignore`, `@ts-expect-error`, or `@ts-nocheck`. They hide a local error that is often a larger type problem. You may use `@ts-expect-error` in unit tests, and you generally should not. It suppresses every error on the next line and can over-match. Prefer a cast to the expected type or to `any` with a comment, which limits the suppression to one expression, or suppress the lint warning and document why, as for `any`.
- Google TypeScript uses the conformance frameworks tsetse and tsec. They enforce restrictions such as defining globals, and security patterns such as `eval` or assigning to `innerHTML`, and also looser quality rules. Google-style TypeScript must follow applicable global or framework-local conformance rules.
- The page says Google uses software to autoformat code so whitespace rules are easy to meet, and that Google requires one set of compiler flags so libraries can assume those flags. It does not name the formatter or the flags on this page. The formatting anchors have no body.

### Comments and documentation

- `/** */` is for documentation a caller should read. `//` is for implementation comments. Do not use `/* */` block comments for multi-line implementation comments. Multi-line comments use several `//` lines, indented with the code. Do not draw comment boxes.
- JSDoc may be one line. If it overflows, `/**` and `*/` go on their own lines. JSDoc must be well-formed because tools read it.
- JSDoc is Markdown and may include HTML when necessary. Plain wrapped text is not a list. Use Markdown list syntax.
- A subset of JSDoc tags is allowed. The page does not enumerate that subset. Most tags occupy their own line and start the line. Do not combine two `@param` tags on one line.
- Wrapped block-tag text is indented four spaces. Lining the wrap up with the first line of the description is allowed and discouraged. Do not indent a wrapped `@desc` or `@fileoverview`.
- Document top-level exports. Do not merely repeat the name. Also document any property or method, exported or not, whose purpose is not obvious from the name, as the reviewer judges. Symbols exported only for tooling, such as `@NgModule` classes, do not require comments.
- A class comment should say how and when to use the class and any extra constraints. The constructor's textual description may be omitted.
- Method, parameter, and return text may be omitted when the name and signature already say it. A method description starts with a third-person verb phrase, as if "This method" preceded it, not an imperative.
- Document a parameter property (`private`, `protected`, `public`, or `readonly` on a constructor parameter) with `@param`. That one parameter declares the parameter, the property, and the assignment.
- Do not repeat types in `@param` or `@return`. Do not write `@implements`, `@enum`, `@private`, `@override`, and similar when the code already uses the keyword.
- `@param` and `@return` are required only when they add information.
- At a call, a parameter-name comment is used when the method name and the argument do not show the meaning. Prefer changing the function to take an interface and destructure it. The comment goes before the argument and includes the name and `=`. Legacy comments after the argument, without `=`, may continue in a file that already uses them.
- When a decorator and JSDoc both apply, the JSDoc comes first. Do not put JSDoc between the decorator and the declaration.
- Mark deprecated methods, classes, or interfaces with `@deprecated`. The comment must give simple directions for fixing call sites.

### Policies

- If the guide does not settle a question, match the file, then the directory. A brand-new file must use Google style even if neighbors do not. When adding to a non-conforming file, reformatting first is recommended. If you do not reformat, new code should match the file and must not violate the guide.
- Reformatting all old code is not required. If a file is changing substantially, it is expected to end up in Google style. Do not bury a behavior change in opportunistic style edits. Put large style-only edits in a separate change.
- Generated code need not follow the guide, except generated names that hand-written code references. Those follow the naming rules and, as an exception, may contain underscores to avoid collisions.
- Goals, which the page uses to judge new rules: avoid patterns that hurt people new to the language; pick one of two equivalent forms so reviews do not debate them (the page cites name capitalization, `Array` syntax versus a disallowed equivalent, and `==` versus `===`); keep code maintainable after the author leaves, including autoformat, one compiler-flag set, importing the libraries you use ("strict deps"), and tests so language changes can be checked; reviewers should spend time on quality, not on rules that could have been automated. If a case is obscure or the bug is unlikely, the page says leave the rule out. The default when a choice is local is to leave the global rule out.

## Names the page actually uses

RFC 2119 terms, `@fileoverview`, `import type`, `export type`, `isolatedModules`, `namespace`, `export let`, `const`, `let`, `var`, `Array.from`, `Map`, `Set`, `readonly`, parameter property, `#private` (banned), `@nocollapse`, `Symbol.iterator`, `arguments`, `const enum`, `with`, `eval`, `Function` constructor, `UpperCamelCase`, `lowerCamelCase`, `CONSTANT_CASE`, `CONST_CASE`, `snake_case`, `opt_`, `unknown`, `any`, `{}`, `object`, `Record`, `Partial`, `Readonly`, `Pick`, `isolatedDeclarations`, `@ts-ignore`, `@ts-expect-error`, `@ts-nocheck`, tsetse, tsec, `innerHTML`, `@param`, `@return`, `@deprecated`, `@desc`, `assertThrows`.

## What this source does not say

- It does not define the TypeScript `strict` flag or list compiler options. "A single set of compiler flags" is a goal, not a flag list.
- It does not state a column limit. The column-limit anchor is empty. Do not invent one.
- It does not name clang-format, Prettier, gts, or ESLint as the required tool. Autoformat is mentioned without a program name.
- It does not ban an explicit `any` as a compiler error. It says consider not using `any`, prefer `unknown` or a specific type, and document a lint suppression when `any` is legitimate.
- It does not say the about-40-line note or the 10-line short-name exception is a hard reject threshold. The length note says there is no hard limit.
- The allowed JSDoc tag subset is not listed.
- tsetse and tsec rule catalogs were not ingested. The page names `eval` and assignment to `innerHTML` as examples of security patterns those frameworks cover. It does not give a bypass procedure.
- Apps JSPB, `@nocollapse`, and `goog.bind` are Google-environment names. The page does not define them for external projects.
- Examples are not the only legal shape. Do not copy them as required patterns.

## Conflicts

- This guide does not override the TypeScript language or the TSConfig `strict` page. Type-system facts follow the handbook pages in this ingest. Naming, layout, quotes, semicolons, and the other style-only rules stay this guide's rules when the code is under Google style.
- `noImplicitAny` errors on an implied `any`. This guide's "consider not using `any`" is stronger and is style. An explicit `any` remains legal TypeScript. The declaration-files page's don't-use-`any` rule is about `.d.ts` authoring and a migration exception, not this guide and not the compiler flag.
- This guide forbids `|null` and `|undefined` on a type alias. The language allows those unions, and `strictNullChecks` is how null and undefined become real types. Handle that as a Google placement rule, not as a TypeScript ban.
- This guide prefers interfaces over type aliases for object types, and chooses `===` with an `== null` exception. The narrowing handbook describes both `===` and `== null` as narrowing mechanisms. The `== null` exception agrees with the handbook. The interface preference does not make type aliases illegal. Unions and tuples may still be aliases under this guide.
- This guide discourages `as` and `!` without a reason. The narrowing chapter shows `!` as an error-prone workaround for a badly encoded variant, not as a required pattern.
- Namespaces, `const enum`, default exports, `#private` fields, and `require` imports are legal TypeScript and disallowed here.
- The declaration-files page also rejects boxed `Number`, `String`, `Boolean`, `Symbol`, and `Object` in `.d.ts` types. This guide rejects constructing `String`, `Boolean`, and `Number`, and rejects those names plus `Object` as types. `Symbol` as a boxed type is named on the declaration page, not in this guide's wrapper-instantiation ban. Do not merge the two into one rule for every application function.
- This guide says catch handlers should assume `Error` and must not defensively handle other throws. `useUnknownInCatchVariables` (part of compiler `strict`) types the catch variable as `unknown`, so a use still has to narrow before reading `Error` properties. The guide itself allows skipping a check only for the `cause` initializer. Do not read the guide as permission to ignore `unknown` in every catch.
- typescript-eslint's shared configs recommend Prettier or an equivalent and do not enable formatting rules. This page does not name Prettier. Do not import that recommendation onto Google style.
- ESLint configs named `strict` are not the compiler flag and are not defined here.
- Conformance mentions of `eval` and `innerHTML` are restrictions. They are not permission to assign untrusted HTML. XSS and untrusted HTML follow the higher-tier injection guidance, not a sample from this guide.

## Source

Google, "Google TypeScript Style Guide," https://google.github.io/styleguide/tsguide.html, captured 2026-12-03. Document license stated by the repository README: CC BY 3.0, https://creativecommons.org/licenses/by/3.0/. Code samples, which this summary does not reproduce, are Apache 2.0, https://www.apache.org/licenses/LICENSE-2.0. Repository note: https://github.com/google/styleguide/blob/gh-pages/README.md.
