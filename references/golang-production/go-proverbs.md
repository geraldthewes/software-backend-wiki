# Go Proverbs

> Captured: 2026-12-03 from https://go-proverbs.github.io/
> The page states no license for the proverb text. The note that the Gopher is based on the Go mascot designed by Renée French and copyrighted under Creative Commons Attribution 3.0 is not a license for the proverbs. No text license is stated here.
> Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/go-proverbs.md` from this summary.

Rob Pike. The page presents these lines as proverbs from his Gopherfest SV 2015 talk, and says the list may change when he next gives the talk. The page is a list of one-line proverbs. Each line below is recorded once. The sentence after the dash is an agent reading, not part of the proverb and not a transcript. The page contains no talk transcript.

A proverb is orientation. It does not create an exception to a documented language rule, to the Go spec, to Effective Go, or to Google's normative style. SWEBOK KA4 still wins on construction.

1. Don't communicate by sharing memory, share memory by communicating. — Hand off the value when the point is ownership. Do not add shared mutable state to avoid a channel, and do not add a channel to avoid a mutex the data actually needs.
2. Concurrency is not parallelism. — Independent progress is a structure. Running that work on more than one core is a separate choice.
3. Channels orchestrate; mutexes serialize. — Use a channel to order steps between goroutines. Use a mutex to protect data. Neither replaces the other.
4. The bigger the interface, the weaker the abstraction. — Require the smallest interface that expresses the behavior. A wide interface couples callers and fakes to methods they do not use.
5. Make the zero value useful. — A `var` of the type should be usable when a constructor would only fill in zeros.
6. interface{} says nothing. — An interface with nothing to say is a weak abstraction, the same warning as a large interface. This is not a ban on the `any` alias.
7. Gofmt's style is no one's favorite, yet gofmt is everyone's favorite. — Format with `gofmt`. Do not spend review time on layout `gofmt` already decided.
8. A little copying is better than a little dependency. — Copy a small helper when the alternative is a dependency you do not need.
9. Syscall must always be guarded with build tags. — A file that uses `syscall` needs build constraints so it is not built for a target that does not have that interface.
10. Cgo must always be guarded with build tags. — Cgo files need build tags so the package still builds when cgo is disabled or the C library is absent.
11. Cgo is not Go. — Cgo is a crossing into C. Do not treat those files as ordinary Go.
12. With the unsafe package there are no guarantees. — `unsafe` leaves the language's safety rules. Do not use it to bypass a type or memory rule the rest of the program relies on.
13. Clear is better than clever. — Prefer the version a later reader can check. Cleverness does not waive a documented rule.
14. Reflection is never clear. — Reflection hides types from the reader and the compiler. Prefer a concrete type or a small interface.
15. Errors are values. — An `error` is a normal return value. Handle it with ordinary control flow.
16. Don't just check errors, handle them gracefully. — A branch that only logs, panics, or discards the error has not handled it.
17. Design the architecture, name the components, document the details. — Name the parts so the structure is visible. Comments cover details. They do not replace the design.
18. Documentation is for users. — Write the comment for the caller. Do not write it as a note to yourself about the implementation.
19. Don't panic. — Return an error from library code. This proverb does not forbid the language's panic for a fault the program cannot repair, and it does not override a documented rule for when panic is specified.
