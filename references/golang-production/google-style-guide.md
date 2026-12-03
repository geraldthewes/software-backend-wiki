# Go Style Guide

> Captured: 2026-12-03 from https://google.github.io/styleguide/go/guide
> © Google. CC BY 3.0 Unported. https://creativecommons.org/licenses/by/3.0/ and the styleguide gh-pages LICENSE. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/google-style-guide.md` from this summary.

This page is one of the Go style documents at Google. It is normative and canonical. The overview defines those words. The principles below are the page's own wording, in the page's order of importance, not slogans substituted for them.

## Style principles

Readable code has these attributes, in order of importance:

1. **Clarity.** The code's purpose and rationale is clear to the reader.
2. **Simplicity.** The code accomplishes its goal in the simplest way possible.
3. **Concision.** The code has a high signal-to-noise ratio.
4. **Maintainability.** The code is written such that it can be easily maintained.
5. **Consistency.** The code is consistent with the broader Google codebase.

### Clarity

The goal is code that is clear to the reader, mostly through naming, commentary, and organization. Judge clarity from the reader's side, not the author's. Easy to read matters more than easy to write. Two questions are distinct: what is the code actually doing, and why is it doing that?

#### What is the code actually doing?

Go is designed so that what the code does should be fairly straightforward to see. Where a reader would otherwise need prior knowledge, spend time making the purpose clearer. The page's examples of how, not a checklist that must all be used:

- More descriptive variable names.
- Additional commentary.
- Whitespace and comments that break the code up.
- Refactoring into functions or methods so it is more modular.

There is no one-size-fits-all approach. Prioritize clarity.

#### Why is the code doing what it does?

Names of variables, functions, methods, and packages often carry the rationale. Where they do not, add commentary. The why matters most when the reader may not know the nuance:

- A language nuance. The page's example: a closure captures a loop variable, and the closure is many lines away.
- A business-logic nuance. The page's example: an access check that must distinguish the actual user from someone impersonating that user.
- An API that is easy to misuse. The page's examples: intricate code written that way for performance, or a sequence of mathematical operations whose type conversions are surprising.

Commentary and documentation should let a later maintainer avoid a mistake and let a reader understand the code without reverse-engineering it.

Attempts to add clarity can hide the purpose: clutter, comments that restate the code, comments that contradict the code, or comments that have to be kept in sync. Prefer names that speak for themselves. Comments should usually say why, not what.

The Google codebase is largely uniform. Code that stands out, often because of an unfamiliar pattern, is usually doing so for a reason, typically performance. Keeping that property tells a reader where to look harder.

The page cites the standard library as the principle in action, without quoting those sources:

- Maintainer comments in package `sort`.
- Runnable examples in the same package, which appear in godoc and run as tests.
- `strings.Cut`, which the page says is only four lines, and which improves clarity and correctness at the call site.

### Simplicity

Code should be simple for the people using it, reading it, and maintaining it. Write it in the simplest way that meets the behavior and performance goals. Within the Google Go codebase, simple code:

- Is easy to read from top to bottom.
- Does not assume the reader already knows what it is doing.
- Does not assume the reader can memorize all of the preceding code.
- Does not have unnecessary levels of abstraction.
- Does not have names that call attention to something mundane.
- Makes the propagation of values and decisions clear.
- Has comments that explain why, not what, so later edits do not drift.
- Has documentation that stands on its own.
- Has useful errors and useful test failures.
- May often be mutually exclusive with clever code.

Code simplicity and API simplicity can trade off. It can be worth making the implementation more complex so callers use the API correctly. It can also be worth leaving a little work to the caller so the implementation stays understandable.

Add complexity deliberately. Typical reasons on this page: more performance is required, or a library or service has many disparate customers. Justify it, and document it so clients and later maintainers can navigate it. Add tests and examples of correct use, especially when there is both a simple way and a complex way.

This principle does not ban complex Go. The aim is to avoid unnecessary complexity, so that complexity which remains is a signal that the code needs care. Commentary should explain the rationale and the care to take. The page's performance example is preallocating a buffer and reusing it for the lifetime of a goroutine. A maintainer should read that as performance-critical. Used without a need, the same shape is only a burden. If the purpose should be simple and the code is very complex, that is a signal to look for a simpler implementation.

#### Least mechanism

Where several forms express the same idea, prefer the one that uses the most standard tools. Sophisticated machinery often exists and should not be used without a reason. Complexity is easy to add and hard to remove after it turns out to be unnecessary.

In order:

- Use a core language construct when it is enough. The page's examples: a channel, slice, map, loop, or struct.
- Otherwise look in the standard library. The page's examples: an HTTP client or a template engine.
- Then consider a core library in the Google codebase before adding a new dependency or writing your own.

Two applications the page gives:

- A flag is bound to a variable, and tests must override the default. Unless the test is of the program's own command-line interface (the page says `os/exec`), set the bound variable directly. Do not go through `flag.Set`.
- A set-membership test is often `map[string]bool`. Use a set library only when the operations you need are impossible or overly complicated with a map.

### Concision

Concise code has a high signal-to-noise ratio. Naming and structure lead the reader through the details that matter. Things that hide those details:

- Repetitive code.
- Extraneous syntax.
- Opaque names.
- Unnecessary abstraction.
- Whitespace.

Repetition in particular hides the differences between nearly identical sections, because the reader has to compare lines by eye. Table-driven tests are the page's example of factoring the common code out. Which columns you put in the table changes how easy the table is to understand. The page does not restate the test-structure rules; those live in the testing pages already ingested.

