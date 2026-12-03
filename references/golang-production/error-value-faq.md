# Error Values FAQ

> Captured: 2026-12-03 from https://go.dev/wiki/ErrorValueFAQ
> Go Wiki, Error Values FAQ, for the Go 1.13 design. © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/error-value-faq.md` from this summary.

The extract matches the wiki page. It is the FAQ for the Go 2 error-values proposal as shipped in Go 1.13. It does not contain a question titled "should I define my error as a type," and it does not choose sentinel over type or the reverse. Where an answer below is conditional, the condition is the FAQ's.

## xerrors

The proposal adds behavior to `errors` and `fmt` in Go 1.13. `golang.org/x/xerrors` exists for earlier Go. The FAQ suggests `xerrors` for backwards compatibility. When you no longer support Go before 1.13, use the corresponding standard library functions. The FAQ itself uses `errors` and `fmt` from Go 1.13.

New code that does not support those old versions uses the standard library. Do not tell that code to import `golang.org/x/xerrors`. One later answer says a type with `Unwrap` works with `Is` and `As` in both `errors` and `xerrors`. That names the compatibility package. It is not an import for new code.

## How should I change my error-handling code to work with the new features?

Be prepared that errors you receive may be wrapped.

- A comparison with `==` becomes `errors.Is`. `err == io.ErrUnexpectedEOF` becomes `errors.Is(err, io.ErrUnexpectedEOF)`.
- `if err != nil` stays as it is.
- Comparisons to `io.EOF` need not change, because `io.EOF` should never be wrapped. The FAQ states that about `io.EOF` only. Do not generalize it to other sentinels.
- A type assertion or type switch becomes `errors.As`. `if e, ok := err.(*os.PathError); ok` becomes `var e *os.PathError` and `errors.As(err, &e)`.
- Use that same pattern to test whether an error implements an interface. The FAQ calls a pointer to an interface appropriate in this rare case. It does not show the interface snippet.
- Rewrite a type switch as a sequence of if-else checks.

## When should fmt.Errorf with %v or %s switch to %w?

Code that does `fmt.Errorf("while frobbing: %v", err)` still works. It builds a string that includes the text of `err`. Changing `%v` to `%w` does not change that string. It does wrap `err`, so the caller can use `errors.Unwrap`, `errors.Is`, or `errors.As`.

Use `%w` when you want to expose the underlying error. That can expose an implementation detail and constrain later changes. Callers can depend on the type and the value, so changing the wrapped error can break them.

The FAQ's example is `pkg.AccessDatabase` using `database/sql` and encountering `sql.ErrTxDone`. With `fmt.Errorf("accessing DB: %v", err)`, callers do not see that sentinel in the returned error. With `%w`, a caller can write `errors.Is(err, sql.ErrTxDone)`, and the function must keep returning `sql.ErrTxDone` or it will break clients, even if the database package changes. One sentence of the FAQ spells the sentinel `sql.ErrTxtDone`. The name it introduces, and the name in the `errors.Is` example, is `sql.ErrTxDone`. Do not invent a sentinel spelled `ErrTxtDone`.

## How can I add context without breaking clients?

Today the code is `return err`. Replacing it with `fmt.Errorf("more info: %v", err)` can break clients because the identity of `err` is gone and only the message remains.

`fmt.Errorf("more info: %w", err)` still breaks clients that test with `==` or a type assertion. The first answer says those clients should move to `errors.Is` and `errors.As`. If you can be sure they have, then changing `return err` to `return fmt.Errorf("more info: %w", err)` is not a breaking change. The FAQ does not say it is safe without that condition.

## I'm writing new code, with no clients. Should I wrap?

The FAQ does not say to always wrap.

With no clients, compatibility does not force the choice. Two considerations still oppose each other:

- Letting client code see underlying errors can help it decide, which can make better software.
- Every error you expose becomes part of the API. Clients may rely on it, and then you cannot change it.

Weigh that for each error. The FAQ says the same kind of choice exists for any feature: client-visible, or an implementation detail.

There is an intermediate choice that is specific to errors. People can read details in the message without programs receiving the error value. One way is `fmt.Errorf` with `%s` or `%v`. Another is a custom error type that puts the details in `Error` and does not define `Unwrap`.

That second way is the closest the FAQ comes to "define my error as a type." It is optional, and it is specifically a type without `Unwrap`. The extract has no question that says you should define errors as types, and no answer that says you should prefer a sentinel to a type.

## I maintain an error-checking predicate. How should I adapt it?

The package exports `IsX(error) bool`. A natural change is to make `IsX` unwrap and test each error in the chain. The FAQ advises against that. The behavior change can break users.

Do what `os` did. Most of its predicates were left alone. `os.IsExist` was not changed to unwrap. Instead, `errors.Is(err, os.ErrExist)` behaves like `os.IsExist` except that `Is` unwraps. The FAQ says that was done by `syscall.Errno` implementing `Is`, as the `errors.Is` documentation describes. It does not show that method. `errors.Is` exists only in Go 1.13 and later, so it is safe there. For older Go, the FAQ says to unwrap recursively yourself and call `os.IsExist` on each underlying error. That older-Go path is not the instruction for new code that has already dropped pre-1.13.

The `Is` technique works only if you control the errors being wrapped, so you can add `Is` methods. Then:

- Do not change `IsX`. Do change its docs to say it does not unwrap.
- If you have no sentinel yet, add `var ErrX = errors.New("has property X")`.
- Add an `Is` method on the types for which `IsX` is true. `Is` returns true if its argument equals `ErrX`.

If you do not control every error that can have the property, either add a separate function that unwraps, or leave unwrapping to callers. Either way, document that `IsX` does not unwrap. The FAQ's separate function is the shape to record, not a required name:

```go
func IsXUnwrap(err error) bool {
    for e := err; e != nil; e = errors.Unwrap(e) {
        if IsX(e) {
            return true
        }
    }
    return false
}
```

## I have a type that implements error and holds a nested error. How should I adapt it?

If the type already exposes the nested error, add `Unwrap`.

```go
func (e *MyError) Unwrap() error { return e.Err }
```

The type then works with `Is` and `As`. The FAQ also names `xerrors` there; see the compatibility note above. The standard library did this for `os.PathError` and similar types.

`Unwrap` is the right choice when the nested error is exported or otherwise visible outside the package, including through a method such as `Unwrap`. If it is not visible, the FAQ says you probably should keep it that way. Returning it from `Unwrap` lets clients depend on its type, which can expose implementation details and constrain the package. It points back at the `%w` discussion.

The extract ends at this question. It does not add a further answer about naming, error strings as a classification method, or a duty to wrap.

## Strings

The FAQ's string claim is narrow. `%w` and `%v` produce the same text. `%v` and `%s` put the underlying text into a new error and drop the identity. `%w` keeps the identity for `Unwrap`, `Is`, and `As`. Nothing in the FAQ says to classify an error by comparing those strings.

## Source

Go Wiki, "Error Values: Frequently Asked Questions", for the Go 1.13 design. https://go.dev/wiki/ErrorValueFAQ. © The Go Authors. BSD-3-Clause. https://go.dev/LICENSE
