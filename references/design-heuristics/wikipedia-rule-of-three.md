# Wikipedia — Rule of three (computer programming)

> Captured: 2026-12-17 from https://en.wikipedia.org/wiki/Rule_of_three_(computer_programming)
> Wikipedia. The captured page says it was last edited on 20 November 2026, 05:06 UTC.
> Text available under CC BY-SA 4.0, https://creativecommons.org/licenses/by-sa/4.0/. Additional terms may apply.
> Structured summary. Not a reproduction. The cited book was not read.

Read-only after ingest. Re-synthesize `wiki/tier2-core/design-heuristics/rule-of-three.md` from this summary.

## The rule as the article states it

The rule of three, also called "three strikes and you refactor", is a refactoring rule of thumb for when similar code should be pulled into one procedure. Two instances of similar code do not require a refactoring. The third use is the point at which the similar code should be extracted.

The article says Martin Fowler popularized the rule in *Refactoring* (1999) and attributed it to Don Roberts. The citation is Martin Fowler, Kent Beck, John Brant, William Opdyke, and Don Roberts, *Refactoring: Improving the Design of Existing Code*, Addison-Wesley Professional, 1999, ISBN 978-0201485677. The book was not read. This file does not import any sentence from it. The article's See also section was empty on the captured page.

## Why the article says people wait

Duplication is treated as harmful because a change to the repeated rule has to be made correctly in every copy.

The article's reason to wait is that a sound design for the shared code is easier to see after more examples. Refactoring too soon can lock in the wrong abstraction. The article cites Sandi Metz, "The Wrong Abstraction" (2016), for that risk, and says the result is worse code as new requirements arrive, which then has to be refactored again.

The cost claim: at three copies, the cost of maintaining the copies outweighs the cost of refactoring plus the risk of a bad design. At two copies, that balance may go either way.

## What the article does not say

It does not give a procedure for the extraction. SWEBOK KA7 is the procedure (tests green, small steps, behavior unchanged). It does not discuss tests, names, or deleting unused elements. Beck's rules cover those. It does not say the first copy should be speculative framework code. Yagni covers that.

The article is a short tertiary summary. It is in this wiki because it is the public record of the name, the count, and the attribution. Metz's post and Fowler's Beck-rules post are the stronger statements of the neighboring decisions.

## Conflicts to keep visible

| Article says | Wiki rule |
|--------------|-----------|
| Two copies do not require extraction | Leave them unless the shared shape is already obvious and a wrong extraction is cheap to undo. The third copy is when extraction is the default |
| Three copies should be extracted | Extract a tested helper, as Foord also says. KA7 governs the edit |
| Premature extraction risks the wrong abstraction | Metz's page is the repair when that happens. The citation is the same 2016 post |
| At two copies the cost balance is undecided | Do not encode "always extract at two" or "never extract before three" as a linter rule |
