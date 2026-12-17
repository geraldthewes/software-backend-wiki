# Yagni (Tier 2)

> **Tier 2** | Source: Martin Fowler, "Yagni", 26 May 2015 | Authority: established | Derives From: SWEBOK KA3, SWEBOK KA7, SWEBOK KA15

## Summary

Yagni means you are not going to need it. Fowler uses the word in lowercase. It is the Extreme Programming refusal to build, now, a capability whose caller does not exist yet. He traces the phrase to Kent Beck answering Chet Hendrickson, on the C3 project, that each "we will soon need this" capability was not going to be needed.

The rule covers user-visible features and it covers abstractions, parameters, fields, and methods added so a future variant will be easy. It does not cover work that makes today's code easier to change. A code base that is hard to change makes yagni harmful. Refactoring, tests, and a releasable system are what make the refusal safe.

Foord's page restates the same refusal for Python. This page is the statement of the costs and of the boundary. KA15 still decides make-versus-buy. KA5 still decides how much to test.

## Key Concepts

### Presumptive feature

A presumptive feature is any code that supports a feature nobody can use yet. Fowler's illustration is a pricing rule the team expects to need months after the rule they are building now. The domain is not the point. The question is whether a current caller exercises the code.

### The four costs

Build the presumptive feature and you pay at least one of these. A correct guess still pays the second and the third.

| Cost | What it is |
|------|------------|
| Build | Analysis, coding, and tests for something that is never used, or is used in a form different from the guess |
| Delay | The effort was not spent on a feature someone can use now, so that value arrives later |
| Carry | The extra code makes every later change harder to write and to debug, until the unused part becomes useful or is deleted |
| Repair | The early construction was the right idea built the wrong way, because the team has since learned more. Pay to rebuild it, or pay to route around it |

He cites Kohavi and others: even with careful up-front analysis, only about one third of features deployed at Microsoft improved the metrics they were intended to improve. He treats that as odds of at least two thirds that a presumptive feature is unnecessary. The paper was not read. Do not use two thirds as a threshold on this codebase. Use it as his reason to put the burden of proof on the early build.

The usual motive for building early is that later will be more expensive. He compares those costs only after including delay and the chance of being wrong. The mentoring question: imagine the refactoring you would do when the need is real. If that refactoring is local, build later. If a small change now adds little complexity and removes a large later cost, that change can land now. His example is a lookup table for messages instead of literals scattered through the code, so a later translation does not become a search. An extension point that nothing calls is wasted, and later edits have to step around it.

### Abstractions

The same costs apply to a base class, a strategy parameter, or a configuration flag whose only purpose is a variant that has not arrived. The variant may never arrive. The shape invented for it now is unlikely to match what the real variant teaches. He does not forbid abstractions that make current behavior clearer. An abstraction that makes the current requirements harder to understand is presumed guilty.

Small cases count. An hour on a helper, a field, or a branch for a case that has not happened is the same decision as a feature on a roadmap. His example is a highlighter that accepts a regular expression and does not grow a "highlight only this group" mode until a real pattern needs it. He does not add a field or a method until he is about to use it.

### What the refusal does not cover

| Work | Why it is not yagni |
|------|----------------------|
| Refactoring so today's behavior is easier to change | Yagni assumes the code can be changed when the need arrives. KA7 is how |
| Tests that pin current behavior | Without them, deferring a feature becomes a fear of editing. KA5 is how much |
| A delivery path that can ship the feature when it is real | He names continuous delivery. KA6 is the operational authority |
| A change aimed at a future need that does not add complexity | Yagni objects to complexity carried for a guess, not to a simplification |
| Reusing a tested component that already exists | That component has a caller. KA15 still judges building a new one |
| Room in a signature for a later keyword, with no extra behavior | This matches his lookup-table example and Foord's published-API note |

Building a general framework so a future product can reuse it, before that second caller exists, is a presumptive feature. "Design for later features" on the Wikipedia coding-practices page is already gated by this rule.

Sometimes waiting is the expensive choice. He says those cases are hard to predict and easy to remember (availability bias), and that in his experience the losses are smaller than the gains. That is his judgment. When the imagined later refactoring is a cross-cutting break of a published contract, record that cost and decide in the open. Do not treat his judgment as a ban on that discussion.

Enabling practices he names, and that this wiki does not restate from unread essays: refactoring, self-testing code, continuous delivery. His essay "Is Design Dead" was not ingested.

## Agent Guidance

### Do

- Ask which current caller executes the new branch, field, parameter, or type. No caller means do not add it.
- Imagine the edit required when the need is real. Build now only when that edit is a break you can already name, or when the present change is a simplification.
- Keep the code malleable: tests green, structure able to change, a way to ship the later feature.
- Prefer a data shape that can gain a value later (a table, a keyword argument left unused) over a second implementation.
- Delete a speculative branch rather than commenting it out. Foord's page has the ticket-and-commit detail.

### Do Not

- Do not add a parameter, a subclass, or a flag for a case the issue does not include.
- Do not justify an unused abstraction as "somewhat generic". Generic, on the deep-modules page, means today's callers share a simple interface.
- Do not skip a refactor, a test, or a releasable structure and call the skip yagni.
- Do not treat the Microsoft one-third figure as a project metric.
- Do not refuse to reuse an existing tested component because the original author once followed yagni.

## Checklist

- [ ] Every new branch, field, parameter, and type has a current caller, or it is a compatibility seam with no new behavior
- [ ] The later change was imagined, and the early build was chosen only because that later change is a named break or because the early change is a simplification
- [ ] The current requirements are easier to read with the abstraction than without it
- [ ] Tests cover the behavior that exists, so the deferred behavior can be added later
- [ ] No framework was added for a second product that has no caller

## See Also

- wiki/tier2-core/design-heuristics/overview.md
- wiki/tier2-core/design-heuristics/deep-modules.md
- wiki/tier2-core/design-heuristics/beck-design-rules.md
- wiki/tier2-core/design-heuristics/rule-of-three.md
- wiki/tier2-core/design-heuristics/wrong-abstraction.md
- wiki/tier1-sources/swebok-v4/ka07-maintenance.md
- wiki/tier1-sources/swebok-v4/ka15-economics.md
- wiki/tier3-working/software-design-practices/foord-30-practices.md
- wiki/tier3-working/software-design-practices/hitchhikers-style.md

## Source

Martin Fowler, "Yagni", 26 May 2015, https://martinfowler.com/bliki/Yagni.html, © Martin Fowler. He cites Kent Beck and Chet Hendrickson on the C3 project; the first edition of Kent Beck, *Extreme Programming Explained*, for the Simple Design practice; Kohavi et al. on feature value at Microsoft; and his essay "Is Design Dead". The book, the paper, and that essay were not ingested. Summary in `references/design-heuristics/fowler-yagni.md`.
