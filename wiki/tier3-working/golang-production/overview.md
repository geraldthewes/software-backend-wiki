# Go Production Practices (Tier 3)

> **Tier 3** | Source: twenty-one Go production documents in `references/golang-production/` | Authority: working | Derives From: SWEBOK KA4

## Summary

This page is the working guide for writing and reviewing production Go. It reconciles twenty-one sources captured on 2026-12-03: Effective Go, the Go wiki's code-review comments, Google's style guide with its decisions and best practices, the Uber style guide, Rob Pike's proverbs, the Go blog and docs on modules, names, doc comments, gofmt, errors, context, pipelines, and slog, and Dave Cheney's Practical Go.

SWEBOK KA4 wins on construction: readable code, coding standards, and less accidental complexity. OWASP wins on what may be logged and on how keys are generated. Official Go documents win over company guides and blog posts. A later official document wins over an older one on the same topic. Google's style guide is the canonical, normative style in this set. Decisions are normative and not canonical. Best practices are neither. Tests stay on `wiki/tier3-working/golang-testing/overview.md`.

The older pages under `wiki/tier3-working/golang/` stay. Where one of them disagrees with this set, this set wins, because each rule here is tied to a fetched document.

## Key Concepts

### Source map

| Page | Source | Read it for |
|------|--------|-------------|
| `wiki/tier3-working/golang-production/effective-go.md` | Effective Go, 2009 baseline | Core language. Not generics, modules, or later libraries |
| `wiki/tier3-working/golang-production/code-review-comments.md` | Go Wiki, Code Review Comments | The review laundry list. gofmt, then the non-mechanical comments |
| `wiki/tier3-working/golang-production/google-style.md` | Google style index | Which Google document is normative, and which is canonical |
| `wiki/tier3-working/golang-production/google-style-guide.md` | Google style guide | Clarity, simplicity, concision, maintainability, consistency. gofmt. MixedCaps. No fixed line length |
| `wiki/tier3-working/golang-production/google-style-decisions.md` | Google style decisions | Names, imports, errors, contexts, `any`, `crypto/rand`. Reviewers use it |
| `wiki/tier3-working/golang-production/google-style-best-practices.md` | Google best practices | Encouraged patterns, including where `%w` goes. Not a gate |
| `wiki/tier3-working/golang-production/uber-style.md` | Uber style guide | Concrete habits that survive the conflicts below |
| `wiki/tier3-working/golang-production/go-proverbs.md` | Rob Pike, 2015 | Orientation. Not an exception to a documented rule |
| `wiki/tier3-working/golang-production/module-layout.md` | Organizing a Go module | Guidelines by project kind. Not one required tree |
| `wiki/tier3-working/golang-production/package-names.md` | Sameer Ajmani, 2015-02-04 | Short names, no stutter, no grab-bag package |
| `wiki/tier3-working/golang-production/doc-comments.md` | Go doc comments | Current comment syntax, including `Deprecated:` |
| `wiki/tier3-working/golang-production/gofmt.md` | Andrew Gerrand, 2013-01-23 | Why formatting is not a review topic |
| `wiki/tier3-working/golang-production/error-handling.md` | Andrew Gerrand, 2011-07-12 | The error interface. Wrapping rules here are historical |
| `wiki/tier3-working/golang-production/errors-are-values.md` | Rob Pike, 2015-01-12 | Handle an error once. Do not hide the check |
| `wiki/tier3-working/golang-production/go1-13-errors.md` | Neil and Amsterdam, 2019-10-17 | `%w`, `errors.Is`, `errors.As` |
| `wiki/tier3-working/golang-production/error-value-faq.md` | Go Wiki, Error Values FAQ | When to wrap. Standard library, not `xerrors` |
| `wiki/tier3-working/golang-production/context.md` | Sameer Ajmani, 2014-07-29 | Deadline, cancel, request values. Package `context` |
| `wiki/tier3-working/golang-production/context-and-structs.md` | Barkhuysen and Proud, 2021-02-24 | Do not store a Context, and the rare retrofit |
| `wiki/tier3-working/golang-production/pipelines.md` | Sameer Ajmani, 2014-03-13 | Stages and leaks. New cancellation uses `context` |
| `wiki/tier3-working/golang-production/slog.md` | Jonathan Amsterdam, 2023-08-22 | `log/slog` for a new service |
| `wiki/tier3-working/golang-production/practical-go.md` | Dave Cheney, QCon China | Advice where the documents above are silent |

### Authority resolution