When several structures are possible, pick the one that makes the important details the most apparent.

Common constructions are part of the signal. The usual error check is recognized immediately:

```go
if err := doSomething(); err != nil {
    // ...
}
```

If the code looks like that but is different, the reader may miss it. Boost the signal with a comment. The page's case is the inverted test, with the comment inside the block:

```go
if err := doSomething(); err == nil {
    // if NO error
    // ...
}
```

### Maintainability

Code is edited many more times than it is written. It has to make sense to a reader and to the person who must change it. Clarity is key. Maintainable code:

- Is easy for a later programmer to modify correctly.
- Has APIs that can grow gracefully.
- Is clear about the assumptions it makes, and chooses abstractions that match the problem, not the shape of the code.
- Avoids unnecessary coupling and does not include features that are not used.
- Has a comprehensive test suite so promised behavior and important logic stay correct, and the tests produce clear, actionable diagnostics on failure.

Interfaces and types drop information at the use site. Editors can jump from a concrete call to the method and its docs. Through an interface, they can only show the interface. Interfaces are powerful and they cost: a maintainer may need the concrete behavior, which then has to be written in the interface docs or at the call site. Use them when the benefit is enough to pay that cost.

Do not hide a detail in a place that is easy to skip. The page gives two lines where one character changes the meaning. Neither is incorrect. Both should be written more explicitly, or commented.

- `if user, err = db.UserByID(userID); err != nil` uses `=` rather than `:=`, which can change what the line does. The page splits it: `u, err := db.UserByID(userID)`, return on error, then `user = u`.
- A Gregorian leap-year expression whose `!` sits in the middle and is easy to miss. The page names the parts `leap4`, `leap100`, and `leap400`, and comments that leap years are not just `year%4 == 0`, citing `https://en.wikipedia.org/wiki/Leap_year#Algorithm`.

A helper that hides critical logic or an important edge case makes a later change likely to miss it.

Predictable names: a caller or a maintainer should be able to guess the name of a variable, method, or function in context. Parameters and receivers for the same concept should usually share a name, so docs stay understandable and renames stay cheap.

Minimize dependencies, implicit and explicit. Fewer packages means fewer lines that can change behavior. Do not depend on internal or undocumented behavior.

When choosing a structure, think about how the code may change. An approach that makes later edits safer is often worth a slightly more complicated design.

### Consistency

Consistent code looks, feels, and behaves like similar code in the broader codebase, in the team or package, and in the file. Consistency does not override clarity, simplicity, concision, or maintainability. If a tie remains, breaking it in favor of consistency is often beneficial.

Consistency inside a package is usually the most immediate level. It is jarring when one package solves one problem in several ways, or when one file gives one concept many names. Even package consistency does not override documented style principles or global consistency.

## Core guidelines

These are the style rules all Go code is expected to follow. The page expects them to be learned by the time readability is granted. They are not expected to change often. Additions have a high bar. They expand on Effective Go, which is the community baseline.

### Formatting

Every Go source file must match `gofmt`. A presubmit check enforces that in the Google codebase. Generated code should generally be formatted too, for example with `format.Source`, because it is read in Code Search. `gofmt` wins over every other layout preference. This page does not state a column limit.

### MixedCaps

Multi-word names use `MixedCaps` or `mixedCaps`, not underscores (snake case). This holds even when it breaks another language's convention. An exported constant is `MaxLength`, not `MAX_LENGTH`. An unexported constant is `maxLength`, not `max_length`. A local variable is unexported for this purpose: it starts with a lower-case letter.

Do not mark unexported names with a leading underscore. Unexported means an initial lower-case letter.

The page's exemptions, and no others:

- Generated Protocol Buffer API.
- The standard library's interface to the operating system, for example the constants in `syscall` (`https://pkg.go.dev/syscall#pkg-constants`).

Human-written code is held to a higher standard.

### Line length

There is no fixed line length for Go source. If a line feels too long, prefer refactoring instead of splitting. If it is already as short as is practical, leave it long.

Do not split a line:

- Before an indentation change, such as a function declaration or a conditional.
- To make a long string, such as a URL, fit on several shorter lines.

A line-length restriction is not a valid local style. See Local consistency. Do not enforce a column cap, including a 99-column cap. Nothing on this page states one.

### Naming

Naming is more art than science. Go names tend to be somewhat shorter than names in many other languages, but the same general guidelines apply. Names should:

- Not feel repetitive when they are used.
- Take the context into consideration.
- Not repeat concepts that are already clear.

More specific naming guidance is in Style Decisions (`https://google.github.io/styleguide/go/decisions`). This capture does not include that document. Do not invent its rules here.

### Local consistency

Where this guide is silent, the author may choose a style, unless code nearby has already taken a consistent position. Nearby usually means the same file or package, and sometimes a team or project directory.

Valid local choices the page names:

- `%s` or `%v` when formatting an error.
- Buffered channels instead of mutexes.

Invalid local choices the page names:

- Line-length restrictions.
- Assertion-based testing libraries.

Local consistency does not excuse a guide violation that spreads or that causes a bug. The page's cases:

- If the local style disagrees with the guide and the readability impact is limited to one file, a review will usually see it, and a consistent fix is outside that CL. File a bug to track the fix.
- If a change would worsen an existing deviation, expose it on more API surfaces, spread it to more files, or introduce an actual bug, local consistency no longer justifies violating the guide. Clean the existing code up in the same CL, refactor before the CL, or choose an alternative that at least does not make the local problem worse.

The capture ends with the open-source "Improve this page" note and no further rules.
