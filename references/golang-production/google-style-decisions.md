# Google Go Style Decisions

> Captured: 2026-12-03 from https://google.github.io/styleguide/go/decisions
> © Google. CC BY 3.0 Unported. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/google-style-decisions.md` from this summary.

This document is **normative and not canonical**. It is subordinate to the core style guide at https://google.github.io/styleguide/go/guide. Where the guide and this page disagree, the guide wins and this page should be updated. It is not exhaustive. Authors are not expected to memorize it. Reviewers use it.

MixedCaps, Formatting, and Line Length have moved to the core guide (`guide#mixed-caps`, `guide#formatting`, `guide#line-length`). This page does not restate them and does not set a column limit for code. Comment wrapping, below, is a separate note and is not a code-width gate.

Several naming rules exempt generated Protocol Buffer APIs and the standard library’s operating-system interface (syscall constants). Human-written code is held to a higher standard than those exemptions.

## About

Style decisions from Google’s Go readability mentors: explanations and examples for the core guide. Not a second canon.

## Naming

The core guide’s naming section is the overarching rule. The subsections below only clarify.

### Underscores

Names generally contain no underscores. Exceptions:

- Package names that are only imported by generated code may contain underscores. See Package names for how this page applies that to `_test` packages.
- `Test`, `Benchmark`, and `Example` function names in `*_test.go` files may include underscores.
- Low-level libraries that interoperate with the operating system or cgo may reuse identifiers, as `syscall` does. The page expects this to be very rare.

Filenames are not Go identifiers and may contain underscores. Do not prefix an unexported Go name with `_`. An unused receiver is omitted, not named `_`.

### Package names

Package names are concise and use only lowercase letters and numbers (`k8s`, `oauth2`). Multi-word names stay one unbroken lowercase word (`tabwriter`, not `tabWriter`, `TabWriter`, or `tab_writer`).

Avoid a name that common local variables will shadow. `usercount` is a better package name than `count`.

Go package names should not have underscores. Importing a package whose name has one (usually generated or third-party code) requires a rename to a name that is legal under these rules. The exception is a package name only imported by generated code. The page’s specific examples of names that may contain underscores are:

- Black-box tests that only exercise the exported API use a `_test` suffix on the real package name. Package `linkedlist` uses `linkedlist_test`, not `linked_list_test`. The `testing` package calls these black box tests.
- Functional or integration tests may use underscores and a `_test` suffix, for example `linked_list_service_test`.
- Package-level documentation examples use a `_test` suffix.

Avoid uninformative names that invite a rename at the import: `util`, `utility`, `common`, `helper`, `model`, `testhelper`, and similar.

A renamed import’s local name must itself follow these rules, because that local name is how the file refers to the package. The page’s example is `import foopb "path/to/foo_go_proto"`. When the same import is renamed in more than one file, especially in the same or nearby packages, use the same local name.

The generated-protobuf and syscall exemption above applies. See also the Go blog post on package names.

### Receiver names

A receiver name is short (usually one or two letters), an abbreviation of the type, and the same on every method of that type. It is not `_`; if the receiver is unused, omit the name. `this` and `self` are worse than a type abbreviation (`t` for `Tray`, `ri` for `*ResearchInfo`, `w` for `*ReportWriter`, `s` for `*Scanner`).

### Constant names

Constants use MixedCaps, like every other Go name. Exported constants start with an uppercase letter; unexported constants start with a lowercase letter. This stands even when it breaks another language’s constant convention.

Do not use `MAX_PACKET_SIZE`, a `k` prefix (`kMaxBufferSize`), or a `K` prefix (`KMaxUsersPergroup`).

Name the role, not a restatement of the value. `MaxPacketSize` denotes a limit; `ExecuteBit`, `WriteBit`, and `ReadBit` denote roles in an iota group. A constant with no role beyond its value should not exist (`Twelve = 12`). `UserNameColumn = "username"` is a role.

The generated-protobuf and syscall exemption applies.

### Initialisms

An initialism or acronym keeps one case: `URL` or `url` (as in `urlPony` or `URLPony`), never `Url`. Identifiers such as `ID` and `DB` follow the same idea: capitalize them as English prose would.

In a name with more than one initialism (`XML` and `API` inside `XMLAPI`), every letter of a given initialism shares a case, but the two initialisms need not share a case with each other.

An initialism that already contains a lowercase letter (`DDoS`, `iOS`, `gRPC`) stays as in prose, unless the first letter must change for export. Then the whole initialism becomes one case (`ddos`, `IOS`, `GRPC`).

| English | Scope | Correct | Incorrect |
| --- | --- | --- | --- |
| XML API | Exported | `XMLAPI` | `XmlApi`, `XMLApi`, `XmlAPI`, `XMLapi` |
| XML API | Unexported | `xmlAPI` | `xmlapi`, `xmlApi` |
| iOS | Exported | `IOS` | `Ios`, `IoS` |
| iOS | Unexported | `iOS` | `ios` |
| gRPC | Exported | `GRPC` | `Grpc` |
| gRPC | Unexported | `gRPC` | `grpc` |
| DDoS | Exported | `DDoS` | `DDOS`, `Ddos` |
| DDoS | Unexported | `ddos` | `dDoS`, `dDOS` |
| ID | Exported | `ID` | `Id` |
| ID | Unexported | `id` | `iD` |
| DB | Exported | `DB` | `Db` |
| DB | Unexported | `db` | `dB` |
| Txn | Exported | `Txn` | `TXN` |

