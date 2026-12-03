# Errors are values

> Captured: 2026-12-03 from https://go.dev/blog/errors-are-values
> Rob Pike, 12 January 2015. © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/errors-are-values.md` from this summary.

## The argument

Pike's claim is that `if err != nil` is not a defect to hide, and that treating it as the only thing one may do with an error is the mistake.

Go programmers, especially new ones, lament how often this sequence appears:

```go
if err != nil {
    return err
}
```

He reports a scan of open source Go: the snippet occurred about once per page or two, less often than the complaint suggests. The perception still matters. His explanation: people ask how to handle errors, learn this pattern, and stop. In a language with try/catch they would have caught an exception; they type `if err != nil` in that same slot. The file fills with copies and feels clumsy. He says that story may or may not be the cause, but the conclusion is the same. Those programmers miss the point. Errors are values. Values can be programmed, so errors can be programmed.

A nil test is the common operation. It is not the only one. Other operations on the value can remove the boilerplate that appears when every error is checked with the same rote `if`. That is not a request to skip the check. He repeats the constraint: whatever the design, the program must check the errors however they are exposed. The post is about handling errors with the language, not about avoiding checks. The last line is: always check your errors.

"Handle each error once" is this post's Scanner and write-sequence argument, not a second slogan pasted on top. When many steps share one failure, the check can appear and run once, after the work. When they do not share one failure, this post does not say to collapse them.

## Scanner: one check after the loop

`bufio.Scanner.Scan` does the I/O, which can fail, and does not return an error. It returns a boolean. `Err` reports the error after the loop. Client shape: loop while `Scan` is true, use `Text`, then one `if err := scanner.Err(); err != nil`.

He contrasts a hypothetical `Scan() (token []byte, error)` that would force a check on every iteration. The real API keeps that check off the token loop, so the client's control flow stays "loop until done, then the error." On an I/O error, `Scan` records the error and returns false. `Err` returns it when asked. He calls that programming with an error value, even though it is simple.

## One sequence, one failure

The repetitive case is a run of `Write` calls, each followed by the same `if err != nil { return err }`. In the real program there was more going on, so a plain helper was not an easy extraction. In the idealized form, a function literal closes over `err`, returns immediately when `err` is already set, and otherwise performs the write. After the writes, one check returns `err`.

He says a closure per function is awkward, and a separate helper is clumsier because `err` has to live across calls. He then borrows the Scanner idea: a small `errWriter` with a writer and an `error`. Its `write` method is not `io.Writer`. The name is lower-case on purpose. If `err` is already set, `write` returns. Otherwise it calls `Write` and stores the error. After the first error, later writes are no-ops and the error is kept. The caller runs the writes and checks `ew.err` once. He says the sequence is easier to see, and that the same package might reuse the type. The type could also count bytes or coalesce writes. He does not require those extras.

He says this pattern shows up in `archive/zip` and `net/http`. `bufio.Writer` is the same idea: `Write` returns an error mostly because `io.Writer` requires it, and the method otherwise behaves like `errWriter.write`, with `Flush` reporting the error.

Do not copy his listings. Do not treat `errWriter` as a required type. He says this is one technique, that `errWriter` and `bufio.Writer` are not the only way, and that the approach does not fit every situation.

## The drawback he states

There is no way, in this style, to know how much finished before the error. If that information matters, use a finer check. Often an all-or-nothing check at the end is enough.

## What this post does not decide

It does not discuss `%w`, `errors.Is`, `errors.As`, or sentinels. A single check at the end still yields an error value; it does not authorize comparing the error string to classify it. It does not say to drop `if err != nil` from ordinary call sites. It does not state a logging or secrets rule.

Building the value (a flag on the scanner, a saved error on a writer) is the lesson. The 1.13 blog and the Error Values FAQ decide how a caller inspects that value, and whether a returned error wraps another.

## Source

Rob Pike, "Errors are values", The Go Blog, 12 January 2015. https://go.dev/blog/errors-are-values. © The Go Authors. BSD-3-Clause. https://go.dev/LICENSE
