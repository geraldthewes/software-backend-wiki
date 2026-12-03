# Go Code Review Comments (Tier 3)

> **Tier 3** | Source: Go Wiki, Code Review Comments | Authority: working

## Summary

The Go wiki's code-review comments are a laundry list, not a style guide. They supplement Effective Go. Google's style guide is the longer, normative document where a review is following Google style. This page does not override SWEBOK KA4 (`wiki/tier1-sources/swebok-v4/ka04-construction.md`). `gofmt` wins over every style preference. Where a testing comment would collide with the pages already ingested, those pages win, and assertion libraries stay rejected.

## Key Concepts

### Gofmt

Run `gofmt` before review. `goimports` is `gofmt` plus import fixes. Everything below is non-mechanical.

### Comments and packages

Declaration comments are complete sentences, start with the declared name, and end with a period. Every exported top-level name has a doc comment, as does a non-trivial unexported type or function. The package comment is the comment immediately above the `package` clause, with no blank line. For `package main`, start with a capital. Acceptable shapes include `Binary`, `Command`, `Program`, `The <name> command`, `The <name> program`, or the capitalized binary name. A lower-case first word is not acceptable. Capitalize the binary name when it is the first word, even though the command is lower case.

Do not repeat the package name inside an exported identifier (`chubby.File`, not `chubby.ChubbyFile`). Do not name a package `util`, `common`, `misc`, `api`, `types`, or `interfaces`.

### Contexts

`context.Context` carries credentials, traces, deadlines, and cancellation. Pass it explicitly, usually as the first parameter. Do not store it in a struct, except when a method signature is forced to match a standard or third-party interface. Do not invent a context type or substitute another interface. Put application data in a parameter, the receiver, or a global, and in a context value only when it truly belongs there. `context.Background()` is for a function that is genuinely not request-scoped, and only when passing a context would be the mistake. Contexts are immutable and may be reused across calls that share the same deadline and cancellation.

### Copying, values, and receivers

Do not copy a struct from another package when its methods are on the pointer type. `bytes.Buffer` is the example: the copy's slice can alias the original.

Do not pass `*string` or a pointer to an interface to save bytes. If the body only ever uses `*x`, the parameter should be the value. Large structs, and small structs that may grow, are the exception.

Receiver names are one or two letters of the type (`c`, `cl`), identical across methods. Not `me`, `this`, or `self`.

Receiver type, when in doubt: pointer. Use a pointer if the method mutates the receiver, if the struct contains a `sync.Mutex` or similar, if the value is large (large means "passing every element would feel too big"; no byte count is given), if concurrent updates must be visible, or if elements are pointers to data that may change. Do not take a pointer to a map, func, or chan. Do not take a pointer to a slice unless the method reslices or reallocates. A small unchanging value (`time.Time`, `int`, `string`) may use a value receiver. Do not choose a value receiver to avoid allocation unless you have profiled. Do not mix pointer and value receivers on one type.

### Crypto, slices, errors, panic

Keys come from `crypto/rand.Reader`. Text comes from `crypto/rand.Text`, or from encoding those bytes with `encoding/hex` or `encoding/base64`. Not `math/rand` and not `math/rand/v2`, even for a throwaway key. The page's reason is that a seed from `Time.Nanoseconds()` has just a few bits of entropy. It states no bit count.

Prefer `var t []string` to `t := []string{}`. They differ for JSON: nil becomes `null`, and a non-nil empty slice becomes `[]`. Do not make an API distinguish those two.

Error strings are lower case, with no trailing punctuation, unless they start with a proper noun or an acronym. Log lines are not error strings and may be capitalized. Do not drop an error with `_`. Handle it, return it, or panic only in a truly exceptional case. Do not use `panic` for ordinary failure.

Do not return an in-band `-1`, `""`, or nil that the caller must treat as failure. Return a final `error` or `bool`. A real zero result, which the caller need not special-case, may be `0`, `""`, `nil`, or `-1`. Package `strings` still uses in-band results; do not copy that as the default.

Keep the normal path at the left margin. Return from the error branch. If an `if` init hides a variable the rest of the function needs, declare it on its own line.

### Imports

Rename an import only to avoid a collision, and rename the more local package. Standard-library imports are the first group. Blank imports are only in `main` or in tests that need the side effect. Dot imports are only the external-test cycle case (`package foo_test` plus a helper that already imports `foo`). Nowhere else.

