# Google Go Style Decisions (Tier 3)

> **Tier 3** | Source: Google Go Style Decisions | Authority: working

## Summary

Google’s Go style decisions are normative and not canonical. They are subordinate to the core style guide at https://google.github.io/styleguide/go/guide. Authors are not expected to memorize this page. Reviewers use it. It is not exhaustive. Where it conflicts with SWEBOK KA4 (software construction) or with that canonical style guide, those win and this page loses. MixedCaps, formatting, and line length live in the guide, not here. This page does not set a code column limit and does not justify a 99-character gate.

The rules below are the decisions an agent applies when writing or reviewing Go. Generated Protocol Buffer APIs and syscall’s operating-system constants are exempt from the naming rules that say so. Human-written code is held to a higher standard. “Useful test failures” and “Test structure” are already ingested; this page only points at them.

## Key Concepts

### About

If the core guide and this document disagree, follow the guide. Do not treat a decision here as a second canon, and do not invent a rule for a case this page leaves open (see Non-decisions).

### Naming

The core guide’s naming section is the overarching rule. Underscores through Repetition only clarify it. Imports, Errors, Language, and Common libraries are headings with no rule of their own beyond their subsections.

### Underscores

Names generally contain no underscores. Do not prefix an unexported identifier with `_`. The exceptions are only: package names that are only imported by generated code; `Test`, `Benchmark`, and `Example` names in `*_test.go`; rare identifiers reused by a low-level syscall or cgo library, as `syscall` does. Filenames may contain underscores. An unused receiver is omitted, not named `_`.

### Package names

Use a short name of lowercase letters and numbers (`k8s`, `oauth2`). A multi-word name is one unbroken lowercase word (`tabwriter`, not `tab_writer` or `tabWriter`). Do not pick a name that common locals will shadow (`usercount`, not `count`). Do not use `util`, `utility`, `common`, `helper`, `model`, or `testhelper`.

A package name with an underscore is renamed at the import to a legal Go name, except a name only imported by generated code. The page’s own underscore examples are black-box `linkedlist_test` (not `linked_list_test`), an integration package such as `linked_list_service_test`, and a `_test` suffix on package-level examples. A rename’s local name follows these rules, and the same package keeps the same local name across files. The page’s proto example is `foosvcpb "path/to/foo_go_proto"`.

### Receiver names

One or two letters, an abbreviation of the type, identical on every method of that type. Not `this`, `self`, or `_`.

### Constant names

MixedCaps, including unexported constants. No `MAX_PACKET_SIZE`, no `k` or `K` prefix. The name is the role (`MaxPacketSize`, `ExecuteBit`), not a spelling of the value. Do not declare a constant that only repeats its literal (`Twelve = 12`).

### Initialisms

One case for the whole initialism: `URL` or `url`, never `Url`. `ID` and `DB` follow English prose the same way. Two initialisms in one name each keep an internal case, and they need not match each other (`XMLAPI` exported, `xmlAPI` unexported). An initialism that already has a lowercase letter stays as prose unless export forces the first letter to change, in which case the whole initialism becomes one case.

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

The page gives no unexported spelling of `Txn`. Do not invent one. Exported `DDoS` stays `DDoS`.

### Getters

No `Get` or `get` prefix unless the domain word is “get” (HTTP GET). Start with the noun (`Counts`). Use `Compute` or `Fetch` when the work is heavy or remote, so the reader expects time, blocking, or failure. Do not copy generated protobuf `Get` accessors into human-written code.

### Variable names

Make the name longer as the scope grows and shorter as the name is used more often. The page’s baseline is not a strict rule: small is about 1–7 lines, medium about 8–15, large about 15–25, very large more than a page (more than 25 lines). Apply judgement from clarity and concision. Similar values in one scope need longer names. A unique concept may stay short in a large scope (`db` when there is one database).

Name the local for how this scope uses it, not for the struct or protobuf field it came from. Start with one word. Add a word only to disambiguate (`userCount`, `projectCount`). Do not drop letters (`Sandbox`, not `Sbx`). Drop type words (`users`, not `userSlice`; `userCount`, not `numUsers` or `usersInt`) unless two representations are in scope (`ageString` and `age`). Drop words the enclosing function already supplies.

