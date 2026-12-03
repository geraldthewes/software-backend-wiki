# Google Go Style Best Practices (Tier 3)

> **Tier 3** | Source: Google, "Go Style Best Practices" | Authority: working

## Summary

This page applies Google's Go style guide in common situations. It is neither normative nor canonical. The series overview encourages Go programmers to use the patterns where possible so a codebase stays uniform, and it says the advice will not fit every circumstance. Where the source shows two approaches, this page records the tradeoff instead of promoting one of them to a gate.

On conflict, this page loses to the Style Guide, to Style Decisions, and to official Go docs. The Style Guide is the definitive basis for both of those Google documents. Effective Go is the baseline the series assumes. SWEBOK KA 04 (Software Construction) is Tier 1 and wins over this working page.

The Tests section is not restated. Its contract, including the ban on assertion helpers, is `wiki/tier3-working/golang-testing/google-style-tests.md`.

## Key Concepts

### Names

At the call site, drop words the reader already has. A function does not repeat its package (`yamlconfig.Parse`). A method does not repeat its receiver (`WriteTo`). Omit input and result types, and whether a value is a pointer, unless two operations would collide (`WriteTextTo` beside `WriteBinaryTo`). Do not echo the parameter names or the result type in the function name.

A function that returns a value is a noun. Avoid a `Get` prefix. A function that acts is a verb. Variants that differ only by type put the type at the end, and the clear primary form may omit it (`Marshal`, `MarshalText`).

The package clause matters more than the import path. Name the package for what the call site needs to say (`elliptic.Marshal`). A package whose whole name is `util`, `helper`, or `common` is usually a poor choice. Those words may sit inside a longer name. Vague names collide and force import renames.

A production package should be specific enough that a double package can be that name plus `test` (`creditcardtest`). A proto-like data struct needs no double. Names of stub types, test locals, and the Bazel `testonly` mark are on the testing page. They do not change production identifiers, and they do not license an assertion library.

`:=` sometimes assigns existing variables (the page calls this stomping) and sometimes, inside a new block, creates new ones (shadowing). Stomping is reasonable when later code must not see the old value, and the type must match. Shadowing is a bug when the code after the block was meant to see the inner value, as with a deadline applied only inside `if`. Declare the cancel func outside and use `=`. Intentional shadowing is allowed, including to change type; a fresh name is always allowed when it is clearer. Do not bind a long-lived variable to the name of a standard package (`url := …` hides `net/url`). Do not give a package a name that will shadow a good client variable or force a rename.

### Package size

One godoc page groups methods under their types and constructors with the types they return. Put types in one package when clients must use them together, and when their unexported details are coupled. The page's test: if a user must import both packages to use either in any meaningful way, combine them. A whole program in one package is likely too large. A conceptually distinct idea can be a small package whose short name plus type reads as one identifier (`bytes.Buffer`).

Files are not an API. There is no one-type-one-file rule and no line budget on this page. Avoid a file of many thousands of lines and a pile of tiny files. A maintainer should be able to guess the file and then find the declaration. `doc.go` may hold only the package comment and the package clause; it is optional. Bazel projects may put several libraries in one directory. Use one directory per package if the code is expected to be open-sourced.

### Imports

Rename a generated proto import with a whole word plus a suffix: `pb` for `go_proto_library`, `grpc` for `go_grpc_library` (`foopb`, `pushqueueservicepb`). Short and ambiguous is worse than short. The old habit of importing as `pb` or `xpb` is not a model for new code, and existing short names need not be rewritten. Import order is not defined here. It is Style Decisions, "Import grouping".

### Errors

Give the error structure when the caller must branch: a sentinel compared with `==`, `errors.Is` if it may be wrapped, or a type with fields (`os.PathError`). Do not match the string. A project-specific code-and-detail struct is allowed. Package `status` with canonical codes is a common choice and not a requirement. Ignoring an error is usually wrong. An exception the page allows is a set of related operations where only the first error matters; it names `errgroup` for that.

Add an annotation only when this frame knows something the error does not. Name the action. Do not repeat a path `os` already included, and do not write a message whose only content is that it failed (`return err` instead of `failed: %v`). Skip stop words such as "failed to", "couldn't", and "unable to". If the function does several steps, say which step failed.

`%v` and `%w` are not interchangeable, and `%w` is not the default.

| Observer | Form | What the caller can do |
| --- | --- | --- |
| A human, or a caller with no contract to inspect | `%v`, or a translated canonical status | Read the text. The chain is dropped. |
| Application code that must recognize a sentinel or a type | `%w` at the end: `fmt.Errorf("find remote file: %w", err)` | `errors.Is` / `errors.As` |
| A boundary (RPC, IPC, storage) | Translate. The page's example uses `%v`, or a status such as Internal | See the canonical result, not the internal cause |
| A documented, tested promise that a specific cause unwraps | `%w` | That promise is part of the API |

