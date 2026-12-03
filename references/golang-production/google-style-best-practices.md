# Google Go Style Best Practices

> Captured: 2026-12-03 from https://google.github.io/styleguide/go/best-practices
> © Google. CC BY 3.0 Unported. Neither normative nor canonical. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/google-style-best-practices.md` from this summary.

This page is an auxiliary document to the core style guide. The series overview says Go programmers are encouraged to use these patterns where possible so the codebase stays uniform. They are not rules for every circumstance. The best-practices page itself discusses alternatives and the considerations for when to apply them. On conflict they lose to the Style Guide and to Style Decisions, and to official Go docs. The Style Guide is the definitive basis for both Decisions and Best Practices. Effective Go is the baseline the series assumes.

The Tests section is not summarized here. It is already ingested at `references/golang-testing/google-style-tests.md` and `wiki/tier3-working/golang-testing/google-style-tests.md`. A pointer is below. Test-double package naming is included only where it constrains the production package name.

## About

Guidance for applying the style guide in common situations. It may not apply in every case. Where the page can, it shows more than one approach and what to weigh. The full set of style documents is the series overview.

## Naming

### Function and method names

#### Avoid repetition

Name a function or method for how it reads at the call site. Omit, in general:

- The types of inputs and outputs, when that does not collide with another function.
- The type of a method's receiver.
- Whether an input or an output is a pointer.
- The package name, on a function (`yamlconfig.Parse`, not `ParseYAMLConfig`).
- The receiver's name, on a method (`WriteTo`, not `WriteConfigTo`).
- The names of variables that will be passed in (`Override(dest, source)`, not `OverrideFirstWithSecond`).
- The names and types of the results (`Transform`, not `TransformToJSON`).

Extra words are acceptable when similar functions would otherwise be ambiguous (`WriteTextTo` beside `WriteBinaryTo`).

#### Naming conventions

- A function that returns something gets a noun-like name (`JobName`). A corollary: avoid a `Get` prefix (`GetJobName`).
- A function that does something gets a verb-like name (`WriteDetail`).
- Functions that differ only by the types involved put the type at the end of the name (`ParseInt`, `ParseInt64`, `AppendInt`, `AppendInt64`).
- If one version is clearly primary, omit the type on that version (`Marshal` beside `MarshalText`).

### Test double and helper packages

A production package should be focused enough that a separate helper package can be named by appending `test` (`creditcard` → `creditcardtest`). A dumb data type, in the sense of a protocol-buffer message, needs no double. How tests name stub types, how they name locals next to production values, and the Bazel `testonly` mark are on the testing page. That page also holds the rule against assertion helpers. Do not restate it here.

#### Creating test helper packages

The double package is a new package. Its name is the production package name plus `test`. It is not a rename of the production package.

#### Simple case

One production type worth doubling: the testing page names the double for its behavior, relying on the production package name. That only works if the production name is already specific.

#### Multiple test double behaviors

Several behaviors of one type: the testing page names each double for the behavior. Not a production naming rule.

#### Multiple doubles for multiple types

Several production types worth doubling: the testing page includes the production type in the double's name. The production types keep their own names.

#### Local variables in tests

Choosing a local name so a double is not confused with a production value is a test-page concern. It does not change production identifiers.

### Shadowing

The page uses two informal words that are not in the language spec.

- **Stomping.** `:=` sometimes does not create a variable; it assigns existing ones. That is reasonable when the old value must not be used again. The usual example is unconditionally replacing `ctx` with a shorter deadline. The page calls that good style when, even as the function grows, nothing should still see the caller's possibly unbounded context. Because no new variable exists, the type must match.
- **Shadowing.** `:=` in a new block does create a variable. Code after the block still sees the outer one. A conditional deadline written with `:=` inside `if` compiles and then uses the original context afterward. The repair declares `cancel` in the outer function and assigns with `=`.

```go
var cancel func()
ctx, cancel = context.WithTimeout(ctx, 3*time.Second)
defer cancel()
```

Intentional shadowing can be useful, including because the new variable may have a different type. A new name is always available when it is clearer.

Do not give a variable the same name as a standard package except in a very small scope. `url := "https://example.com/"` hides `net/url` for the rest of the function. When naming a package, avoid a name that will force import renaming or that will shadow a good variable name at the client.

### Util packages

The package clause matters more for readability than the import path. The name should say what the package provides. A package named only `util`, `helper`, `common`, or similar is usually a poor choice. Those words may be part of a longer name. A vague name is hard to read at the call site and tends to collide on import. The page's contrast is `spannertest.NewDatabaseFromFile`, `io.SeekStart`, and `elliptic.Marshal` against `test.…`, `common.SeekStart`, and `helper.Marshal`.

## Package size

Start from the Go blog post on package names. It is not only about names.

Users see one godoc page. Methods are grouped under their type, and constructors are grouped with the type they return. If client code needs two types to interact, the same package is often the convenient place.

Code in one package can use unexported identifiers. Tightly coupled implementations can share those details without putting them in the public API. The page's test: imagine two packages on closely related topics; if a user must import both to use either in any meaningful way, combining them is usually right. The standard library is the model for that layering.

An entire project in one package is likely too large. Something conceptually distinct can be its own small package. The short package name plus the exported type is the identifier (`bytes.Buffer`, `ring.New`).

File size is flexible because moving code between files in a package does not affect callers. A single file of many thousands of lines is usually a bad idea, and so is a pile of tiny files. There is no one-type-one-file convention. The rule of thumb is that a maintainer can tell which file holds a thing, and can find it once there. The standard library splits large packages by grouping related code (`bytes`, `csv` as `reader.go` and `writer.go`, `expvar` in one file, `flag` in one file, `http` split into client, server, and cookie, `os` split into exec, file, and temp file).

A package with a long document may put only the package comment and the package clause in `doc.go`. That is not required.

Inside Google, and in Bazel projects, one directory may hold several `go_library` targets. Give each package its own directory if the project is expected to be open-sourced.

The page points at test-double packages and at the "Organizing Go Code" blog post and talk as further, non-canonical illustrations. Its own examples of scope: `csv` and `expvar` as one cohesive idea; `flag` as one large domain; `http` and `os` as several closely related domains across files.

## Imports

### Protocol Buffer Messages and Stubs

Generated proto imports are renamed because they are cross-language. The suffix follows the generator:

- `pb` for a `go_proto_library` rule.
- `grpc` for a `go_grpc_library` rule.

Prefer one whole word that describes the package (`foopb`, `foogrpc`). Follow the style guide's package-name guidance. Short is good; ambiguous is not. When in doubt, take the proto package name up to `_go` and add `pb` (`pushqueueservicepb` for `push_queue_service_go_proto`).

Older guidance allowed very short names such as `xpb` or `pb`. New code should be more descriptive. Existing short names are not an example to copy, and they do not have to be changed.

### Import ordering

The page does not define grouping. It points at Go Style Decisions, section "Import grouping".

## Error handling

Errors are values, produced and consumed by code. They become diagnostics for humans, information for the maintainer, and values an end user or another program interprets. They show up in logs, dumps, and UIs. Produce and consume them deliberately. It is tempting to ignore an error or to pass it on blindly. Ask whether this frame is the one that can handle it. The page says categorical advice is hard and judgment is required, with the considerations below.

Two decisions at the point of creation and handling: whether the error needs structure, and whether this frame should add information the caller or the callee does not have. See also the logging section.

Ignoring an error is usually wrong. A reasonable exception is orchestrating related operations where only the first error is useful. `errgroup` is the abstraction the page names for a group that can fail or be canceled together.

The page also points at Effective Go, the Go blog on errors, package `errors`, `upspin.io/errors`, and Go Tips on canonical status codes, sentinels, and designing errors for checking. Those are references, not extra rules copied here.

### Error structure

If the caller must tell conditions apart, give the error structure so the check is programmatic. Do not make the caller match strings. The same applies to tests that care which condition failed.

The simplest structure is an unparameterized package-level sentinel (`errors.New`). The caller may compare with `==`. That is adequate in many cases. If the function returns a wrapped error, compare with `errors.Is`.

Information the caller needs in code belongs in a field, as `os.PathError` puts the pathname in the struct. Another shape the page allows is a project struct with an error code and a detail string. Package `status` is a common encapsulation. The page does not require it. If you use it, use canonical codes. The page points at Go Tip 89 for whether status codes are the right choice.

### Adding information to errors

Do not repeat what the underlying error already has. `os` errors already include the path, so the annotation is the action in this function (`load launch code settings`), not `could not open settings.txt`.

Do not annotate only to say that something failed. The error itself says that. `fmt.Errorf("failed: %v", err)` should be `return err`.

When you do add a message, name the action and the context, without stop words. "failed to", "couldn't", and "unable to" add nothing and stack into `failed to X: failed to Y: failed to Z`. If one function does several actions, say which action failed, and attach context the inner error lacks. `os.ReadFile` already names the path; a later verify or apply step may need the path added because its own error does not include it.

`%v` and `%w` are a nuanced choice. The page's principle: make the value useful to whoever observes it, human or code.

Use `%v` when the new error should carry the text and drop the structure:

- A non-redundant annotation, as in the action-plus-`%v` examples.
- Logging or display, when the caller is not supposed to use `errors.Is` or `errors.As`. The page notes that `errors.Unwrap` is generally not recommended on that path because it does not handle multi-errors.
- A fresh error that hides the original. The page calls this particularly useful at a system boundary, including RPC, IPC, and storage, where a domain error is translated into a canonical error space. The shown shape is `fmt.Errorf("find fortune database: %v", err)`. The same section says the boundary may instead return a canonical status such as Internal. A comment on that example says to use `%w` only when deliberately wrapping an error the caller is meant to unwrap.

Use `%w` when the caller must inspect the chain with `errors.Is` or `errors.As`:

- The primary case is inside application helpers: add what was being attempted, and still let a higher frame recognize a sentinel or a type (`errors.Is(err, fs.ErrNotExist)` after `fmt.Errorf("find remote file: %w", err)`).
- Not as the default at an RPC, IPC, or storage boundary. The page says it is often better to translate into a canonical space (for example gRPC status codes) than to wrap the raw internal error with `%w`. The client cares about Internal, NotFound, or PermissionDenied, not the filesystem error.
- When the package documents and tests that specific underlying errors may be unwrapped. That promise is part of the package contract. The page points at its own error-documentation section and at the Go blog on wrapping.

So the page's "do not use `%w`" cases are: annotation or display that is not a contract, a new error that must hide the cause, and a boundary translation into a canonical code. In those cases the text form is `%v`, or a status constructor, not a wrap.

### Placement of %w in errors

If you do wrap with `%w`, prefer `%w` at the end, in the form `...: %w`.

Wrapping with `%w`, or with a type that implements `Unwrap() error` (the page's example is `fs.PathError`), builds a chain. Each wrap adds a new head. `Unwrap` always walks newest to oldest. Where the verb sits does not change that. It changes only the printed order:

- `"err2: %w"` then `"err3: %w"` prints newest to oldest (`err3: err2: err1`).
- `"%w: err2"` then `"%w: err3"` prints oldest to newest.
- Text on both sides (`"err2-1 %w err2-2"`) prints neither order.

The end placement is preferred so the text mirrors the chain.

#### Sentinel error placement

The exception is wrapping a sentinel. A sentinel is the primary category of the failure, so a reader can see "not found" or "invalid argument" without parsing the whole string. The category should appear as early as possible. The page's examples are `os` errors such as `os.ErrInvalid`, other package-level errors, and a status error used the same way.

Put `%w` at the beginning. The page's examples attach the incidental error as text with `%v`, not as a second wrap:

```go
return fmt.Errorf("%w: invalid character in header: %v", ErrParseInvalidHeader, err)
```

A more specific sentinel may itself wrap the broader one the same way: `fmt.Errorf("%w: invalid header", ErrParse)`. The page shows the opposite, `%v` in the middle and `%w` at the end, and says the category is then buried in the details. The same contrast is drawn for `ErrInternal` plus a dynamic error: `"%w: find fortune database: %v"` versus `"find fortune database: %v: %w"`.

### Logging errors

Sometimes a function must tell an outside system and must not propagate. Logging is the obvious tool. Be deliberate about what and how.

A log line, like a good test failure, should say what went wrong and include what a maintainer needs to diagnose it.

If you return the error, usually do not also log it. The caller logs, rate-limits with `rate.Sometimes`, tries to recover, or stops the program. Caller control avoids log spam. The cost of that choice is that the log line carries the caller's source location.

Do not put PII in a sink that is not fit for it.

Use `log.Error` sparingly. ERROR flushes and is more expensive than lower levels, enough to matter. Choose error versus warning by whether the message is actionable, not by whether it feels more serious than a warning.

Inside Google, monitoring can alert better than a log file nobody is watching. The page says this is similar to, not the same as, `expvar`.

#### Custom verbosity levels

`log.V` is for development and tracing. One convention the page offers, as an example: a little extra at `V(1)`, more trace at `V(2)`, large internal state at `V(3)`.

Do not pay for work when the level is off. The convenient `log.V(n).Infof(...)` form evaluates its arguments anyway. When the argument is expensive, or when in doubt, use the longer form: `if log.V(2) { log.Infof("Handling %v", sql.Explain()) }`.

### Program initialization

Bad flags and bad configuration propagate to `main`. `main` calls `log.Exit` with an error that says how to fix the problem. `log.Fatal` is generally the wrong call here: a stack trace aimed at the check is less useful than that message.

### Program checks and panics

The page defers to the style decision against panics: ordinary handling uses returned errors. A library should return an error rather than abort, especially for a transient error.

An invariant check may terminate the process when a failed check means internal state cannot be recovered. In the Google codebase the reliable call is `log.Fatal`. `panic` is not reliable there, because a deferred function can deadlock or corrupt more state.

Do not recover a panic merely to avoid a crash. Recovery can spread corrupted state. Farther from the panic, less is known: locks and other resources may be held, and later failures become harder to diagnose. Surface unexpected failures with monitoring and fix the bugs at high priority.

The page notes that `net/http` recovers panics from request handlers and calls that a historical mistake by the consensus of experienced Go engineers. Do not copy it. Unhandled stack traces in other languages' server logs are the pitfall being named.

### When to panic

The standard library panics on API misuse. `reflect` does this when a value is used as if it were a different kind of value. That is the same idea as a slice index out of range. Review and tests should find those bugs; they are not expected in production. The panic is an invariant check that does not need a library. The standard library cannot call the leveled log package the Google codebase uses.

A second, uncommon case is an internal implementation detail that always has a matching `recover` in the same package. Parsers and similar deep, tightly coupled helpers are the example: threading errors out adds complexity without value. The panic must never escape the package and must not be part of the API. A deferred function at the public boundary recovers and turns the panic into a returned error. It must tell its own panic from any other, and re-panic the others. The shown technique is a private `syntaxError` type. Code that does this must still close, free, or unlock resources associated with the deferred section. The page points at Go Tip 81.

`panic("unreachable")` is also used when the compiler cannot see that a call such as `log.Fatal` does not return.

Do not call log functions before flags have been parsed. If an `init` or a "must" function has to abort, a panic is acceptable in place of the fatal log call.

The page also points at the spec sections on handling panics and run-time panics, at "Defer, Panic, and Recover", and at commentary on uses and misuses of panic.

## Documentation

### Conventions

This section adds to the commentary section of the decisions document. Familiar documentation is easier to read and less likely to be misused. Runnable examples appear in godoc and Code Search.

#### Parameters and configuration

Do not enumerate every function parameter, method parameter, struct field, or option. Document a field or parameter that is error-prone or non-obvious, and say why it is interesting. Restating that `format` is the format does not help. Saying that `Sprintf` inlines formatting warnings into the result does. Write for maintainers, newcomers, external users, and yourself later; they do not all need the same depth. The page points at Go Tips on identifying parameters and on configuration patterns.

#### Contexts

Cancellation of a context argument is implied, and a function that returns an error conventionally returns `ctx.Err()`. Do not restate that.

Document context behavior when it is different or non-obvious:

- Cancellation returns something other than `ctx.Err()`, including a nil error.
- Something else can interrupt the function or change its lifetime. The page's example is async cancellation versus a synchronous `Stop` used for graceful shutdown.
- The function has a special requirement on lifetime, lineage, or values: no deadline, or a value that `security.NewContext` must have attached.

The page warns against designing APIs that demand those things. The examples show how to document a demand that could not be avoided. They are not an endorsement.

#### Concurrency

Readers assume a conceptually read-only operation is safe for concurrent use without extra synchronization. A comment that says so can be removed. They assume a mutating operation is not safe. A comment that says so can also be removed.

Document concurrency when:

- It is unclear whether the operation mutates. The page's example is an LRU `Lookup`: a hit updates the cache, which is not obvious.
- The API itself provides the synchronization. Say so. If the whole type is synchronized, the convention is to document that on the type, not on every method. The page's example is a generated client that is safe for simultaneous use because the RPC stack synchronizes.
- The API takes a user-implemented interface and the consumer has a concurrency requirement. Safety for multiple goroutines is then part of the contract, so it belongs on the interface. The page's example is `Watcher`.

#### Cleanup

Document cleanup the caller must perform, or the API will be used wrong and will leak. Name the call (`Ticker.Stop`). If the procedure is unclear, show it. The page's example is `http.Get`: on a nil error the body is non-nil and the caller closes it, with a short godoc snippet. The page points at Go Tip 110 on not mixing exit with `defer`.

#### Errors

Document significant sentinels and error types so callers know what they can handle. The page's example is `File.Read` returning `0, io.EOF` at end of file.

If the function returns a specific type, say whether it is a pointer. `Chdir`'s godoc says the error will be of type `*PathError`. Callers need that to use `errors.Is`, `errors.As`, and `package cmp`, because a non-pointer value is not the same as a pointer. The return type of `Chdir` stays `error`, not `*PathError`, because of how nil interfaces work.

If the same convention covers most errors in the package, document it on the package. The page's example is `os`: a file-name failure includes the name when printed and is a `*PathError` that can be unpacked. That is also how extra structure reaches callers without making them repeat annotations.

The page points at Go Tips on error names and on canonical status codes.

### Preview

Go has a documentation server. Preview the rendered docs before review and during it, to check that the formatting below actually renders.

### Godoc formatting

Godoc has its own markup.

- A blank line separates paragraphs.
- Examples live in test files and attach to the documented identifier.
- A line indented two extra spaces is verbatim. A runnable example is often a better place for code than a comment. Verbatim text is also how lists and tables are written, because godoc has no native list or table syntax. The page's example is a `LoadConfig` comment whose special keys are indented lines.
- A single line that starts with a capital letter, contains no punctuation except parentheses and commas, and is followed by another paragraph, renders as a heading. Headings get anchor tags.

### Signal boosting

Some code looks like the common case and is not. The page's example is `err == nil`, which is easy to read as `err != nil`. A short comment on the uncommon branch (`// if NO error`) makes the difference visible.

