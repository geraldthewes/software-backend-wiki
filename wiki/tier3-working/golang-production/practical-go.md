# Practical Go (Tier 3)

> **Tier 3** | Source: Dave Cheney, Practical Go, QCon China | Authority: working | Derives From: wiki/tier1-sources/swebok-v4/ka04-construction.md

## Summary

This page is Dave Cheney's QCon China workshop notes on writing Go. The captured text states no license and no publication date. Treat the text as all rights reserved. The notes are his advice. He says he will not push the suggestions before the API section hard in review, and that he will push public API shape because it is expensive to change.

SWEBOK KA4 wins. Official Go documents win. Google's style guide is canonical and Google's style decisions are normative. Google's best practices are not normative. His "fewer, larger packages" default still loses where it conflicts with Google's package-size section, and his "unique package name in the project" rule loses to the Go blog on package names. Those two conflicts were read. His identifier-length advice was compared with the same blog post and the same package-size section. No conflict was found there. Do not invent one. Do not treat a length preference as an exception to Google's naming decisions.

## Key Concepts

### 1. Guiding principles

He takes from Russ Cox the line that software engineering is programming plus time and other programmers. The three principles he names are simplicity, readability, and productivity. Performance and concurrency matter and are not in that list. Simplicity is the highest goal: complexity is code you cannot change because you do not understand the other part. Readability matters because code is read far more often than it is written, and an unmaintainable program is rewritten. Productivity is time spent on the work rather than on the tools or on a codebase you cannot navigate. `gofmt` is part of that, because there is one dialect.

### 2. Identifiers

Choose a name for clarity, not for the fewest characters. A good name is concise, describes the role rather than the implementation, and is predictable. He also says a constant should describe the value it holds, not the way that value is used. Both sentences are his.

Length follows distance. A short name is enough when the declaration and the last use are close. A long name has to earn its length. Do not put the type name in the variable name. Prefer one letter for a loop or a branch, one word for a parameter or a result, and more than one word for a function or a package-level declaration. Prefer one word for a method, an interface, and a package, because the caller already says the package name. This is a principle, not a rule: `i` is fine for a tiny loop, and `oid` should not become `o` in an SNMP API where that word is the domain's word. Do not mix a long formal and a short formal in one parameter list. Use a blank line the way you use a paragraph.

No conflict was found between that length advice and the Go blog's package-name rules, or between it and Google's package-size section. The blog wants package names that are short and clear and that do not repeat themselves in the contents. Google's package-size section does not discuss length. MixedCaps, no underscores, and names that are not repetitive remain Google's normative rules.

Do not name a variable for its type (`usersMap`, a parameter called `config` of type `*Config`). If `users` is unclear, the suffix will not save it. Two values of the same type should be named for their roles (`original`, `updated`), not `conf1` and `conf2`. Do not let a package take a good variable name. The variable for `context.Context` is `ctx`. That agrees with the Go blog's "don't steal a good name" rule. It is not a conflict.

Keep one name for one role (`db` for `*sql.DB` everywhere). Use one receiver name on every method of a type. Receivers stay one letter, or an acronym of the type, even though that is shorter than his distance rule. He treats that as settled, like camel case. Conventional letters: `i`, `j`, `k` for loops, `n` for a count, `v` for an encoded value, `k` for a map key, `s` for a string. If you run out of loop letters, split the function.

Declaration style: `var` when the zero value is intentional, including a value filled in later. `:=` when the initializer is real. Do not write `var n int = 0`. `var s = nil` is illegal. `var s []T` is the nil slice. `s := make([]T, 0)` is an explicit empty slice and should look explicit. Prefer `var thing Thing` and `&thing` over `new(Thing)` when you wanted the zero value. Two related numbers may share one `:=`. A declaration that is unusual should look unusual (`var length uint32 = 0x80` when the library requires `uint32`).

Follow the local style. If it passes `gofmt`, do not block the review for layout. Do not hide a rename inside another change.

### 3. Comments

A comment does one job: what, how, or why. What belongs on exported symbols. How belongs inside a function. Why records an external constraint the code cannot show, and it does not replace the other two. The name of a variable carries the purpose. The comment carries the contents, such as which RFC defined the number, or who writes a variable that has no initializer. If the comment contains a better name, rename and delete the comment.

Document exported symbols. He cites two Google-style sentences: a public function that is not both obvious and short must be commented, and a library function must be commented regardless. Those sentences are his citation. The current Google decision, which is normative, says every top-level exported name must have a doc comment, as should an unexported declaration whose behavior is not obvious. Doc comments are full sentences and start with the name. His "obvious and short" exception loses.

A comment that only says a method implements an interface says nothing. Delete that sentence. Do not use his `LimitedReader.Read` example as permission to skip a real doc comment on an exported method. Write the comment before the function. If you cannot, the function is probably unclear. Do not comment bad code. Rewrite it, or record the debt. He describes the standard-library `TODO(name)` habit. The name is not a promise to fix it. Extract a block that is unrelated to the rest of the function instead of commenting it.

