# The Cover Story (Tier 3)

> **Tier 3** | Source: Rob Pike, Go Blog, 2013-12-02 | Authority: working | Derives From: SWEBOK KA5, `wiki/tier2-core/testing-strategies/mutation-testing.md`

## Summary

Go 1.2 added `go test -cover`. The tool rewrites the package source so each basic region records that it ran, then compiles and tests that rewritten package. The result is statement coverage. It is not the breakpoint instrumentation gcov uses, and it is not branch coverage.

The post's worked example prints `coverage: 42.9% of statements` because several switch arms never run. That figure is a weak suite in the article. It is not a target. The sentence that 80% means 80% of statements defines the percentage. It is not a gate. SWEBOK KA5 still requires statement coverage above 90% and branch coverage above 80% on owned unit-level code. This tool reports one of those two. A high statement percentage does not imply a high mutation score. The mutation-testing page still owns that metric.

The toolchain page already runs `go test -race -cover ./...`. This page says what that percentage is. It does not add a second command to the CI sample.

## Key Concepts

### How the rewrite works

The post's premise is that Go's syntax and the standard library's parser and printer make source-to-source tools practical. `gofmt` and `gofix` came first. Cover followed. An earlier Go coverage tool instrumented the binary, which is hard to map back to source and is not portable. gccgo users can still use gcov. The `gc` compiler got the source rewrite in Go 1.2.

Each basic region gets an assignment that records that it ran. The counter maps back to a source position. The post says the assignment compiles to one move and costs about 3% on a typical test, so coverage can stay in the normal pipeline.

### Commands

```text
go test -cover
go test -coverprofile=coverage.out
go tool cover -func=coverage.out
go tool cover -html=coverage.out
go test -covermode=count -coverprofile=count.out
```

`-coverprofile` turns coverage on. `-func` prints a percentage per function. The HTML view paints covered blocks green, uncovered red, and uninstrumented code grey.

### Modes

| Mode | Question |
|------|----------|
| `set` | Did the statement run? This is the default |
| `count` | How many times did it run? |
| `atomic` | The same counts, with `sync/atomic`, so parallel tests do not lose updates |

The percentage does not change with the mode. `atomic` is the expensive one. Use it when the counts themselves must be right under `t.Parallel` or `-race`. `count` is enough for most heat maps. In count mode the HTML view uses greener shades for hotter statements, and a tooltip shows the count. The post notes that the same data can be read as a crude profile. It is not a substitute for a profiler. The 2013 count-mode figure for `fmt` is historical.

`testing.CoverMode` and `testing.Coverage`, described on the testing-package page, read the same run. They do not replace `go tool cover`.

### What a block is

Instrumentation follows blocks, usually bounded by braces. It does not follow source lines, and it does not follow every branch. A closing brace is attributed to the block it closes. An opening brace can look as if it sits outside the block. In `f() && g()` the tool does not instrument the calls separately, so the display can show `g` running as often as `f` even when `g` was skipped. The post says gcov presents the same situation imperfectly because it is line-based.

That gap is why KA5's branch target is not satisfied by the number `go test -cover` prints. Raise branch coverage with tests that take both sides of a condition. Do not add a test whose only effect is to touch a statement.

The post shows a rewritten function that assigns into `GoCover.Count`. That listing is how the tool works. It is not a style to copy into a package.

## Agent Guidance

### Do

- Run `go test -cover` to see which statements the unit tests never reach.
- Open `go tool cover -html` when a percentage is surprising, and add a case for the red block.
- Use `-covermode=atomic` when publishing counts from a parallel or `-race` run.
- Keep the KA5 unit-level targets, and keep a mutation-score plan for critical logic.

### Do Not

- Do not treat 42.9%, or the post's definitional "80% of statements", as the wiki's bar.
- Do not lower the branch target because this tool has no branch mode.
- Do not add an assertion-free test to paint a block green.
- Do not read a count-mode heat map as a profile.

## Checklist

- [ ] `go test -cover` is available in the same CI job that runs the unit tests
- [ ] The statement percentage is read as statement coverage, and branch coverage is judged separately
- [ ] A red block in the HTML view has a test, or an explicit reason it is unreachable
- [ ] Parallel count profiles use `-covermode=atomic`
- [ ] Critical logic still has the mutation-score plan from the Tier 2 page

## See Also

- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang-testing/testing-package.md
- wiki/tier2-core/testing-strategies/overview.md
- wiki/tier2-core/testing-strategies/mutation-testing.md
- wiki/tier3-working/golang/toolchain.md
- wiki/tier3-working/checklists/testing-review.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Rob Pike, "The cover story", The Go Blog, 2013-12-02, https://go.dev/blog/cover. Introduces the Go 1.2 coverage tool. © The Go Authors, BSD-3-Clause. Structured summary in `references/golang-testing/cover.md`. Coverage targets are from SWEBOK KA5.