## Variable declarations

### Initialization

For consistency, prefer `:=` over `var` when the initializer is non-zero (`i := 42`, not `var i = 42`).

### Declaring variables with zero values

Use the zero value to say "empty, and ready to use later." An explicit composite of zeros is clumsier (`Point{X: 0, Y: 0}`, a four-byte array of zeros, `[]int(nil)`).

A common case is the unmarshal target: `var coords Point`, then pass `&coords`. A pointer variable may be `new(pb.Bar)` or `&pb.Bar{}`. Both are acceptable.

A field that must not be copied, such as a lock, can be a value so the zero value is a valid lock. The containing type is then passed as a pointer, and methods take a pointer receiver. The page's example is `sync.Mutex` inside `Counter`.

A local composite may be a value even if it contains an uncopyable field. If the function returns it, or if every use takes its address anyway, declare the pointer at the start (`new(Counter)` or `&Counter{}`). Declare protobuf messages as pointers: `*pb.Something` implements `proto.Message` and `pb.Something` does not.

Map types must be initialized before they are written. Reading a zero-value map is fine. Performance-sensitive maps and slices with a known size are the size-hint section.

### Composite literals

Use a composite literal when the elements or members are known: a `Point` with coordinates, a byte array of characters, a prime slice, a map of names.

An empty composite is noisier than a zero value. For a pointer to a zero, `new` and an empty composite are both fine. `new` reminds the reader that a non-zero value would not be written that way: a non-empty `bytes.Buffer` comes from a constructor; a non-empty proto comes from a builder or from setting fields.

