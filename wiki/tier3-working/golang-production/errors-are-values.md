# Errors Are Values (Tier 3)

> **Tier 3** | Source: Rob Pike, "Errors are values", The Go Blog, 12 January 2015 | Authority: working
>
> Tier 3. SWEBOK KA4 wins. For inspection and wrapping, the Go 1.13 blog and the Error Values FAQ win over the 2011 post and over company guides. A non-normative Google page, `wiki/tier3-working/golang-production/google-style-best-practices.md`, discusses `%w` placement. This ingest has not read that page and does not state its rule. The FAQ and the 1.13 blog are the language contract.

## Summary

Pike's argument is that `if err != nil` is not a problem to hide. New Go programmers learn that check, map it onto try/catch, and stop. The file fills with the same few lines. Errors are values, so the rest of the language can process them. The nil test stays. It is not the only operation.

When many steps share one failure, his Scanner and `errWriter` examples record the error and handle it once, after the sequence. That is one way to avoid repeating the same handling. It is not a required type, and it is the wrong tool when the caller must know how far the work got. This post does not decide wrapping. Inspection is `errors.Is`, `errors.As`, or a nil check.

## Key Concepts

### The check is real

A scan he cites found `if err != nil { return err }` about once per page or two. The complaint overstates the count. The design point does not. People who stop at that pattern miss that an error value can be stored, returned later, or turned into a different API. He is explicit that this is not about avoiding checks. However the API exposes the error, the program checks it. The post ends on that: always check your errors.

### Handle a shared failure once

`bufio.Scanner.Scan` returns a boolean, not an error. On I/O failure it records the error and returns false. The client loops until `Scan` is done, then calls `Err` once. A signature that returned `(token, error)` would force a check on every iteration. The real API keeps the check off the token loop.

The same idea applies to a run of writes that share one failure. A closure can skip later writes after the first error, and the function checks once at the end. A small type can do that without a closure per function: it holds a writer and the first error; later writes become no-ops; the caller checks the saved error once. Pike calls that type `errWriter`. `archive/zip` and `net/http` use the pattern. `bufio.Writer` is the same idea: `Write` returns an error mostly to satisfy `io.Writer`, and `Flush` reports the saved error.

He states the cost. This style cannot say how much completed before the failure. If that matters, check each step. Often an all-or-nothing check at the end is enough. He also says `errWriter` and `bufio.Writer` are not the only simplification and do not fit every situation. Do not copy the listings, and do not add `errWriter` as a project type because this post exists.

### What is out of scope

Nothing here defines `%w` or a chain. Collapsing repeated handling does not mean discarding the error or comparing its string. A09 is not weakened: error text does not include a secret, and this post states no logging procedure.

## Agent Guidance

### Do

- Check every error the design exposes.
- Leave a direct `if err != nil` in place when that step's failure is its own event.
- When many steps share one failure and partial progress does not matter, record the first error and handle it once.
- Keep using `errors.Is`, `errors.As`, or a nil check to classify. The testing pages already require that.

### Do Not

- Do not hide `if err != nil` by ignoring `err`.
- Do not make `errWriter`, a scanner-shaped API, or a closure the required pattern.
- Do not use the all-or-nothing check when the caller must know which step failed.
- Do not treat this post as the wrapping rule. Use the 1.13 blog and the FAQ.
- Do not compare error strings. Do not put a secret in the error text.

## Checklist

- [ ] Every exposed error is checked
- [ ] A repeated check was removed only because those steps share one failure
- [ ] A case that needs progress uses a per-step check, not `errWriter`
- [ ] `errWriter` was not added as a required type
- [ ] Classification is `errors.Is`, `errors.As`, or a nil check, not the error string

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/owasp/a09-logging-monitoring.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier3-working/golang-production/error-handling.md
- wiki/tier3-working/golang-production/go1-13-errors.md
- wiki/tier3-working/golang-production/error-value-faq.md
- wiki/tier3-working/golang/idioms.md
- wiki/tier3-working/golang-testing/overview.md

## Source

Rob Pike, "Errors are values", The Go Blog, 12 January 2015. https://go.dev/blog/errors-are-values. © The Go Authors. BSD-3-Clause. Structured summary in `references/golang-production/errors-are-values.md`.