The page does not give an unexported form for `Txn`. Do not invent one.

The generated-protobuf and syscall exemption applies.

### Getters

Do not prefix a function or method with `Get` or `get` unless the concept itself uses “get” (an HTTP GET). Start with the noun: `Counts`, not `GetCounts`.

If the function does heavy computation or a remote call, a word such as `Compute` or `Fetch` tells the reader the call may take time and may block or fail.

The generated-protobuf and syscall exemption applies. That is why generated protobuf accessors are not a pattern to copy into human-written code.

### Variable names

Length is proportional to the size of the scope and inversely proportional to how often the name is used there. A file-scope variable may need several words. A variable used in one inner block may be one word or one or two characters.

The numeric scale is a rough baseline, not a strict rule. Apply judgement from context, clarity, and concision:

- Small: one or two small operations, say 1–7 lines.
- Medium: a few small operations or one large one, say 8–15 lines.
- Large: one or a few large operations, say 15–25 lines.
- Very large: more than a page, say more than 25 lines.

A name that is clear in a small scope (`c` for a counter) can be too thin in a larger one. Many variables, or variables for similar things, can need longer names than the scope size alone suggests. A very specific concept can stay short: if there is only one database, `db` can remain clear in a very large scope. `database` is acceptable and not required; `db` is a common shortening with few other readings.

Name a local for what it holds and how this scope uses it, not for the field or protobuf it came from. The best local name is often not the field name.

- Start from one word: `count`, `options`.
- Add words only to separate similar names: `userCount`, `projectCount`.
- Do not drop letters to save typing. `Sandbox` over `Sbx`, especially when exported.
- Omit types and type-like words. A count is `userCount`, not `numUsers` or `usersInt`. A slice is `users`, not `userSlice`. A type-like word is acceptable when two forms are in scope, such as `ageString` for the input and `age` for the parsed value.
- Omit words the surrounding context already supplies. Inside `UserCount`, `userCount` is probably noise; `count`, `users`, or even `c` can be as readable.

#### Single-letter variable names

A single letter can cut repetition and can also hide meaning. Use one only when the full word is obvious and repeating that word would be noisy.

- Receivers: one or two letters (see Receiver names).
- Familiar names: `r` for an `io.Reader` or `*http.Request`; `w` for an `io.Writer` or `http.ResponseWriter`.
- Integer loops: `i` for an index, `x` and `y` for coordinates.
- A short abbreviation is acceptable in a short loop, as in `for _, n := range nodes`.

### Repetition

The captured source tells future editors not to call repetitive names “stutter.”

Avoid unnecessary repetition. Names repeat a word, a context, or a type that the reader already has. Code is repetitive when the same or a similar segment sits more than once nearby.

#### Package vs. exported symbol name

Outside the package, the package name is always visible, so the exported identifier should not repeat it. If the package exports a single type named after the package, the constructor is `New` when a constructor is required.

Repetitive forms and the page’s replacements: `widget.NewWidget` to `widget.New`; `widget.NewWidgetWithName` to `widget.NewWithName`; `db.LoadFromDatabase` to `db.Load`; `goatteleportutil.CountGoatsTeleported` to `gtutil.CountGoatsTeleported` or `goatteleport.Count`.

#### Variable name vs. type

The compiler knows the type, and use usually tells the reader. Repeat the type in the name only when the value appears twice in the scope. The page’s pairs: `numUsers` to `users`, `nameString` to `name`, `primaryProject` to `primary`.

When two forms are in scope, distinguish them with a word such as `raw` and `parsed`, or with the representation: `limitRaw` and `limit`, or `limitStr` and `limit`.

#### External context vs. local names

Package, method, type, function, import path, and filename already qualify the names inside them. Do not copy that context into the identifier. In package `ads/targeting/revenue/reporting`, `AdsTargetingRevenueReport` becomes `Report`, and `ProjectName` on `Project` becomes `Name`. In package `sqldb`, `DBConnection` becomes `Connection`. In package `ads/targeting`, a local taken from `GetAdsTargetingID` can be `id` rather than `adsTargetingID`.

Judge repetition from the caller’s point of view, not from the name in isolation. The page’s `UserCount` example is the shape of that cut: the method does not name its results `userCount` and `err` when the signature already says what they are; the local is `count`, not `userCountInt64`; the error is `err`, not `dbLoadError`; the loader is `Load`, not `LoadFromDatabase`.

## Commentary

Comment conventions exist so a reader of a public API’s documentation can use the package. Effective Go’s commentary section and the best-practices documentation conventions are the further reading. During development and review, use doc preview and check that the docs and runnable examples look the way you expect.

Godoc has almost no special formatting. Indent lists and code snippets so they do not get line-wrapped. Besides indentation, skip decoration.

### Comment line length