### Size hints

`make` with a length or capacity is a size hint: a large byte buffer, a slice with a small expected cap, a map sized to a shard. Hints matter together with measurement, for code that is actually sensitive to allocation.

Most code should let the runtime grow the slice or map. Preallocating when the final size is known, such as a map converted to a slice, is acceptable. It is not a readability requirement, and in a small case the clutter may not be worth it.

Preallocating more than you need can waste memory across a fleet and can hurt performance. When in doubt, benchmark (the page points at Go Tip 3) and default to a zero value or a composite literal.

### Channel direction

Give a channel parameter a direction when you can (`values <-chan int`). That stops simple mistakes, such as closing a channel that the receiver must already find closed, which would panic. It also records who owns the channel. The page points at Bryan Mills's talk "Rethinking Classical Concurrency Patterns".

## Function argument lists

Do not let a signature grow until parameters are unclear, same-typed neighbors swap unnoticed, and the call site is hard to remember. Consider splitting a highly configurable function into simpler ones. They may share an unexported implementation.

If many inputs remain, consider an option struct or variadic options. Choose by how calls look across the use cases you actually expect. This advice is aimed at exported APIs, which are held to a higher standard than unexported ones. The technique may be unnecessary. Balance clarity and least mechanism. The page points at Go Tip 24 on case-specific constructions.

