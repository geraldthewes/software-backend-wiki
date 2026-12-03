# Uber Go Style Guide — Test Tables

> Captured: 2026-12-03 from https://github.com/uber-go/guide/blob/master/src/test-table.md
> © Uber Technologies, Inc. Apache-2.0.
> Structured summary. Not a reproduction. The page's listings use testify (`require`, `assert`). Those calls conflict with the Go Wiki and Google style and are not the practice this wiki adopts.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-testing/uber-test-tables.md` from this summary.

Use a table with subtests when the same logic runs against many conditions and only inputs and outputs change. The page's preferred shape replaces four copied `SplitHostPort` checks. Tables make it easier to add context to errors, to delete duplicate logic, and to add a case.

Names: the slice is `tests`, each element is `tt`, inputs use a `give` prefix, outputs use a `want` prefix (`give`, `wantHost`, `wantPort`). The subtest name is `tt.give` when that string identifies the case.

## Complexity

Do not put conditional assertions or other branching in the subtest. Do not use a table when each row needs different logic. Split into several tables or several `Test` functions. Large conditional tables are hard to debug.

Ideals the page names:

- Test the narrowest behavior.
- Keep "test depth" small: fewer assertions that depend on earlier assertions, in the sense of cyclomatic complexity. Conditional assertions are the problem.
- Every field of the case struct is used by every case.
- The same test logic runs for every case.

Concrete smells: columns such as `shouldError`, `shouldCallX`, `expectCall`, and `setupMocks func(...)`; `if` statements that install different mock expectations per row. A single success-versus-failure branch is acceptable when the body stays short, with a field like `shouldErr` or `wantErr`.

When behavior changes only with the input, one table shows the change better than splitting comparable cases apart.

The page's bad example is a table that configures two mocks from booleans and then branches on `wantErr`. The good example is two functions, `TestShouldCallX` and `TestShouldCallYAndFail`, each with the mock setup written out. Both still call `require` and `assert`. Keep the split. Write the checks with `t.Errorf` and `cmp`, not testify.

## Parallel

The page says a parallel subtest must redeclare the loop variable so the goroutine does not observe a later iteration. It shows `t.Run` then `t.Parallel` without an explicit `tt := tt` in the captured text, and the prose says the declaration is required. The Go wiki's table page dates that capture to Go before 1.22. Follow the wiki: on Go 1.22 and newer, do not add the capture.