### 4. Package design

A package should be shy: callers depend on behavior, not on another package's implementation. Low source coupling is the point. A refactor that edits the whole tree limits how fast the code can change.

Name the package for the service it provides, in one word, not for the types it contains. He also says each package name in a project should be unique, and that a clash means the name is generic or the packages should be merged. That uniqueness rule loses to the Go blog. The blog allows the same name in different directories (`runtime/pprof` and `net/http/pprof`) and tells you to avoid clashes between packages that are imported together, and to avoid taking `io` or `http`. Do not merge two packages only because their last path element matches.

Avoid `base`, `common`, and `util`. A util package is often an import cycle broken into a junk drawer. Move the helpers to their callers, and accept a little duplication, or split them into several single-purpose packages. That part agrees with the Go blog's rejection of `util`, `common`, and `misc`. His tip to use a plural for a utility package (`strings`) is his. Uber says package names are not plural. The Go blog does not ban plurals. Do not rename a package to satisfy either Tier 3 tip.

For a `base` or `common` package that exists only because a client and a server were split, he says to put the client, the server, and the shared transport back into one package named for the job, in separate files, as `net/http` does. The caller's name includes the package: `http.Get`, `strings.Reader`.

Return on the error or the failed precondition. Keep the success path at the left. He calls that line of sight. A nested success path hides the normal return.

Make the zero value useful. `sync.Mutex` and `bytes.Buffer` need no constructor. A nil slice accepts `append`. It is not the same value as a non-nil empty slice. A method may treat a nil pointer receiver as a default. That is an illustration, not a rule that every pointer method must be nil-safe.

Do not keep mutable package-level state. An exported variable is an invisible parameter of every function. Put the data on the struct that needs it, and describe the behavior with an interface.

### 5. Project structure

A library project should do one thing. A `common` repository couples itself to its largest consumer and cannot be fixed alone. An application may have more than one `main`, often under `cmd/`.

Prefer fewer, larger packages. His default is not to create a package. Go has only exported and unexported, so an early package makes a wide public surface. His analogy: a Java package is one `.go` file, and a Go package is a whole Maven module. Every package except `cmd/` and `internal/` should contain source.

That default loses to Google's package-size guidance where they conflict. Google says one package for a whole project is likely too large, and that a conceptually distinct idea gets its own small package (`bytes.Buffer`, `ring.New`). Google also says to combine two packages when a caller must import both to use either, and it points at `net/http` as a large package split across files. His advice to keep a coupled client, server, and transport in one package does not conflict with that. His advice not to create a package, used as a ban on a small cohesive package or as permission to put the whole project in one package, does conflict. He loses there. The Go blog does not forbid a large cohesive package. It forbids a grab-bag (`util`, `common`, `misc`, or one `api` / `types` / `interfaces` package). His util advice already agrees. Do not cite him as permission to keep a grab-bag, and do not cite the blog as a ban on an `net/http`-sized package.

Start a package as one file named for the directory. Split files when responsibilities split. Merge files that import the same set, or move the code that causes the extra import. Prefer noun file names. Moving code between files in one package is not a compile-time concern he worries about.

Prefer internal tests (`package foo` in `foo_test.go`) so the test can call unexported functions. Put `Example` functions in an external test package so `godoc` shows the prefix. No Google decision was read that forbids internal tests.

Directories are not parent packages, except `internal`. `net/http` is not a child of `net`. An empty intermediate directory is a taxonomy smell. `internal` is a directory name. Code under it can be imported only from the tree rooted at the parent of `internal`.

Keep `main` small. It is a singleton, including under test, and code it calls tends to assume it runs once. Parse flags, open connections, and hand off to another type.

### 6. API design

Make the simple call look simple, so a hard call is visible. Two parameters of the same type are easy to swap unless the operation is commutative (`Max` is, `CopyFile(to, from string)` is not). A small named type can make the direction obvious and can be the only exported entry.

Design for the common case. Do not force the caller to pass a value they do not care about. Do not use nil as a second spelling of a default. `ListenAndServe`'s nil handler means `DefaultServeMux`, and that nil spreads until `Serve(nil, nil)` panics. Do not mix a nil-able parameter with a parameter that must not be nil. Clear beats a saved line. Do not export a parameter that exists only for tests.

Prefer `func f(first T, rest ...T)` over `[]T` when the caller usually has one element and an empty slice should not compile. A bare `...T` accepts zero arguments.

Ask only for the behavior you use. `*os.File` is a poor `Save` parameter: it cannot target the network, it is hard to test, and it offers methods `Save` must not call. Narrow `ReadWriteCloser` to `WriteCloser` and then to `io.Writer`, and let the caller close.