### Option structure

A struct collects some or all of the arguments and is passed last. Export the struct only if an exported function uses it.

What the page says you gain: the literal names each field, so arguments are harder to swap; default fields can be omitted; callers can share the struct and write helpers; per-field comments read better than a long signature; the struct can grow without touching old call sites.

Contexts are never fields of an option struct.

The page says this shape is often preferred when some of the following hold: every caller must set at least one option; many callers set many options; several functions share the same options.

### Variadic options

Exported functions return closures. The closures are passed to a variadic parameter and mutate an unexported options struct (usually through a pointer).

What the page says you gain: a call with no options passes nothing; options are values, so callers can share, wrap, and accumulate them; one option can take several parameters; a named function type groups the options in godoc; the package can allow or refuse options defined in other packages.

The page's caution: the extra code is substantial, so use this only when the advantages outweigh it. Prefer it when many of the following hold: most callers pass no options; most options are rare; there are many options; options take arguments; an option can fail or be set wrong, in which case the option function returns an `error`; the documentation does not fit on a struct; users or other packages supply custom options.

Accept a parameter. Do not use the mere presence of a function as the value. `rpc.FailFast(enable bool)` is preferable to `rpc.EnableFailFast()`. `log.Format(log.Capacitor)` is preferable to `log.CapacitorFormat()`. Presence forces the caller who chooses dynamically to rebuild the argument list instead of changing an argument. Do not assume every caller knows the full set statically.

