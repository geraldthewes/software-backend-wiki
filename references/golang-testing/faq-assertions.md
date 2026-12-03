# Go FAQ — Assertions and testing frameworks

> Captured: 2026-12-03 from https://go.dev/doc/faq#assertions and https://go.dev/doc/faq#testing_framework
> Two answers only. The rest of the FAQ was not ingested.
> © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-testing/faq-assertions.md` from this summary.

## Why Go has no assertions

Go does not provide assertions. They are convenient. The project's experience is that programmers use them to avoid thinking about error handling and reporting. Handling means a server keeps running after a non-fatal error. Reporting means the error is direct, so the reader does not have to interpret a crash trace. That matters when the person who sees the error does not know the code. The FAQ says this is contentious and that Go sometimes chooses a different approach on purpose.

This answer is about production code. The testing answer below applies the same reasons to tests.

## Where the assert helper is

`testing` makes unit tests easy and does not ship assertion functions. The same reasons apply to `assert` in tests.

Letting later checks run after one failure gives the person debugging a complete picture. Reporting that `isPrime` is wrong for 2, 3, 5, and 7 (or for 2, 4, 8, and 16) is more useful than stopping at 2. The person who hits the failure may not know the code. A good message written now pays off when the test breaks.

Frameworks grow into mini-languages with their own conditionals, control, and printing. Go already has those. Tests stay in Go so there is not a second language, and so the tests stay straightforward.

The fetched page continues past "If the amount of extra code required to write" and was truncated in the FAQ dump. The two reasons above are the part this ingest uses. Do not invent the rest of the answer.
