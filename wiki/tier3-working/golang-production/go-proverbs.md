# Go Proverbs (Tier 3)

> **Tier 3** | Source: Rob Pike, Go Proverbs, Gopherfest SV 2015 | Authority: working | Derives From: wiki/tier1-sources/swebok-v4/ka04-construction.md

## Summary

The proverb page is a list of one-line sayings Rob Pike used at Gopherfest SV 2015. They orient a reading of Go. They are not a style guide and not a spec. SWEBOK KA4 wins on construction. A proverb does not create an exception to the language spec, to Effective Go, to the Go wiki, or to Google's normative style (the style guide is canonical, the decisions are normative, the best practices are not). The page states no license for the text. The Gopher credit to Renée French, CC BY 3.0, is a credit for the mascot, not a license for the lines.

Each proverb is recorded once. The sentence after the dash is an agent reading. The page has no talk transcript.

## Key Concepts

### The lines

1. Don't communicate by sharing memory, share memory by communicating. — Hand off the value when the point is ownership. Do not add shared mutable state to avoid a channel, and do not add a channel when the data needs a mutex.
2. Concurrency is not parallelism. — Independent progress is a structure. Using more than one core is a separate choice.
3. Channels orchestrate; mutexes serialize. — A channel orders steps between goroutines. A mutex protects data. Neither replaces the other.
4. The bigger the interface, the weaker the abstraction. — Require the smallest interface that states the behavior. A wide interface couples callers and fakes to methods they do not use.
5. Make the zero value useful. — A `var` of the type should be usable when a constructor would only store zeros.
6. interface{} says nothing. — An interface that states no behavior is a weak abstraction, the same warning as a large interface. This is not a ban on the `any` alias.
7. Gofmt's style is no one's favorite, yet gofmt is everyone's favorite. — Format with `gofmt`. Do not spend a review on layout `gofmt` already fixed.
8. A little copying is better than a little dependency. — Copy a small helper when the alternative is a dependency you do not need.
9. Syscall must always be guarded with build tags. — A file that uses `syscall` needs build constraints so the wrong target does not compile it.
10. Cgo must always be guarded with build tags. — Cgo files need build tags so the package still builds when cgo is off or the C library is missing.
11. Cgo is not Go. — Those files cross into C. Do not treat them as ordinary Go.
12. With the unsafe package there are no guarantees. — `unsafe` leaves the language's safety rules. Do not use it to break a rule the rest of the program relies on.
13. Clear is better than clever. — Prefer the form a later reader can check. Cleverness does not waive a documented rule.
14. Reflection is never clear. — Reflection hides types from the reader and the compiler. Prefer a concrete type or a small interface.
15. Errors are values. — An `error` is an ordinary return. Handle it with ordinary control flow.
16. Don't just check errors, handle them gracefully. — Logging, panicking, or discarding is not handling.
17. Design the architecture, name the components, document the details. — Name the parts so the structure is visible. Comments do not replace that design.
18. Documentation is for users. — Write the comment for the caller, not as a note to yourself about the implementation.
19. Don't panic. — Library code returns an error. The proverb does not forbid panic where the language uses it for a fault the program cannot repair.

### How to apply them

"interface{} says nothing" sits next to "the bigger the interface, the weaker the abstraction." Read both as a warning about interfaces that do not earn their size, including the empty interface. `any` is the alias for that empty interface. Using the alias is not a violation of the proverb. Rejecting `any` because the proverb spells the old name is an agent error.

"Don't panic" agrees with Uber's production rule and with Cheney's error advice. It does not override a documented library contract that panics, and it does not tell you to recover from a nil dereference and continue.

"Gofmt's style is no one's favorite" agrees with Cheney's review rule: if `gofmt` accepts it, layout is usually not a review block. It does not waive Google's naming decisions.

## Agent Guidance

### Do

- Treat each line as a bias when two designs are otherwise legal.
- Keep interfaces small, zero values useful, errors as values, and `gofmt` as the formatter.
- Guard `syscall`, cgo, and `unsafe` the way the lines say, and still follow the build-tag and safety rules in the official docs.

### Do Not

- Do not cite a proverb as an exception to SWEBOK KA4, the Go spec, Effective Go, or a Google style decision.
- Do not ban `any` because the proverb says `interface{}`.
- Do not treat the mascot's CC BY 3.0 credit as a license to copy or relicense the proverb text.
- Do not expand these lines into a talk the page does not contain.

## Checklist

- [ ] The proverb was used as orientation, not as a waiver of a documented rule
- [ ] `any` was not rejected because of the `interface{}` line
- [ ] A large interface was questioned because of the abstraction line, not because the empty interface is spelled `any`
- [ ] Panic, `unsafe`, cgo, and `syscall` still follow the official language and library rules
- [ ] No proverb text was given a license the page does not state

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier3-working/golang-production/google-style-guide.md
- wiki/tier3-working/golang-production/google-style-decisions.md
- wiki/tier3-working/golang/idioms.md
- wiki/tier3-working/golang/concurrency.md
- wiki/tier3-working/golang-production/uber-style.md
- wiki/tier3-working/golang-production/practical-go.md

## Source

Rob Pike. *Go Proverbs*. From his Gopherfest SV 2015 talk. https://go-proverbs.github.io/. Captured 2026-12-03. The page states no license for the proverb text. Summary in `references/golang-production/go-proverbs.md`.