There is no fixed line length for comments. The core guide’s line-length section is what this sentence points at, and that guide does not impose a fixed code width either. Do not turn the numbers below into a column limit for code, and do not invent a 99-column gate.

Wrap long comment lines so tools that do not wrap comments stay readable. If you are unsure where to wrap, 80 or 100 columns are common choices. That is not a hard cut-off. Breaking a long literal, especially a URL, can be worse than the long line. Nothing requires a particular column. Be consistent within a file. Do not put a large paragraph on one comment line; that is a poor reading experience even when an editor wraps it. A long URL or other awkward literal may stay on one line when a break would hurt.

### Doc comments

Every top-level exported name has a doc comment. So should an unexported type or function whose behavior or meaning is not obvious. Doc comments are full sentences and begin with the name being described. An article (“a”, “an”, “the”) may come before the name so the sentence reads naturally.

They are written for anyone using the package, because Godoc and IDEs show them. A doc comment attaches to the next symbol, or to the following group of fields when it labels a group inside a struct (the page’s example groups “General setup”, “Dependencies”, and “Customization”, with short end-of-line notes such as an optional default).

If an unexported declaration is documented, start the comment with the unexported name, the same way an exported comment starts with the exported name. Exporting later is then a rename of both the code and the comment.

### Comment sentences

A comment that is a complete sentence is capitalized and punctuated as standard English. It is acceptable to begin a sentence with an uncapitalized identifier when the sentence is still clear; the page says that is probably best only at the start of a paragraph. A sentence fragment has no capitalization or punctuation requirement.

A documentation comment is always a complete sentence, so it is always capitalized and punctuated. A simple end-of-line comment, especially on a struct field, may be a phrase that takes the field name as its subject.

### Examples

Document intended use. Prefer a runnable example; Godoc shows it. Runnable examples live in the test file, not in production source. If a runnable example is not feasible, example code may sit in a comment, and code or command snippets in comments follow ordinary formatting.

### Named result parameters

Name results for how the signature reads in Godoc. The function name plus the result types are often enough, so `Parent() *Node` and `Parent() (*Node, error)` need no result names.

Names help when two or more results have the same type (`left, right *Node`). Names help when the caller must do something with a particular result: in the page’s `WithTimeout`, `cancel` tells the caller to call the function, which `(Context, func())` alone does not. A named type such as `CancelFunc` can make the signature clearer than a raw `func()` and then needs little extra documentation.

Do not name results when the names only repeat the type (`node *Node`). Do not name them merely to avoid declaring a variable in the body; that makes the API verbose for a small saving in the implementation. A naked return is acceptable only in a small function. Once the function is medium-sized, write the returned values. Do not name results just so a naked return is possible. Clarity beats saving a few lines. The 1–7 and 8–15 line figures in Variable names are a baseline for name length; this section does not attach those counts to “small” and “medium-sized.”

It is always acceptable to name a result when a deferred closure must assign it.

### Package comments

The package comment sits immediately above the `package` clause, with no blank line between them. There is exactly one package comment per package. In a multi-file package, exactly one file carries it.

A normal package comment starts “Package math provides …”. A `main` package is different: the `go_binary` name in the BUILD file takes the place of the package name, and that name is spelled exactly as in the BUILD file. When that binary name is the first word, capitalize it even though the command-line spelling is not capitalized. Forms the page accepts include “Binary seed_generator …”, “Command seed_generator …”, “Program seed_generator …”, “The seed_generator command …”, “The seed_generator program …”, and “Seed_generator …”.

Command-line examples and API usage are useful; indent the comment lines that contain code so Godoc keeps them. If there is no obvious primary file, or the comment is extraordinarily long, `doc.go` may hold only the comment and the package clause. A block comment (`/* */`) may replace a run of line comments when a section is meant to be copied, such as a sample command or a template.

Comments for maintainers that apply to the whole file usually go after the imports. Godoc does not show them, and the package-comment rules do not apply.

## Imports

### Import renaming

Do not rename an import in the ordinary case. Rename when you must, or when a rename actually helps the reader.

The local name follows Package names: no underscores, no capitals. Use the same local name for the same package wherever it is renamed.

A name collision with another import must be renamed. Prefer to rename the most local or project-specific import. A good package name should not need a rename.

A generated protocol-buffer package must be renamed to remove underscores, and the local name must end in `pb`. The page’s example is `foosvcpb "path/to/package/foo_service_go_proto"`.

A non-generated package may be renamed when its name is uninformative (`util`, `v1`). Do this rarely. Do not rename when the surrounding code already supplies the context. Prefer fixing the package name itself. The page’s example renames Kubernetes `core/v1` to `core` and `meta/v1beta1` to `meta`.

If the package name collides with a common local you want to use (`url`, `ssh`) and you still need the package while that local is in scope, the preferred rename adds a `pkg` suffix (`urlpkg`). A local may shadow a package; the rename is only for the region where both must be visible.

### Import grouping

Four groups, in this order:

1. Standard library.
2. Other packages (project and vendored).
3. Protocol buffer imports, such as `foopb "path/to/foo_go_proto"`.
4. Side-effect imports, such as `_ "path/to/package"`.