| Conflict | Winner | Rule an agent applies |
|----------|--------|------------------------|
| A company guide, a proverb, or Practical Go disagrees with an official Go document | The official document | Follow the Go blog, the Go wiki, or the current language doc |
| Effective Go disagrees with a later official doc, or it is silent on generics, modules, wrapping, context, or slog | The later document | Effective Go's own note says it is not actively updated. Use it for the core language it still describes |
| Google decisions or best practices disagree with the style guide | The style guide | The guide is canonical. Decisions are normative and subordinate. Best practices are neither |
| Uber's soft limit of 99 characters, or a review that counts columns | Google style guide and the code-review comments | There is no fixed line length. Refactor a line that is hard to read. Do not split before an indentation change, and do not break a long string to hit a column. 80 and 100 are optional comment wraps, not a code gate |
| Uber prefixes an unexported global with `_` | Google decisions on underscores | Names do not contain underscores, except a generated package imported only by generated code, a `Test` / `Benchmark` / `Example` name, or a rare syscall or cgo identifier |
| Uber's import block has two groups, and the file also has protobuf or side-effect imports | Google decisions on import grouping | Standard library, then other packages, then protocol-buffer imports, then side-effect imports |
| Uber's listings call `assert` or `require`, or name `zap` for a new service | This page and the testing overview | New tests use `testing` and `cmp`. New services use `log/slog`. Do not migrate a repository that already uses `testify`, zap, or `go.uber.org/atomic` unless the change asks for that |
| Cheney's default is not to create a package | Module layout, and Google's package-size section | One package when clients must use the types together. A distinct idea may be a small package. A whole program in one package is likely too large. The package-size section is not normative |
| The 2011 error post shows string errors and type switches | The Go 1.13 blog and the error FAQ | Check the error. Wrap with `%w` only when the caller may use `errors.Is` or `errors.As`. Do not wrap an implementation detail the caller must not depend on. Do not classify by the error string |
| Where to put `%w` in the message | Google best practices, as a working default | At the end, so the text runs newest to oldest. A sentinel category prints first. Do not use `%w` for a note that is only for humans, for a log line, or at a boundary that translates the failure into a canonical status. This placement is not a canonical gate |
| Returning an error and also logging it | Pike, Cheney, and the best-practices page | Handle it once. If the function returns the error, it usually does not also log it |
| Storing `context.Context` in a struct | The 2021 blog, with the decisions exception | Do not store it. Pass it as the first parameter. The rare retrofit is a compatibility case such as `net/http.Request`, after a duplicate `Context` function was impractical. Google also allows a field when a method must match an interface the module does not control. Do not put a context field on a long-lived value shared by every call |
| A custom context type, or an interface other than `context.Context` | Google decisions | No exceptions |
| `context.Background` in a library or a test | Google decisions | `main` and `init` may use it. Tests prefer `(testing.TB).Context()` when that method exists. A handler uses `req.Context()`. A stream uses the stream's context |
| A new pipeline copies the 2014 `done` channel | The context pages | Cancel with `context.Context`. The 2014 article is how the leak was explained |
| A new service adds zap or logrus because Uber names zap | The slog blog | Use `log/slog`. Leave an existing logger in place during unrelated work |
| What a production log line must contain, and whether a secret may appear | `wiki/tier3-working/observability/structured-logging.md` and OWASP A09 | The slog blog does not weaken those pages. Do not log credentials or tokens |
| `math/rand` for a key, including a throwaway key | Google decisions and the code-review comments | Use `crypto/rand`. OWASP A02 still applies |
| A style-only rewrite of a repository | The Google style index | The documents do not justify a large change whose only purpose is to remove style differences |
| `wiki/tier3-working/golang/idioms.md`, `concurrency.md`, or `toolchain.md` disagrees with a page in this directory | This directory | Keep the older page. Apply the sourced rule |

### What new Go code does

Format with `gofmt`. Name with MixedCaps. Keep the package name short, lower case, and free of underscores and of the exported identifier it qualifies. Document every exported name with a doc comment. Return an `error` as the last result and check it. Pass `context.Context` first. Give every goroutine a way to stop. Log a new service with `log/slog`.

## Agent Guidance

### Do

- Run `gofmt` before review. `goimports` may fix imports and must not undo gofmt.
- Prefer `any` to `interface{}` in new code. Use a type parameter only when more than one concrete type is a real requirement.
- Wrap with `%w` when the caller has a contract to inspect the chain. Put `%w` at the end, or put a sentinel category first.
- Put packages other modules must not import under `internal`. Put programs in `cmd/<name>` when the module also exports packages or contains non-Go files.
- Read `crypto/rand` for key material. Encode text as hexadecimal or base64.
- Follow `wiki/tier3-working/golang-testing/overview.md` when the change includes tests.

### Do Not

- Do not enforce a 99-character line, or any other column count, on code.
- Do not prefix an unexported global with `_`.
- Do not import `golang.org/x/xerrors` in a module that is on Go 1.13 or newer.
- Do not store a `Context` on a long-lived struct, and do not invent a context type.
- Do not start a goroutine without knowing when it stops.
- Do not add zap, logrus, or `testify` to a new module because a guide's listing uses them.
- Do not log a secret. Do not use `math/rand` for a key.
- Do not open a style-only rewrite to apply Uber or to chase Effective Go.
- Do not treat a proverb as permission to skip a documented rule.

## Checklist

- [ ] `gofmt` is clean. There is no column-count failure
- [ ] Names are MixedCaps. Package names are short, lower case, and do not stutter
- [ ] Exported names have doc comments. A deprecation starts with `Deprecated:`
- [ ] Errors are checked. `%w` is used only when the caller may inspect the chain. The error string is not how the code classifies the error
- [ ] `context.Context` is the first parameter and is not stored on a long-lived struct
- [ ] Every new goroutine can stop
- [ ] A new service logs with `log/slog`. The line does not contain a secret
- [ ] Keys come from `crypto/rand`
- [ ] The module layout matches a project kind on the layout page
- [ ] Tests, if any, follow the Go testing overview. No new `testify` import

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/golang-production/google-style-guide.md
- wiki/tier3-working/golang-production/go1-13-errors.md
- wiki/tier3-working/golang-production/context-and-structs.md
- wiki/tier3-working/golang-production/slog.md
- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang/toolchain.md
- wiki/tier3-working/checklists/pre-commit.md

## Source

Structured summaries in `references/golang-production/` of the twenty-one documents listed in `references/golang-production/SOURCE.txt`, captured 2026-12-03. Go documents © The Go Authors, BSD-3-Clause. Google Go style © Google, CC BY 3.0. Uber Go style guide © Uber Technologies, Inc., Apache-2.0. Go Proverbs, Rob Pike, 2015; the page states no text license. Practical Go, Dave Cheney; the fetched page states no license.