Apply options in order. If they conflict, or a non-cumulative option is repeated, the last one wins.

The struct the closures mutate is generally unexported, so only this package defines options. That is the default. Sometimes another package should be allowed to define them.

The page points at Rob Pike's blog post and Dave Cheney's talk for the longer treatment.

## Complex command-line interfaces

Programs with subcommands (`kubectl create`, `kubectl run`) have at least two libraries in common use.

- `cobra`: getopt-style flags, common outside Google, many extra features, and pitfalls in use.
- `subcommands`: Go-style flags, simple, easy to use correctly.

If you have no preference and other considerations are equal, the page recommends `subcommands`. If you need features it does not have, pick the other.

`cobra` command functions should take the context from `cmd.Context()`. They should not build a fresh root context with `context.Background()`. Code written against `subcommands` already receives the context as a parameter.

Each subcommand does not have to be its own package, and often should not be. Use the same package-boundary judgment as the rest of a Go codebase. If the code is both a library and a binary, separate the CLI from the library and let the CLI be one more client. The page notes that this split is not special to subcommands; CLIs are just a common place it comes up.

## Tests

Not summarized. The contract for where a test fails, helpers versus assertions, real transports, `t.Fatal` and goroutines, table literals, and fixture scope is `wiki/tier3-working/golang-testing/google-style-tests.md`. Do not add an assertion library. Do not invent a second test contract from this file.