The page’s `package main` example places a blank line between those groups. Within the second group it shows a third-party compress package, `golang.org/x/text`, and `google.golang.org/protobuf` before the proto and blank groups.

### Import “blank” (`import _`)

A package imported only for side effects (`import _ "package"`) may be imported in a `main` package, or in tests that require it. Examples the page names: `time/tzdata`, and `image/jpeg` in image-processing code.

Do not blank-import in a library, even when the library indirectly depends on that side effect. Keeping the side-effect import in `main` controls dependencies and lets tests import something else without a clash or a wasted build.

The only exceptions the page allows:

- A blank import that bypasses a disallowed-import check in the nogo static checker (rules_go).
- A blank import of `embed` in a file that uses `//go:embed`.

If a library indirectly depends on a side-effect import in production, document the intended use. Do not add a blank import in external library code merely to imitate the nogo exception.

### Import “dot” (`import .`)

`import .` pulls another package’s exported names into the current package with no qualifier. Do not use it in the Google codebase: the reader cannot see where the name comes from. This wiki applies that prohibition. Write `foo.Bar()`, not an unqualified `Bar` introduced by `. "foo"`.

## Errors

### Returning errors

Use an `error` result to say a function can fail. By convention it is the last result.

A nil error means the operation succeeded. If the function returned a non-nil error, the caller treats every other result as unspecified unless the docs say otherwise. Those other results are often zero values. That cannot be assumed.

An exported function that reports failure returns an `error`, not a concrete error type. A concrete nil pointer stored in an interface becomes a non-nil interface (the Go FAQ). `func Bad() *os.PathError` is the page’s counterexample.

A function that takes a `context.Context` should usually return an `error`, so the caller can tell whether the context was cancelled while it ran.

### Error strings

An error string is not capitalized, unless it begins with an exported name, a proper noun, or an acronym, and it does not end with punctuation. Error strings are usually wrapped in other context before a person sees them. `fmt.Errorf("something bad happened")` is the page’s good form; `"Something bad happened."` is not.

A full message that is shown as a log line, a test failure, an API response, or other UI is a different case. It is typically capitalized, unless it directly names an unexported identifier (as a test failure may). The page’s log examples start with “Operation aborted”. Test-message shape is not restated here; it is already ingested under Useful test failures.

### Handle errors

An error is a decision, not something to drop into `_`. When a function returns an error, do one of these:

- Handle it immediately.
- Return it to the caller.
- In an exceptional case, call `log.Fatal`, or `panic` if that is absolutely necessary.

`log.Fatalf` in this document is not the standard library’s `log`. See Logging. Those names refer to Google’s log variant (open-source form `glog`).

The rare ignore is a call documented never to fail, such as `(*bytes.Buffer).Write`. A comment must say why the discard is safe. The page’s shape is `n, _ := b.Write(p)` with that comment.

Further discussion is Effective Go and the best-practices error-handling section.

### In-band errors

Do not signal failure or absence with an in-band value such as `-1`, a null, or an empty string. A caller that forgets the check blames the wrong function: `Parse(Lookup(missingKey))` reports a parse failure when the real problem is a missing key.

Return an extra result, last, that says whether the other results are valid. That result is an `error`, or a boolean when no explanation is needed. `Lookup(key) (value string, ok bool)` makes `Parse(Lookup(key))` a compile error.

Some standard-library functions, including package `strings`, still use in-band values. That simplifies string code and demands more care. The page’s general rule for Go in the Google codebase is to return the extra value. New APIs in this wiki follow that rule rather than copying the `strings` exception.

### Indent error flow

Handle the error before the rest of the function so the reader sees the normal path. The same shape applies to any check that ends in a terminal statement (`return`, `panic`, `log.Fatal`): the continuing code comes after the `if`, not inside an `else`.

```go
if err != nil {
    return err // or continue, etc.
}
// normal code
```

If the value is used for more than a few lines, an `if` with an initializer is usually not worth it. Declare the value, then use a plain `if`. Do not put a long body in the `else` of `if x, err := f(); err != nil`.

See Go Tip #1 (line of sight) and the Testing on the Toilet note on reducing nesting.

## Language

### Literal formatting

Prefer a composite literal to building a value field by field. `gofmt` is usually enough; the following rules are the extra constraints.

#### Field names

A struct literal for a type defined in another package must name its fields. Field order and the full field set are not usually part of the public API; positional literals couple the caller to both. The page’s example is `csv.Reader` with `Comma`, `Comment`, and `FieldsPerRecord` named, not a positional list of runes and bools.

Inside the current package, field names are optional. Use them when they make the value clearer. A struct with many fields is almost always written with names.

#### Matching braces

The closing brace of a pair is on a line indented the same as the opening brace. A one-line literal already satisfies that. On a multi-line literal, do not put the closing brace on the same line as a value. End the value line with a comma and put the brace on the next line.

The page’s good one-liner is `[]*Type{{Key: "value"}}`. The good multi-line form ends each inner literal with `},` and closes the outer slice on its own line. The bad forms close the outer slice on the last element’s line (`{Key: "line"}}`) or close an inner struct on the value’s line (`Key: "value"},`).