### 7. Error handling

Do not delete checks. Remove errors by choosing an API whose normal end is not an error. A `ReadString` loop that special-cases `io.EOF` and a missing final newline becomes `bufio.Scanner`, whose `Scan` is true only for a real line and whose `Err` turns EOF into nil. A response writer that checks every `Fprintf` becomes a small `errWriter` that stores the first error and lets the function return that error once. He credits Ousterhout: define errors out of existence.

Handle an error once. Zero decisions means you ignored it. Logging and returning is two decisions. The log duplicates what the caller will log, the top of the stack still lacks context, and a forgotten `return` after the log continues with results the language leaves unspecified. A failed `json.Marshal` may leave a partial buffer. Put the context on the `return` with `fmt.Errorf`.

His listings use `%v`, which he says hides the original type. When the caller must recover the cause, he shows `github.com/pkg/errors` (`Wrap`, `WithMessage`, `Cause`, `%+v`). He says wrapping was moving into the standard library and does not name the release. New code uses the standard library: `%w` when the caller may match the cause, `%v` when the cause stays hidden, and `errors.Is` or `errors.As`. Do not add `github.com/pkg/errors` because this talk used it. The `%w` versus `%v` choice is written up on the Uber page and still loses to official Go if they diverge.

### 8. Concurrency

If you would only block until the other goroutine finishes, do the work on this goroutine. An empty `for {}` after starting a server wastes a CPU. He explains that by saying the loop never blocks and that the runtime is mostly cooperatively scheduled. `runtime.Gosched` and a bare `select {}` only hide an idle `main`. Call `ListenAndServe` directly. When `main` returns, the process exits even if other goroutines are running.

Leave the decision to run asynchronously to the caller. A function that returns `chan string` usually starts a goroutine, cannot report a partial failure (close looks the same as an empty directory), and forces the caller to drain the channel. A callback, as in `filepath.WalkDir`, avoids that. If you do start a goroutine, the caller needs a way to stop it.

Do not start a goroutine unless you know when it stops. Two servers should return errors to the starter. A nil error or a dead debug listener must not leave the process half up. Do not call `log.Fatal` outside `main` or `init`. His shutdown shape is a `done` channel buffered to the number of goroutines, a `stop` channel closed on the first exit, and `http.Server.Shutdown` on the others. Do not close `done`. He points at `github.com/heptio/workgroup` for the boilerplate. Do not add that module unless the repository already uses it. Restart belongs to the process manager, not to the process. Uber's page says `log.Fatal` belongs only in `main`, not in `init`. Both are Tier 3. The rule that does not depend on that disagreement is his: know how the goroutine stops, because `main` returning exits the process.

## Agent Guidance

### Do

- Name for the role and the distance. Document exported names with a real doc comment. Return early on errors.
- Keep a package cohesive. Add a small package when the idea stands alone. Use `internal` for project-private exports.
- Make the common API call hard to misuse. Take the smallest interface that states the need. Handle each error once, with context on the return.
- Do synchronous work synchronously. If you start a goroutine, have a stop path and wait for it.

### Do Not

- Do not treat "do not create a package" as a ban on a cohesive small package, or as permission to put a whole project in one package.
- Do not merge packages only to make every package name unique in the repository.
- Do not skip an exported doc comment because the function looks obvious and short.
- Do not add `github.com/pkg/errors` or `heptio/workgroup` from this talk.
- Do not ban a longer identifier, or require a shorter one, beyond what he wrote and what Google's naming decisions already require.
- Do not let these notes override SWEBOK KA4, the Go spec, or a Google style decision.

## Checklist

- [ ] Package split was judged against Google's package-size guidance, not against "never add a package"
- [ ] A repeated package name in another directory was not treated as automatically illegal
- [ ] Exported doc comments exist and say what the symbol does
- [ ] Each error is either handled once or wrapped on the return, using `%w` or `%v` on purpose
- [ ] No new `pkg/errors` import was added
- [ ] A new goroutine has a stop signal and a waiter, or the work stayed on the caller's goroutine
- [ ] `main` stays small, and `log.Fatal` is not used as library control flow
- [ ] Identifier length was not used as a new gate

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier2-core/design-heuristics/deep-modules.md
- wiki/tier3-working/golang-production/google-style-guide.md
- wiki/tier3-working/golang-production/google-style-decisions.md
- wiki/tier3-working/golang/idioms.md
- wiki/tier3-working/golang/concurrency.md
- wiki/tier3-working/golang-production/uber-style.md
- wiki/tier3-working/golang-production/code-review-comments.md

## Source

Dave Cheney. *Practical Go*. QCon China presentation. https://dave.cheney.net/practical-go/presentations/qcon-china.html. Captured 2026-12-03. The captured text states no license and no publication date. Treat the text as all rights reserved. Summary in `references/golang-production/practical-go.md`.
