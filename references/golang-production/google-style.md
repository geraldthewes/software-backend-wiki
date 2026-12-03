# Go Style (Google Style Guides overview)

> Captured: 2026-12-03 from https://google.github.io/styleguide/go
> © Google. CC BY 3.0 Unported. https://creativecommons.org/licenses/by/3.0/ and the styleguide gh-pages LICENSE. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/google-style.md` from this summary.

The captured page is the index of Go style at Google. The document table below was flattened in the text capture. Every cell was readable, so the reconstruction is the page's table, not a guess.

## About

The Go Style Guide and its companion documents codify current approaches to readable, idiomatic Go. Adherence is not absolute. The documents will never be exhaustive. They exist to cut the guesswork for newcomers and to give reviewers one shared set of guidance.

| Document | Link | Primary audience | Normative | Canonical |
|---|---|---|---|---|
| Style Guide | https://google.github.io/styleguide/go/guide | Everyone | Yes | Yes |
| Style Decisions | https://google.github.io/styleguide/go/decisions | Readability mentors | Yes | No |
| Best Practices | https://google.github.io/styleguide/go/best-practices | Anyone interested | No | No |

### Documents

The Style Guide is the foundation. It is definitive. Style Decisions and Best Practices base their recommendations on it. Audience: everyone. Normative: yes. Canonical: yes.

Style Decisions is more verbose. It records decisions on specific points and the reasoning where that helps. Decisions may change when new data, language features, libraries, or patterns appear. Individual Go programmers at Google are not expected to keep up to date with it. Audience: readability mentors. Normative: yes. Canonical: no. Authors are not expected to memorize it. Reviewers use it.

Best Practices records patterns that have evolved, that solve common problems, that read well, and that hold up under maintenance. They are not canonical. Go programmers at Google are encouraged to use them where possible so the codebase stays uniform. They are encouraged, not a rulebook. Audience: anyone interested. Normative: no. Canonical: no.

The documents intend to:

- Agree on principles for weighing alternate styles.
- Codify settled matters of Go style.
- Document Go idioms and provide canonical examples.
- Document pros and cons of style decisions.
- Cut surprises in Go readability reviews.
- Give readability mentors shared terminology and guidance.

They do not intend to:

- List every comment a readability review might make.
- List every rule everyone must remember and follow at all times.
- Replace judgment about language features and style.
- Justify large-scale changes whose purpose is to erase style differences.

Differences between programmers and between codebases will remain. Google and Alphabet still want the codebase as consistent as possible. The page points at the guide for more on consistency. Make style improvements as you see fit. Do not nit-pick every violation you find. The documents change over time, and that is not a reason to churn existing code. Write new code to the latest practices and fix nearby issues over time.

Style issues are personal and full of trade-offs. Much of the guidance is subjective. Uniformity is still valuable, as it is with `gofmt`. Recommendations do not change without due discourse. Go programmers at Google are encouraged to follow the style guide even where they disagree.

## Definitions

Words used across the style documents:

**Canonical.** Establishes prescriptive and enduring rules. A standard that all code, old and new, should follow, and that is not expected to change substantially. Authors and reviewers should understand the principles in a canonical document, so the bar for inclusion is high. Canonical documents are generally shorter and prescribe fewer elements of style than non-canonical documents.

**Normative.** Intended to establish consistency. An agreed element of style for Go code reviewers, so that suggestions, terminology, and justifications stay consistent. These elements may change, and the documents are updated so reviewers stay consistent. Authors of Go code are not expected to be familiar with the normative documents. Reviewers use them as a reference in readability reviews.

**Idiomatic.** Common and familiar. Prevalent in Go code and easy to recognize. Prefer an idiomatic pattern to an unidiomatic one when both serve the same purpose in context, because readers already know it.

The page anchors these at `https://google.github.io/styleguide/go#canonical`, `#normative`, and `#idiomatic`.

## Additional references

The guide assumes the reader knows Effective Go. That document is the common baseline for Go code across the community.

The resources below are for self-education and for reviewers who want a link. Participants in the Go readability process are not expected to know them. They may still come up as context in a review. This capture names them and does not include their URLs, except where a name is itself the citation. "Stay tuned" is the page's own mark on two entries.

External references:

- Go Language Specification
- Go FAQ
- Go Memory Model
- Go Data Structures
- Go Interfaces
- Go Proverbs
- Go Tip Episodes — stay tuned
- Unit Testing Practices — stay tuned

Testing on the Toilet articles named on the page:

- Identifier Naming
- Testing State vs. Testing Interactions
- Effective Testing
- Risk-driven Testing
- Change-detector Tests Considered Harmful

Additional external writings:

- Go and Dogma
- Less is exponentially more
- Esmerelda's Imagination
- Regular expressions for parsing
- Gofmt's style is no one's favorite, yet Gofmt is everyone's favorite (YouTube)

The site is open source. The capture ends with an "Improve this page" note and no further rules.
