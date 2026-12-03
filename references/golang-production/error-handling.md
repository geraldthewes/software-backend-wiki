# Error handling and Go

> Captured: 2026-12-03 from https://go.dev/blog/error-handling-and-go
> Andrew Gerrand, 12 July 2011. © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/error-handling.md` from this summary.

## Scope

This post predates Go 1.13. It does not describe `%w`, `Unwrap`, `errors.Is`, or `errors.As`. It does not name `os.PathError`. Wrapping and inspection for new code are in `go1-13-errors.md` and `error-value-faq.md`. The 2011 `fmt.Errorf` is a string constructor, not a wrapping API.

## The error value

Go reports an abnormal state with an `error` value. `os.Open` is `func Open(name string) (file *File, err error)`. The caller checks `err != nil`. The introductory snippet then calls `log.Fatal(err)`, which prints and stops. That is a short program, not the post's library or handler pattern. Later handler code returns the error.

`error` is a predeclared interface. The shape is the whole contract the post gives:

```go
type error interface {
    Error() string
}
```

Any value with that method is an error. `fmt` prints an error by calling `Error`. The usual implementation in this post is the `errors` package's unexported `errorString`, built by `errors.New(text)`. Callers are shown obtaining the text by `Error` or by printing. They are not shown asserting the concrete string type.

The `Error` text is responsible for context. The post's contrast: `os.Open` formats as `open /etc/passwd: permission denied`, not only `permission denied`.

## fmt.Errorf in this post

`fmt.Errorf` formats with `Printf` rules and returns an error created by `errors.New`. The post uses it so a square-root error can include the bad number. That result is a new string. It has no wrap, no chain, and no later `Unwrap`. Do not present this as how new code wraps an error.

The post says `fmt.Errorf` is often enough, and that a custom type is for when the caller must inspect data.

## Custom types carry data

A named type can be an error and hold data the string does not need to be parsed for.

`NegativeSqrtError` is a `float64` whose `Error` method formats the number. The post's "sophisticated caller" uses a type assertion. Callers that only print or `log.Fatal` see the same text. The assertion is the 2011 inspection style. It is not the inspection rule for new code.

`json.SyntaxError` has an unexported message and an `Offset int64` that `Error` does not show. The post's caller type-asserts, turns `Offset` into line and column, and returns a new `fmt.Errorf` string that includes the original error with `%v`. Simplified from Camlistore. Not a wrapping API.

The interface requires only `Error`. Other methods are allowed. The post shows `net.Error` embedding `error` with `Timeout() bool` and `Temporary() bool`. A crawler type-asserts to `net.Error` and, on `Temporary`, sleeps and continues; any other non-nil error stops with `log.Fatal`. Record that example as 2011. Do not adopt `Temporary` as a rule, and do not keep the type assertion as the way to classify.

## Check at the failure; repetition is centralized, not skipped

The post's design point: check errors where they occur. That is contrasted with exceptions that are thrown and only sometimes caught. Checks can be verbose. The remedy in the post is to move one repeated check into one place.

The HTTP walk-through is one illustration. Do not copy it as a required framework.

- Several handlers each called `http.Error` with status 500.
- `appHandler` is a function type that returns `error`. The handler returns the datastore or template error instead of writing the response itself.
- `ServeHTTP` on that function type calls the function and, on a non-nil error, writes the 500. The method receiver is the function.
- Registration uses `http.Handle`, because the value implements `http.Handler`, not `http.HandlerFunc`.

A second variant returns a concrete `*appError` with fields `Error error`, `Message string`, and `Code int`. `ServeHTTP` logs the full `Error` to the App Engine console (`c.Errorf`) and sends `Message` to the user with `Code`. A missing record is 404 with "Record not found"; a template failure is 500 with "Can't display record". The comment in the post says the value is `*appError`, not `os.Error` (the old name). The post says returning the concrete type rather than `error` is usually a mistake, points at the Go FAQ, and does not reproduce that FAQ. The exception it allows is that only `ServeHTTP` sees the value.

Ordinary failures in this section are returned errors: datastore get, template execute. They are not panics.

The post then lists ideas it does not specify: an HTML template, a stack trace in the response for an administrator, a constructor that stores a stack, and recovering panics inside the handler. The panic idea is only for programming errors: log them as critical and tell the user a serious error occurred, so the user does not see an inscrutable message. It cites Defer, Panic, and Recover. It is not how the post reports a failed open or a missing record. No recovery procedure is given. Do not invent one.

## Still true, and what not to copy

Still true after 1.13:

- An error is a value. Check it.
- Ordinary failure is an error return, not a panic.
- A custom type may carry data that `Error` does not fully expose.
- The error string should include the context a person needs. The post's open example includes operation and path.
- Returning a concrete error type to ordinary callers is usually a mistake. The post's exception is a type that never leaves the one function that handles it.

Historical. Do not use these as the wrapping or inspection design:

- `fmt.Errorf` / `errors.New` as if building a string preserved the previous error for programs.
- Type assertions and type switches as the way to classify, including the `net.Error` example.
- The App Engine program, `log.Fatal` as the library pattern, and `os.Error` as a type name.

The post never says to classify by comparing error strings. It never states a rule about secrets in error text. Logging the full error and showing the user a separate message is what the `appError` example does. It is not a logging standard.

## Source

Andrew Gerrand, "Error handling and Go", The Go Blog, 12 July 2011. https://go.dev/blog/error-handling-and-go. © The Go Authors. BSD-3-Clause. https://go.dev/LICENSE
