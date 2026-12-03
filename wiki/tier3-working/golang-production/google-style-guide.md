# Go Style Guide (Tier 3)

> **Tier 3** | Source: Google Go Style Guide | Authority: working

## Summary

This is the canonical, normative Go style guide at Google. Everyone is expected to follow it. The principles, in the page's order, are clarity, simplicity, concision, maintainability, and consistency. Each principle below is the page's meaning, not a slogan. The guide assumes Effective Go and then tightens formatting, MixedCaps, and line length. This page does not override SWEBOK KA4 (`wiki/tier1-sources/swebok-v4/ka04-construction.md`). `gofmt` is mandatory and wins over every style preference. There is no fixed line length. Do not enforce a 99-column limit. Do not prefix names with underscores.

## Key Concepts

### Principles, in order

Clarity means the reader can see the code's purpose and its rationale. Readability is judged from the reader, not the author. Easy to read beats easy to write. "What is it doing?" is answered with clearer names, commentary where the reader would otherwise need private knowledge, whitespace, or a split into functions. There is no single technique. "Why is it doing that?" belongs in a comment when names are not enough: a language surprise (the page's example is a closure capturing a loop variable many lines away), a business rule (an access check that must tell a real user from an impersonator), or an API that is easy to misuse (performance code, or surprising numeric conversions). Comments that restate, contradict, or add clutter fail this test. Say why, not what. Code that stands out should stand out because it is special, usually for performance. The page points at comments and runnable examples in package `sort`, and at `strings.Cut`, which it says is four lines and makes call sites clearer.

Simplicity means the simplest code that still meets the behavior and the performance goal. Simple code reads from top to bottom, does not require the reader to already understand it or to remember everything above, skips needless abstraction, does not name a mundane thing loudly, shows how values and decisions move, explains why, documents itself, fails usefully, and is often the opposite of clever code. A harder implementation is justified when it makes the API harder to misuse. Leaving work to the caller is justified when that keeps the implementation understandable. Add complexity on purpose: performance, or many different clients. Document it, and show both the simple and the complex use in tests and examples when both exist. Complexity that remains should signal "handle with care". The page's picture of that signal is a buffer preallocated and reused for one goroutine's lifetime. If the job is simple and the code is not, look for a simpler way.

Least mechanism is part of simplicity. Prefer a language construct (channel, slice, map, loop, struct), then the standard library, then an existing core library in the Google codebase, before a new dependency or a new helper. In tests, override a flag's bound variable directly unless the test is of the command-line interface itself (`os/exec`). Do not call `flag.Set` for an ordinary override. Membership tests are `map[string]bool` until a real set operation is impossible or unreasonable with a map.

Concision means a high signal-to-noise ratio. Repetition, extra syntax, opaque names, unused abstraction, and whitespace all hide the detail that matters. Repetition is the worst, because the reader has to diff the lines by eye. Pick the structure that makes the important difference obvious. The ordinary `if err := doSomething(); err != nil` is one of those shapes. An inverted check (`err == nil`) needs a comment that boosts the signal, such as "if NO error", or the reader will see the usual pattern and miss the change.

Maintainability means a later edit can be made correctly. APIs should be able to grow. Abstractions should match the problem. Drop unused features and needless coupling. Tests should cover the promised behavior and fail with an actionable diagnosis. An interface hides the concrete method docs that an editor would otherwise show, so use one only when that cost is paid back, and write the missing specifics on the interface or at the call. Do not hide a one-character decision: `=` versus `:=` in an `if` init should be split into a short declaration and a later assignment when the difference matters, and a buried `!` in a leap-year expression should be named (`leap4`, `leap100`, `leap400`) or commented. The page cites the Gregorian rule at `https://en.wikipedia.org/wiki/Leap_year#Algorithm`. A helper that swallows an edge case is the same class of bug. Use the same parameter and receiver names for the same concept. Depend on less, and not on undocumented behavior. A slightly larger design is acceptable when later change becomes safer.

Consistency means the code looks and behaves like the code around it: codebase, team or package, and file. It does not override the four principles above. Use it to break a tie. Package-level consistency matters most day to day, and it still does not override a documented style rule or global consistency.

