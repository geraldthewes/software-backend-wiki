# Error Handling and Go (Tier 3)

> **Tier 3** | Source: Andrew Gerrand, "Error handling and Go", The Go Blog, 12 July 2011 | Authority: working
>
> Tier 3. SWEBOK KA4 wins. For inspection and wrapping, the Go 1.13 blog and the Error Values FAQ win over this 2011 post and over company guides. A non-normative Google page, `wiki/tier3-working/golang-production/google-style-best-practices.md`, discusses `%w` placement. This ingest has not read that page and does not state its rule. The FAQ and the 1.13 blog are the language contract.

## Summary

Gerrand's 2011 post is the introduction to `error` as a value you check. The interface is one method, `Error() string`. `errors.New` and the `fmt.Errorf` of that year build a string. A custom type can carry data the string does not, so a caller can inspect the value instead of the sentence. Ordinary failures in the post are returned errors. Panic is not how those failures are reported.

The post predates Go 1.13. It does not wrap. Its type assertions are the old way to inspect. For `%w`, `errors.Is`, and `errors.As`, use `wiki/tier3-working/golang-production/go1-13-errors.md` and `wiki/tier3-working/golang-production/error-value-faq.md`. The extract never names `os.PathError`. Custom types with extra fields are the idea it actually teaches.

## Key Concepts

### The interface

```go
type error interface {
    Error() string
}
```

A non-nil `error` means the operation failed. `fmt` prints it by calling `Error`. The post's usual constructor is `errors.New`. The `Error` text should carry context: `os.Open` formats as `open /etc/passwd: permission denied`, not only `permission denied`.

### What 2011 fmt.Errorf is

In this post, `fmt.Errorf` formats like `Printf` and returns an error from `errors.New`. That is a new string. It does not preserve the previous error for `errors.Is` or `errors.As`. Using it to add words is not wrapping.

### Custom data

A type with `Error() string` can hold fields. The post's cases are a `NegativeSqrtError` that is the invalid number, and `json.SyntaxError`, whose `Offset` is not in the default text. Callers in the post use a type assertion. That inspection is historical. New code uses `errors.As` or `errors.Is`.

Extra methods are allowed. The post shows `net.Error` with `Timeout` and `Temporary`, tested by a type assertion. Record it as an example of methods beyond `Error`. Do not adopt `Temporary` from this page, and do not keep the assertion.

### Where the check goes

Check the error where the failure happens. The post contrasts that with exceptions that are only sometimes caught. If many handlers repeat the same response, the post folds the check into one `ServeHTTP` on a function type. That is one illustration, not a required HTTP framework. Returning a concrete error type to ordinary callers is usually a mistake; the post's exception is a type that only the single handler function sees. It cites the Go FAQ for the mistake and does not reproduce that answer.

The introductory `log.Fatal` prints and stops a short program. Handler code in the same post returns the error. Do not take `log.Fatal` as the library pattern. A comment in the post says `os.Error`. That is the old name. Do not look for that type.

Panic appears once, as an optional net for a programming error inside the handler, so the user does not see an inscrutable message. A missing record, a bad argument, and a failed open are returned errors.

The post's `appError` example logs the full error and shows the user a separate message and status. That is the example. It is not a logging procedure. This page does not weaken `wiki/tier1-sources/owasp/a09-logging-monitoring.md`. Error text does not include a secret.

## Agent Guidance

### Do

- Treat `error` as a value. Check it at the caller.
- Return an error for an ordinary failure. Do not panic for it.
- Put data the caller must use on a custom type, not only in the sentence.
- Include context in the error text, as the post's open error includes the operation and the path.
- Classify with `errors.Is`, `errors.As`, or a nil check, as the testing pages already require.
- Read the 1.13 blog and the FAQ before wrapping or inspecting.

### Do Not

- Do not use this post's `fmt.Errorf` as the way to wrap. It only builds a string.
- Do not classify with a type assertion, a type switch, or by comparing error strings.
- Do not copy the App Engine handler, and do not return a concrete error type to ordinary callers.
- Do not treat `log.Fatal` or `Temporary` as rules from this page.
- Do not invent a logging procedure. Do not put a secret in the error text. A09 still applies.

## Checklist

- [ ] An ordinary failure is a returned `error`, and the caller checks it
- [ ] Panic is not the report for a failed open, a bad argument, or a missing record
- [ ] Data the caller must inspect is on a type, and the check is `errors.Is` or `errors.As`
- [ ] A string built with `fmt.Errorf` is not treated as a wrap
- [ ] The error text has context and does not include a secret

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/owasp/a09-logging-monitoring.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier3-working/golang-production/errors-are-values.md
- wiki/tier3-working/golang-production/go1-13-errors.md
- wiki/tier3-working/golang-production/error-value-faq.md
- wiki/tier3-working/golang/idioms.md
- wiki/tier3-working/golang-testing/overview.md

## Source

Andrew Gerrand, "Error handling and Go", The Go Blog, 12 July 2011. https://go.dev/blog/error-handling-and-go. © The Go Authors. BSD-3-Clause. Structured summary in `references/golang-production/error-handling.md`.