#### Cuddled braces

Dropping the space between braces (“cuddling”) on a slice or array literal is allowed only when both are true: indentation still matches, and every inner value is itself a literal or a proto builder (not a variable or other expression).

A variable next to a struct literal is not cuddled. Proto builders may be cuddled to save vertical space; the page’s okay example cuddles `pb.Type_builder{...}.Build()` calls. Cuddling a mix of a variable and a multi-line literal is the bad case.

#### Repeated type names

Repeated type names may be omitted inside slice and map literals. Repeating them is reasonable when the type is complex and uncommon in the project, and the names sit far enough apart to remind the reader what they are. `gofmt -s` can strip repetitive type names from struct literals.

#### Zero-value fields

Omit a zero-value field when the literal stays clear. A well-designed API uses the zero value so the caller can show only the option being set. The page’s leveldb example sets `BlockSize` and `ErrorIfDBExists` and drops the zero `BlockRestartInterval`, nil comparer, nil compression, nil file system, nil filter, zero `MaxOpenFiles`, zero write buffer, and false checksum flag.

In a table-driven test, a non-trivial case struct usually names its fields, which lets a successful case omit error or failure fields that are not part of the case. When the case is about a zero or nil input, name that field. This is a literal rule, not the test-structure contract.

### Nil slices

For most uses, a nil slice and an empty slice behave the same. `len` and `cap` of a nil slice are 0, ranging over it does nothing, and `append` to it works. The page prints a nil `[]int` as `[]`.

A local empty slice, especially one that may be returned, should be the nil form `var t []string`, not `t := []string{}`, so callers are less likely to depend on a distinction.

Do not design an API that makes the caller tell nil from empty. The page’s bad `Ping` uses a nil return to mean a system error and an empty slice to mean the input was empty. That is an in-band error. Check emptiness with `len`, not `== nil`. A function that treats only `== nil` as “skip” changes behavior depending on whether another function returned nil or a zero-length slice. See In-band errors.

### Indentation confusion

Do not break a line so the remainder lines up with an indented block. If a break is unavoidable, leave a space so the wrapped text is not read as the block. Function formatting, conditionals and loops, and literal formatting are the specific cases.

### Function formatting

Keep a function or method signature on one line. The parameter list is often a long line, and it sits just before an indent change, so a broken signature looks like the body.

Shorten a call by factoring arguments into locals. See the best-practices notes on calls with many arguments. Do not break a call only because of line length. Do not attach an inline comment to an argument; use an options struct, or put the detail in the function’s doc. The page’s good call is `server.New(ctx, server.Options{Port: 42})`, not a bare `42` with a `// Port` comment.

If the API cannot change, or this particular call is unusual, line breaks are allowed when they help. Break on a semantic group, not on a column. The page’s heptagon example groups each vertex’s coordinates with its color. A long string literal inside a function is not broken just to shorten the line. You may break after the format string and put arguments on following lines, grouped by meaning. Do not split one format string with `+` to wrap it.

### Conditionals and loops

Do not line-break an `if`. A multi-line condition shares its indent with the body and causes indentation confusion. If short-circuit evaluation is not required, pull the boolean operands into locals and keep the `if` on one line. Pull out other repeated calls the same way (the page computes a user id once instead of calling `GetUniqueUserID` on every operand).

An `if` whose condition contains a closure or a multi-line struct literal still keeps matching braces, so the condition is not mistaken for the body.

Do not insert line breaks into a `for` just to shorten it. A long `for` is allowed when there is no clear refactor. Often there is one: the page moves `HasPendingWriters` from the `for` header into a `break` in the body.

`switch` and `case` lines stay on one line. If a case list is excessively long, indent every case and separate the cases with a blank line so they are not read as the body.

When comparing a variable to a constant, the variable is on the left. `"foo" == result` is a Yoda conditional and is the less clear form.

### Copying

Copying a struct from another package can alias unexpectedly. `sync.Mutex` must not be copied.

`bytes.Buffer` holds a `[]byte` and, for small strings, a small array that the slice may point at. A copied `Buffer` can leave the copy’s slice pointing at the original’s array, so later method calls surprise the caller.

In general, do not copy a `T` whose methods are on `*T`. A value-receiver call can hide that copy. If a struct contains a field that must not be copied, the API should take and return pointers. The page’s acceptable `Record` stores a `bytes.Buffer`, `New` returns `*Record`, `Process` has a pointer receiver, and `Consumer` takes `*Record`. A value receiver or a `Consumer(r Record)` copies `r.buf` and is usually wrong. The same warning covers copying a `sync.Mutex`.

### Don’t panic

Do not use `panic` for ordinary errors. Return an `error` and the other results. See Effective Go.

In `package main` and in initialization, the page suggests `log.Exit` for errors that should stop the program, such as invalid configuration, because a stack trace often does not help. `log.Exit` here is `glog.Exit`: it calls `os.Exit`, and deferred functions do not run. It is not the standard library `log` package, which has no `Exit`.

