# Effective Go (Tier 3)

> **Tier 3** | Source: Effective Go (Go Authors, 2009) | Authority: working

## Summary

Effective Go is the community baseline for core Go: formatting, names, control flow, allocation, methods, interfaces, embedding, concurrency, and errors. It was written for Go's release in 2009 and is not actively updated. It does not cover generics, modules, or libraries added since. Later official docs and Google's normative style win on those topics. This page does not override SWEBOK KA4 (`wiki/tier1-sources/swebok-v4/ka04-construction.md`). `gofmt` wins over every style preference. Do not invent a column limit from the "wrap a long line" sentence.

Read the language spec, the Tour of Go, and How to Write Go Code first, as the document says. When a library package already demonstrates the approach, follow that package instead of inventing one.

## Key Concepts

### Formatting

Run `gofmt` (or `go fmt` on a package). If the layout looks wrong, change the program or report a `gofmt` bug. Do not work around the tool. Do not hand-align field comments. Indentation is tabs, which `gofmt` emits. The text says to use spaces only if you must; an agent runs `gofmt` rather than inserting spaces. There is no line length limit. If a line feels too long, the text says to wrap it and indent with an extra tab. That is not a column cap. Google's style guide, which is normative, prefers refactoring and forbids some splits; apply that guide when writing new Google-style code. Control structures are not parenthesized.

### Commentary

`//` is the normal comment. Block comments are mostly package comments, or they sit inside an expression, or they disable a span of code. A comment with no blank line before a top-level declaration is the doc comment. The fuller convention is "Go Doc Comments". The sentence shape (name, period) is stated on the code-review page, not in this capture.

### Names

Upper case exports. Package names are short, lower case, and one word: no underscores, no mixedCaps. The name is the directory's base name (`encoding/base64` is package `base64`). Do not repeat that name in exported identifiers (`bufio.Reader`, `ring.New`). Avoid `import .` except for tests that must live outside the package. A getter is `Owner`, not `GetOwner`. A setter, if needed, is `SetOwner`. One-method interfaces use an `-er` name. Do not reuse `Read`, `Write`, `Close`, `Flush`, or `String` unless the signature and meaning match. Use `String`, not `ToString`. Multiword names are MixedCaps, not snake case. This text lists no exemptions. The Google style guide exempts generated protobuf APIs and syscall-style OS constants; do not "fix" those names, and do not prefix any name with `_`.

### Semicolons and braces

The lexer inserts semicolons after a newline that follows an identifier, a literal, or `break`, `continue`, `fallthrough`, `return`, `++`, `--`, `)`, `}`. The opening brace of `if`, `for`, `switch`, and `select` stays on the same line. Idiomatic semicolons appear in `for` clauses and between statements on one line.

### Control flow

There is no `do` or `while`. Bodies are braced. `if` and `switch` may declare a variable in an init statement. If the body ends in `break`, `continue`, `goto`, or `return`, omit `else` and let the success path fall through down the page.

`:=` reuses a variable only when the declaration is in the same scope, the value is assignable, and at least one other name is new. A name that exists only in an outer scope is shadowed. Result and parameter names share the function body's scope.

`for` has the three C-like forms, and `range` over an array, slice, string, map, or channel. Use `_` for an unused range variable. Ranging a string yields runes; bad UTF-8 yields one byte and U+FFFD. `++` and `--` are statements. Step two indices with parallel assignment.

`switch` cases need not be constants. No expression means `switch true`. There is no automatic fallthrough; list alternatives in one case. `break` leaves the switch. A labeled `break` leaves a loop. A labeled `continue` applies only to a loop. A type switch `t := t.(type)` gives each case its own type; reusing the name is idiomatic.

### Functions, defer, new, and make

Return extra results instead of in-band sentinels or pointer out-parameters. `Write` returns a count and an error; a short write has `n != len(b)`. Named results are zeroed documentation. A bare `return` returns them. The text treats that as a good fit for a short function such as its `ReadFull`.

