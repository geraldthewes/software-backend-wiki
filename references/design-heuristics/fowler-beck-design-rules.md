# Martin Fowler — Beck Design Rules

> Captured: 2026-12-17 from https://martinfowler.com/bliki/BeckDesignRules.html
> Martin Fowler, 2 March 2015. Footer on the captured page: © Martin Fowler. No reuse license is stated.
> Kent Beck reviewed the post. Fowler says he folded much of that review into the text.
> Structured summary. Not a reproduction.
> *Extreme Programming Explained* was not read. The further-reading pages (Rainsberger, Jeffries, Ward's Wiki) were not fetched. *The Pragmatic Programmer* and *The Art of Unix Programming* were not ingested.

Read-only after ingest. Re-synthesize `wiki/tier2-core/design-heuristics/beck-design-rules.md` from this summary.

## Where the rules come from

Kent Beck formed four rules of simple design while developing Extreme Programming in the late 1990s. Fowler says many restatements exist, including his own, and that Beck stated them in many places. For Beck's own wording he points at the first edition of *Extreme Programming Explained*, page 57, in the Simple Design practice. He also notes a formulation on page 109 that drops "runs all the tests" and splits "fewest classes" from "fewest methods". He remembers page 109 as the earlier wording, improved while the book was written. The book was not read. The page numbers are Fowler's citations.

## The list Fowler uses

In priority order:

1. Passes the tests
2. Reveals intention
3. No duplication
4. Fewest elements

The White Book list he quotes, as the formulation to prefer when an authoritative wording is needed:

- Runs all the tests
- Has no duplicated logic, including hidden duplication such as parallel class hierarchies
- States every intention important to the programmer
- Has the fewest possible classes and methods

Priority is part of the rule. Passing the tests outranks revealing intention.

## What each rule is for

Passes the tests. The software has to work as intended. Tests are how you know. Fowler ties the prominence of this rule to XP making testing a first-class activity.

Reveals intention. The code should be understandable. Fowler reads Beck as saying the reader understands by seeing the author's intention in the code. Communication is an XP value. Programs are read by people.

No duplication. Fowler calls this the subtle rule. The same idea appears as DRY in *The Pragmatic Programmer* and as SPOT (single point of truth) in Eric Raymond's *The Art of Unix Programming*. Beck's phrasing, as Fowler reports it, is that everything should be said once and only once. Fowler's own experience, and a  column he wrote for IEEE Software, is that removing duplication is a way to force a better design into the open. The column PDF was not ingested. Hidden duplication counts. Parallel class hierarchies are the example Fowler includes from the White Book list.

Fewest elements. Anything that does not serve the first three rules comes out. When the rules were written, a common advice was to add architectural elements so the system would be flexible later. Fowler says the extra elements usually made the system harder to change.

## Rules 2 and 3

People argue about whether "no duplication" should outrank "reveals intention". Fowler says he has always treated that order as unimportant because the two rules correct each other. Adding duplication in order to look clearer often covers a problem that should be fixed instead.

Beck, reviewing the post, said that when the two really conflict — and tests are the only cases he could recall — empathy for the reader wins over a strict technical count. Fowler endorses that: write for the reader.

## Why Fowler keeps the rules

They are short, and he has found them usable in every language and paradigm he has worked in. He wanted criteria that are concrete enough to act on now. He quotes Beck: the real quality test is minimizing cost, including delay, and maximizing benefit over the software's life, and that test can only be applied afterward, under bias. The four rules are imperfect and they are predictive enough to reject obvious bad design immediately. The quote is Beck's, as Fowler prints it. It is paraphrased here, not copied. Do not treat the four rules as a substitute for measuring cost after the fact. Do treat them as the check available while the change is still open.

## Conflicts to keep visible

| Post says | Wiki rule |
|-----------|-----------|
| Passes the tests, first | Agrees with SWEBOK KA7: a refactoring starts and ends with passing tests, and does not change behavior in the same step. The rule does not set a coverage number. KA5 does |
| No duplication | The rule of three decides when there is enough evidence to extract. Metz decides when the extraction was wrong and the copies should return. This rule is the target, not the timer |
| Empathy wins in tests | Agrees with Foord and with the Flowers testing page: a test may repeat setup when the repetition is what makes the case readable |
| Fewest elements, against speculative flexibility | Agrees with yagni. An element that exists so a future requirement can plug in, and that no current test needs, fails this rule and fails yagni |
| DRY and SPOT are the same notion | Those books are citations only. They add no extra rule on this page |