For an “impossible” condition (a bug that review and tests should already have caught), the function may return an error or call `log.Fatal`. The page also points at “when panic is acceptable” in the best-practices material. `log.Fatalf` in this note is the Google log variant, not standard-library `log`.

### Must functions

A helper that stops the program on failure is named `MustXYZ` or `mustXYZ`. Call it early at startup, not on user input or anywhere normal error handling is the right tool.

The usual case is a package-level variable initialized only at package-initialization time, as with `template.Must` and `regexp.MustCompile`. The page’s `MustParse` calls `Parse` and panics with a formatted message that includes the input when `Parse` fails, so `var DefaultVersion = MustParse("1.2.3")` does not need an `init`.

The same name may be a test helper that stops only the current test with `t.Fatal`. That is useful for a value in a table-driven composite literal, because a function that returns an error cannot be placed in a struct field. Mark it with `t.Helper`. Do not copy a test-failure format from this page; the test contract lives on the testing pages.

The point of either helper is that it can be used where a value is required. Do not call it where a failure would be hard to catch, or where the error should be checked, including many request handlers. Constant inputs let a test show that the `Must` argument is well-formed. Non-constant inputs should return errors so the caller, and tests, can see that the error is handled or propagated. Do not use `Must` when ordinary handling is possible, even if that takes a small refactor. The page’s bad case is `version.MustParse` on a request object’s version string inside a function that already returns `error`.

### Goroutine lifetimes

When code starts a goroutine, it is clear when, or whether, that goroutine exits.

A goroutine leaks if it blocks forever on a send or receive. The garbage collector does not stop a goroutine blocked on a channel just because nothing else holds the channel.

A goroutine that is still running after it is no longer needed causes other problems. Sending on a closed channel panics. Changing inputs that are still in use “after the result isn’t needed” races. Leaving goroutines running for an arbitrary time makes memory use unpredictable.

Keep the synchronization inside the function and put the work in a synchronous function. If the lifetime is still not obvious, document when and why the goroutine exits.

Context is the usual tool. The page’s `Worker.Run` takes a `context.Context`, starts `process` in goroutines that return at the latest when the context is cancelled, and `Wait`s on a `sync.WaitGroup` so those goroutines cannot outlive `Run`. A `chan struct{}`, a synchronized variable, or a condition variable is an acceptable variant. What matters is that the next reader can see the end.

A loop of `go process(item)` with no cancellation and no wait is the careless form. The page’s consequences: likely undefined behavior in production and a program that may not exit cleanly even if the operating system reclaims resources; tests that cannot mean much because the lifecycle is indeterminate; resource leaks.

See “Never start a goroutine without knowing how it will stop”, Bryan Mills’s “Rethinking Classical Concurrency Patterns”, “When Go programs end”, and the documentation-conventions note on contexts.

### Interfaces

Do not introduce an interface until there is a real need. Name the behavior that is required. Do not invent a type called “service” or “repository” as a stand-in for that behavior.

Do not wrap an RPC client in a hand-written interface just to abstract it or to test it. Use a real transport (the page points at testing RPC). Do not add a back door, and do not export a test double of an interface only so tests can use it. Test through the public API of the real implementation.

When the real implementation is impractical, a test-specific configuration or a test double is acceptable, in its own package (the page’s example is `spannertest`).

Keep interfaces small so they are easy to implement and to compose. Document the contract, the edge cases, and the errors. Leave the interface unexported when only the same package uses it.

The consumer defines the interface and includes only the methods it calls. The producer exports an interface when the interface itself is the product, a shared protocol, so every consumer does not redefine it.

The page’s adage: functions accept interfaces and return concrete types. The caller then has the concrete methods and fields, and can still pass the value to anything that wants an interface. Returning an interface is acceptable for encapsulation (the `error` interface) and for some command, chaining, factory, and strategy constructions.

More is in the best-practices interfaces section.

### Generics

Generics (type parameters) are allowed when they meet a real requirement. Slices, maps, and interfaces are often enough; do not reach for generics early. The page points at “least mechanism.”

An exported generic API needs real documentation, and a motivating runnable example is strongly encouraged.

Do not add generics only because an algorithm or a container does not care about the element type. If practice instantiates it for one type, write it for that type. Adding a type parameter later is easier than deleting an abstraction nobody needed.

Do not use generics to build a domain-specific language. In particular, do not build an error-handling framework that readers must learn. Use ordinary error handling. In tests, do not build an assertion library or a framework that makes failures less useful.

“Write code, don’t design types” (Robert Griesemer and Ian Lance Taylor). If several types already share a useful interface, model them with that interface; generics may be unnecessary. If the alternative is `any` plus a pile of type switches, generics are worth considering.

### Pass values

Do not pass a pointer only to save a few bytes. If the function only ever uses `*x`, the parameter should not be a pointer. A `*string` or a pointer to an interface (`*io.Reader`) is the usual mistake: the value is already a fixed size.

This does not apply to a large struct, or to a small struct that may grow. Protocol buffer messages are generally passed and stored as pointers, not values. The pointer type satisfies `proto.Message` (used by `proto.Marshal`, `protocmp.Transform`, and similar), and protobuf messages are often large and tend to grow.

### Receiver type

