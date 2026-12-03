# Practical Go

> Captured: 2026-12-03 from https://dave.cheney.net/practical-go/presentations/qcon-china.html
> The fetched page states no license. Treat the text as all rights reserved. The captured text states no publication date.
> Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/practical-go.md` from this summary.

Dave Cheney, Practical Go, the QCon China presentation page. He frames it as a workshop document, not a slide deck, and says the latest version lives at that URL. Advice below is his unless a later paragraph says a higher-priority source wins. SWEBOK KA4 wins. Official Go docs win. Google's style guide is canonical and Google's style decisions are normative. Google's best practices are not normative, but his package-size advice loses where it conflicts with the package-size section of those best practices, because this wiki was told to apply that comparison. Do not invent a further conflict.

He says the suggestions before the API section are how he tries to write Go and that he will not push them hard in review. He says he is less forgiving about public API shape, because the earlier items can change without breaking callers and the API cannot.

## 1. Guiding principles

He defines the goal with a line he attributes to Russ Cox: software engineering is what happens to programming when you add time and other programmers. He refuses to rank his own seniority as authority. The three principles he names are simplicity, readability, and productivity. He explicitly does not put performance or concurrency in that list. They matter, and he says they matter less than the three.

Simplicity. He quotes Dijkstra ("Simplicity is prerequisite for reliability") and Hoare (a design that is obviously free of deficiencies, versus one so complicated that the deficiencies are not obvious). Complexity is code you cannot change because you do not understand the other part. He calls simplicity the highest goal of Go.

Readability. He quotes Mark Reinhold and Abelson and Sussman (programs are written for people to read). Code is read many more times than it is written. If a program more than one person will maintain cannot be understood, it will be rewritten. A program only you will ever run is outside this advice.

Productivity. He quotes Sandi Metz: design arranges code to work today and to stay changeable. Productivity, for him, is time spent on useful work rather than on tools or on a codebase you cannot navigate. He treats fast compilation, `gofmt` as a single dialect, and the absence of days lost to compile errors and build scripts as the language scaling to a team. Reading is placed above writing.

## 2. Identifiers

Poor naming is a symptom of poor design. Go's syntax is small, so names carry more of the readability.

### 2.1. Choose identifiers for clarity, not brevity

He quotes Ukiah Smith: what you can do in one line you should do in three. Do not optimize for the shortest source or the fewest lines. A name is concise when it wastes no space, descriptive, and predictable. In this section he says a name describes the application of a variable or constant, not its contents; the result of a function or the behavior of a method, not the implementation; and the purpose of a package, not its contents. You should be able to infer use from the name, partly by following tradition. He calls that what "idiomatic" means. Section 2.2 then says constants should describe the value they hold, not how that value is used. Both sentences are his. They are not collapsed into one rule here.

### 2.2. Identifier length

He cites Rob Pike: the right length, not a short length. He cites Andrew Gerrand: a longer name signals higher importance, and the greater the distance between declaration and use, the longer the name should be. His guidelines:

- A short name is enough when the declaration and the last use are close.
- A long name has to earn its length. A bureaucratic name has a low signal-to-noise ratio.
- Do not put the type's name inside the variable's name.
- A constant names the value it holds, not the use of that value.
- Prefer a single letter for loops and branches, a single word for parameters and results, and more than one word for functions and package-level declarations.
- Prefer a single word for methods, interfaces, and packages. The package name is already part of the caller's name.

His `AverageAge` example uses `p` for the person in a two-line loop, and `people`, `sum`, and `count` for names that live for the whole function. He would not shorten `sum` to `s` if that made every name equally important, and he would not name the slice `p` and the element `person`. Use a blank line the way you use a paragraph. In that function the three paragraphs are the empty-input guard, the accumulation, and the division.

Context is the point, and he calls the length advice a principle rather than a rule. `i` and `index` are not different when both live only in a small loop. In an SNMP `Fetch`, shortening `oid` to `o` and `index` to `i` is worse, because those words are the domain's words. Do not mix a long formal and a short formal in the same parameter list.

This length advice is his. It was compared with the Go blog on package names and with Google's package-size section. No conflict with either text was found. The blog's "short and clear" package names, and its warning not to repeat the package name in the contents, point the same way as his "single word, and the package name is part of the call." Google's package-size section does not discuss identifier length. The advice does not override Google's normative naming (MixedCaps, no underscores, names that are not repetitive and that respect context). It does not forbid a longer name when the distance or the domain needs it.

### 2.3. Don't name your variables for their types

Do not suffix a variable with its type (`usersMap`). The type is already in the declaration, and the suffix does not distinguish `usersMap` from `companiesMap`. If `users` is unclear, `usersMap` is unclear too. A parameter named `config` of type `*Config` is the same redundancy. Prefer `conf`, or `c` when the name is short-lived. Two configs in scope should be `original` and `updated`, not `conf1` and `conf2`.

Do not let a package name take a good variable name. `context.Context` means the variable cannot be called `context`. The local name is `ctx`.

### 2.4. Use a consistent naming style

The same role keeps the same name. A `*sql.DB` is `db` at every parameter, not `d`, `dbase`, `DB`, and `database` in turn. A reader who sees `db` should already know the type. Use one receiver name for every method on a type. He notes that the short receiver is at odds with the longer-name advice, and that it is settled style anyway, like camel case rather than snake case. Receivers are one letter, or an acronym taken from the type. If the receiver collides with a parameter, lengthen the parameter and keep that longer name everywhere.

Letters he treats as conventional: `i`, `j`, and `k` for loop indexes; `n` for a count or accumulator; `v` for a value in an encoding function; `k` for a map key; `s` for a string. Keep `i` and `j` for loops so the reader knows a loop is nearby. If you run out of `i`, `j`, and `k`, split the function.

### 2.5. Use a consistent declaration style

He lists six forms (`var x int = 1`, `var x = 1`, a split declare-and-assign, a conversion, and `:=`) and calls the variety a mistake that is too late to fix. His own style:

- Declare without an initializer with `var`. That includes a value you will fill in later. `var` means the zero value was chosen on purpose. Package-level declarations already have to use `var`. He says he will argue later that you should not have package-level variables at all (section 4.5).
- Declare and initialize with `:=`, so the reader can see the initialization was deliberate.
- Do not write `var players int = 0` when `0` is the zero value. Write `var players int`.
- `var things = nil` is illegal because `nil` has no type. `var things []Thing` is the nil slice. `things := make([]Thing, 0)` is an explicit empty slice, and it should look explicit because it is not the zero value.
- Prefer `var thing Thing` and pass `&thing` over `new(Thing)` or `&Thing{}` when the value is supposed to be zero. He says `new` and `&Thing{}` are the same allocation and that some programmers dislike having both.
- Exception: two related numbers may be clearer as `min, max := 0, 1000` than as `var min int` next to `max := 1000`.
- A tricky declaration should look tricky. `var length uint32 = 0x80` keeps the type visible when a library demands `uint32`. Breaking his usual `:=` rule is the signal that something unusual is going on.

### 2.6. Be a team player

Follow the local style. A style change in the middle of a file is harder to maintain than a style you dislike. If the code passes `gofmt`, it is usually not worth blocking a review. Do not mix a repository-wide rename into another change. A bisect should not have to step through the rename.

## 3. Comments

He quotes *The Pragmatic Programmer*: good code has lots of comments, bad code requires lots of comments. Each comment should do only one of three jobs: what the thing does, how it does it, or why it is the way it is. What belongs on public symbols. How belongs inside a method. Why explains an external constraint that the code cannot show, and it does not replace what or how. His example is a zero `HealthyPanicThreshold` whose comment says the zero disables the behavior.

### 3.1. Comments on variables and constants

The name describes the purpose. The comment describes the contents, not the purpose: where the value came from, not where it will be used. His example is `const randomNumber = 6 // determined from an unbiased die`. HTTP status constants comment the RFC section, not the call sites. For a variable with no initializer, the comment should say who is responsible for setting it.