## String concatenation

There is no single winner. The page names `+`, `fmt.Sprintf`, `strings.Builder`, `text/template`, and `safehtml/template`.

### Prefer "+" for simple cases

A few strings: `+` is the simplest and needs no import (`"projectid: " + p`).

### Prefer fmt.Sprintf when formatting

A complex format: `fmt.Sprintf`. A chain of `+` and `String` calls hides the result.

If the destination is an `io.Writer`, do not build a string with `Sprintf` only to write it. Use `fmt.Fprintf`.

Richer formatting: `text/template`, or `safehtml/template` when that is the appropriate one.

### Prefer strings.Builder for constructing a string piecemeal

Bit by bit, in a loop: `strings.Builder`. It is amortized linear. Repeated `+` or `Sprintf` is quadratic. The page's shape is `Fprintf` into `new(strings.Builder)`, then `String()`. It points at Go Tip 29.

### Constant strings

A constant multi-line literal uses backticks, not a chain of quoted lines and `\n`.

## Global state

Libraries should not force clients onto APIs that depend on global state. Do not export, as the API, package-level variables or functions that control behavior for every client. In this section "global" and "package-level state" mean the same thing.

If the feature has state, let the client construct an instance and pass it. The page says this matters for every author and matters most for infrastructure providers. The worked contrast is `sidecar.New` and `(*Registry).Register` passed in a config, against a package-level `Register` into a private map.

