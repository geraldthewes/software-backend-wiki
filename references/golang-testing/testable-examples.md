# Go Blog — Testable Examples

> Captured: 2026-12-03 from https://go.dev/blog/examples
> Andrew Gerrand, 2015-05-07.
> © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-testing/testable-examples.md` from this summary.

An example is a snippet shown as package documentation and executed as a test. On pkg.go.dev a reader can run it. Executable documentation does not drift from the API. The standard library uses them (the post points at `strings.Contains`).

## Shape

Examples live in `_test.go` files. They take no arguments and start with `Example`, not `Test`. `go test` compiles them and, when they have an output comment, runs them.

The post's `ExampleString` is in `package reverse_test`, prints `reverse.String("hello")`, and ends with `// Output: olleh`. The external test package is what a caller imports, so the example matches user code.

The testing harness captures standard output and compares it to the output comment, ignoring nothing the post states beyond that match. A wrong comment fails with `got` and `want`. With no output comment, the example is compiled and not executed. Use that for code that cannot run as a unit test, such as a network call, while still proving it builds.

Current `testing` docs, captured the same day against go1.27.4, add `Unordered output:` for lines that may appear in any order, and they say the comparison ignores leading and trailing space. This 2015 post does not mention `Unordered output:`. Prefer the package page for that form.

## Names

| Function | Documents |
|----------|-----------|
| `Example` | The package |
| `ExampleFoo` | Function or type `Foo` |
| `ExampleBar_Qux` | Method `Qux` of type `Bar` |
| `ExampleString_second` | Another example of `String`. The suffix starts with an underscore and a lowercase letter |

The package docs, which are newer than this post, also show `ExampleT_M_suffix` and `Example_suffix`. Use those names when attaching an example to a method or to the package as a whole with a suffix.

## Whole file

When one function is not enough, because a method cannot be declared inside a function, use a whole-file example: a `_test.go` file with exactly one example function, no test or benchmark functions, and at least one other package-level declaration. Godoc shows the entire file. A package may have several such files, one example each. The post's illustration is `sort_test` with a `Person` type and a `ByAge` slice that implements `sort.Interface`, then `Example` with a multi-line `// Output:` comment.
