# Go Code Review Comments

> Captured: 2026-12-03 from https://go.dev/wiki/CodeReviewComments
> © The Go Authors. BSD-3-Clause (https://go.dev/LICENSE). The article body did not repeat the license. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/code-review-comments.md` from this summary.

This is a laundry list of comments made in Go reviews, so a short name can point at one explanation. It is not a comprehensive style guide. It is a supplement to Effective Go. Testing comments also live on the Go wiki page "Go Test Comments". Google has published a longer Go style guide. The upstream page asks editors to discuss changes before editing, even minor ones. That is an upstream-wiki rule, not a coding rule.

## Gofmt

Run `gofmt` so mechanical layout is fixed before review. Almost all Go code uses it. The rest of this page is the non-mechanical points. `goimports` is a superset: it runs `gofmt` and adds or removes imports.

## Comment Sentences

Doc comments on declarations are full sentences, even when that feels redundant, so they read well in godoc. Start with the name being described and end with a period. Examples from the text: `// Request represents a request to run a command.` and `// Encode writes the JSON encoding of req to w.` The page points at Effective Go's commentary section. This capture of Effective Go points onward to "Go Doc Comments" and does not itself restate this sentence rule.

## Contexts

`context.Context` carries security credentials, tracing, deadlines, and cancellation across API and process boundaries. Pass it explicitly from the incoming RPC or HTTP request down to outgoing calls.

Most functions that use a context take it as the first parameter: `func F(ctx context.Context, /* other arguments */)`. A function that is never request-specific may call `context.Background()`, but default to passing a context. Use `context.Background()` only when passing one would be a mistake.

Do not put a `Context` field on a struct. Add a `ctx` parameter to each method that needs to pass it on. The exception is a method whose signature must match an interface in the standard library or a third-party library.

Do not invent a custom context type, and do not use any interface other than `context.Context` in a function signature for this job.

Application data goes in a parameter, the receiver, a global, or, only when it truly belongs there, in a context value.

Contexts are immutable. The same `ctx` may be passed to several calls that share a deadline, cancellation, credentials, and parent trace.

## Copying

Copying a struct from another package can alias unexpectedly. `bytes.Buffer` contains a `[]byte`. A copy of the `Buffer` may alias the original array, so later method calls surprise you. In general, do not copy a `T` whose methods are on `*T`.

## Crypto Rand

Do not use `math/rand` or `math/rand/v2` to generate keys, even throwaway keys. The text says that, seeded with `Time.Nanoseconds()`, there are just a few bits of entropy. It does not give a bit count. Use `crypto/rand.Reader`. For text, use `crypto/rand.Text`, or encode random bytes with `encoding/hex` or `encoding/base64`. The page's sketch imports `crypto/rand` and returns `rand.Text()`.

## Declaring Empty Slices

Prefer a nil slice:

```go
var t []string
```

over `t := []string{}`. The first is nil. The second is non-nil and empty. `len` and `cap` are zero either way, and they behave the same for most uses. The nil slice is the preferred style.

A non-nil empty slice is preferred in limited cases. JSON encoding is the one the text names: a nil slice encodes as `null`, and `[]string{}` encodes as `[]`.

When you design an interface, do not treat a nil slice and a non-nil empty slice as different. That distinction causes subtle bugs. The page points at Francesc Campoy's talk "Understanding Nil" and does not summarize the talk.

## Doc Comments

Every top-level exported name should have a doc comment. So should a non-trivial unexported type or function. See Effective Go's commentary section, which in this capture points at "Go Doc Comments".

## Don't Panic

Do not use `panic` for ordinary errors. Return an `error` and use multiple results. The page points at Effective Go's errors section.

## Error Strings

Error strings are not capitalized, unless they start with a proper noun or an acronym, and they do not end with punctuation. They are usually printed after other context. Use `fmt.Errorf("something bad")`, not `fmt.Errorf("Something bad")`, so `log.Printf("Reading %s: %v", filename, err)` does not grow a capital letter in the middle. This does not apply to logging, which is line-oriented and is not glued into other messages.

## Examples

A new package should include an example of intended use: a runnable `Example`, or a simple test that shows a complete call sequence. The page points at testable `Example` functions and does not restate their naming rules.

## Goroutine Lifetimes

Make it clear when a spawned goroutine exits, or whether it exits. A goroutine blocked on a send or receive is not collected just because the channels it uses have become unreachable. Even a non-leaking goroutine left running can panic on a send to a closed channel, race by writing inputs after the result is no longer needed, or grow memory without a bound. Keep concurrent code simple enough that lifetimes are obvious. If that is not possible, document when and why the goroutines exit.

## Handle Errors

Do not discard an error with `_`. If a function returns an error, check it. Handle it, return it, or, only in a truly exceptional situation, panic. The page points at Effective Go's errors section.

## Imports

Do not rename an import except to avoid a collision. A good package name should not need a rename. If you must rename, rename the most local or project-specific import.

Group imports with a blank line between groups. The standard library is always the first group. `goimports` does this.

## Import Blank

`import _ "pkg"` is only for side effects. Use it only in a program's `main` package, or in tests that require those side effects.

## Import Dot

`import .` is for one testing case: the test is `package foo_test` because a helper such as `bar/testutil` imports `foo`, so the test file cannot be `package foo` without a cycle. Dot-importing `foo` lets the external test file use `foo`'s names. Except for that case, do not use `import .`. Readers cannot tell whether a name is local or imported.

## In-Band Errors

Do not signal failure with an in-band sentinel such as `-1`, `""`, or a null when the caller must treat that value differently from a real result. The text's bad `Lookup` returns `""` for a missing key, and `Parse(Lookup(key))` then reports a parse failure instead of a missing key.

Return an extra result, last: an `error`, or a `bool` when no explanation is needed. `Parse(Lookup(key))` then fails to compile. The rule applies to exported functions and is also useful for unexported ones.

Returning `nil`, `""`, `0`, or `-1` is fine when that value is a genuine result and the caller need not handle it specially. Some standard-library functions, including package `strings`, still return in-band sentinels. That simplifies string code and demands more care. In general, return an additional value for errors.

## Indent Error Flow

Keep the normal path at the minimum indentation. Handle the error first, in the indented branch.

```go
if err != nil {
    // error handling
    return // or continue, etc.
}
// normal code
```

Do not put the normal path in `else`. If the `if` has an init and the `else` needs the new variable, move the short declaration to its own line so the success path can use it after the error return.

## Initialisms

Initialisms and acronyms keep a consistent case: `URL` or `url`, never `Url`. `ServeHTTP`, not `ServeHttp`. Several initialisms: `xmlHTTPRequest` or `XMLHTTPRequest`. `ID` meaning identifier is an initialism: `appID`, not `appId`. The syllable in "ego" or "superego" is not that initialism. Code generated by the protocol-buffer compiler is exempt. Human-written code is held to a higher standard than machine-written code.

## Interfaces

Define an interface in the package that uses it, not in the package that implements it. The implementing package should return a concrete type, usually a pointer or a struct, so methods can be added without refactoring callers.

Do not define an interface on the implementor side "for mocking". Shape the API so tests use the public API of the real implementation.

Do not declare an interface before it is used. Without a real caller, you cannot tell whether it is needed or which methods it should have.

The page's negative example puts `Thinger` in `producer` and returns `Thinger` from `NewThinger`. The positive example returns the concrete `Thinger` struct and lets the consumer declare the interface and a fake in the consumer's test.

## Line Length

There is no rigid line-length limit. Avoid lines that are uncomfortable to read. Do not break a line only to make it short when the long form is more readable, including repetitive lines.

An unnatural wrap, in the middle of a call or a declaration, is often a sign of too many parameters or names that are too long. Long lines travel with long names. Break because of what the code means, not because of a column count. If the result is still too long, change the names or the shape.

The same idea applies to function length. The text states no rule of the form "never more than N lines". A function can be too long, and a set of tiny repetitive functions can be too small. Move the boundaries. Do not count lines.

## Mixed Caps

See Effective Go's mixed-caps section. The convention holds even when another language would use underscores. An unexported constant is `maxLength`, not `MaxLength` and not `MAX_LENGTH`. See Initialisms for acronym case.

## Named Result Parameters

Look at the godoc. Names such as `(node *Node)` or `(node *Node, err error)` repeat the type in the docs. Prefer `func (n *Node) Parent1() *Node` and `func (n *Node) Parent2() (*Node, error)` when the types are enough.

Names help when a function returns two or three results of the same type, or when the meaning is not clear from context. The text's example is `(lat, long float64, err error)` with a comment that negative means south and west. Do not name results only so the body can avoid a `var`. That saves a little inside the function and adds noise to the API.

A naked return is fine when the function is a handful of lines. In a medium-sized function, write the result values explicitly. Do not name results only to enable a naked return. Doc clarity beats saving a line or two.

Naming a result because a deferred closure must assign it is always acceptable.

## Naked Returns

A `return` with no operands returns the named results. See Named Result Parameters. The page shows `split` assigning `x` and `y` and then executing a bare `return`.

## Package Comments

A package comment sits immediately above the `package` clause, with no blank line, because godoc presents it that way. A `//` comment or a `/* */` block are both shown.

For `package main`, after the binary name (which may be capitalized when it is the first word), sensible variants of these are acceptable: `Binary seedgen`, `Command seedgen`, `Program seedgen`, `The seedgen command`, `The seedgen program`, and `Seedgen` when the name itself starts the sentence. Starting with a lower-case word is not acceptable. These comments are public and should be proper English, including a capital on the first word. If the binary name is that first word, capitalize it even though the command-line spelling is lower case. The page points at Effective Go's commentary section for the rest.

## Package Names

Callers qualify every name with the package name, so do not repeat it. In package `chubby`, the type is `File`, which clients write `chubby.File`, not `ChubbyFile` (`chubby.ChubbyFile`).

Avoid meaningless package names: `util`, `common`, `misc`, `api`, `types`, and `interfaces`. The page points at Effective Go's package-names section and the blog post on package names.

## Pass Values

Do not pass a pointer only to save a few bytes. If the function only ever uses the argument as `*x`, the argument should not be a pointer. Common mistakes are `*string` and a pointer to an interface (`*io.Reader`). Both values are a fixed size and can be passed directly. This advice does not apply to large structs, or to small structs that might grow.

## Receiver Names

The receiver name reflects the type's identity. One or two letters often suffice (`c` or `cl` for `Client`). Do not use `me`, `this`, or `self`. The receiver is just another parameter, not a special object-oriented binding. It can be shorter than an ordinary argument because its role is obvious and it appears on almost every line. Be consistent: do not use `c` in one method and `cl` in another.

## Receiver Type

Choosing a value or pointer receiver is hard for newcomers. If in doubt, use a pointer. A value receiver is sometimes right, often for efficiency: small unchanging structs, or basic types. The page's guidelines:

- If the receiver is a map, func, or chan, do not use a pointer to it. If it is a slice and the method does not reslice or reallocate, do not use a pointer to the slice.
- If the method must mutate the receiver, the receiver must be a pointer.
- If the receiver is a struct that contains a `sync.Mutex` or a similar synchronizing field, the receiver must be a pointer so the mutex is not copied.
- If the receiver is a large struct or array, a pointer is more efficient. How large: imagine passing every element as its own argument. If that feels too large, the value receiver is too large. No byte threshold is stated.
- If other functions or methods, concurrently or called from this method, can mutate the receiver, a value receiver sees a copy and will miss those updates. If the updates must be visible, use a pointer.
- If the receiver is a struct, array, or slice and any element is a pointer to something that might be mutating, prefer a pointer receiver so the intent is obvious.
- If the receiver is a small array or struct that is naturally a value (the text cites `time.Time`), with no mutable fields and no pointers, or it is a basic type such as `int` or `string`, a value receiver makes sense. A value receiver can cut garbage: an on-stack copy instead of a heap allocation. The compiler tries to avoid that allocation and does not always succeed. Do not pick a value receiver for the allocation reason without profiling first.
- Do not mix receiver types. Choose either pointers or struct types for all methods on the type.
- When in doubt, use a pointer receiver.

## Synchronous Functions

Prefer synchronous functions: they return their results directly, or they finish any callbacks or channel operations before returning. Goroutines then stay inside the call, so lifetimes, leaks, and races are easier to see, and tests can pass an input and check an output without polling. A caller who wants concurrency calls the function from another goroutine. Removing concurrency that the callee started is hard and sometimes impossible.

## Useful Test Failures

Failure text, the got-then-want order, and assert-helper policy are already ingested at `wiki/tier3-working/golang-testing/google-useful-test-failures.md` and `wiki/tier3-working/golang-testing/test-comments.md`. Follow those pages. Do not restate a second contract here. `testify` and other assertion libraries stay rejected. The Google style guide lists assertion-based testing libraries as an invalid local style.

## Variable Names

Prefer short names, especially for locals with a small scope. Prefer `c` to `lineCount`. Prefer `i` to `sliceIndex`. The basic rule: the further a name is used from its declaration, the more descriptive it must be. A receiver is one or two letters. Loop indices and readers are often one letter (`i`, `r`). Unusual values and globals need more descriptive names. The page points at the longer discussion in the Google Go style guide.