Migration is dependency passing: constructor parameters, function and method parameters, or struct fields. The page points at Go Tips on slimming clients, case-specific construction, time as a function or a field, identifying parameters, and dependency injection.

A global registry makes tests order-dependent. The page walks three tests: one assumes the production logger, the next registers a double, the third assumes the production logger again and silently sees the double. Default test order is sequential, so filters, `t.Parallel`, and sharding break.

Questions the page says do not have easy answers once state is global:

- Can one process hold two independent sets of plugins, for example two servers?
- Can a test replace one plugin with a double?
- Can tests keep instances, or the whole registry, hermetic?
- If two clients register the same name, which wins?
- How are errors handled? A panic or `log.Fatal` is not appropriate for every call site.
- Can the client check before it acts?
- At which startup stage is `Register` legal? `init`, before flags, and after `main` change how errors can be handled. An author who assumes "only during initialization" without requiring it may turn the API into a `Must` that aborts. Aborting is not appropriate for a general-purpose library function that may run at any stage.
- What if the client's concurrency needs and the designer's do not match?

The page points at Go Tips on enclosing package-level state, reducing parallel-test flakiness, and dependency injection, and at "look before you leap" versus "easier to ask forgiveness." It says global state has cascading effects on the health of the Google codebase and should be approached with extreme scrutiny. It then gives forms and litmus tests rather than a total ban.

### Major forms of package state APIs

Common problematic shapes:

- A top-level variable, exported or not. The page's example is `logger.Sinks`, documented as set at init and never again. Safety is the litmus tests, not the comment.
- A service locator. The pattern is not the problem. A global locator is.
- A registry of callbacks, such as a package-level slice appended to by `OnUnhealthy`.
- A thick-client singleton for a backend, storage, a data-access layer, or another system resource, often with extra reliability problems. The page's example is a `Client()` that lazily fills a package-level stub.

Many legacy Google APIs, and some of the Go standard library, configure themselves through globals. That contravention is not precedent. The page prefers designing the API properly now over a later redesign.

### Litmus tests

The forms above are unsafe when any of these are true:

- Functions that are otherwise independent, even written by different people in different directories, interact through the global when run in one program.
- Independent tests interact through it.
- Users will want to swap it in tests, especially for a stub, fake, spy, or mock.
- Users must reason about order: `init`, whether flags are parsed, and similar stages.

If those are avoided, the page allows a few limited safe cases, when any of the following is true:

- The state is logically constant.
- Observable behavior is stateless. A private cache is the example, if the caller cannot tell a hit from a miss.
- The state does not leak outside the program, such as into a sidecar or a file on a shared filesystem.
- There is no expectation of predictable behavior.

Sidecars are often not process-local. They are shared by several application processes and they talk to external distributed systems. The same stateless, idempotent, and local rules apply to the sidecar's own code.

The page's safe illustration is `image.RegisterFormat` and a typical decoder such as PNG. `image.Decode` calls do not interfere with each other, including across tests. The exception is `RegisterFormat` itself, which the following points limit. Replacing the PNG decoder with a double is extremely unlikely; the codebase prefers real objects here. A double becomes more likely if the decoder uses operating-system resources such as the network. Registration collisions are conceivable and probably rare. The decoders are stateless, idempotent, and pure.

### Providing a default instance

A simpler API that uses package-level state is not recommended, and it is acceptable when convenience is the goal, if the litmus tests hold and the following are true:

- Clients can still construct isolated instances, as in the instance-first guidance above.
- The global functions are a thin proxy over that API. The page's example is `http.Handle` calling `Handle` on `http.DefaultServeMux`.
- Only binary build targets use the global API. Libraries do not, except a library that is in the middle of a refactor toward dependency passing. An infrastructure library that other packages import must not depend on package-level state of the packages it imports. The page's shape for a shared sidecar is `cloudlogger.New` plus `Register(r *sidecar.Registry, l *Logger)`.
- The global API documents and enforces its invariants: when in the process lifetime it may be called, and whether it is safe for concurrent use. It also offers a way to reset the global state to a known-good default, so tests can.

The page again points at the Go Tips on enclosing package state and on dependency injection.

## Interfaces

Interfaces are easy to overuse. They are structural: a type satisfies one by having the methods, not by declaring it. The page sends the reader to the decisions document for a summary, then gives the practices below.

### Avoid unnecessary interfaces

The common mistake is declaring an interface before a real need.

