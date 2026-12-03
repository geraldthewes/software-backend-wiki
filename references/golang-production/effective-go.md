# Effective Go

> Captured: 2026-12-03 from https://go.dev/doc/effective_go
> © The Go Authors. BSD-3-Clause (https://go.dev/LICENSE). The article body did not repeat the license. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/effective-go.md` from this summary.

This document was written for Go's release in 2009 and is not actively updated. It remains a guide for the core language. It does not cover generics, modules, or libraries added since. See issue 28782 and the release notes. Later official docs and Google's normative style win on those topics. The rules below are only what this text gives.

## Introduction

Go aims at simplicity, reliability, and efficiency for software at scale. A straight translation of C++ or Java is unlikely to be good Go. Learn the language's properties, idioms, and the conventions for naming, formatting, and program construction. This document augments the language specification, the Tour of Go, and How to Write Go Code, which the text says to read first.

### Examples

The standard library sources are examples of how to use the language, and many packages include runnable examples on go.dev. Look there before inventing an approach.

## Formatting

Formatting is contentious and the least consequential, so the machine does it. `gofmt` (also `go fmt`, which operates on a package rather than one file) emits standard indentation and alignment and reformats comments. If a layout looks wrong, rearrange the program or file a bug against `gofmt`. Do not work around it. Do not hand-align struct-field comments; `gofmt` lines up the columns. All standard-library code is `gofmt`'d.

Residual details the text still states:

- Indent with tabs. `gofmt` emits tabs. Use spaces only if you must.
- There is no line length limit. Do not worry about overflowing a punched card. If a line feels too long, wrap it and indent with an extra tab. That is not a column cap.
- Control structures (`if`, `for`, `switch`) have no parentheses. Operator precedence is shorter and clearer, so `x<<8 + y<<16` means what the spacing implies.

## Commentary

Both `/* */` and `//` exist. Line comments are the norm. Block comments appear mostly as package comments, and also inside an expression or to disable a large span of code. A comment immediately before a top-level declaration, with no blank line, is a doc comment and is the primary documentation for a package or command. The text points the rest at "Go Doc Comments". It does not, in this capture, spell the "start with the name" sentence rule; that rule is stated on the code-review page.

## Names

The first character's case is the export rule: upper case is visible outside the package.

### Package names

The package name is what callers type. Make it short, concise, and evocative: lower case, one word, no underscores and no mixedCaps. Prefer brevity. Do not worry about collisions in advance; the import path identifies the package, and the importer can rename locally. The package name is the base name of its directory: `encoding/base64` is imported as `"encoding/base64"` and named `base64`, not `encoding_base64` or `encodingBase64`.

Do not repeat the package name in exported identifiers. `bufio.Reader`, not `BufReader`. If the package exports one main type, the constructor is `New`, so clients see `ring.New`, not `NewRing`. `once.Do` is better than a long name. A doc comment often beats a longer name. Avoid `import .` except where tests must run outside the package they test.

### Getters

Go has no automatic getters or setters. Do not put `Get` on a getter. Unexported field `owner`, exported method `Owner`, setter `SetOwner` if one is needed.

### Interface names

A one-method interface is the method name plus an `-er` (or a similar agent noun): `Reader`, `Writer`, `Formatter`, `CloseNotifier`. `Read`, `Write`, `Close`, `Flush`, `String`, and similar names have canonical signatures and meanings. Do not use one of those names unless the signature and meaning match. If your method means the same thing as a well-known method, use that name and signature: `String`, not `ToString`.

### MixedCaps

Multiword names use `MixedCaps` or `mixedCaps`, not underscores. This capture lists no exemptions.

## Semicolons

The grammar uses semicolons, but the lexer inserts them. If the last token before a newline is an identifier (including words like `int` and `float64`), a basic literal, or one of `break`, `continue`, `fallthrough`, `return`, `++`, `--`, `)`, `}`, a semicolon is inserted. A semicolon may be omitted immediately before a closing brace, so `go func() { for { dst <- <-src } }()` needs none. Idiomatic source has semicolons only in `for` clauses and when several statements share a line.

Consequence: the opening brace of `if`, `for`, `switch`, or `select` stays on the same line. A newline before the brace inserts a semicolon.

```go
if i < f() {
    g()
}
```

Do not write the brace on the next line.

## Control structures

There is no `do` or `while`, only `for`. `switch` is more general. `if` and `switch` take an optional init statement, as `for` does. `break` and `continue` take an optional label. A type switch and `select` (a multiway communications multiplexer) are additional. There are no parentheses, and bodies are always braced.

### If

Braces are mandatory, so write a simple `if` on multiple lines, especially when the body is `return` or `break`. An init statement is common: `if err := file.Chmod(0664); err != nil`.

When the body does not flow into the next statement — it ends in `break`, `continue`, `goto`, or `return` — omit the `else`. Handle the error and return; let the success path run down the page. The text's `os.Open` then `Stat` example closes the file on the `Stat` error path because `defer` has not been introduced yet. Prefer the `defer` form once the resource is acquired (see Defer).

### Redeclaration and reassignment

`:=` may list a variable that already exists, and then it reassigns that variable, if all of these hold:

- The new declaration is in the same scope. If the name exists only in an outer scope, `:=` creates a new variable.
- The new value is assignable to the existing variable.
- At least one other name in the same `:=` is a new variable.

That is why a second `d, err := f.Stat()` reuses `err`. Parameter and result names have the same scope as the function body, even though they are written outside the braces.

### For

Three forms, and only the C-like form has semicolons: `for init; condition; post`, `for condition`, and `for { }`.

`range` iterates an array, slice, string, map, or a channel receive. Drop the second variable if you need only the key or index. Use `_` if you need only the value. On a string, `range` yields the starting byte index and a rune (one Unicode code point). A bad UTF-8 sequence consumes one byte and yields U+FFFD.

There is no comma operator, and `++` and `--` are statements, not expressions. To move two indices, use parallel assignment: `i, j = i+1, j-1`. Do not write `i++, j--` in the post clause.

The map example deletes the current key while ranging. The text presents that as ordinary.

### Switch

Cases need not be constants or integers. They are tried top to bottom. A `switch` with no expression switches on `true`, which is the idiomatic replacement for an `if` / `else if` chain. There is no automatic fallthrough. Put alternatives in one case as a comma-separated list. `break` leaves the `switch`. To leave a surrounding loop, label the loop and `break` that label. `continue` also takes a label, but only a loop label.

### Type switch

`switch t := t.(type)` uses a type assertion with the keyword `type`. The name declared there has the case's type in each clause. Reusing the outer name is idiomatic: each case is a new variable of that type. `%T` prints the dynamic type. A `default` handles the unexpected type.

## Functions

### Multiple return values

Use extra results instead of in-band sentinels such as `-1` for EOF, and instead of writing through a pointer to simulate a reference parameter. `os.File.Write` returns `(n int, err error)`: some bytes may have been written and `n != len(b)` when the error is set. The text's `nextInt` returns the parsed value and the next index rather than updating an out-parameter.

### Named result parameters

Result names are ordinary variables, initialized to the zero value. A bare `return` returns their current values. Names are optional documentation. The text presents `io.ReadFull` as a good use: the names `n` and `err` are documented, updated in the loop, and returned bare.

### Defer

`defer` runs the call immediately before the surrounding function returns, on every return path. Use it to unlock a mutex or close a file. Defer `Close` next to a successful `Open`, not at the bottom of the function.

Arguments, including the method receiver, are evaluated when the `defer` statement runs, not when the call runs. Deferred calls run LIFO, so deferring `fmt.Printf("%d ", i)` in a loop from 0 to 4 prints `4 3 2 1 0`. One defer site can therefore schedule many calls. `defer un(trace("a"))` runs `trace` immediately and defers `un` with the string `trace` returned. `defer` is function-scoped, not block-scoped. Panic and recover, below, are the other use.

In the file example, a non-EOF read error returns `("", err)` and `Close` still runs. EOF ends the loop and returns the accumulated string.

## Data

### Allocation with new

`new` and `make` do different jobs.

`new(T)` allocates zeroed storage and returns `*T`. It does not run a constructor. From Go 1.26, `new` also accepts a value expression: `new(int64(300))` allocates an `int64` set to 300 and returns its address.

Design types so the zero value is useful. `bytes.Buffer`'s zero value is an empty buffer ready to use. `sync.Mutex`'s zero value is unlocked, with no constructor and no `Init`. The property is transitive: a struct of those fields is ready to use after `new` or a `var` declaration.

### Constructors and composite literals

When the zero value is not enough, a constructor can use a composite literal. Returning the address of a local is fine; the storage outlives the function. `&File{fd, name, nil, 0}` allocates a fresh value. Unlabeled fields are positional and all must be present. Labeled fields may be in any order, and omitted fields are zero. `new(File)` and `&File{}` are the same. Composite literals also build arrays, slices, and maps, with indices or keys as labels.

### Allocation with make

`make(T, args)` is only for slices, maps, and channels. It returns an initialized `T`, not `*T`. Those types are descriptors that must be set up before use. A slice descriptor is pointer, length, and capacity; until then the slice is nil.

`make([]int, 10, 100)` allocates 100 ints and a slice of length 10 and capacity 100. Capacity may be omitted. `new([]int)` returns a pointer to a nil slice and is rarely useful. Do not `new` a slice and then `make` into it.

```go
var p *[]int = new([]int)       // *p == nil; rarely useful
v := make([]int, 100)           // idiomatic
```

`make` does not return a pointer. To get a pointer, `new` the pointed-to type or take an address explicitly.

### Arrays

Arrays are values. Assignment copies every element. A function receives a copy, not a pointer. The length is part of the type: `[10]int` and `[20]int` differ. A pointer to an array is legal and can avoid the copy, but it is not idiomatic. Use a slice.

### Slices

Slices are the usual sequence type, except where the dimension is part of the data (a matrix). A slice refers to an underlying array. Assigning a slice shares that array. A function that writes elements writes the caller's array. `Read` therefore takes `[]byte`, and the slice length is the maximum to read: `f.Read(buf[0:32])`.

Length may change up to `cap`. The slice header itself is passed by value, so a function that grows the slice must return the new header. `len` and `cap` of a nil slice are 0. The text's pre-builtin sketch reallocates to double what is needed, copies, and returns the slice. Built-in `append` is the operation to use; do not reimplement that sketch.

### Two-dimensional slices

Arrays and slices are one-dimensional. A 2D value is an array of arrays (`[3][3]float64`) or a slice of slices (`[][]byte`). Inner slices may have different lengths. Allocate each inner slice separately if rows may grow or shrink, so one row cannot overwrite the next. If sizes are fixed, one backing array sliced into rows is more efficient. The text sketches both and does not give a third method.

### Maps

A map associates keys with elements. Keys must support `==`: integers, floating-point and complex numbers, strings, pointers, interfaces whose dynamic type supports equality, structs, and arrays. Slices cannot be keys. Maps are references; a function that changes the map changes the caller's map.

A missing key yields the zero value of the element type. A set is `map[string]bool`: store `true`, test by indexing. To tell a missing key from a stored zero, use the comma-ok form: `seconds, ok := timeZone[tz]`. To test presence only, `_, present := timeZone[tz]`. `delete(m, key)` is safe if the key is already absent.

### Printing

`fmt.Printf`, `fmt.Fprintf`, and `fmt.Sprintf` take a format. `Print` / `Println` (and the `F` and `S` pairs) do not. `Println` inserts blanks and a newline. `Print` inserts a blank only when neither adjacent operand is a string. `Fprint` and friends write to an `io.Writer` (`os.Stdout`, `os.Stderr`).

Numeric formats such as `%d` do not take signedness or size flags. The argument's type decides. `%v` is the default conversion and can print arrays, slices, structs, and maps. For maps, `Printf` and friends sort keys lexicographically. `%+v` adds struct field names. `%#v` prints Go syntax. `%q` quotes a string or `[]byte` (and a rune or integer as a rune constant). `%#q` uses backquotes when it can. `%x` hex-encodes strings, byte arrays, byte slices, and integers; a space in the format (`% x`) puts spaces between bytes. `%T` prints the type.

A `String() string` method sets the default format. To format both `T` and `*T`, the receiver must be a value. The text's struct example uses a pointer receiver because that is more efficient and idiomatic for structs, and then only the pointer gets the method. `fmt` is reentrant, so `String` may call `Sprintf`. Do not let that call print the receiver as a string: it will call `String` forever. Convert to the underlying basic type first (`string(m)` for a defined string type). A non-string verb such as `%f` does not call `String`.

A final `...interface{}` (as in `Printf`) is a slice inside the function. Pass it on with `v...`; without `...` it is one slice argument. A variadic parameter may be a concrete type (`...int`). The text's `Min` illustration computes a starting upper bound with `int(^uint(0) >> 1)`. That expression is part of the illustration, not a separate rule.

### Append

`append` is built in because its element type is chosen by the caller. It appends elements and returns the slice, which the caller must keep, because the backing array may change. Append another slice with `y...`. Without `...`, a slice argument does not match the element type and the program does not compile.

## Initialization

Initialization can build complex values, and initialization order across packages is defined.

### Constants

Constants are compile-time, even inside a function. They are numbers, runes, strings, or booleans, and the expression must be constant. `1<<3` is constant. `math.Sin(math.Pi/4)` is not, because the call runs at run time.

`iota` builds enumerations. It may sit inside an expression, and a later name with no expression repeats the previous expression. The text's `ByteSize` block assigns the first `iota` to `_` so that value is ignored, then defines `KB` as `1 << (10 * iota)` and lists `MB` through `YB` with the expression repeated. A `String` method on `ByteSize` prints a unit suffix. The text says `YB` prints as `1.00YB` and `ByteSize(1e13)` prints as `9.09TB`. `Sprintf` with `%f` is safe inside that `String` because `%f` does not re-enter `String`.

### Variables

A variable initializer may be any run-time expression. The text groups `os.Getenv` results for `HOME`, `USER`, and `GOPATH` in one `var` block.

### The init function

Each file may define its own `init`, and a file may have several. `init` runs after every variable initializer in the package, and those run only after every imported package has been initialized. Use `init` for setup that is not a declaration, and to check or repair state before `main`. The text's example `log.Fatal`s when `USER` is empty, fills default `home` and `gopath`, and registers `flag.StringVar` for a `gopath` override. (The panic section shows a different init that panics when `USER` is empty. Both are in the text.)

## Methods

### Pointers vs. Values

Methods attach to any named type except a pointer or an interface. The receiver need not be a struct. To modify the caller's slice header, take a pointer receiver (`*ByteSlice`) and assign back through it. A pointer receiver whose method has `Write`'s signature makes `*ByteSlice` an `io.Writer`. Pass `&b` where an `io.Writer` is required, because the value type does not implement it. `bytes.Buffer` is the standard version of writing into a byte buffer.

Rule: value methods can be called on values and pointers. Pointer methods can be called only on pointers, because they can modify the receiver and a call on a copy would drop those writes. If the value is addressable, the compiler inserts `&` automatically, so `b.Write` becomes `(&b).Write`.

The code-review page has the longer receiver checklist. This section is the language rule.

## Interfaces and other types

### Interfaces

An interface is a set of methods: if a value can do this, it can be used here. One or two methods are common, named from the method (`io.Writer`). A type may implement several interfaces. `sort.Interface` is `Len() int`, `Less(i, j int) bool`, and `Swap(i, j int)`. The text's `Sequence` example implements those plus `String`, and `String` sorts a copy rather than the original. The copy's print loop is called out as O(N²) and then replaced in the next section.

### Conversions

A conversion between types that share an underlying type does not allocate a new value; it treats the existing value as the other type. Other conversions, such as integer to floating point, do create a new value. Converting `Sequence` to `[]int` lets `fmt.Sprint` do the printing, and it also avoids the `String` recursion problem. Converting to `sort.IntSlice` reuses `Sort` so `Sequence` does not itself implement `sort.Interface`. The idiom is: convert to the type whose methods you need.

### Interface conversions and type assertions

A type switch converts an interface value to the type of each case. Concrete cases and interface cases may be mixed (`string`, then a `Stringer` interface).

A single type uses a type assertion, `value.(typeName)`. The target must be the concrete type in the interface, or a second interface the value can be converted to. A failed assertion panics. The comma-ok form `str, ok := value.(string)` does not panic: on failure `ok` is false and `str` is the zero value. An `if` / `else if` chain of comma-ok assertions is the one-case equivalent of the type switch.

### Generality

If a type exists only to implement an interface and will never have exported methods beyond that interface, do not export the type. Exporting the interface says there is no extra behavior, and the method docs live once. The constructor returns the interface. `crc32.NewIEEE` and `adler32.New` both return `hash.Hash32`, so swapping the algorithm is a constructor change. `crypto/cipher.Block` is a block cipher (`BlockSize`, `Encrypt`, `Decrypt`). `Stream` is `XORKeyStream`. `NewCTR(block Block, iv []byte) Stream` builds a counter-mode stream from any `Block`. Callers that hold only a `Stream` do not notice a change of mode. The `iv` length must equal the block size, as the doc comment in the text says.

This is not the code-review rule about mocking. That rule says not to invent an interface on the producer side so tests can mock it. This section is about a type whose whole public behavior is one interface.

### Interfaces and methods

Almost any named type can have methods, so almost any named type can satisfy an interface. `http.Handler` is `ServeHTTP(ResponseWriter, *Request)`. `ResponseWriter` includes `Write`, so it is an `io.Writer`. `Request` is a struct.

The text builds handlers from a struct, a named integer (pointer receiver so the increment is visible), a channel of `*http.Request` (it says the channel should probably be buffered), and a function. A real counter must protect `n` from concurrent access; the text points at `sync` and `atomic` and does not show the lock.

`http.HandlerFunc` is `func(ResponseWriter, *Request)` with a `ServeHTTP` method that calls the function. A function with that signature converts to `HandlerFunc` and can be registered: `http.Handle("/args", http.HandlerFunc(ArgServer))`.

## The blank identifier

`_` may be assigned or declared with any value of any type, and the value is discarded. It is a write-only placeholder, not a name prefix.

### The blank identifier in multiple assignment

Use `_` when one result is unused, including in `range`. Keep the error and discard the other result when only the error matters: `if _, err := os.Stat(path); os.IsNotExist(err)`. Discarding the error with `_` is bad practice. The text's counterexample, `fi, _ := os.Stat(path)` then `fi.IsDir()`, crashes when the path does not exist. Always check error results.

### Unused imports and variables

An unused import or variable is a compile error. Unused imports bloat the build and slow compilation. An initialized unused variable is wasted work and may be a bug. While a program is unfinished, the blank identifier can silence that: after the imports, `var _ = fmt.Printf` and `var _ io.Reader`, each commented as temporary, and `_ = fd` on the unused variable. Put those global declarations immediately after the imports, with comments, and delete them later. They mark work in progress, not a finished style.

### Import for side effect

A finished program should use or remove a normal import. To import only for side effects, use `import _ "net/http/pprof"`. The blank name makes the intent obvious: the package's `init` runs (pprof registers handlers) and the file cannot refer to the package by name. If it had a name and the name were unused, the compiler would reject the file.

### Interface checks

A type implements an interface by having the methods. It does not declare the interface. Most conversions are checked at compile time (passing `*os.File` where an `io.Reader` is required). Some checks are dynamic: `encoding/json` type-asserts `json.Marshaler` and, if it succeeds, calls the custom marshaler.

To ask whether a value implements an interface without using the result, assert and discard: `if _, ok := val.(json.Marshaler); ok`.

To force a compile-time check when no static conversion already exists, assign a converted nil pointer to the interface with a blank:

`var _ json.Marshaler = (*RawMessage)(nil)`

If `Marshaler` changes, the package stops compiling. Do this only when nothing else in the package already forces the check. Do not write one for every implementation.

## Embedding

Go has no type-driven subclassing. Embedding borrows an implementation inside a struct or an interface.

Interface embedding lists other interfaces and no field names. `io.ReadWriter` embeds `Reader` and `Writer`. Only interfaces may be embedded in interfaces. The result is the union of the methods.

Struct embedding lists types without field names. `bufio.ReadWriter` embeds `*Reader` and `*Writer`. Those pointers must be initialized before use. Promoted methods satisfy `io.Reader`, `io.Writer`, and `io.ReadWriter` without hand-written forwarders. The receiver of a promoted method is the inner value, not the outer struct. That is the difference from subclassing.

The inner type's name, without the package, is the field name (`job.Logger` for an embedded `*log.Logger`). An outer method may call the inner method to wrap it. Initialize embedded fields with an ordinary composite literal.

Name conflicts: an outer field or method `X` hides an `X` nested deeper. The same name at the same depth is usually an error. It is allowed if the duplicate name is never mentioned outside the type definition, so a newly added field in an embedded type does not break a program that never mentions it.

## Concurrency

### Share by communicating

Do not communicate by sharing memory. Share memory by communicating. Pass values on channels so that only one goroutine holds a value at a time. The text says this can be taken too far: a reference count may be better as a mutex around an integer. As a high-level approach, channels make the program easier to get right. The model is CSP, and also a type-safe generalization of Unix pipes. Two single-threaded programs need no synchronization until they communicate, and the communication is the synchronization.

### Goroutines

A goroutine is a function running concurrently in the same address space. It is lightweight: little more than a stack, starting small and growing by heap allocation. Goroutines are multiplexed onto OS threads, so one blocked on I/O does not stop the others. `go list.Sort()` runs the call and does not wait; when the call returns, the goroutine exits silently. A function literal used with `go` must be called (`()`). Function literals are closures: captured variables live as long as the closure does. The examples that do not signal completion are incomplete without a channel.

### Channels

`make` allocates a channel. The optional integer is the buffer size. The default is 0, an unbuffered synchronous channel. `make(chan int)` and `make(chan int, 0)` are both unbuffered. `make(chan *os.File, 100)` is buffered.

An unbuffered send exchanges a value and synchronizes: the sender blocks until the receiver has taken it. A buffered sender blocks only until the value is copied into the buffer, or until a receiver drains a full buffer. A receiver always blocks until there is a value.

A buffered channel can act as a semaphore. The text's first `Serve` starts a goroutine per request, and `handle` sends on `sem` before `process` and receives after. Once `MaxOutstanding` handlers are inside `process`, further sends block. That first design can still create unlimited goroutines if requests arrive faster than they finish. Gate creation: receive a token before `go`, and release it inside the goroutine. The text notes that before Go 1.22 that closure form is buggy because the loop variable is shared across goroutines, and points at the Go wiki for details. It does not spell the fix here.

The other design starts a fixed number of handler goroutines, each ranging the request channel, and `Serve` blocks on a `quit` channel. The number of goroutines caps concurrent `process` calls.

### Channels of channels

Channels are first-class values. A request can carry the channel on which to send the reply, so each client has its own answer path. The text's `Request` has `args`, a function, and `resultChan`. The handler sends `req.f(req.args)` on `req.resultChan`. The text calls this a framework for a rate-limited parallel non-blocking RPC system, with no mutex, and says more would be required to make it realistic.

### Parallelization

Independent pieces of a calculation can run together, with a channel signaling completion. The text launches one goroutine per CPU, then drains that many signals. Buffering the signal channel is optional but sensible. The illustration uses `const numCPU = 4`, then says not to hard-code that: `runtime.NumCPU` is the number of hardware cores, and `runtime.GOMAXPROCS` reports or sets how many cores user code may run at once. It defaults to `NumCPU`, and a shell variable or a positive argument overrides it. Zero only queries. To honor the user's limit, use `runtime.GOMAXPROCS(0)`.

Concurrency (independent components) is not parallelism (using many CPUs for speed). Go is a concurrent language, not a parallel one, and not every parallel problem fits. The text points at a blog post for the distinction and does not restate that post.

### A leaky buffer

A buffered channel plus `select` can express a free list without extra machinery. The client `select`s a receive from `freeList` and, in `default`, allocates. The server processes the buffer and `select`s a send back to `freeList`; `default` drops the buffer for the garbage collector when the free list is full. `default` runs when no other case is ready, so these `select`s do not block. The text calls the result a leaky-bucket free list.

## Errors

Return an `error` beside the normal result. `os.Open` returns a nil `*os.File` and an error, not only a nil pointer. `error` is the interface with `Error() string`. A concrete type may carry more. `os.PathError` has `Op`, `Path`, and `Err`, and its `Error` string looks like `open /etc/passwx: no such file or directory`. When feasible, the string should name its origin, as in `image: unknown format`.

Callers that need the details use a type switch or a type assertion. The text retries `os.Create` when the error is a `*os.PathError` whose `Err` is `syscall.ENOSPC`, after deleting temp files. A failed assertion leaves `ok` false and the result nil. This capture compares errors with `==` (`io.EOF`, `syscall.ENOSPC`). It does not document `errors.Is`, `errors.As`, or `%w`. Those belong to later libraries.

### Panic

The normal report is an `error` result. `panic` is for a condition the program cannot continue from. It takes one argument of any type, often a string, printed as the program stops. It is also how the text signals an impossible state, such as a numerical loop that does not converge. Library functions should avoid `panic`. If the problem can be masked or worked around, keep running rather than taking down the process. A possible exception is `init`, if the library truly cannot set itself up: the text panics when `$USER` is empty.

### Recover

`panic`, including a run-time panic such as a slice bounds error or a failed type assertion, stops the function and unwinds the goroutine, running deferred calls. If it reaches the top of the goroutine, the program dies. `recover` stops the unwind and returns the value passed to `panic`. It is useful only inside a deferred function. Called any other way, it returns nil, so a deferred function may call library code that itself uses `panic` and `recover` before it calls `recover`.

One use is to log a failed worker and let that goroutine exit without killing the others: `defer` a function that `recover`s and logs. `recover` fully handles the panic; the deferred function need not do more.

The other use stays inside a package. The text's idealized `regexp` parser panics with a local `Error` type and `Compile` recovers. The deferred function sets the named `regexp` result to nil and type-asserts the panic value to `Error`. If the value is not an `Error`, the assertion panics again and the unwind continues, so an unexpected fault (an index error) is not swallowed. `Parse` turns internal panics into `error` values and does not expose panics to its client. Follow that boundary.

A deferred function may assign named results. The simple re-panic changes the panic value when the failure was unexpected, but the text says the crash report shows both the original and the new failure. Suppressing the new value and re-panicking the original is left as an exercise. This summary does not invent that filter.

## A web server

The closing program is a small HTTP server, not a library API to copy into production calls. A flag sets the listen address. `template.Must` parses an `html/template`. `main` parses flags, registers `QR` with `http.HandlerFunc`, and checks `http.ListenAndServe`'s error with `log.Fatal`. `QR` runs the template on the form value `s`. `html/template` escapes data so the text is safe to display. `{{if .}}` ... `{{end}}` runs only when the current value (dot) is non-empty. `{{.}}` inserts that value. The chart-service URL inside the template is part of the illustration. The text points at the template package docs for the rest.