Do not use `%w` for a note, for a log line, or to hide a cause. The page says `errors.Unwrap` is the wrong tool on the display path because it does not handle multi-errors. At a boundary, wrapping the raw error with `%w` is often the worse choice: the client wants NotFound or PermissionDenied, not the filesystem error. Use `%w` there only when the caller is deliberately supposed to unwrap.

Placement, when `%w` is used: the chain is always newest-first, and `Unwrap` always walks that way, no matter where the verb sits. The verb only changes the printed order. Put `%w` at the end (`…: %w`) so the text matches the chain. Text on both sides of `%w` prints neither order.

The exception is wrapping a sentinel, the category of the failure (`os.ErrInvalid`, another package-level error, or a status used the same way). Put that `%w` first so the category is what the reader sees. The page's examples keep the incidental error as text:

```go
return fmt.Errorf("%w: invalid character in header: %v", ErrParseInvalidHeader, err)
```

A narrower sentinel may wrap a broader one the same way (`"%w: invalid header"`). The page shows `%w` at the end of a sentinel wrap and says the category is then buried.

Returning an error and logging it are different jobs. If the function returns the error, it usually should not log it. The caller logs, rate-limits with `rate.Sometimes`, recovers, or stops the process. That avoids spam and moves the source location to the caller. Log without returning when an external system must be told and this caller will not see the error. Say what failed and what would diagnose it. Keep PII out of sinks that are not meant for it. `log.Error` flushes and is expensive; reserve it for actionable messages, not for "more serious than a warning." Monitoring is how Google expects to hear about failures; the page likens that to `expvar` without equating them.

Verbose logs are an example convention, not a quota: a little extra at `V(1)`, a trace at `V(2)`, a large dump at `V(3)`. `log.V(n).Infof` evaluates its arguments even when the line is dropped. When the argument is expensive, or when unsure, use `if log.V(2) { log.Infof(...) }`.

Startup failures (flags, configuration) travel to `main`, which calls `log.Exit` with a message that says how to fix them. `log.Fatal` is generally wrong there because the stack trace is less useful than the message.

### Panics

Ordinary failures return errors. That is the style decision this page points at. A library does not abort on a transient error.

| Situation | What the page says |
| --- | --- |
| Invariant failed and state cannot be recovered, inside Google code | `log.Fatal`. `panic` is unreliable because defers can deadlock or corrupt more state. |
| API misuse, as in `reflect` or a bad index | `panic`. Review and tests should catch it. The standard library has no Google leveled logger to call. |
| Parser-style internal control flow | `panic` and `recover` in the same package. Never part of the API. Re-panic a panic this code did not raise. Still release resources. |
| Compiler cannot see that `log.Fatal` does not return | `panic("unreachable")`. |
| `init` or a Must function that must abort | `panic` is acceptable, because log functions must not run before flags are parsed. |
| Recovering in order to keep serving | Do not. Distance from the panic hides locks and other damage. The `net/http` handler recover is called a historical mistake. |

### Documentation

Document what is easy to misuse, not every parameter, field, or option. Say why a non-obvious parameter matters. Do not restate that cancellation returns `ctx.Err()`. Do document a different cancellation result, another way the call stops (a synchronous `Stop` beside an async cancel), or a real constraint on deadline, lineage, or values. Avoid designing that constraint; the examples are how to document one that could not be avoided.

Readers assume read-only means concurrently safe and mutation means it is not. Comments that only repeat those assumptions can go. Document when mutation is surprising (an LRU lookup), when the API provides the synchronization (on the type, if the whole type is safe), and when a user-implemented interface has a concurrency contract.

Document cleanup the caller must run, and how, if the how is not obvious. Document significant sentinels and concrete error types, including pointer versus value (`*PathError`), because `errors.Is`, `errors.As`, and `cmp` care. Keep the Go result typed as `error`; a nil `*PathError` inside an `error` interface is not a nil error. Package-wide error behavior belongs on the package comment.

Preview godoc before and during review. A blank line separates paragraphs. Two extra spaces mark verbatim text, which is also how lists are written. Prefer a runnable example in a test file to a long snippet in a comment. A one-line paragraph that starts with a capital and has no punctuation except parentheses and commas becomes a heading. An `err == nil` check is easy to misread; a comment such as `// if NO error` boosts it.

### Variables and channels