- Do not confuse the idea with the keyword. A "service" or a "repository" does not by itself need `type Service interface`. Start with the behavior and the concrete type.
- Reuse an interface that already exists, especially a generated RPC client or server. Do not wrap generated RPC code in a new hand-written interface for abstraction or for tests. Use a real transport. The testing page is the contract for that test.
- Do not export a test double from the API that consumes the interface. Prefer a design that tests through the public API of the real implementation. Every exported type costs attention. Shipping the interface, the real type, and a double makes the reader learn three things instead of one.
- Export an interface so a double can be substituted only when there is a material need to substitute.
- When the real implementation is impractical in tests, test-specific configuration or a double is acceptable inside a dedicated package. The page's example of the package shape is `spannertest`.

Declare an interface when one of these is true:

- Several concrete types must be handled by the same logic, for example something that works with both `json.Encoder` and `gob.GobEncoder`. The consumer can define the interface.
- Two packages would otherwise import each other. The producer can define an interface to break the cycle. The page says to apply the package-size guidance carefully: an interface introduced to break a cycle is often a sign the packages are structured poorly.
- A concrete type has a large surface and this function needs one or two methods. The consumer may define the small interface.

### Interface ownership and visibility

Do not export an interface that exists only for control flow inside the package. Exporting it is a commitment to external callers.

The consumer usually owns the interface, not the package that implements it. The consumer lists only the methods it calls. The page cites the proverb that the bigger the interface, the weaker the abstraction, and Go Tip 78 on minimal interfaces.

The producer exports the interface in a few common cases:

- The interface is the product: a protocol many implementations must follow, with the behavior documented in one place (expected use, edge cases, concurrency). `io.Writer` and `hash.Hash` are the examples. A generated protobuf interface is the other prominent case. It does not abstract one behavior. It is the boundary that forces the server to match the `.proto` schema, a contract with clients.
- The interface would otherwise sit in a huge implementation package, so every client imports that world to name the type. A standalone package with no implementation avoids the extra symbols and the cycle. Generated protobuf code follows the same idea.
- Many packages would otherwise keep identical copies of something like `type Authorizer interface`. Go often prefers a little copying to a little dependency, but perfectly mirrored interfaces are their own maintenance cost. That cost is a reason for one definition.
- A cycle has to be broken. The designing section has the example.

### Designing effective interfaces

Keep interfaces small. A large one is harder to implement and harder to use well. Small ones compose.

Document an interface as the manual for the abstraction. Depth follows cognitive load, not the number of methods. `io.Writer` has one method and still needs a real contract. For a single-method interface, documentation on the type is usually enough: contract, edge cases, expected errors. For several methods, document each method. Consider documenting an unexported interface too. It is invisible to outsiders and becomes unexplained glue.

Prefer accepting interfaces and returning concrete types, so the caller can use the whole value and is not locked to one abstraction. The page cites Go Tip 49. Returning an interface is still idiomatic in the cases below.

- Encapsulation. An interface does not truly hide exported methods, because a type assert can reach them. It does limit the default surface and steer the caller. The usual example is `error`: almost never return a concrete `*MyCustomError`. The page's longer example is a `ThrottledReader` with an exported `Refill` that would let a caller break the limiter. `New` returns `io.Reader`. An internal `AggregateReader` may still call `Refill` to share a budget; the caller who only reads should not see that. Casting back to refill breaks the contract. Before hiding methods this way, ask whether calling them would actually break integrity or would make it impossible to change the provider later without a breaking change. If yes, returning an interface is justified. Do not encapsulate by habit.
- A function that picks among concrete types at run time has to return an interface. Command, chaining, factory, and strategy are the patterns named. `NewWriter(format string) io.Writer` is the factory sketch. A `Client` interface with `WithAuth(...) Client` and `Do` is the chaining sketch: `client.Do(req)` and `client.WithAuth("token").Do(req)` can swap implementations. These are guidelines, not rules. Do not force an interface when one concrete type can hold the variation. `database/sql` exports `DB`, not a `MySQLDB` / `OracleDB` interface pair.
- A concrete return type would import a package that already imports this one. Return an interface so the cycle breaks. The page's sketch: `plugin.New` cannot return `*app.Config` if `app` imports `plugin`. `plugin` instead returns its own small `Configurer` implemented by an unexported struct, and `app` calls that. The same package-size caution applies: a cycle is often a sign of packages that are too small to stand alone, and a consolidated package is often better.