If the better name is sitting in the comment, use the name and delete the comment. He attributes that tip to Kate Gregory. `// registry of SQL drivers` above `registry` becomes `sqlDrivers` with no comment.

### 3.2. Always document public symbols

`godoc` is the documentation. Comment every exported variable, constant, function, and method. He attributes two sentences to the Google style guide: any public function that is not both obvious and short must be commented, and any function in a library must be commented regardless of length or complexity. He shows `ioutil.ReadAll` as the shape of a useful comment.

Those two sentences are his citation. They do not match the current Google style decision, which is normative: every top-level exported name must have a doc comment, and so should unexported types or functions whose behavior is not obvious. Doc comments are full sentences and begin with the name being described. His "obvious and short, so no comment" exception loses to that decision. Do not skip an exported doc comment because this talk allowed it.

His own exception is a method comment that only says the method implements an interface (`// Read implements the io.Reader interface`). He says that comment tells the reader to look elsewhere, and he would delete it. He shows `io.LimitedReader` and `LimitedReader.Read`, where the constructor and the type are documented and the method is not, and says the method is still clearly an `io.Reader`. Deleting a comment that only names the interface is fine. Omitting a real doc comment on an exported method is not, because Google's decision requires one. The comment has to say what the method does.

Write the comment before the function. If the comment is hard to write, the function will be hard to understand.

