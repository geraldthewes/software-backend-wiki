# Working with Errors in Go 1.13

> Captured: 2026-12-03 from https://go.dev/blog/go1.13-errors
> Damien Neil and Jonathan Amsterdam, 17 October 2019. © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/go1-13-errors.md` from this summary.

This post is the language contract for wrapping and inspection, together with the Error Values FAQ. It wins over the 2011 post. It does not discuss `golang.org/x/xerrors`.

## Before 1.13, as this post describes it

Errors are values. The common test is `err != nil`. A specific condition was a sentinel and `==`:

```go
var ErrNotFound = errors.New("not found")
if err == ErrNotFound { /* not found */ }
```

A specific type was a type assertion or type switch. The post's `NotFoundError` struct carries `Name` and is asserted with `err.(*NotFoundError)`.

Adding context with `fmt.Errorf("decompress %v: %v", name, err)` keeps the previous text and discards everything else. A custom type can hold the original error instead. The post's `QueryError` has `Query string` and `Err error`, and `Error` joins them with `": "`. Callers type-assert and then compare the inner error: `e.Err == ErrPermission`. The post calls that looking inside, sometimes called unwrapping. `os.PathError` is named as another standard-library error that contains an error. The post does not show `PathError`'s fields.

## Unwrap and the chain

The important 1.13 addition is a convention. An error that contains another may have:

```go
func (e *QueryError) Unwrap() error { return e.Err }
```

If `e1.Unwrap()` returns `e2`, then `e1` wraps `e2`, and unwrapping `e1` yields `e2`. Repeating `Unwrap` is the error chain. The result may itself wrap.

`errors.Unwrap` returns the result of the `Unwrap` method, or nil when the error has no `Unwrap` method. The post says it is usually better to call `errors.Is` or `errors.As`, because those examine the whole chain in one call.

## errors.Is and errors.As

`errors.Is` compares to a value. `errors.As` tests a type. In the simple case `Is` is like `==` and `As` is like a type assertion. On a wrapped error they consider every error in the chain.

```go
if errors.Is(err, ErrNotFound) { /* not found */ }

var e *QueryError
if errors.As(err, &e) { /* e is the *QueryError */ }
```

The post says a pointer to a pointer looks odd and is correct: it is a pointer to a value of the error's type, and that type happens to be a pointer. The old `QueryError` plus `==` test becomes `errors.Is(err, ErrPermission)`, which is true if `err` or something it wraps is that permission error.

The post does not show `errors.As` against an interface.

## The verb is %w

`fmt.Errorf` grows a `%w` verb. When `%w` is present, the returned error has an `Unwrap` method that returns the `%w` argument. That argument must be an error. In every other way `%w` is identical to `%v`.

```go
return fmt.Errorf("decompress %v: %w", name, err)
```

Wrapping makes the inner error visible to `errors.Is` and `errors.As`. `fmt.Errorf("access denied: %w", ErrPermission)` then matches `errors.Is(err, ErrPermission)`.

`%v` does not do this. The post's non-wrapping form remains `fmt.Errorf("decompress %v: %v", name, err)`.

## Whether to wrap

There is no single answer. It depends on the context of the new error. Wrap to expose the original to callers. Do not wrap when that would expose implementation details.

`Parse` reading a complex structure from an `io.Reader` should wrap a read error if the caller should be able to inspect the underlying problem. The caller provided the reader, so exposing the reader's error makes sense. The post also wants line and column in the report. It does not show that formatting code.

`LookupUser` that calls `database/sql` should not return an error that unwraps to those calls if the database is an implementation detail. `fmt.Errorf("accessing DB: %v", err)` keeps `sql.ErrNoRows` out of the chain. `fmt.Errorf("accessing DB: %w", err)` lets a caller write `errors.Is(err, sql.ErrNoRows)`. That makes `sql.ErrNoRows` part of the API: the function must keep returning it, even if the package switches databases, or clients break.

Whether or not you wrap, the error text is the same. A person sees the same information. Wrapping is about whether programs get the underlying error so they can branch, or are refused it so the abstraction holds.

The conclusion hopes wrapping to add context will become commonplace, so programs can decide better and programmers can find bugs faster. That hope does not cancel "Whether to Wrap." Commonplace is not "always."

## Custom Is and As methods

By default an error in the chain matches a target when the two are equal. It may also match by implementing an `Is` method. The post's example, inspired by Upspin, is an `Error` with `Path` and `User`. `Is` accepts a `*Error` target and treats an empty field on the target as a wildcard. `errors.Is(err, &Error{User: "someuser"})` means the user field is `someuser`. That wildcard behavior is the example, not the required shape of every `Is` method. The required point is: equality is the default, and an `Is` method can declare another match.

`errors.As` consults an `As` method when one is present. This post does not show that method. Do not invent its signature.

## What a package may let callers rely on

A package that returns errors should describe which properties callers may rely on, and should not return properties they must not rely on.

The simplest specification is nil for success and non-nil for failure. Often that is enough.

For an identifiable condition such as "item not found," the post shows a sentinel `ErrNotFound` and a function documented to return an error wrapping that sentinel, using `fmt.Errorf("%q: %w", name, ErrNotFound)`.

Other existing patterns, listed and not ranked: return a sentinel directly, return a specific type, or return a value a predicate function can examine. In all of them, do not expose internal details.

Returning another package's error: convert it to a form that does not expose the underlying error, unless you will keep returning that specific error. The post's case is `os.Open`. The `*os.PathError` is an internal detail. Repackage with the same text using `%v`, because `%w` would let the caller unwrap the `*os.PathError`:

```go
return fmt.Errorf("%v", err)
```

If the function is defined as returning an error that wraps a sentinel, do not return that sentinel directly. The post's `DoSomething` is documented to return an error wrapping `ErrPermission`. Returning `ErrPermission` itself would let callers write `err == pkg.ErrPermission` and then break when context is added later. Return `fmt.Errorf("%w", ErrPermission)` so callers use `errors.Is`.

## What this post does not say

It does not say to compare error strings. It does not say every `fmt.Errorf` must use `%w`. It does not show `errors.Join` or more than one `%w`. It does not state a logging or secrets rule. It points at the earlier "Errors are values" post only as the decade of treating errors as values.

The three functions are `errors.Is`, `errors.As`, and `errors.Unwrap`. The verb is `%w`.

## Source

Damien Neil and Jonathan Amsterdam, "Working with Errors in Go 1.13", The Go Blog, 17 October 2019. https://go.dev/blog/go1.13-errors. © The Go Authors. BSD-3-Clause. https://go.dev/LICENSE