`defer` runs on the way out of the function, LIFO. Defer `Close` or `Unlock` next to the successful acquire. Arguments, including the receiver, are evaluated at the `defer` statement. `defer` is not block-scoped.

`new(T)` zeroes memory and returns `*T`. From Go 1.26 it also accepts a value expression, as in `new(int64(300))`. Make the zero value useful (`bytes.Buffer`, `sync.Mutex`). `make` is only for slices, maps, and channels and returns an initialized value, not a pointer. `new([]int)` is rarely useful. `make([]int, 10, 100)` sets length and capacity. Returning `&local` is safe. Unlabeled composite literals are positional and complete. Labeled ones may omit fields, which stay zero. `new(File)` and `&File{}` match.

### Slices, arrays, maps, append, printing

Arrays are values, and the length is part of the type. Pass slices, not arrays, unless a matrix-style dimension is the data. A slice shares its array. Element writes are visible to the caller. The header is copied, so a function that grows a slice returns the new slice. `len` and `cap` of nil are 0. Use built-in `append` and keep the result. Append a slice with `...`.

Two-dimensional data is an array of arrays or a slice of slices. Allocate rows separately if they can grow or shrink. One backing array is appropriate when they cannot.

Map keys must be comparable. Slices are not keys. Maps are references. A missing key reads as the zero value. Use comma-ok, or `_` plus a bool, to detect absence. `delete` of a missing key is safe. A set is often `map[K]bool`.

`fmt` numeric verbs do not take size or signedness flags. `%v`, `%+v`, `%#v`, `%q`, `%x`, and `%T` are the conversions this text describes. Map printing is sorted by key. A `String() string` method owns the default format. Do not `Sprintf` the receiver in a way that calls `String` again; convert to the underlying type. `%f` does not call `String`. Forward a variadic `...interface{}` with `v...`.

### Initialization and methods

Constants are compile-time numbers, runes, strings, or booleans. `iota` may be used in an expression that later names repeat. The text skips a value by assigning it to `_`. Variable initializers may run at run time. `init` runs after the package's variable initializers, which run after imports are initialized. A file may have several. Use it for checks that are not declarations. The text shows both `log.Fatal` and `panic` when required environment is missing; panic is reserved for a library that cannot start.

Value methods are callable on values and pointers. Pointer methods are callable only on pointers, with an automatic `&` when the value is addressable. Use a pointer receiver when the method must update the caller's header or value. The detailed receiver checklist is on the code-review page.

### Interfaces, blank identifier, embedding

Small interfaces live near the behavior they name. A type may implement several. Convert a defined type to its underlying type, or to a type such as `sort.IntSlice`, to reuse methods. A conversion that only changes a defined name does not copy. A type assertion panics if the type is wrong. Comma-ok does not: failure yields the zero value.

Export an interface and return it from the constructor only when the concrete type will never have extra exported methods (`hash.Hash32`, `cipher.Stream`). That is not permission to invent a producer-side interface for tests. The code-review page forbids that. `http.Handler` can be a struct, a named integer, a channel, or a function adapted with `HandlerFunc`. Protect shared handler state; the text points at `sync` and `atomic`.

`_` discards a value. It is not a prefix on a name. Never discard an error. An unused import or variable does not compile. A temporary `var _ = symbol` immediately after the imports, commented, is only for unfinished code and must be removed. `import _ "pkg"` is for side effects such as `net/http/pprof`'s registration. A compile-time interface check is `var _ json.Marshaler = (*RawMessage)(nil)`, and only when no other static conversion already checks it.

Embedding is not subclassing. Interfaces may embed interfaces. A struct embeds a type by listing it with no field name. Promoted methods keep the inner value as their receiver. The unqualified type name is the field name. An outer name hides a deeper one. A same-depth clash is an error unless the program never mentions the name.

### Concurrency

Share memory by communicating. Do not communicate by sharing memory. The text allows a mutex around an integer for a reference count. A goroutine is a concurrent call in the same address space. It exits silently when the function returns. Function literals are closures and must be invoked.