#### Single-letter variable names

Use a single letter only when the word is obvious and repeating it would be noise. Receivers are one or two letters. `r` is an `io.Reader` or `*http.Request`; `w` is an `io.Writer` or `http.ResponseWriter`. `i`, `x`, and `y` are fine as integer loop indexes and coordinates. A short loop may use an abbreviation (`for _, n := range nodes`).

### Repetition

Do not call this “stutter”; the captured source tells editors not to. Cut a word that repeats the package, the type, or the enclosing name, and cut duplicated code that sits next to itself.

#### Package vs. exported symbol name

The package name is already visible at the call. `widget.NewWidget` is `widget.New`. `widget.NewWidgetWithName` is `widget.NewWithName`. `db.LoadFromDatabase` is `db.Load`. If the package exports one type and that type is named after the package, the constructor is `New`.

#### Variable name vs. type

Do not put the type in the variable name unless two forms share the scope. `numUsers` becomes `users`, `nameString` becomes `name`, `primaryProject` becomes `primary`. Two forms use `raw` and `parsed`, or the representation (`limitRaw` and `limit`, or `limitStr` and `limit`).

#### External context vs. local names

Package path, type, function, and file already qualify inner names. `AdsTargetingRevenueReport` in that package is `Report`. `(*Project).ProjectName` is `Name`. `sqldb.DBConnection` is `Connection`. A local copied from `GetAdsTargetingID` inside package `ads/targeting` can be `id`. Judge the name from the caller’s side. The page’s `UserCount` method drops result names, calls the local `count`, calls the error `err`, and calls the method `Load`.

### Commentary

Comments exist so a public API’s documentation is usable. Check them with doc preview. Godoc has almost no markup: indent lists and code, and do not decorate.

### Comment line length

Comments have no fixed line length. Wrap long comments for tools that do not wrap them. 80 or 100 columns are common choices, not a hard cut-off, and not a code-width rule. Stay consistent within a file. Do not break a URL or another literal when the break is harmful, and do not put a whole paragraph on one comment line.

### Doc comments

Every top-level exported name has a doc comment. An unexported type or function with non-obvious behavior has one too. The comment is a full sentence beginning with the declared name; “a”, “an”, or “the” may precede it. It is written for a user of the package. A comment immediately before a group of fields documents that group. Document an unexported name with that unexported name, so a later export is a rename.

### Comment sentences

Complete sentences are capitalized and punctuated. Starting a sentence with an uncapitalized identifier is acceptable when it stays clear, and is best only at the start of a paragraph. Fragments need neither capital nor period. Doc comments are always complete sentences. An end-of-line field comment may be a fragment that assumes the field name as the subject.

### Examples

Show intended use with a runnable example in the test file, not in production source. If that is not feasible, a comment may hold example code, formatted as code.

### Named result parameters

Leave results unnamed when the function name and the types are enough. Name them when two or more share a type, or when the caller must act on one of them (a cancel function). A named function type such as `CancelFunc` can replace a raw `func()` and then needs little extra prose. Do not name a result only to repeat the type, only to avoid a local variable, or only to enable a naked return. Naked returns are only for a small function; a medium-sized function writes its return values. The line counts under Variable names are not a definition of “small” here. Naming a result is always fine when a deferred closure assigns it.

### Package comments

One package comment per package, in one file, immediately above the `package` clause with no blank line. It starts “Package name provides …”. For `main`, the page uses the `go_binary` name from the BUILD file, spelled exactly as written there. If that name is the first word, capitalize it (`Seed_generator`). Also accepted: “Binary …”, “Command …”, “Program …”, “The name command …”, and “The name program …”.

Indent command and API samples in the comment. A very long comment, or a package with no obvious primary file, may live in `doc.go` with nothing else but the package clause. Use a block comment when a sample command or template is meant to be copied. Maintainer notes for the whole file go after the imports; they are not Godoc and are not package comments.

### Import renaming

