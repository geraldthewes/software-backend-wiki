# Error Values FAQ (Tier 3)

> **Tier 3** | Source: Go Wiki, Error Values FAQ, for the Go 1.13 design | Authority: working
>
> Tier 3. SWEBOK KA4 wins. For inspection and wrapping, the Go 1.13 blog and this FAQ win over the 2011 post and over company guides. A non-normative Google page, `wiki/tier3-working/golang-production/google-style-best-practices.md`, discusses `%w` placement. This ingest has not read that page and does not state its rule. The FAQ and the 1.13 blog are the language contract.

## Summary

The FAQ is the migration and API note for the Go 1.13 error chain. Errors you receive may be wrapped, so `==` becomes `errors.Is` and a type assertion becomes `errors.As`. `%w` does not change the text that `%v` would produce. It does let callers unwrap. The FAQ does not say to always wrap. For new code it says to weigh each error: helping the client against freezing the API.

`golang.org/x/xerrors` is only the compatibility package for Go before 1.13. New code uses `errors` and `fmt` from the standard library. The extract has no question that says to define an error as a type, and no verdict of sentinel versus type.

## Key Concepts

### Standard library, not xerrors

The FAQ suggests `xerrors` while you still support Go before 1.13. When you do not, use the standard library functions. This FAQ is written against `errors` and `fmt` in Go 1.13. One answer mentions that `Unwrap` also satisfies `xerrors`. That is the same compatibility package. Do not import it in new code.

### Is and As

Be prepared that a returned error is wrapped.

- `err == io.ErrUnexpectedEOF` becomes `errors.Is(err, io.ErrUnexpectedEOF)`.
- `err != nil` does not change.
- Comparisons to `io.EOF` need not change, because `io.EOF` should never be wrapped. The FAQ says that about `io.EOF` only.
- `err.(*os.PathError)` becomes `var e *os.PathError` and `errors.As(err, &e)`.
- The same `As` pattern tests an interface. The FAQ says a pointer to an interface is appropriate in this rare case. It does not show the snippet.
- A type switch becomes a sequence of if-else checks.

### %w does not change the string

`fmt.Errorf("while frobbing: %v", err)` still builds a string that includes `err`'s text. Switching the verb to `%w` leaves that string alone and wraps, so `errors.Unwrap`, `errors.Is`, and `errors.As` can see `err`. Use `%w` only to expose the underlying error. Callers can depend on its type and value.

The FAQ's case is `AccessDatabase` hitting `sql.ErrTxDone`. `%v` hides it. `%w` lets a caller use `errors.Is`, and then the function must keep returning `sql.ErrTxDone` even if the database package changes. One sentence spells the name `sql.ErrTxtDone`. The sentinel the FAQ introduces is `sql.ErrTxDone`. Do not look up `ErrTxtDone`.

Adding context to an existing `return err` has the same split. `%v` drops the identity and can break clients. `%w` still breaks clients that use `==` or a type assertion. It is not a breaking change only if you know those clients have moved to `errors.Is` and `errors.As`.

### New code: not always wrap

No clients means compatibility does not decide. Two facts remain. Seeing the underlying error can help a client. Every exposed error is API, and then you cannot change it. Weigh that per error. The FAQ says package authors already make this choice for features that are not errors.

The intermediate choice is to show detail to a person and not to a program. Use `fmt.Errorf` with `%s` or `%v`, or a custom type whose `Error` method has the detail and which has no `Unwrap`.

That custom type is as close as the FAQ gets to "should I define my error as a type?" The extract does not ask that question. It does not say to make errors types, and it does not prefer a sentinel to a type. The 1.13 blog lists a direct sentinel, a type, and a predicate as existing patterns and does not rank them either.

### Predicates and nested errors

Do not change an existing `IsX(error) bool` so that it unwraps. That can break users. `os.IsExist` was left as it was. `errors.Is(err, os.ErrExist)` unwraps, because `syscall.Errno` implements `Is`. The FAQ does not show that method. For Go before 1.13 it says to unwrap yourself and call the old predicate. New code does not take that path and does not import `xerrors`.

If you control the error types: leave `IsX` alone, document that it does not unwrap, add `var ErrX = errors.New("has property X")` if you need a sentinel, and add `Is` that reports whether the target equals `ErrX`. If you do not control the types, add a separate unwrapping function, or let callers unwrap. Still document that `IsX` does not unwrap. The FAQ's loop calls `errors.Unwrap` until nil and tests `IsX` on each step.

If a type already exposes a nested error, add `Unwrap` returning that field. `os.PathError` and similar standard-library types did. If the nested error is not visible outside the package, do not add `Unwrap`. That would publish its type.

Nothing in the FAQ says to classify by the error string. A nil check, `errors.Is`, or `errors.As` is the test. This page does not state a logging procedure and does not weaken `wiki/tier1-sources/owasp/a09-logging-monitoring.md`. Error text does not include a secret.

## Agent Guidance

### Do

- Import `errors` and `fmt` from the standard library.
- Replace `==` on errors with `errors.Is`, except a nil check and the FAQ's `io.EOF` case.
- Replace type assertions and type switches with `errors.As`.
- Decide wrapping per error. Use `%w` to expose, `%v` or `%s` to keep the text only.
- Add `Unwrap` when the nested error is already part of the type's visible behavior.
- Leave an existing `IsX` predicate unwrapping-blind, and say so in its docs.

### Do Not

- Do not import `golang.org/x/xerrors`.
- Do not wrap every returned error. The FAQ does not say to.
- Do not treat "no clients yet" as permission to put dependency errors in the API.
- Do not change `IsX` to walk the chain.
- Do not invent a sentinel-versus-type rule. The extract has none.
- Do not compare error strings. Do not put a secret in the error text.
- Do not apply a `%w` placement rule from the unread Google best-practices page.

## Checklist

- [ ] New code calls `errors` and `fmt`, not `golang.org/x/xerrors`
- [ ] Sentinel checks are `errors.Is`, type checks are `errors.As`, and nil stays `err != nil`
- [ ] `io.EOF` is the only sentinel this page still compares another way, and only because the FAQ says it must not be wrapped
- [ ] Each wrap was chosen because callers may rely on that inner error
- [ ] An existing `IsX` was not changed to unwrap
- [ ] `Unwrap` was added only for a nested error the type already exposed
- [ ] The error string is not compared, and it contains no secret

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/owasp/a09-logging-monitoring.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier3-working/golang-production/google-style-decisions.md
- wiki/tier3-working/golang-production/error-handling.md
- wiki/tier3-working/golang-production/errors-are-values.md
- wiki/tier3-working/golang-production/go1-13-errors.md
- wiki/tier3-working/golang-testing/overview.md

## Source

Go Wiki, "Error Values: Frequently Asked Questions", for the Go 1.13 design. https://go.dev/wiki/ErrorValueFAQ. © The Go Authors. BSD-3-Clause. Structured summary in `references/golang-production/error-value-faq.md`.
