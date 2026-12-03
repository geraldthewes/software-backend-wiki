# Table-Driven Tests (Tier 3)

> **Tier 3** | Source: Go Wiki, TableDrivenTests | Authority: working | Derives From: SWEBOK KA5, `wiki/tier3-working/golang-testing/test-comments.md`

## Summary

A table-driven test is a loop, not a framework. Each entry holds the inputs, the expected results, and usually a name. The loop body is written once, so its failure message has to carry the case. Reach for a table when a test is being copied.

Uber's page names the slice `tests` and the row `tt`, with `give` and `want` prefixes. Use those names. Uber's `testify` calls do not come with them. The failure text still follows Test Comments: function, input, got, want.

## Key Concepts

### Shape

A slice of structs runs in source order, which is what a reader wants when a failure should be stable. A map is appropriate when the test must not depend on order, because map iteration order is unspecified. Prefer the slice unless that independence is the point.

`t.Errorf` does not stop the loop. That is useful: one run can show that every input fails, or only the odd ones, or only the powers of two.

Call `t.Run` with a name taken from the case. The name is an identifier, not a sentence, and it contains no slash.

### Parallel

`t.Parallel` on the parent lets the test run beside other parallel tests. `t.Parallel` inside the subtest lets cases run beside each other. Cases must not share mutable state.

The wiki's listing tells the reader to uncomment `test := test` on Go before 1.22. On Go 1.22 and newer the variable declared by `for _, tt := range tests` is already per iteration. Do not add the capture on a current module. The 2016 subtest blog and the Uber page still describe the old capture. They lose on this point.

### When not to use a table

Different checks belong in different functions. A table whose body branches on `shouldCallX` or swaps in a different fake per row is the case Uber and Google both say to split. A short nil-versus-non-nil branch may stay when the rest of the body is the same.

## Agent Guidance

### Do

- Name the slice `tests` and the element `tt`.
- Put the empty value, the boundary, and the error input in the table.
- Run independent cases with `t.Parallel` when they do not share a process-wide resource such as the working directory or an environment variable.

### Do Not

- Do not copy the same check into four functions.
- Do not recapture the loop variable on Go 1.22 or newer.
- Do not store a `setup func()` on the row to hide a second test.

## Checklist

- [ ] One loop body serves every row
- [ ] The subtest name identifies the row without an index
- [ ] Parallel cases do not share mutable fixtures
- [ ] The module's Go version was checked before adding a loop-variable capture
- [ ] Rows that need different assertions are separate tests

## See Also

- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang-testing/test-comments.md
- wiki/tier3-working/golang-testing/subtests.md
- wiki/tier3-working/golang-testing/uber-test-tables.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Go Wiki, "TableDrivenTests", https://go.dev/wiki/TableDrivenTests. © The Go Authors, BSD-3-Clause. Structured summary in `references/golang-testing/table-driven-tests.md`.
