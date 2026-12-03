# Go Blog — The cover story

> Captured: 2026-12-03 from https://go.dev/blog/cover
> Rob Pike, 2013-12-02. Introduces the Go 1.2 coverage tool.
> © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.
> The 42.9% figure is the post's example of a weak suite. It is not a coverage target.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-testing/cover.md` from this summary.

The post argues that Go's syntax and the standard library's parser and printer make source-to-source tools practical (`gofmt`, `gofix`, and then cover). Coverage here means how much of a package's source the tests execute. The post defines 80% as 80% of statements. That sentence is a definition of the percentage, not a gate.

Traditional tools such as gcov instrument the binary. That is hard to map back to source, and it is not portable. An early Go tool worked that way. gccgo users can still use gcov. The `gc` compiler got source rewriting in Go 1.2.

`go test -cover` runs the cover tool, which rewrites the package before compilation. Each basic region gets an assignment that records that it ran. The counter maps back to a source position. The post says the assignment compiles to one move and costs about 3% on a typical test, so coverage can stay in the normal pipeline.

The worked example reports `coverage: 42.9% of statements` because several switch arms are untested. The HTML view (`go tool cover -html`) paints covered blocks green, uncovered red, and uninstrumented grey.

## Commands the post shows

```text
go test -cover
go test -coverprofile=coverage.out
go tool cover -func=coverage.out
go tool cover -html=coverage.out
go test -covermode=count -coverprofile=count.out
```

`-coverprofile` turns coverage on. `-func` prints a percentage per function.

## Modes

| Mode | Question |
|------|----------|
| `set` | Did the statement run? This is the default |
| `count` | How many times did it run? |
| `atomic` | Like `count`, using `sync/atomic`, for accurate counts when tests run in parallel |

The percentage does not change with the mode. `atomic` is expensive. `count` is enough for most heat maps. In count mode the HTML view uses greener shades for hotter statements, and a tooltip shows the count. The post notes that the same data can be read as a crude profile.

## What the numbers are not

Instrumentation is by block, usually bounded by braces, not by source line and not by every branch. A closing brace is attributed to the block it closes; an opening brace looks like it sits outside. In `f() && g()` the tool does not instrument the calls separately, so the display can show `g` running as often as `f` even when `g` was skipped. The post says gcov also presents this imperfectly because it is line-based.

SWEBOK KA5's unit-level targets are statement coverage above 90% and branch coverage above 80%. This tool reports statement coverage. It does not report branch coverage. A high statement percentage does not imply a high mutation score. Do not treat the post's 42.9%, or its illustrative "80% of statements" definition, as the wiki's gate.
