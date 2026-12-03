# Go Style (Tier 3)

> **Tier 3** | Source: Google Go Style overview | Authority: working

## Summary

This is the index of Go style at Google, not the rule list. The Style Guide is the definitive foundation. Style Decisions are for reviewers. Best Practices are encouraged and are not rules. Adherence is not absolute, the set is not exhaustive, and it does not justify a large-scale style-only rewrite. This page does not override SWEBOK KA4 (`wiki/tier1-sources/swebok-v4/ka04-construction.md`). `gofmt` wins over every style preference. Effective Go is the assumed community baseline. It does not cover generics, modules, or later libraries; the normative Google guide wins on the style points it actually states.

## Key Concepts

### The three documents

The captured table was flattened. Every cell was readable.

| Document | Audience | Normative | Canonical | What an agent does with it |
|---|---|---|---|---|
| Style Guide | Everyone | Yes | Yes | Learn and follow it. It is the foundation for the other two. |
| Style Decisions | Readability mentors | Yes | No | Reviewers use it so comments stay consistent. Authors are not expected to memorize it or to track every change. |
| Best Practices | Anyone interested | No | No | Encouraged where they fit, so code stays uniform. Not a rulebook. Not canonical. |

Canonical means a prescriptive, enduring rule that old and new code should follow, not expected to change substantially. The bar is high, so canonical documents stay shorter and prescribe less.

Normative means an agreed reviewer convention so suggestions, terms, and justifications match. It may change. Authors need not know the normative documents. Reviewers consult them.

Idiomatic means common and familiar. Prefer it when it does the same job, because readers already recognize it.

### What the set is for

The documents exist to agree on principles, settle what is already settled, show idioms, record trade-offs, and give readability reviews a shared vocabulary. They are not a complete list of review comments, not a list of rules everyone must hold in memory, and not a substitute for judgment.

Do not nit-pick every violation. Write new code to current practice and clean up what is nearby. A change to the documents is not a reason to churn a codebase. Style advice is often subjective. Uniformity is still worth following, including where the author disagrees. Recommendations do not move without due discourse.

### What this page does not contain

The index does not restate formatting, naming, or line length. Those rules are on the style-guide page. In particular, nothing here sets a column width or tells you to prefix names with underscores.

Effective Go is required background. The index also names extra reading that readability participants are not expected to know: the language spec, FAQ, memory model, data-structure and interface articles, Go Proverbs, and two items marked "stay tuned" (Go Tip Episodes and Unit Testing Practices). It names Testing-on-the-Toilet pieces on identifier naming, state versus interactions, effective testing, risk-driven testing, and change-detector tests. It names outside essays, including the talk whose title is that `gofmt`'s style is no one's favorite and still everyone's favorite. Those names are pointers. They are not extra rules.

## Agent Guidance

### Do

- Treat the Style Guide as the canonical Google style document, and this page as its scope and ranking.
- Use Style Decisions when reviewing, without expecting every author to have memorized them.
- Use Best Practices only as encouragement. Do not cite them as a violation by themselves.
- Prefer an idiomatic form when it does the same job.
- Leave old style differences alone unless the edit is already in that code. Fix what is nearby.

### Do Not

- Do not override SWEBOK KA4.
- Do not treat non-adherence as an automatic defect. The page says adherence is not absolute.
- Do not start a repository-wide style rewrite from these documents.
- Do not promote Best Practices to a normative rule, or Style Decisions to a canonical rule.
- Do not invent a line-length limit or an underscore prefix. This overview states neither. `gofmt` remains mandatory via the style guide.

## Checklist

- [ ] The citation matches the document's rank: guide (canonical), decisions (normative, not canonical), best practices (neither)
- [ ] Authors were not held to memorizing Style Decisions
- [ ] A style disagreement did not become a large-scale rewrite
- [ ] Nearby violations were fixed; distant ones were left or filed, not driven through unrelated code
- [ ] Effective Go was the baseline, and later normative Google rules were used where the 2009 text is silent or stale
- [ ] No column limit and no underscore name prefix were added from this page

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/golang/idioms.md
- wiki/tier3-working/golang/toolchain.md
- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/golang-production/effective-go.md
- wiki/tier3-working/golang-production/code-review-comments.md
- wiki/tier3-working/golang-production/google-style-guide.md

## Source

Google, "Go Style", https://google.github.io/styleguide/go. © Google, CC BY 3.0 Unported (https://creativecommons.org/licenses/by/3.0/) and the styleguide gh-pages LICENSE. Structured summary in `references/golang-production/google-style.md`.