Do not rename without a reason. A local name is lowercase, has no underscores, and is stable across files. A collision must be renamed; rename the most local import. Generated protobuf imports must drop underscores and end in `pb`. An uninformative name (`util`, `v1`) may be renamed sparingly; prefer renaming the package, and do not rename when the call site is already clear. A clash with a local you still need (`url`, `ssh`) uses a `pkg` suffix (`urlpkg`). Shadowing the package with a local is fine when the package is not used in that region.

### Import grouping

Order: standard library, then other (project and vendored) packages, then protobuf imports, then side-effect imports. The page’s example puts a blank line between those groups.

### Import “blank” (`import _`)

A side-effect import belongs in `main`, or in a test that requires it (`time/tzdata`, `image/jpeg` in image code). Do not blank-import it from a library. The page’s only exceptions are a blank import that bypasses a nogo disallowed-import check, and `embed` in a file that uses `//go:embed`. External library code does not add a blank import to imitate nogo. If a library indirectly needs the side effect in production, document that.

### Import “dot” (`import .`)

Do not use a dot import. The reader cannot see which package the name came from. Qualify it.

### Returning errors

Failure is an `error` result, and it is last. Nil error means success. On a non-nil error, other results are unspecified unless the docs say otherwise; do not assume they are zero. Exported functions return the `error` interface, not a concrete type such as `*os.PathError`: a nil pointer inside an interface is a non-nil error. A function that takes a context usually returns an `error` so cancellation is visible.

### Error strings

Do not capitalize an error string, and do not end it with punctuation, unless it starts with an exported name, a proper noun, or an acronym. `"something bad happened"`, not `"Something bad happened."`. A full log line, API message, or other UI is typically capitalized, unless it starts by naming an unexported identifier. Test-message wording is on the testing pages, not here.

### Handle errors

Do not discard an error with `_` unless the call is documented never to fail, and then a comment says why (`(*bytes.Buffer).Write` is the page’s case). Otherwise handle it, return it, or, in an exceptional case, `log.Fatal` or a truly necessary `panic`. `log.Fatal` and `log.Fatalf` on this page are the Google log variant, not the standard library. See Logging.

### In-band errors

Do not report failure as `-1`, nil, or `""`. Return a final `error`, or a final bool when no explanation is required, so `Parse(Lookup(key))` does not compile. Package `strings` still uses in-band results; that is a standard-library exception, not a pattern for a new API. New Google-style Go returns the extra value.

### Indent error flow

Handle the error first. The normal path is after the `if`, not in an `else`. The same shape applies to `return`, `panic`, and `log.Fatal`.

```go
if err != nil {
    return err
}
// normal code
```

If the value is used for more than a few lines, do not use `if` with an initializer. Declare it, then test it. Do not hide a long body in the `else`.

### Literal formatting

Build values with composite literals rather than field-by-field assignment when a literal can express them. `gofmt` is the base; the next headings are the extra rules.

#### Field names

A struct from another package is written with field names. Positional literals couple the caller to order and to the full field set, which are not usually API. Inside the package, names are optional and still usual, and a large struct almost always names its fields.

#### Matching braces

The closing brace lines up with the opening brace. A multi-line literal ends the value line with a comma and puts the brace on the next line. A one-line literal such as `[]*Type{{Key: "value"}}` is fine. Closing the outer brace on the last element’s line is not.

#### Cuddled braces

Cuddling slice or array braces is allowed only when the braces still match and every inner value is a literal or a proto builder. A variable cannot be cuddled against a struct literal. Proto builder calls may be cuddled.

#### Repeated type names

Element types may be omitted inside a slice or map literal. Repeat the type when it is unfamiliar and the entries are far apart. `gofmt -s` removes repetitive struct type names.

#### Zero-value fields

Omit a zero field when the literal stays clear, so the set options stand out. In a non-trivial table case, name the fields and omit error or failure fields that are not part of a success case. Name the field when the case is specifically a zero or nil input.

### Nil slices

Nil and empty are the same for `len`, `cap`, `range`, and `append`. Prefer `var t []string` over `[]string{}` for a local that may be returned. Do not make callers distinguish nil from empty, and do not use nil as an error signal. Test emptiness with `len`, not `== nil`.

### Indentation confusion

Do not break a line so the rest of it aligns with an indented block. If you must break, leave a space between the wrapped text and the block.

