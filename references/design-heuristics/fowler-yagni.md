# Martin Fowler — Yagni

> Captured: 2026-12-17 from https://martinfowler.com/bliki/Yagni.html
> Martin Fowler, 26 May 2015. Footer on the captured page: © Martin Fowler. No reuse license is stated.
> Structured summary. Not a reproduction.
> Further reading named on the page was not fetched: "Is Design Dead", Ward's Wiki page YouArentGonnaNeedIt, and the Kohavi paper. *Extreme Programming Explained* was not read.

Read-only after ingest. Re-synthesize `wiki/tier2-core/design-heuristics/yagni.md` from this summary.

## Meaning and origin

Yagni stands for "you aren't gonna need it". Fowler writes it as an ordinary word. It comes from Extreme Programming. On the C3 project, Chet Hendrickson brought Kent Beck capabilities the system would soon need, and Beck answered, for each one, that they were not going to need it. Hendrickson then became known for spotting the same move.

Fowler treats yagni as the name of the XP practice Simple Design in the first edition of *Extreme Programming Explained* (he calls it the White Book). He says the second edition talks instead about incremental design. The book was not read. The late-1990s contrast he draws is with up-front planning that tried to settle future needs before building.

A presumptive feature, in this post, is any code that supports a feature not yet available for use.

## The four costs

He argues against building a capability now because the team expects to need it later. His illustration is a pricing change for one risk while a second risk is expected months afterward. The pricing-versus-sales story is the illustration. The rule does not depend on that domain.

1. Cost of build. If the guess is wrong, the analysis, programming, and testing of the unused feature are wasted. He says agile work expects requirements to change, and that even a careful requirements effort can be overtaken by events. He rejects the reply that the team should simply have analyzed harder.

2. Cost of delay. Even when the guess is right, the effort spent early was not spent on something that could be used now. The value of the current feature arrives later.

3. Cost of carry. The extra code makes the system harder to modify and debug, so every feature built before the presumptive one becomes useful costs more and arrives later. If it is never needed, that tax continues until someone removes it, plus the cost of the removal.

4. Cost of repair. A feature built early is often the right idea built the wrong way, because the team has since learned more about users, the code, and the tools. That is technical debt: either repair it or keep paying to work around it. His technical-debt bliki was not ingested. SWEBOK KA7 is this wiki's debt page.

He groups presumptive features as unsuccessful, successful, and "right idea, wrong construction", and says all four costs show up across those cases. A sketch on the page pictures the costs. The image was not interpreted beyond the labels he states in the prose.

People build early because they believe it will be cheaper now than later. He says that comparison has to include the cost of delay, and the chance the feature is unnecessary. He cites Kohavi and others, who found that even with careful up-front analysis only about one third of features deployed at Microsoft improved the metrics they were meant to improve. Fowler reads that as odds of at least two thirds against a presumptive feature. The paper was not read. The fraction is his citation, not a threshold this wiki measures.

When mentoring, he asks the developer to imagine the refactoring required to add the capability later. Often that shows the later cost is not much higher. Sometimes the imagining shows a small present change that adds little complexity and cuts the later cost. His example is lookup tables for messages instead of inline literals, so a later translation does not require a hunt through code. He also says an extensibility point that is never used is wasted and gets in the way of later work.

## Abstractions and small decisions

The same argument covers an abstraction or a parameterization added now so a future variant will be easy. He says not to do that: the variant may never arrive, and the abstraction you would invent now is unlikely to match what you learn when it does. He does not forbid every abstraction. An abstraction that makes the current requirements harder to understand is presumed guilty.

The same costs apply under the planning radar: an hour spent on a helper, a field, or a method for a case that has not happened. His own example is a highlighter that takes a regular expression. He can see a future need to highlight only a group inside a larger match, and he does not build that until a real pattern needs it. He likewise does not add a field or a method until he is ready to use it. Many small decisions of that kind, he says, remove more complexity than one large deferred feature, and they free effort for work that has a user now.

## What yagni does not forbid

Yagni applies to capability built now for a presumptive feature. It does not apply to work that makes the software easier to modify. Refactoring is not a violation, because yagni is only safe when the code is malleable. The same goes for self-testing code and continuous delivery. He calls those enabling practices for evolutionary design (the essay "Is Design Dead" is the link; it was not fetched). Without them, yagni becomes harmful. With a malleable code base, yagni increases that flexibility: it is both enabled by evolutionary design and an enabler of it.

He says yagni is not a reason to neglect the health of the code. If a future-facing change does not increase complexity, yagni is not the objection.

## When waiting is expensive

Sometimes an earlier change would have been much cheaper than the later one. He says those cases are hard to see in advance and easy to remember afterward (availability bias). His judgment is that the failures are rare and smaller than the successes. That judgment is his, not a measurement in this wiki.

## Conflicts to keep visible

| Post says | Wiki rule |
|-----------|-----------|
| Do not build the presumptive capability | Agrees with Foord's "no code for an imaginary caller". This page is the statement of the rule. Foord's page keeps the Python consequences (commented-out code, published signatures) |
| A published shape can still be easy to extend | His lookup-table example and Foord's "room for a later keyword" are the same kind of move: no unused behavior |
| Imagine the later refactoring | Use that question before adding a seam. If the later change is a local edit, skip the seam |
| About one third of Microsoft features improved their target metric | Citation only. Do not treat two thirds as a gate on this codebase |
| Refactoring, tests, and continuous delivery are required for yagni to be safe | KA7, KA5, and KA6 remain the authorities for how those practices work |
| Reuse | Not discussed as make-versus-buy. KA15 still decides that. Reusing a component that already exists is not a presumptive feature. Building a framework so a future caller can reuse it, before that caller exists, is |
