# Testable Examples (Tier 3)

> **Tier 3** | Source: Andrew Gerrand, Go Blog, 2015-05-07 | Authority: working | Derives From: `wiki/tier3-working/golang-testing/testing-package.md`

## Summary

An example is a snippet shown as package documentation and executed as a test. On pkg.go.dev a reader can run it. Because the snippet is compiled with the tests, it does not drift away from the API. The standard library uses them. The post points at `strings.Contains`.

The post is from 2015. The output-comment rules on the `testing` package page are newer and win where they add detail. In particular, `Unordered output:` and the rule that leading and trailing space are ignored come from the package docs. This post does not mention `Unordered output:`.

## Key Concepts

Examples live in `_test.go` files. They take no arguments and start with `Example`, not `Test`. `go test` compiles them. When they have an output comment, `go test` runs them and compares standard output to the comment.

The post's `ExampleString` is in `package reverse_test`. It prints `reverse.String("hello")` and ends with `// Output: olleh`. The external test package is the one a caller imports, so the example matches user code. An example inside `package reverse` would not show that import.

A wrong comment fails with `got` and `want`. With no output comment, the example is compiled and not executed. Use that form for a snippet that must build and cannot run as a unit test, such as a call that needs the network.

### Names

| Function | Documents |
|----------|-----------|
| `Example` | The package |
| `ExampleFoo` | Function, type, or constant `Foo` |
| `ExampleBar_Qux` | Method `Qux` of type `Bar` |
| `ExampleString_second` | A second example of `String`. The suffix starts with an underscore and a lowercase letter |

The package docs, which are newer, also show `ExampleT_M_suffix` and `Example_suffix`. Use those names when the suffix attaches to a method or to the package.

### Whole-file examples

A method cannot be declared inside a function. When the snippet needs extra types, use a whole-file example: a `_test.go` file with exactly one `Example` function, no `Test` or `Benchmark` or `Fuzz` function, and at least one other package-level declaration. Godoc shows the entire file. A package may have several such files, one example each. The post's illustration is `sort_test` with a `Person` type and a `ByAge` slice that implements `sort.Interface`, then `Example` with a multi-line `// Output:` comment.

## Agent Guidance

### Do

- Put examples of exported API in `package foo_test`.
- End a runnable example with `// Output:` and the exact text, or with `// Unordered output:` when the package docs' line-order rule applies.
- Use a whole-file example when the snippet needs its own types.

### Do Not

- Do not put a `Test` function in a whole-file example.
- Do not rely on this post for `Unordered output:`. Use the `testing` package page.
- Do not write an example that dials the network and then expect `go test` to execute it. Omit the output comment so it is compile-only, or replace the network with a fake in a normal test.

## Checklist

- [ ] The function is `Example`, `ExampleName`, or `ExampleType_Method`, with an optional `_suffix` that starts with a lowercase letter
- [ ] Public examples use `package foo_test` and show the import
- [ ] A runnable example has an output comment that matches stdout
- [ ] A compile-only example has no output comment on purpose
- [ ] A whole-file example is the only example in that file and the file has no test, benchmark, or fuzz function

## See Also

- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang-testing/testing-package.md
- wiki/tier3-working/golang-testing/add-a-test.md
- wiki/tier3-working/golang-testing/google-useful-test-failures.md
- wiki/tier2-core/engineering-playbook/documentation-practices.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Andrew Gerrand, "Testable Examples in Go", The Go Blog, 2015-05-07, https://go.dev/blog/examples. © The Go Authors, BSD-3-Clause. Structured summary in `references/golang-testing/testable-examples.md`. Output-comment additions are from the `testing` package docs rendered for go1.27.4.