Prefer `:=` when the initializer is non-zero. Use a zero value to mean empty and ready, including an unmarshal target. `new(T)` and `&T{}` are both fine for a pointer to zero; `new` signals that a non-zero value would use a constructor, a builder, or field assignment. A lock that must not be copied is a value field, the containing type is passed as a pointer, and methods take a pointer. A local composite may still be a value. If it is returned, or if every use takes its address, declare the pointer immediately. Protobuf messages are pointers because that is what `proto.Message` is. Nil maps may be read and must not be written.

Use a composite literal when you know the elements. Empty literals are noisier than a zero value. Preallocate when measurement, or a known final size, says it pays. Most code should let the runtime grow the slice or map. Extra capacity can waste memory and slow the process down. Specify channel direction when you can; it records ownership and lets the compiler reject a close the receiver cannot mean.

### Arguments, options, and CLIs

A long parameter list hides which argument is which, especially when neighbors share a type. Split the function, sharing an unexported body if needed. If many inputs remain, pick a shape by looking at real call sites. The advice is for exported APIs. Clarity and least mechanism both count, and either technique may be unnecessary.

An option struct is the last parameter. Export it only with an exported function. Callers see field names, omit defaults, share the value, and keep compiling when a field is added. A context is never a field. The page leans this way when callers usually set something, when they set many fields, or when several functions share the struct.

Variadic options are closures over an unexported struct. They disappear from the call when unused, they compose, they can take several arguments or return an error, and they group in godoc. They are a lot of code. The page leans this way when most callers pass nothing, options are numerous or rare, they need long docs, or other packages should supply them. Take a parameter (`FailFast(enable bool)`), not a no-arg function whose presence is the value. Last option wins. Other packages define options only when that is a deliberate choice.

For a subcommand CLI, `subcommands` is the recommendation when you have no other preference: Go-style flags, little to misuse. `cobra` is the other common library, with getopt-style flags, more features, and pitfalls. A `cobra` command takes its context from `cmd.Context()`, not from `context.Background()`. Subcommands need not be separate packages. If the program is also a library, the CLI is one client of that library.

### Strings

`+` for a few strings. `fmt.Sprintf` when the format is the point. `fmt.Fprintf` when the destination is an `io.Writer`; do not allocate a string just to write it. `text/template` or `safehtml/template` when the format is richer than a format string. `strings.Builder` when the string grows in a loop (`+` and `Sprintf` are quadratic there). Backticks for a constant multi-line literal.

### Global state

Do not make package-level state the way every client configures behavior. Let the client construct an instance and pass it. This binds most tightly on infrastructure libraries. "Global" here includes unexported package state.

The page does not claim every package-level variable is a defect. These forms are the ones it treats as suspect: any top-level variable, a service locator that is global (the locator pattern itself is fine), a callback registry, and a thick-client singleton for a backend or store. Legacy Google APIs and some standard-library globals are not precedent.

Unsafe when independent code or tests couple through the state, when tests will want to swap in a double, or when callers must know whether `init` has run and whether flags are parsed. A global `Register` makes test order part of the result and fights filters and `t.Parallel`. It also cannot answer, in general, how two servers share a process, which duplicate name wins, whether `log.Fatal` is legal at every call site, or whether a `Must` helper is quietly assuming "called only at startup."

Still acceptable, if those hazards are absent, when the state is logically constant, when observable behavior is stateless (a cache the caller cannot distinguish), when nothing leaks to a sidecar or a shared file, or when nobody expects predictable behavior. Sidecars are often shared across processes; the same limits apply inside the sidecar. `image.RegisterFormat` is the page's safe case: decoders do not interfere, a PNG decoder is a poor double unless it touches the network or the OS, collisions are rare, and the decoders are pure.

A convenience wrapper over package state is not the recommended design. It is acceptable when isolated instances exist, the wrapper is a thin proxy (`http.Handle` onto `http.DefaultServeMux`), only binaries call it (a library mid-migration may be the exception), infrastructure libraries do not depend on globals of packages they import, the lifetime and concurrency rules are documented and enforced, and tests can reset the state.

### Interfaces

An interface is a structural tool. Declaring one before a need is the common mistake. A type named Service or Repository does not require `type Service interface`. Use a generated RPC interface as it stands; do not wrap it so a test can substitute, and do not export a double next to the real implementation. Test through the real public API, or put a double in a separate package such as `spannertest`, when the real type is impractical. The testing page owns how that test is written.

The consumer usually defines the interface, and only the methods it calls. Keep an internal interface unexported. The producer defines it when the interface is the protocol (`io.Writer`, `hash.Hash`, a generated proto boundary) and the contract, edge cases, and concurrency need one manual; when putting it in the implementation package would force every client to import that package; when many hand-copied identical interfaces have become their own burden (copying is often cheaper than a dependency, until the copies must stay identical); or when a concrete signature would import-cycle. An interface whose job is to break a cycle is also a signal to look at package size. Too many packages that cannot stand alone are worse than one consolidated package.