Do not comment bad code. Rewrite it, or file the debt. He says a known amount of debt is acceptable. The standard-library habit he describes is `// TODO(dfc)` plus the problem. The username is not a promise to fix it. Other projects use a date or an issue number.

Do not comment a block that is unrelated to the rest of the function. Extract it. He quotes Steve McConnell to that effect. Smaller functions are easier to test, and the new name may be enough documentation.

## 4. Package design

He quotes Dave Thomas: shy modules that reveal nothing unnecessary and do not depend on another module's implementation. A package is its own small program. Callers depend on behavior, not on how the exported API is implemented. Low source-level coupling is the goal. A change that forces a stop-the-world edit across the tree caps how fast the codebase can move.

### 4.1. A good package starts with its name

The name is a one-word description of what the package does. Ask what service it provides, not which types it holds. "It lets you speak HTTP" is his example of a good answer. "It provides the X type" is not. Name the package for what it provides, not for what it contains.

Good package names should be unique inside the project. If two packages need the same name, either the name is too generic or the packages overlap and should be reviewed or merged.

That uniqueness rule is his, and it loses to the Go blog on package names. The blog says packages in different directories may share a name (`runtime/pprof` and `net/http/pprof`), that client code tells them apart by import path, and that a local rename follows the same rules as package names. The blog also says packages that are often imported together should have different names, and that a package should not take the name of a popular standard package such as `io` or `http`. Do not merge or rename solely because the same last element appears in two directories. Do still avoid a collision between packages that are imported together.

### 4.2. Avoid package names like base, common, or util

`utils` and `helpers` appear when a deep tree extracts functions to break an import cycle. The name then describes the cycle break, not a purpose. His fix is to move the helpers to their callers, and to accept duplication, which he supports with a line from Sandi Metz that a little duplication is cheaper than the wrong abstraction. Where the helpers are used in many places, he prefers several single-purpose packages over one monolithic util package. That part agrees with the Go blog, which says to break up `util`, `common`, and `misc`, and with Google's rejection of uninformative names such as `util` and `helper`.

He adds a tip to use plurals for utility packages, with `strings` as the example. Uber's guide says package names are not plural (`net/url`, not `net/urls`). The Go blog does not ban plurals. Neither Tier 3 tip outranks the blog. Do not rename a package to satisfy either one.

`base` and `common` often hold the overlap of two implementations, or types shared by a client and a server. His fix is fewer packages: put the client, the server, and the common code in one package named for the job. `net/http` is his example. It has `client.go`, `server.go`, and `transport.go`, not `client` and `server` subpackages.

The identifier's name includes the package name. `Get` in `net/http` is `http.Get`. `Reader` in `strings` is `strings.Reader`. `Error` in `net` reads as a network error.

### 4.3. Return early rather than nesting deeply

Go does not use exceptions, so there is no reason to indent the success path to make room for a handler. Keep the success path going down the page. He credits Mat Ryer for the name "line of sight." Use a guard clause. His comparison is `bytes.Buffer.UnreadRune`: the error returns immediately, and the rest of the function assumes the precondition. The nested form hides `return nil` inside the success branch and puts the error return at the bottom, where the reader has to match braces. He says Go prefers the guard.

### 4.4. Make the zero value useful

A variable with no initializer is zeroed. Numbers are `0`, and pointers, slices, maps, and channels are `nil`. `sync.Mutex` is written so the zero value is a valid unlocked mutex. `bytes.Buffer` can be declared and written to immediately. A nil slice can be `append`ed to. `var s []Thing` is not the same value as `[]Thing{}` or `make([]Thing, 0)`. He shows `reflect.DeepEqual` of those two slices printing false. A nil pointer may still have methods. His `Config.Path` returns a default when the receiver is nil. That is his illustration of a useful zero, not a requirement to make every pointer method nil-safe.