A receiver is a value or a pointer according to which method set the method belongs in. Correctness beats speed or simplicity. Some cases require a pointer. Otherwise use a pointer for a large type, or when you cannot tell how the type will grow, and use a value for simple plain data.

- A slice receiver that does not reslice or reallocate is a value (`Buffer []byte` with `Len` returning `len(b)`).
- A method that mutates the receiver uses a pointer (`*Counter` incrementing through the pointer; `*Queue` whose `Push` assigns a new slice).
- A struct that contains a field that cannot be copied safely uses a pointer. `sync.Mutex` and other synchronization types are the common case. Godoc for the field type says whether a copy is safe.
- A large struct or array may use a pointer because passing the value passes every field. If that is too large to pass by value, use a pointer.
- If the method runs at the same time as other code that mutates the receiver, use a value when those mutations must not be visible inside the method, and a pointer when they must.
- If any element is a pointer to something that may be mutated, prefer a pointer receiver so the mutation is obvious to the reader.
- A built-in type that is not modified, such as an integer or a string, uses a value (`type User string`).
- A map, function, or channel uses a value, not a pointer. `net/http.Header` is `map[string][]string` and `Add` has a value receiver.
- A small array or struct that is naturally a value, with no mutable fields and no pointers, usually uses a value. `time.Time` is the page’s example.
- When in doubt, use a pointer receiver.

Prefer every method on a type to be pointer methods, or every method to be value methods. Do not mix them without a reason from the list above.

There is a lot of bad advice about value versus pointer and performance. The compiler can pass a pointer to a stack value or copy a stack value. That should not beat readability and correctness in ordinary code. When performance matters, profile both ways with a realistic benchmark before choosing.

### switch and break

Do not write a `break` with no label at the end of a `switch` clause. Go breaks automatically. `fallthrough` is how a clause continues into the next one, which is the opposite of C and Java. An empty clause is explained with a comment, not with `break`.

A `break` inside a `switch` that is inside a `for` leaves the `switch` only. To leave the loop, label the `for` and `break` that label. The page’s label is `loop`.

### Synchronous functions

A synchronous function returns its results directly and finishes callbacks and channel operations before it returns. Prefer that to an asynchronous function.

The goroutines stay inside the call, so their lifetimes, leaks, and races are easier to see, and a test can pass an input and check an output without polling. The caller can add concurrency by calling the function in another goroutine. Taking concurrency out at the call site is hard and sometimes impossible.

See the Mills talk cited under Goroutine lifetimes.

### Type aliases

`type T1 T2` defines a new type. `type T1 = T2` is an alias and does not define a new type. Aliases are rare. Their main use is moving a package to a new import path. Do not alias when you do not need to.

### Use %q

`%q` prints a string in double quotes. Prefer it to hand-written quotes around `%s`, and do not wrap the value in single quotes either. Use `%q` in text a person will read when the string might be empty or might contain control characters. An empty string is easy to miss; `""` is not.

### Use any

Go 1.18 adds `any` as an alias of `interface{}`. Because it is an alias, `any` and `interface{}` are equivalent in many places and, where they are not, an explicit conversion switches between them. Prefer `any` in new code.

## Common libraries

### Flags

Programs in the Google codebase use an internal variant of the standard `flag` package. The interface is similar and the variant talks to internal Google systems. Do not tell an external module to import that internal package. Code this wiki governs uses the standard library `flag` package. The naming rule below is what transfers.

The flag’s name uses underscores between words. The Go variable uses ordinary Go mixed caps. The page states both: the flag name is snake case, and the variable is the same name in camel case.

```go
var (
    pollInterval = flag.Duration("poll_interval", time.Minute, "Interval to use for polling.")
)
```

The page’s counterexample names the variable `poll_interval` and the flag `"pollIntervalSeconds"`.

Define flags only in `package main` or an equivalent. A general-purpose package is configured through a Go API, not by registering flags as a side effect of import. Prefer arguments or struct fields. An exported global is much less common and needs strict scrutiny. If a flag in a library is truly unavoidable, its name must say which package it configures.

Global flag variables sit in their own `var` block after the imports.

The page points at further notes on complex CLIs and subcommands, and at Tip of the Week #45 (avoid flags, especially in libraries), Go Tip #10 (configuration structs and flags), and Go Tip #80 (dependency injection).

### Logging

Google programs use a variant of the standard `log` package with a stronger interface and internal integration. The open-source form the page names is package `glog`. Open-source Google projects may use `glog`. This guide still calls it `log`.

On that library, `log.Fatal` aborts with a stack trace and `log.Exit` stops without one. There is no `log.Panic`, unlike the standard library. `log.Info(v)` is the same as `log.Infof("%v", v)`, and the same pattern holds for other levels. Prefer the non-formatting call when there is nothing to format.

Do not treat `log.Info`, `log.Exit`, `log.Fatal`, or `log.Fatalf` on this page as the standard library `log` package. This wiki does not require external modules to import `glog`, and it does not tell them to import an internal Google logging package. The standard library has no `Exit` and no `Info`.

See the best-practices notes on logging errors and on verbosity, and the note on stopping the program.

### Contexts