### Formatting

Every Go file must match `gofmt`. Google enforces that in presubmit. Format generated code as well (`format.Source`), because people read it. No other formatter and no hand layout outranks `gofmt`.

### MixedCaps

Multiword names are `MixedCaps` or `mixedCaps`, never snake case, even when another language would use `MAX_LENGTH`. Exported `MaxLength`, unexported `maxLength`. Locals are unexported, so they start lower case. Do not prefix a name with `_` to mean unexported.

Exemptions the page names, and only these: generated Protocol Buffer APIs, and OS constants in the standard library's syscall interface (`https://pkg.go.dev/syscall#pkg-constants`). Human-written code does not get the exemption.

### Line length

There is no fixed line length. If a line feels too long, refactor it. If it is already as short as it practically can be, leave it long. Do not split before an indentation change (a function declaration or a conditional). Do not split a long string, such as a URL, just to shorten the line. A project or file rule that sets a column limit is an invalid local style. Do not enforce 99 columns or any other number. This guide does not state one.

### Naming

Names in Go tend to be shorter than in other languages. They should not feel repetitive at the use site, they should respect the context, and they should not repeat a concept the context already makes clear. Specific decisions live in the Style Decisions document, which authors are not expected to memorize. This page does not copy rules that are not in the guide.

### Local consistency

Where the guide is silent, match the surrounding file or package, sometimes the team or project directory. The author may choose only when the neighbors have not chosen.

Valid local choices named here: `%s` versus `%v` when printing an error, and a buffered channel versus a mutex.

Invalid local choices named here: a line-length restriction, and an assertion-based testing library. `testify` and other assertion libraries stay rejected. Failure-message rules stay on `wiki/tier3-working/golang-testing/google-useful-test-failures.md` and `wiki/tier3-working/golang-testing/test-comments.md`.

A local deviation that contradicts the guide is not a license to spread it. If the damage is one file and fixing it is outside the change, file a bug. If the change would make the deviation worse, push it into more APIs or files, or cause a bug, local consistency no longer applies. Clean it up in the same change, refactor first, or pick a design that does not spread the problem.

## Agent Guidance

### Do

- Apply the principles in order: clarity, then simplicity, then concision, then maintainability, then consistency.
- Run `gofmt` on hand-written and generated Go.
- Use MixedCaps. Leave generated protobuf names and syscall OS constants alone.
- Refactor a line that feels too long. Leave a line that is already as short as it can be.
- Comment an inverted error check and any one-character surprise. Prefer a standard construct over a new dependency.
- Where the guide is silent, match the file. Where the guide speaks, follow the guide.

### Do Not

- Do not override SWEBOK KA4.
- Do not replace `gofmt` with a preferred layout, and do not skip it for generated code that people read.
- Do not introduce a fixed line length, wrap before a brace or a function signature, or break a long string to satisfy a column.
- Do not use snake_case or a leading underscore on a human-written name.
- Do not let package habit override clarity, simplicity, concision, maintainability, or a rule in this guide.
- Do not add an assertion library because nearby tests use one. That local style is invalid.

## Checklist

- [ ] The code is clearer to a reader than it was convenient to write
- [ ] Complexity is either absent or documented because of performance or a real API need
- [ ] The standard construct was used before a new dependency
- [ ] `gofmt` matches, including generated sources that are read
- [ ] Names are MixedCaps, with underscores only in generated protobuf or syscall OS constants
- [ ] No column limit was enforced; long lines were refactored or left intact
- [ ] No split was added before an indentation change or inside a long string
- [ ] Local style was followed only where this guide is silent, and it was not spread
- [ ] Tests do not use an assertion library

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/golang/idioms.md
- wiki/tier3-working/golang/toolchain.md
- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/golang-production/google-style.md
- wiki/tier3-working/golang-production/effective-go.md
- wiki/tier3-working/golang-production/code-review-comments.md

## Source

Google, "Go Style Guide", https://google.github.io/styleguide/go/guide. Normative and canonical. © Google, CC BY 3.0 Unported (https://creativecommons.org/licenses/by/3.0/) and the styleguide gh-pages LICENSE. Structured summary in `references/golang-production/google-style-guide.md`.