### 4.5. Avoid package-level state

Loose coupling means a change in one package is unlikely to affect a package that does not import it. His two tools are interfaces that describe the behavior a function needs, and no global state. An exported package variable is visible to every importer at any time. A mutable global is an invisible parameter. Any function that depends on its type breaks if the type changes, and any function that depends on its value breaks if some other code writes it. Move the data onto the struct that needs it, and use an interface between behavior and implementation.

## 5. Project structure

A project here is usually one git repository. He expects "module" and "project" to be used interchangeably. A project, like a package, should have one purpose. A library that parses XML should not also be a logger. Combining purposes produces the common library he wants to avoid. He says a `common` repo becomes coupled to its largest consumer, so a fix cannot be back-ported without upgrading both and taking unrelated API breaks with them.

An application, such as a web service or a Kubernetes controller, may contain one or more `main` packages. His controller has a single `cmd/contour` package that is both the in-cluster server and a debug client.

### 5.1. Consider fewer, larger packages

He sees programmers who are new to Go create too many packages. Go has no `protected`, `friend`, or default access. Exported or not is the whole mechanism, so an identifier that is exported is visible to every other package. His advice, which he says he repeats in review: prefer fewer, larger packages. The default should be not to create a new package. Creating one too early makes too many types public and produces a wide, shallow API. Every package except `cmd/` and `internal/` should contain Go source. His rule of thumb for people coming from Java or C#: a Java package corresponds to one `.go` file, and a Go package corresponds to a Maven module or a .NET assembly.

Record that as his advice. It loses where it conflicts with Google's package-size guidance. That section says a single package for the whole project is likely too large, and that a conceptually distinct idea should get its own small package so the package name and the type name form a meaningful identifier (`bytes.Buffer`, `ring.New`). It also says to combine packages when a caller would have to import both to use either, and it uses `net/http` as an example of a large package split across files (`client.go`, `server.go`, `cookie.go`), not as an example of one package per type. His `net/http` argument for keeping a coupled client, server, and transport together does not conflict with that. His default of "do not create a new package," and the Java-package-equals-one-file rule of thumb, do conflict when they would block a small cohesive package or would put an entire project in one package. In that conflict he loses. Do not refuse a new package whose clients can use it on its own.

The Go blog does not forbid a large cohesive package. It forbids a grab-bag (`util`, `common`, `misc`, and a single `api`, `types`, or `interfaces` package for every API). His section 4.2 already agrees with breaking those up. Do not read the blog as a ban on `net/http`-sized packages, and do not read his "fewer, larger" line as permission to keep a grab-bag.

Arrange files by what they provide. Start with one file named after the directory (`http.go` in package `http`). Split when responsibilities diverge: messages, client, server. If two files have the same imports, consider merging them, or move the code that causes the import difference. Different files own different areas of the package. Prefer nouns for file names. He says the compiler compiles packages in parallel and functions inside a package in parallel, so moving code between files in one package should not change compile time.

Prefer internal tests (`package http2` in `http2_test.go`) so a unit test can reach unexported functions without an external-test wrapper. Put `Example` functions in an external test package so `godoc` shows the package prefix and the example can be copied. No conflict with Google's decisions was read. Those decisions allow a `pkg_test` package. They do not require one.

Package directories are not parent packages. `net/http` is not a child of `net`. The `go` tool gives the hierarchy no meaning except for `internal`. An intermediate directory with no `.go` files is a sign the tree was over-taxonomized. He says to resist taxonomy, with `internal` as the exception.

`internal` is a directory name, not a package name. The `go` tool allows an import of a package under `internal` only from the tree rooted at the parent of that `internal` directory. His example: `.../a/b/c/internal/d/e/f` may be imported only by code under `.../a/b/c`, not by `.../a/b/g` and not by another repository. Use it for functions that other packages in the project need and that are not part of the project's public API.

### 5.2. Keep package main small

`main.main` is a singleton, including under test. Code it calls tends to assume it runs once, from `main` or from `init`. That is hard to test. Move the business logic out of `main` and, if you can, out of `package main`. `main` should parse flags, open databases and loggers, and hand off to a high-level object.

## 6. API design

He says this is the part he will push in review. The public API is expensive to change later.