A `context.Context` carries credentials, trace data, deadlines, and cancellation across API and process boundaries. Google C++ and Java use thread-local storage for this. Go passes the context explicitly from the incoming RPC or HTTP request all the way to outgoing calls.

The context is the first parameter of a function or method that takes one.

Exceptions:

- An HTTP handler takes the context from `req.Context()`.
- A streaming RPC takes the context from the stream. Generated gRPC code exposes `Context()` on the server type that implements `grpc.ServerStream`.
- `Test`, `Benchmark`, and `Fuzz` functions take the context from `(testing.TB).Context()`.
- Other entry points use `context.Background()`. For a binary that is `main`. For general-purpose code and libraries that is `init`.

Code in the middle of a call chain almost never builds its own base context with `context.Background()`. Take the caller’s context unless that context is the wrong one.

Server frameworks (the page names Stubby, gRPC, and HTTP in Google’s Go server framework) build a fresh context per request, fill it from the incoming request, and cancel it when the request ends. Unless you are writing a server framework, do not call `context.Background()` in library code. If a context already exists, the page prefers detachment (below). The page says to discuss a `context.Background()` outside an entry point with the Google Go style mailing list before committing. This wiki does not invent a replacement approval step. The default stands: library code does not create a background context.

Test helpers follow the same first-parameter rule: `readTestFile(ctx, t, path)` puts the context before `*testing.T`.

Do not put a context field on a struct. Add a context parameter to each method that needs to pass one on. The only exception the page allows is a method that must match an interface in the standard library or in a third-party library outside Google’s control. The page calls that very rare and, inside Google, requires discussion with the style mailing list before implementation. This wiki keeps the default: no context field.

Tests take the initial context from the innermost `(testing.TB).Context()`, not from `context.Background()`. Helpers, environment setup, test doubles, and anything else the test calls that needs a context receive it as an argument.

A context from `(testing.TB).Context()` is cancelled before `(testing.TB).Cleanup` functions run. Cleanup uses `context.Background()`, or `context.WithoutCancel` to keep values from the test context.

Google code that must keep a background operation running after the parent context is cancelled uses an internal detachment package. The page does not name that package. It points at issue #40221 for an open-source alternative. Do not invent the internal package path.

Contexts are immutable, so the same context may be passed to every call that shares a deadline, a cancellation signal, credentials, and a parent trace.

See also “Contexts and structs.”

#### Custom contexts

Do not define a custom context type, and do not use any interface other than `context.Context` in a signature. The page states there are no exceptions.

If every team had its own context type, every call from package `p` to package `q` would need a conversion, for every pair of packages. That is impractical, easy to get wrong, and it blocks automated refactors that add a context parameter.

Application data goes in a parameter, the receiver, a global, or a `context.Context` value when it truly belongs on the context. A private context type is not acceptable. The page’s reason is that it undermines the Go team’s ability to make programs work in production.

### crypto/rand

Do not use `math/rand` to generate keys, including throwaway keys. The page’s reason: if the generator is unseeded, it is completely predictable; seeded with `time.Nanoseconds()`, there are just a few bits of entropy. Use `crypto/rand`’s `Reader`. When the key must be text, encode it as hexadecimal or base64.

The page’s example reads from `crypto/rand` with `rand.Read` and formats the buffer with `%x`, or `hex.EncodeToString`, or `base64.StdEncoding.EncodeToString`. The example buffer is 16 bytes; that is the example’s length, not a rule that every key is 16 bytes. On a read error the example calls `log.Fatalf` with a message that randomness was exhausted and should never happen. That `log.Fatalf` is the Google log variant, not standard-library `log`.

## Testing

“Useful test failures” and “Test structure” are already ingested. Do not restate that contract here, and do not add an assertion library. This wiki’s comparison order stays `cmp.Diff(want, got)`.

- `references/golang-testing/google-useful-test-failures.md`
- `wiki/tier3-working/golang-testing/google-useful-test-failures.md`
- `wiki/tier3-working/golang-testing/google-style-tests.md` (best practices, not this document)

The generics section’s warning against assertion libraries still applies.

## Non-decisions

A style guide cannot list every positive rule, and it cannot list every topic it has no opinion on. The readability community has debated the following and has no consensus. An author may use either form. A readability mentor might leave an optional comment in a special case. Do not treat these as defects.

- Zero-value local initialization. `var i int` and `i := 0` are equivalent. See initialization best practices.
- An empty composite versus `new` or `make`. `&File{}` and `new(File)` are equivalent. `map[string]bool{}` and `make(map[string]bool)` are equivalent. See composite-declaration best practices.
- Argument order of `got` and `want` in `cmp.Diff`. The page says be locally consistent and put a legend in the failure message. This wiki does not leave that choice open: testing pages already require `cmp.Diff(want, got)`. Do not invent the other order.
- `errors.New` versus `fmt.Errorf` for a string with no formatting. `errors.New("foo")` and `fmt.Errorf("foo")` may be used interchangeably.

Anything this page and the core guide do not cover is not an implicit rule. Inside Google, the page says authors may ask in the review or on internal message boards. This summary does not add an external substitute for that list.