### Concurrency

Document when a goroutine exits if it is not obvious from the code. The garbage collector will not end a goroutine blocked on a channel. A late send on a closed channel panics. Writing inputs after the consumer is finished races. Prefer a synchronous function. Callers add goroutines; they cannot easily remove them.

### Names and line length

Initialisms stay in one case: `URL` or `url`, never `Url`. `ServeHTTP`. `appID`, not `appId`. `xmlHTTPRequest` or `XMLHTTPRequest`. Generated protobuf code is exempt from the initialism rule. Human-written code is not.

Unexported multiword names are `maxLength`, not `MAX_LENGTH` and not `MaxLength`. Do not prefix a name with an underscore.

There is no rigid line-length limit and no maximum function length N. Break on meaning, not on a column. Shorten names or change the shape before wrapping a call in the middle. Do not wrap a repetitive line just to make it short. Do not enforce a 99-column limit.

Locals are short. The further from the declaration, the longer the name. Receivers, loop indices, and readers stay very short. Globals and unusual values get descriptive names. The longer naming discussion is the Google style guide.

### Interfaces and results

Put the interface in the consumer package. Return a concrete type from the producer. Do not add an interface on the producer "for mocking", and do not declare an interface before a real caller exists. Test through the real public API.

Name result parameters when godoc would otherwise be ambiguous (two or three results of one type, or an unclear meaning), or when a deferred function must assign them. Do not name them only to avoid a local variable or only to write a naked return. A naked return is for a handful of lines. A medium-sized function returns its values explicitly. The page states no line count for "handful" or "medium".

### Examples and tests

A new package includes a runnable example or a test that shows a full call sequence. Useful-test-failure wording is not restated here. Follow `wiki/tier3-working/golang-testing/google-useful-test-failures.md` and `wiki/tier3-working/golang-testing/test-comments.md`. Do not add `testify` or another assertion library.

## Agent Guidance

### Do

- Run `gofmt` or `goimports` and review what remains.
- Pass `context.Context` first. Check errors. Keep the happy path flat.
- Return concrete types and an extra `error` or `ok` instead of a sentinel.
- Use `crypto/rand` for keys. Prefer a nil slice unless JSON must emit `[]`.
- Keep receiver names stable and, if unsure, use a pointer receiver.
- Make goroutine shutdown obvious, and prefer synchronous functions.

### Do Not

- Do not override SWEBOK KA4 or skip `gofmt`.
- Do not set a line-length or function-length cap.
- Do not use snake_case or a leading underscore on a name. Protobuf generator output and the initialism exemption are not a license to do that by hand.
- Do not store a `Context` on a struct, discard errors, or panic for a normal failure.
- Do not dot-import, blank-import outside `main` or tests, or define a producer-side interface for a fake.
- Do not introduce `testify` or assert helpers. The testing pages own failure text.

## Checklist

- [ ] `gofmt` / `goimports` is clean
- [ ] Doc comments are sentences that start with the name; the package comment touches the `package` line
- [ ] Context is a first parameter, not a struct field
- [ ] Errors are checked, uncapitalized, and not encoded as in-band sentinels
- [ ] Names are MixedCaps; initialisms are `URL` / `ID`; receivers are short and consistent
- [ ] No line-length limit and no leading underscores were added
- [ ] Keys use `crypto/rand`; empty slices are nil unless a non-nil empty encoding is required
- [ ] Interfaces sit with the caller; constructors return concrete types
- [ ] Goroutines have an obvious exit; the API is synchronous unless concurrency is the feature
- [ ] Tests follow the existing failure-message pages and do not use an assertion library

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/golang/idioms.md
- wiki/tier3-working/golang/concurrency.md
- wiki/tier3-working/golang/toolchain.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/golang-production/effective-go.md
- wiki/tier3-working/golang-production/google-style.md
- wiki/tier3-working/golang-production/google-style-guide.md

## Source

The Go Authors, "Go Code Review Comments", https://go.dev/wiki/CodeReviewComments. © The Go Authors, BSD-3-Clause (https://go.dev/LICENSE). The article body did not repeat the license. Structured summary in `references/golang-production/code-review-comments.md`.