Channels are made with `make`. Buffer size defaults to 0. An unbuffered send waits for the receive. A buffered send waits only if the buffer is full. Receivers wait until there is a value. A buffered channel can cap concurrency. Do not start an unbounded goroutine per request and only then acquire the token. Either take the token before `go`, or run a fixed pool. The text says the closure form shares the loop variable on Go versions before 1.22. A reply channel carried on the request demultiplexes answers.

Concurrency is not parallelism. Do not hard-code a CPU count. `runtime.NumCPU` is the hardware count. `runtime.GOMAXPROCS(0)` is the user's current limit. A `select` with `default` does not block; the text uses that for a free-list that drops buffers when it is full.

### Errors, panic, recover

Return an `error`. Put origin in the string (`image: unknown format`). Rich types such as `os.PathError` (`Op`, `Path`, `Err`) are for callers who type-assert. This text compares with `==` (`io.EOF`, `syscall.ENOSPC`). It does not define `errors.Is` or `%w`. Do not treat it as the wrapping contract.

`panic` is for a state the program cannot continue from, or for impossible conditions. Libraries should not panic if they can keep running. `init` may panic when setup is impossible. `recover` works only when called directly from a deferred function. Use it to isolate a worker goroutine, or inside a package boundary that converts a local panic type into an `error` and re-panics anything else. Do not leak panics to clients. Deferred functions may set named results. This text does not provide a filter that re-panics the original value unchanged.

### Web server

The closing example is a small server: a flag for the address, `template.Must`, `http.HandlerFunc`, and `log.Fatal` on `ListenAndServe`'s error. `html/template` escapes the substituted value. The chart URL in the sample template is illustration, not an API to call.

## Agent Guidance

### Do

- Run `gofmt` and leave its layout alone.
- Keep MixedCaps names, same-line braces, and the success path unindented.
- Return errors and the `append` result. Defer cleanup next to acquisition.
- Use `make` for slices, maps, and channels. Design the zero value so `new` is enough when it can be.
- Pass channels or a fixed pool instead of sharing mutable state by default. Document goroutine exit when it is not obvious.
- Check every error. Use comma-ok for maps and type assertions that must not panic.

### Do Not

- Do not apply this page to generics, modules, or libraries it does not mention. Later docs win there.
- Do not override SWEBOK KA4, and do not override `gofmt` with a local layout.
- Do not enforce a line-length or function-length number. This text has no column cap.
- Do not put underscores in multiword names, and do not prefix a name with `_`. The blank identifier is a discard, not a prefix.
- Do not discard errors, copy a value whose methods are on the pointer, or panic across a package boundary.
- Do not export a concrete type that exists only as one interface, and do not invent a producer-side interface merely so a test can mock it.

## Checklist

- [ ] `gofmt` was applied and not worked around
- [ ] No column limit was introduced
- [ ] Exported names are MixedCaps; package name is one lower-case word and is not repeated
- [ ] Braces for `if`, `for`, `switch`, and `select` are on the opening line
- [ ] Errors are returned and checked; `defer` sits next to the acquire
- [ ] Slices, maps, and channels are made with `make`; grown slices keep `append`'s result
- [ ] Pointer versus value receivers match whether the method mutates the caller
- [ ] Goroutine lifetimes are obvious or documented; concurrency is bounded
- [ ] Panics are recovered only inside the package or a worker, and unexpected panics still propagate
- [ ] Generics, modules, and post-2009 library APIs were taken from later docs, not invented from this page

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/golang/idioms.md
- wiki/tier3-working/golang/concurrency.md
- wiki/tier3-working/golang/toolchain.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/golang-production/code-review-comments.md
- wiki/tier3-working/golang-production/google-style.md
- wiki/tier3-working/golang-production/google-style-guide.md

## Source

The Go Authors, "Effective Go", https://go.dev/doc/effective_go. Written for the 2009 release; not actively updated (issue 28782). © The Go Authors, BSD-3-Clause (https://go.dev/LICENSE). The article body did not repeat the license. Structured summary in `references/golang-production/effective-go.md`.