### 6.1. Design APIs that are hard to misuse

He quotes Josh Bloch: easy to use, hard to misuse. If the simple case looks complicated, a genuinely complicated call will not stand out.

Be wary of two or more parameters of the same type. `Max(a, b int)` is commutative, so the order does not matter. `CopyFile(to, from string)` is not, and a reviewer cannot see a swapped pair without the docs. His mitigation is a small type that makes the direction obvious (`Source.CopyTo`) and that can be the only exported entry, with `CopyFile` unexported behind it. Multiple parameters of the same type are hard to use correctly.

### 6.2. Design APIs for their default use case

He points at his earlier talk and article on functional options. The caller should not have to pass values they do not care about.

Discourage `nil` as a parameter. `http.ListenAndServe` documents that a nil handler means `DefaultServeMux`, so `nil` and `http.DefaultServeMux` are two spellings of one behavior. He says that nil behavior spreads to `Serve`, and that `Serve(nil, nil)` panics. Do not mix a parameter that may be nil with a parameter that must not be nil in the same signature. Passing `DefaultServeMux` explicitly is not longer in any way that matters. He asks whether saving a line was worth the confusion. Clear is better than concise. Do not add a public parameter that exists only so tests can vary it. Wrap that knob. Tests can use a test-scoped helper.

Prefer a variadic parameter to a `[]T` when the caller usually has one element and would otherwise have to box it, and when an empty or nil slice would be a legal call you then have to test. His `anyPositive(values ...int)` can be called with no arguments and then returns false, which he does not want. Require one value and variadic the rest:

```go
func anyPositive(first int, rest ...int) bool
```

The name in the talk is spelled `anyPostive` in one comment and `anyPositive` on the function. The constraint is the part to keep: the compiler rejects a call with no arguments.

### 6.3. Let functions define the behavior they require

`Save(f *os.File, doc *Document)` cannot write to the network, is awkward to test because it touches the disk, and exposes directory and symlink methods the function does not need. Narrow the parameter to the behavior `Save` actually uses. He walks the same function from `*os.File` to `io.ReadWriteCloser`, then to `io.WriteCloser`, then to `io.Writer`. `ReadWriteCloser` still offers `Read`, which a function that only writes should not have. `WriteCloser` raises the question of who calls `Close`, and the caller may want to write more after `Save` returns. `io.Writer` leaves closing to the caller and accepts any writable destination. He calls that the interface-segregation principle: the requirement is more specific, and the set of usable types is larger.

## 7. Error handling

He points at two blog posts, "Inspecting errors" (2014-12-24) and "Constant errors" (2016-04-07), and says he will not repeat an earlier session. He names two topics.

### 7.1. Eliminate error handling by eliminating errors

This does not mean delete the check. It means change the code so the expected case is not an error the caller has to interpret. He credits John Ousterhout, *A Philosophy of Software Design*, chapter "Define Errors Out of Existence."

Counting lines. A loop on `bufio.Reader.ReadString` increments before checking the error, because a missing final newline returns an error together with the data, and then it has to treat `io.EOF` as success and anything else as failure. He says the logic still has a bug and does not identify it. The rewrite uses `bufio.Scanner`. `Scan` returns true only when a line was read and no error occurred, so the counter is simple. `Err` remembers the first error and turns EOF into nil. When the error handling is drowning the operation, move the operation into a helper type.

`WriteResponse`. A hand-written HTTP response checks the error after the status line, after every header, after the blank line, and after `io.Copy`, and it has to collapse `io.Copy`'s two results into one. His `errWriter` embeds an `io.Writer` and stores the first error. A later `Write`, once an error is stored, returns `0` and that error. The `Write` that fails stores the error and returns the byte count with a nil error of its own. The caller ignores the per-call results and returns `ew.err` once. He presents this as clarity, not as a new error package.

### 7.2. Only handle an error once

Handling means inspecting the value and making one decision. Zero decisions is ignoring the error, as in a `Write` whose error is discarded. More than one decision is also wrong. The case he sees often is log the error and return it. The caller logs again. The log fills with duplicate lines, and the top of the program still has the original error with no context. Worse, the author logs and forgets the `return`. Go's contract is that other results are unspecified when `err != nil`. A failed `json.Marshal` can leave `buf` empty or partial. The forgotten return writes that buffer and the function still returns nil. The only signal is a log line about marshaling, not about the write.