### Function formatting

Keep the signature on one line. Do not wrap a call only to shorten it; factor locals instead. Do not comment an argument inline; pass an options struct or document the parameter. Break a call only when the API cannot change or this call is unusual, and break on meaning, not on a column. Do not split a long string literal, or a format string with `+`, just to wrap it. A break after the format string, with arguments grouped underneath, is the allowed form.

### Conditionals and loops

Do not break an `if`, a `for`, a `switch`, or a `case` across lines. If the `if` does not need short-circuit evaluation, hoist the operands to locals. A closure or multi-line literal inside an `if` still uses matching braces. A long `for` may stay long; prefer moving an extra condition into a `break` in the body when that is clearer. An excessively long `switch` indents every case and puts a blank line between cases. The variable goes on the left of a comparison, not the constant.

### Copying

Do not copy a `sync.Mutex`. Do not copy a `bytes.Buffer`: its slice can alias a small array inside the original. Do not copy a `T` whose methods are on `*T`; a value receiver hides the copy. If a field must not be copied, take and return a pointer.

### Don’t panic

`panic` is not error handling. Return an `error`. In `main` or initialization, a bad configuration may stop the process with the Google log variant’s `log.Exit`, which calls `os.Exit` and skips defers, because a stack trace often does not help. An impossible bug may return an error or call that variant’s `log.Fatal`. Neither name is the standard library `log` package.

### Must functions

`MustXYZ` or `mustXYZ` stops the program and is only for startup and package-level initialization (`template.Must`, `regexp.MustCompile`), not for user input or request handlers. A test helper of the same shape calls `t.Helper` and `t.Fatal`, and exists so a table literal can hold a value. Do not use `Must` where a normal error return works. Constant inputs are the case `Must` is for; non-constant inputs return errors so tests can see them handled.

### Goroutine lifetimes

Every started goroutine has a visible end. A goroutine blocked on a channel is not collected just because the channel is otherwise unreachable. A leftover goroutine can panic on a closed-channel send, race on inputs still in use, and grow memory without a bound. Keep the wait inside the function, do the work in a synchronous function, and cancel with a context. `WaitGroup`, a `chan struct{}`, or a condition variable is fine if the stop is obvious. Document the lifetime when it is not. A bare `go process(item)` with no wait is the failure mode: unclear production behavior, a process that may not exit cleanly, tests that cannot pin the lifecycle, and leaks.

### Interfaces

Do not add an interface before a real need, and do not name it “service” or “repository” in place of a behavior. Do not wrap an RPC client in a manual interface for abstraction or for tests; use a real transport. Do not export a test double or a back door. Test the real public API. A dedicated test package (`spannertest` is the page’s example) is acceptable when the real type is impractical. Keep the interface small, document its contract, edges, and errors, and leave it unexported if only this package uses it. The consumer defines it and lists only the methods it calls. The producer exports it when the interface is the shared protocol. Accept interfaces; return concrete types, except for encapsulation such as `error` and for some command, chaining, factory, and strategy types.

### Generics

Use type parameters when the requirement needs them, not because a container could be generic. One real instantiation stays concrete until a second type appears. Document an exported generic API and prefer a runnable example. Do not build a DSL, an error framework, or an assertion library with generics. If an interface already unifies the types, use the interface. Prefer generics over `any` plus a stack of type switches.

### Pass values

Do not pass `*string` or a pointer to an interface (`*io.Reader`) to save bytes. If the function only reads `*x`, pass `x`. Do pass a pointer for a large struct, a struct that may grow, and a protocol buffer. Protobuf pointers are what satisfy `proto.Message`.

### Receiver type

Choose the receiver for the method set and for correctness, not for speed folklore. Pointer when the method mutates the receiver, when a field must not be copied (`sync.Mutex`), when the value is large or likely to grow, or when a nested pointer is mutated and the pointer receiver makes that obvious. Value when a slice method does not reslice, when the receiver is a map, function, or channel, when it is an unmodified built-in, or when it is a small immutable value such as `time.Time`. If the method runs concurrently with a mutation, a value receiver hides that mutation and a pointer receiver shows it; pick the one you mean. When in doubt, use a pointer. Prefer all pointer methods or all value methods on a type. Profile both with a realistic benchmark before changing a receiver for speed. The compiler already chooses some passing details.

