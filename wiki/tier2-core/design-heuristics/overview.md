# Design Heuristics (Tier 2)

> **Tier 2** | Source: Ousterhout, Metz, Fowler, Beck, and the rule of three | Authority: established | Derives From: SWEBOK KA3, SWEBOK KA7

## Summary

These pages decide two questions that show up in almost every module: how deep the interface should be, and when to add or remove an abstraction. They are established design practice. SWEBOK KA3 still defines abstraction, cohesion, coupling, and information hiding. SWEBOK KA7 still defines how a refactoring is done. SOLID still requires one reason to change. This overview is the order an agent applies. Open a source page for that author's test.

The book *A Philosophy of Software Design* was not read. Depth is taken from Ousterhout's own course notes, which he assigns as the reading for the modular-design chapters. Fowler's essays and Metz's post were read. The rule of three is Wikipedia's short statement of a rule Fowler popularized and attributed to Don Roberts. The book those pages cite was not read.

## Key Concepts

### The order

Apply the first rule that fires.

| Step | Question | If yes |
|------|----------|--------|
| 1 | Is this capability for a caller that does not exist? | Do not build it. A seam that adds no behavior can stay. See `yagni.md` |
| 2 | Are the tests failing? | Make them pass before a structural edit. See `beck-design-rules.md` and KA7 |
| 3 | Is this the first or second copy of a behavior? | Leave the copies, unless the shared shape is already obvious. See `rule-of-three.md` |
| 4 | Is this the third copy of the same shape? | Extract a named, tested helper. See `rule-of-three.md` |
| 5 | Does a shared function need a new parameter or conditional so one caller can differ? | Inline it, keep each caller's own path, then extract again only from what is actually shared. See `wrong-abstraction.md` |
| 6 | Is the interface almost as hard to learn as the body? | The module is shallow. Hide the decision, or delete the wrapper. See `deep-modules.md` |
| 7 | Does the module have more than one reason to change? | Split it. Depth does not excuse coincidental cohesion. KA3 and SRP |
| 8 | Does an element serve none of: passing tests, a name the reader needs, or real shared behavior? | Delete it. See `beck-design-rules.md` |

A new requirement that does not fit the current abstraction is two edits. Rewind the structure while behavior stays the same and the tests stay green. Then add the behavior. KA7 forbids folding those into one change.

### Authority

| Tension | Winner | What the agent does |
|---------|--------|---------------------|
| These pages vs KA3's definitions of abstraction, information hiding, cohesion, coupling | KA3 | Depth is a test of those definitions, not a replacement |
| These pages vs KA7's refactoring steps | KA7 | The count and the depth test say when. KA7 says how: tests green, small steps, no behavior change mixed in |
| These pages vs SOLID SRP | SRP | A deep module still has one reason to change. Do not stuff unrelated work behind one small interface |
| Ousterhout's "somewhat generic" interface vs yagni | Both | Capabilities match callers that exist. The interface is not welded to one caller's incidental details. Unused methods, unused parameters, and hierarchies for a case that has not appeared are rejected by both |
| Rule of three vs Beck's "no duplication" vs Metz | The table above | Beck is the target. The rule of three is the timer. Metz is the undo |
| Ousterhout on class and method length vs Foord's 30 and 500 lines | Neither number | Both are prompts. Cohesion and depth decide. A line count is not a failing gate |
| NSLS-II "wide over deep" vs a deep module | Different words | NSLS-II means: reusable without a jump in complexity, and understand the bottom before stacking wrappers. Ousterhout means: small interface, a lot of hidden functionality. A pass-through stack fails both. See `deep-modules.md` |
| Ousterhout: handle errors inside the module | Library code still raises on invalid input | Defining a normal end so it is not an error is allowed, and the 2024 course says that move is easy to overuse. Swallowing a real failure is not |
| Beck's rules vs a coverage percentage | KA5 | "Passes the tests" does not set 90%, 80%, or 100% |
| These pages vs PEP 8 comments | PEP 8 | Comment why, side effects, and constraints the signature cannot show |
| A GoF pattern vs a shallow wrapper | `design-patterns/overview.md` | A pattern needs a real problem. A pass-through pattern is classitis |

### What stays on other pages

Python signature shape, keyword-only arguments, and the class-versus-function split stay on `wiki/tier3-working/software-design-practices/overview.md`. Those pages defer to this one on yagni, on when to extract, and on depth. Test doubles, coverage, and the pyramid stay on the testing pages. Debt accounting stays on KA7 and KA15.

## Agent Guidance

### Do

- Run the table before adding a helper, a parameter, a base class, or a new package.
- Make two designs for a module whose interface is not obvious, and keep the one with the smaller interface for the same behavior.
- Leave a published function able to grow by a keyword argument. Do not implement the future argument's behavior.
- Inline a shared function when the next caller would add a conditional, and do that inline as its own change with the tests still passing.
- Reuse a component that already exists and is tested. Judge make-versus-buy on KA15.

### Do Not

- Do not build a framework so a later caller might reuse it.
- Do not extract on the first copy because a pattern has that name.
- Do not keep a conditional-laden helper because deleting it would waste the earlier extraction.
- Do not split a deep module into pass-throughs to satisfy a length preference or the phrase "wide over deep".
- Do not treat a 200-to-2000-line range, or a 30-line function, as a linter failure.
- Do not cite chapter rules from *A Philosophy of Software Design*. The book was not read.

## Checklist

- [ ] No behavior was added for a caller that does not exist
- [ ] Tests passed before any structural edit, and the structural edit did not change behavior
- [ ] The third copy of a behavior is a named helper; the first copy is not a framework
- [ ] A shared function that needs per-caller conditionals was inlined instead of grown
- [ ] The caller can use the module without learning the steps inside it
- [ ] The module has one reason to change
- [ ] Elements that no test, name, or real shared behavior requires were removed

## See Also

- wiki/tier2-core/design-heuristics/deep-modules.md
- wiki/tier2-core/design-heuristics/yagni.md
- wiki/tier2-core/design-heuristics/beck-design-rules.md
- wiki/tier2-core/design-heuristics/rule-of-three.md
- wiki/tier2-core/design-heuristics/wrong-abstraction.md
- wiki/tier1-sources/swebok-v4/ka03-design.md
- wiki/tier1-sources/swebok-v4/ka07-maintenance.md
- wiki/tier2-core/solid-principles/overview.md
- wiki/tier2-core/design-patterns/overview.md
- wiki/tier3-working/software-design-practices/overview.md
- wiki/tier3-working/checklists/design-review.md

## Source

John Ousterhout, software-design book page, captured 2026-12-17, https://web.stanford.edu/~ouster/cgi-bin/book.php, and his CS 190 notes, Winter 2018, https://web.stanford.edu/~ouster/cgi-bin/cs190-winter18/lecture.php?topic=modularDesign, and CS 190 agenda, Winter 2024, https://web.stanford.edu/~ouster/cs190-winter24/lectures/aposd/. Sandi Metz, "The Wrong Abstraction", 2016-01-20, https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction. Martin Fowler, "Yagni", 26 May 2015, https://martinfowler.com/bliki/Yagni.html, and "Beck Design Rules", 2 March 2015, https://martinfowler.com/bliki/BeckDesignRules.html. Wikipedia, "Rule of three (computer programming)", last edited 20 November 2026, CC BY-SA 4.0, https://en.wikipedia.org/wiki/Rule_of_three_(computer_programming). Summaries in `references/design-heuristics/`. The book text was not ingested.