Add the context on the return instead. His listing is `fmt.Errorf("could not marshal config: %v", err)` and the same shape for the write. Putting the annotation on the `return` makes the forgotten return harder. The `Error` string becomes `could not write config: write failed: input/output error`. Those listings use `%v`.

He then says `%v` annotates the message and hides the original type. If the caller only checks non-nil and prints the error, the type does not matter. When the caller must recover the cause, he shows `github.com/pkg/errors`: `errors.Wrap`, `errors.WithMessage`, `errors.Cause`, and `%+v` for a stack. He says that if you saw his previous session you know wrapping was moving into the standard library in an upcoming release. He does not name the release.

New code follows the standard library. Use `fmt.Errorf` with `%w` when the caller should match the cause, and `errors.Is` or `errors.As`. Use `%v` only when the cause should stay hidden. Do not add `github.com/pkg/errors` because this talk used it. Uber's error section is the working write-up of that `%w` versus `%v` choice. Official Go wins over both if they diverge.

## 8. Concurrency

He says Go's concurrency is cheap and still easy to misuse, and that courses and this workshop leave it until the end even though it is the feature the language is known for. Three rules follow.

### 8.1. Keep yourself busy or do the work yourself

An HTTP server started in a goroutine, with `for {}` in `main`, serves traffic and also spins. He explains the spin by saying the empty loop does not block on I/O, a lock, or a channel, and that the runtime is mostly cooperatively scheduled, so the loop can live-lock a CPU. That is his explanation of the example. The fix he rejects is `runtime.Gosched` inside the loop, which he says he sees in real code, and an empty `select {}`, which blocks without spinning but still only treats the idle main goroutine. Call `ListenAndServe` on the main goroutine. If `main` returns, the process exits no matter what other goroutines are doing. If a goroutine cannot make progress until another goroutine returns, do the work yourself. That removes the channels and the bookkeeping used to plumb the result back. Do not start a goroutine by default.

### 8.2. Leave concurrency to the caller

`ListDirectory` that returns `[]string` is synchronous. The caller blocks, and a large directory costs time and memory. `ListDirectory` that returns `chan string` looks more like Go and usually starts a goroutine. He notes it could instead fill a buffered channel and close it before returning, which has the same memory cost, so that is unlikely. The channel form cannot tell the caller that the listing stopped early because of an error. An empty directory and a failure to open the directory are both a channel that is already closed. The caller must drain the channel to know the producer has stopped, even after it has the answer it wanted. It is not faster than the slice. His replacement is a callback, `func(string)`, which is how `filepath.WalkDir` works. If a function starts a goroutine, it must give the caller a way to stop that goroutine. It is usually easier to let the caller decide to run the function asynchronously.

### 8.3. Never start a goroutine without knowing when it will stop

His example is an application server and a debug server. Splitting them into `serveApp` and `serveDebug` leaves concurrency to `main`, which matches 8.2. If `serveApp` returns, `main` returns and the process exits. He says the process manager outside the application should restart it. Do not restart yourself from inside the process. The debug server, if it is the one in the goroutine, can die while the application keeps running, and operators lose `/debug`.

Calling `log.Fatal` inside each server is his next attempt, with `main` blocked in `select {}`. He rejects it. A nil error from `ListenAndServe` shuts that port down without stopping the process. `log.Fatal` calls `os.Exit`, so defers do not run and other goroutines are not told to stop, and the functions become hard to test. His rule: call `log.Fatal` only from `main.main` or from `init`.

The shape he wants is to return the error to the goroutine's starter. A `done` channel buffered to the number of goroutines lets each send without blocking during shutdown. Do not close that channel. Loop `cap(done)` times instead of `range`, because the channel stays open. On the first exit, close a `stop` channel. Each server waits on `stop` and calls `http.Server.Shutdown`. The other `ListenAndServe` calls return. When every goroutine has reported, `main` returns and the process stops. He says this logic is repetitive and points at `https://github.com/heptio/workgroup`. That is a suggestion in the talk. Do not add the module unless the repository already uses it.

Uber's guide, separately, says `os.Exit` and `log.Fatal` belong only in `main`, not in `init`, and that `init` should not start goroutines. Both pages are Tier 3. Neither is a reason to ignore the rule he does state: you do not start a goroutine unless you know how it stops, and `main` returning exits the process.