### switch and break

An unlabeled `break` at the end of a case is redundant. Go does not fall through; `fallthrough` is the explicit opposite of C and Java. Explain an empty case with a comment. `break` inside a `switch` does not leave the enclosing `for`. Label the loop to do that.

### Synchronous functions

Prefer a function that returns its result and finishes channel work and callbacks before returning. The caller can add a goroutine. The caller often cannot remove one. Synchronous functions are also what make goroutine lifetimes local and tests straightforward.

### Type aliases

`type T1 T2` is a new type. `type T1 = T2` is an alias. Use an alias only to move an identifier to a new source location. Do not alias for style.

### Use %q

Print strings to humans with `%q` when the value may be empty or may contain control characters. Do not build the quotes with `%s` or with single quotes.

### Use any

In new code, prefer `any` to `interface{}`. `any` is the Go 1.18 alias. They match in many positions; an explicit conversion covers the rest.

### Flags

Google’s own programs use an internal flag variant. Do not import that internal package from an external module. This wiki’s external code uses the standard library `flag` package. The naming rule still applies: the flag string is snake case, and the Go variable is mixed caps (the page also says camel case) for the same words.

```go
var (
    pollInterval = flag.Duration("poll_interval", time.Minute, "Interval to use for polling.")
)
```

`poll_interval` as the variable, or `"pollIntervalSeconds"` as the flag, is the page’s bad pair. Define flags only in `main` or an equivalent. A library is configured with arguments or struct fields, not with flags registered on import. An exported flag global is rare and needs strict scrutiny; if it exists, the flag name identifies the package. Group global flags in their own `var` block after the imports.

### Logging

The `log.Info`, `log.Exit`, `log.Fatal`, and `log.Fatalf` names on this page are Google’s log variant. The open-source package the page names is `glog`; open-source Google projects may use it. This wiki does not require `glog` and does not tell external code to import an internal logger. Do not call those names on the standard library `log` package. On the Google variant, `Fatal` aborts with a stack, `Exit` stops without one and does not run defers, and there is no `Panic`. Prefer `Info(v)` over `Infof("%v", v)` when there is no format.

### Contexts

Pass `context.Context` explicitly, first, from the incoming request to outgoing calls. It carries credentials, traces, deadlines, and cancellation. Do not store it in a struct. Do not invent a context type (see Custom contexts).

`context.Background()` is for entry points: `main`, and `init` in libraries. HTTP handlers use `req.Context()`. Streaming RPCs use the stream’s `Context()` (`grpc.ServerStream`). Tests, benchmarks, and fuzz functions use `(testing.TB).Context()`, and so does the initial context of a test or subtest. A helper that needs a context takes it after that rule: context first, then `*testing.T`. Do not create a background context in the middle of a call or in ordinary library code. The page tells Google authors to discuss those rare cases, and a context field required by a non-Google interface, with its style mailing list. This wiki adds no extra approval ritual; the default is still no.

`(testing.TB).Context()` is cancelled before `Cleanup` runs. Cleanup uses `context.Background()` or `context.WithoutCancel`. Google-internal detachment of a context that must outlive its parent is an unnamed internal package; the page points at issue #40221 and does not give a path to import. The same immutable context may be passed to every call that shares its deadline, cancel, credentials, and trace.

#### Custom contexts

No custom context type, and no substitute interface in a signature. No exceptions. A private context type forces a conversion at every package boundary and blocks mechanical edits that add a context. Put application data in a parameter, a receiver, a global, or a real `context.Context` value when it belongs there.

### crypto/rand

Do not use `math/rand` for keys, even throwaway keys. The page’s reason: an unseeded generator is completely predictable, and seeding with `time.Nanoseconds()` yields just a few bits of entropy. Read from `crypto/rand`’s `Reader`, and encode text as hexadecimal or base64 (`%x`, `hex.EncodeToString`, or `base64.StdEncoding.EncodeToString`). The page’s sample buffer is 16 bytes; that length is the sample, not a required key size.

### Testing

