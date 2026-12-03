# Working with Errors in Go 1.13 (Tier 3)

> **Tier 3** | Source: Damien Neil and Jonathan Amsterdam, "Working with Errors in Go 1.13", The Go Blog, 17 October 2019 | Authority: working
>
> Tier 3. SWEBOK KA4 wins. For inspection and wrapping, this post and the Error Values FAQ win over the 2011 post and over company guides. A non-normative Google page, `wiki/tier3-working/golang-production/google-style-best-practices.md`, discusses `%w` placement. This ingest has not read that page and does not state its rule. The FAQ and this blog are the language contract.

## Summary

Go 1.13 keeps errors as values and adds a chain. An error wraps another when its `Unwrap` method returns that other error. `fmt.Errorf` grows the `%w` verb, which is `%v` plus `Unwrap`. `errors.Is` and `errors.As` walk the chain. `errors.Unwrap` returns one step, or nil if there is no `Unwrap` method.

Wrapping is a choice about the API, not about the sentence. The text is the same with `%w` or `%v`. Wrap to let callers inspect. Do not wrap an implementation detail. The 2011 post's string-only `fmt.Errorf` and its type assertions lose on this page.

## Key Concepts

### Before, and what replaced it

A nil check was already the common test. A sentinel was `==`. A richer error was a type assertion, sometimes followed by `==` on a field inside. `fmt.Errorf` with `%v` kept the text and dropped the value. A struct such as `QueryError` could hold the inner error by hand. `os.PathError` is the standard-library case of one error containing another. The post does not list `PathError`'s fields.

Those examination forms are what `Is` and `As` replace once a chain exists. `errors.Is(err, ErrNotFound)` is the sentinel test. `errors.As` takes a pointer to a value of the target type, including when that type is itself a pointer:

```go
var e *QueryError
if errors.As(err, &e) { /* e is set */ }
```

On a wrapped error, both functions see the whole chain. Prefer them to `errors.Unwrap`, which does not walk the chain by itself.

### The verb

`%w` is the verb. Its argument must be an error. The error from `fmt.Errorf` unwraps to that argument. In every other way `%w` is identical to `%v`.

```go
return fmt.Errorf("decompress %v: %w", name, err)
```

`%v` still builds a string and does not wrap. A custom type wraps by implementing `Unwrap`, as `func (e *QueryError) Unwrap() error { return e.Err }`.

### When not to wrap

There is no single answer. Wrap to expose the original to callers. Do not wrap when that exposes an implementation detail.

A `Parse` that reads a caller-supplied `io.Reader` should wrap the reader's error, because the caller owns that reader and may need to inspect the read failure. A `LookupUser` whose database is an implementation detail should not wrap `sql.ErrNoRows`. `%w` would make that sentinel part of the API, and the function would have to keep returning it after a database change. `%v` leaves the text and withholds the value.

The conclusion expects wrapping for context to become common. That does not override this section. Common is not always.

A package should say which error properties callers may rely on. Nil versus non-nil is often enough. An identifiable condition can be documented as an error wrapping a sentinel (`fmt.Errorf("%q: %w", name, ErrNotFound)`). Direct sentinels, concrete types, and predicates are other existing patterns. The post lists them and does not rank them.

If the documented contract is "wraps `ErrPermission`", return `fmt.Errorf("%w", ErrPermission)`, not the bare sentinel. Callers who compare with `==` would break when context is added later. They should use `errors.Is`.

If the error comes from another package and is not part of your API, repackage it with `%v`. The post's case is `os.Open`: `*os.PathError` is an internal detail, and `%w` would let the caller unwrap it.

### Custom match methods

By default, `errors.Is` matches equal values along the chain. An error may also implement `Is` and declare a match. The post's Upspin-style example treats empty fields on the target as wildcards. That wildcard logic is the example, not the required body of every `Is` method. `errors.As` consults an `As` method when present. This post does not show that method. Do not invent the signature.

This page does not state a logging procedure. It does not weaken `wiki/tier1-sources/owasp/a09-logging-monitoring.md`. Error text does not include a secret. Do not classify by comparing strings. The testing pages require `errors.Is`, `errors.As`, or a nil check.

## Agent Guidance

### Do

- Use `%w` when the caller must inspect the inner error with `errors.Is` or `errors.As`.
- Use `%v` or `%s` when the inner error must not become part of the API.
- Document the sentinels and types callers may rely on.
- Return a wrapped sentinel, not the bare value, when the contract says the function wraps that sentinel.
- Give a custom container `Unwrap` only when the inner error is part of the contract.
- Keep `err != nil` as the failure test.

### Do Not

- Do not wrap every error because the conclusion hopes wrapping becomes common.
- Do not wrap `*os.PathError`, `sql.ErrNoRows`, or another package's error unless this API commits to it.
- Do not inspect with `==`, a type assertion, or the error string. The FAQ's `io.EOF` exception is the FAQ's, not a general `==` permission.
- Do not invent an `As` method signature. Do not invent `errors.Join` or a second `%w`. This post has one `%w` argument, and it must be an error.
- Do not apply a company `%w` placement rule. The Google best-practices page was not read.
- Do not put a secret in the error text.

## Checklist

- [ ] `%w` is used only where the inner error is part of the API, and its argument is an error
- [ ] An implementation-detail error is formatted with `%v` or `%s`, not `%w`
- [ ] Call sites use `errors.Is` for sentinels and `errors.As` for types
- [ ] A documented wrapping function does not return the bare sentinel
- [ ] The error string is not compared, and it contains no secret

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/owasp/a09-logging-monitoring.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier3-working/golang-production/google-style-decisions.md
- wiki/tier3-working/golang-production/error-handling.md
- wiki/tier3-working/golang-production/errors-are-values.md
- wiki/tier3-working/golang-production/error-value-faq.md
- wiki/tier3-working/golang-testing/overview.md

## Source

Damien Neil and Jonathan Amsterdam, "Working with Errors in Go 1.13", The Go Blog, 17 October 2019. https://go.dev/blog/go1.13-errors. © The Go Authors. BSD-3-Clause. Structured summary in `references/golang-production/go1-13-errors.md`.