Accept interfaces and return concrete types, so callers are not stuck on a partial view. Return an interface when the extra methods would let a caller break an invariant (the usual case is `error`, which is almost never returned as `*MyCustomError`; a rate-limited reader can return `io.Reader` so `Refill` stays an internal control), when the function chooses among concrete types at run time (factory, strategy, command, chaining), or when a concrete type would cycle. Those are guidelines. `database/sql` exports one `DB` rather than a driver interface pair. Do not hide a concrete type by habit. Ask whether the extra methods would actually break integrity or freeze the provider.

Document the interface in proportion to how hard it is to use, not to how many methods it has. A single method can be documented on the type: contract, edges, errors. Each method of a wider interface needs its own text. Unexported interfaces are worth documenting because the next maintainer cannot see them from outside.

## Agent Guidance

### Do

- Prefer a call-site name that does not repeat the package, the receiver, or a type, and add the extra word when two operations would otherwise collide.
- Choose `%v` or `%w` from the table above. Put a non-sentinel `%w` at the end. Put a sentinel `%w` at the start when the category is what the reader and `errors.Is` need.
- Leave logging, rate-limiting, recovery, or exit to the caller when you return the error. Guard expensive `log.V` arguments.
- Return errors from libraries. Use the panic table for the cases the page actually names, and keep an internal panic inside the package.
- Pick an option struct or variadic options by the call sites, and only when a long exported signature is the problem. Keep the context as a real parameter.
- Offer an instance to clients that need state. Treat a global proxy as the narrow exception in Key Concepts.
- Add an interface for a real consumer, a real protocol, or one of the return-an-interface cases. Otherwise return the concrete type.

### Do Not

- Do not treat this page as a gate. The Style Guide, Style Decisions, official Go docs, and SWEBOK KA 04 win on conflict.
- Do not match error text, and do not wrap with `%w` only to add a sentence or to cross a boundary that should translate.
- Do not log the error you are returning, as the usual path, and do not put end-user secrets in an ordinary log sink.
- Do not abort a library on a transient error, and do not recover a panic to keep running. Do not copy `net/http`'s handler recover.
- Do not call a log function before flags are parsed, and do not use `log.Fatal` for a bad flag when `main` can `log.Exit` with a fix.
- Do not put a context in an option struct, and do not encode an option by the presence of a function that takes no argument.
- Do not make a global registry, locator, or thick client the only API, and do not cite legacy globals as precedent.
- Do not declare an interface, or export a test double beside the production type, before something must be substituted. Do not add an assertion library. The test contract is the testing page.

## Checklist

- [ ] Names read cleanly at the call site, and the package is not named only `util`, `helper`, or `common`
- [ ] Proto imports use a whole-word `pb` or `grpc` alias
- [ ] Callers that branch use a sentinel or a typed error, not the string
- [ ] Annotations name the action, skip stop words, and skip facts the inner error already has
- [ ] `%w` is a contract to unwrap: at the end for an ordinary cause, at the start for a sentinel category; `%v` or a canonical status otherwise
- [ ] A returned error is not also logged on the usual path
- [ ] Startup failure reaches `main` as a fixable `log.Exit` message
- [ ] Panics match the table and do not cross a package boundary
- [ ] Docs skip implied context and concurrency facts, and they state cleanup and significant errors
- [ ] A long exported signature was split or given options only because the call sites needed it
- [ ] Package-level behavior, if any, is a thin, documented, resettable proxy used by binaries, with instances available
- [ ] Each interface has a consumer, a protocol, or a listed reason to exist
- [ ] Tests follow `wiki/tier3-working/golang-testing/google-style-tests.md`

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier3-working/golang-production/google-style-guide.md
- wiki/tier3-working/golang-production/google-style-decisions.md
- wiki/tier3-working/golang-production/error-value-faq.md
- wiki/tier3-working/golang/idioms.md
- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/checklists/pre-commit.md

## Source

Google, "Go Style Best Practices", https://google.github.io/styleguide/go/best-practices, captured 2026-12-03. © Google, CC BY 3.0 Unported, https://creativecommons.org/licenses/by/3.0/. Neither normative nor canonical. Series overview, including the uniformity encouragement and the normative/canonical table: https://google.github.io/styleguide/go. Structured summary: `references/golang-production/google-style-best-practices.md`. The Tests section is `wiki/tier3-working/golang-testing/google-style-tests.md`. SWEBOK V4 KA 04 outranks this page.