Do not restate the test contract here. Do not add an assertion library. `cmp.Diff(want, got)` stays the order already fixed on the testing pages. Failure text and test structure are in `wiki/tier3-working/golang-testing/google-useful-test-failures.md`. Helpers versus assertions are in `wiki/tier3-working/golang-testing/google-style-tests.md`, which summarizes best practices, not this document.

### Non-decisions

These are not defects. Either form is allowed, and a reviewer does not demand a change:

- `var i int` and `i := 0`.
- `&File{}` and `new(File)`; `map[string]bool{}` and `make(map[string]bool)`.
- `errors.New("foo")` and `fmt.Errorf("foo")` when the string has no formatting.

`cmp.Diff` argument order is a non-decision on the Google page (local consistency, plus a legend). This wiki does not reopen it: call `cmp.Diff(want, got)`. Silence in this document is not a hidden rule.

## Agent Guidance

### Do

- Apply this page in review. Do not expect an author to have memorized it.
- On conflict, follow SWEBOK KA4 and https://google.github.io/styleguide/go/guide.
- Use MixedCaps, `any` in new code, `%q` for human-readable strings, and `crypto/rand` for keys.
- Return `error` last, handle it before the happy path, and keep goroutine lifetimes inside the function that starts them.
- Pass `context.Context` first. Configure libraries with arguments or structs. In external modules, define flags with the standard library `flag` package, snake_case flag names, and mixedCaps variables, and only from `main`.
- Leave the non-decisions alone, except `cmp.Diff(want, got)`.

### Do Not

- Do not prefix an unexported name with an underscore, and do not treat filenames as the exception that allows it in identifiers.
- Do not enforce a 99-character line, or treat 80 or 100 as a code limit. Those numbers are optional comment-wrap choices.
- Do not import Google’s internal flag package, and do not call `log.Exit` or `log.Info` on the standard library `log` package.
- Do not use `math/rand` for a key, `import .`, a `Get` prefix, a context field, or a custom context type.
- Do not add an assertion library, and do not swap `cmp.Diff` to another argument order.
- Do not panic for a normal failure, and do not start a goroutine with no end.

## Checklist

- [ ] The core style guide and SWEBOK KA4 were not overridden by a decision on this page
- [ ] Identifiers have no underscores except generated-only package names, `Test` / `Benchmark` / `Example` names, and rare syscall or cgo identifiers
- [ ] Package names are short, lowercase, and not `util` or `common`; proto imports are renamed with a `pb` suffix
- [ ] Receivers are short, stable, and not `this` or `_`; constants are MixedCaps role names; initialisms match the table, including `DDoS` and `iOS`
- [ ] Exported API names and non-obvious unexported types have full-sentence doc comments; there is one package comment directly above `package`
- [ ] Comments are wrapped for readability without a fixed code column and without a broken URL
- [ ] Imports are standard, other, protobuf, then blank; no dot import; no blank import in a library except `embed` with `//go:embed`
- [ ] Errors are the last result, uncapitalized, and not in-band; the happy path is not in an `else`
- [ ] Struct literals from other packages name their fields; nil and empty slices are not distinct in the API
- [ ] Signatures, `if`, `for`, and `case` are not broken only for length; copies do not duplicate a mutex or a `bytes.Buffer`
- [ ] New code uses `any`; keys come from `crypto/rand`; context is the first parameter and is not stored
- [ ] Flags, if any, use the standard library, live in `main`, and pair a snake_case flag with a mixedCaps variable
- [ ] No assertion library; comparisons use `cmp.Diff(want, got)`

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/owasp/a02-cryptographic-failures.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier3-working/golang-production/google-style-guide.md
- wiki/tier3-working/golang-production/code-review-comments.md
- wiki/tier3-working/golang/idioms.md
- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/checklists/pre-commit.md

## Source

Google, “Go Style Decisions”, https://google.github.io/styleguide/go/decisions, captured 2026-12-03. © Google, CC BY 3.0 Unported, https://creativecommons.org/licenses/by/3.0/. Normative and not canonical; subordinate to “Go Style Guide”, https://google.github.io/styleguide/go/guide. Structured summary in `references/golang-production/google-style-decisions.md`. Not a reproduction.
