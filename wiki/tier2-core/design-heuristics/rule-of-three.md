# Rule of Three (Tier 2)

> **Tier 2** | Source: Wikipedia, "Rule of three (computer programming)" | Authority: established | Derives From: SWEBOK KA7

## Summary

The rule of three, also called three strikes and you refactor, says when similar code is ready to become one procedure. Two copies do not require an extraction. The third copy does. Wikipedia traces the popular form to Martin Fowler's *Refactoring* (1999), which attributes it to Don Roberts. The book was not read. This page uses the article's statement of the count and of the attribution, and nothing from the unread book.

The reason to wait is that the shared design is easier to see after more than one example, and an early extraction can become the wrong abstraction. Metz's page is that failure and the repair. Beck's "no duplication" is the target once the third copy has shown the shape. KA7 is the procedure for the edit itself: tests green, small steps, behavior unchanged.

Foord's "extract on the third copy, and test the helper" is the Python restatement. This page is the rule those words point at.

## Key Concepts

### The count

| Copies of the same behavior | What the rule requires |
|----------------------------|------------------------|
| 1 | Write it. Do not build a shared abstraction for a single caller. Yagni agrees |
| 2 | Extraction is not required. The article says the cost of maintaining two copies may or may not exceed the cost of refactoring plus the risk of a bad design. Extract only when the shared shape is already obvious and putting it back would be cheap |
| 3 | Extract. At three copies the article says maintenance of the copies outweighs the refactoring and the risk of a bad design |

"The same behavior" means the copies change for the same reason. Incidental similarity, two blocks that look alike and vary for different reasons, is not the third strike. Extracting that pair produces the wrong abstraction immediately.

The article's cost of duplication is the ordinary one: when the rule changes, every copy has to be changed correctly. That is why three is enough to stop waiting. It is not a reason to extract the first copy "so we never have this problem".

### What the article cites and does not decide

The article cites Metz (2016) for the risk of refactoring too soon: the wrong abstraction gets worse as requirements arrive, and it has to be refactored again. It does not give her repair. Use `wrong-abstraction.md` for the inline-and-trim steps.

It does not say how to extract, what to name, or when to delete the result. Beck's rules cover the name, the tests, and the deletion of surplus. KA7 covers the mechanics. A helper private to one test file is still Foord's exception: it is not a product, and it does not need its own tests until a second production caller uses it. In tests, readability can beat the extraction. That exemption is Beck's review note and the testing pages, not this article.

The article's See also section was empty. It is a short tertiary page. It is here because it is the public record of the name, the number, and the attribution to Don Roberts via Fowler.

### How this sits with the neighbors

| Neighbor | Role |
|----------|------|
| Yagni | Forbids the abstraction that has no caller at all, including the framework built before the first duplication |
| Beck, "no duplication" | The state you want after the third copy has been extracted and named |
| Metz | What to do when the extraction later grows a parameter and a conditional per caller |
| Deep modules | The extracted helper must be simpler to call than the body it replaced. A pass-through of the three copies is not the extraction |
| KA7 | Tests pass before the extract, the extract does not change behavior, tests pass after |

Do not encode the count as a linter rule. Two blocks can be the right extraction when the concept is already named by the domain. Three blocks of almost-the-same code with different reasons to change are three behaviors, not one strike.

## Agent Guidance

### Do

- Leave the first copy as a straight implementation.
- On the second copy, duplicate unless you can already name the shared concept and a test pins it.
- On the third copy, extract a helper, name it for the intention, and test it through the callers.
- Keep the extraction in its own change, separate from the feature that created the third copy, when doing both would mix behavior and structure. If the third copy is the feature, extract only after that behavior is green, or extract the two existing copies first while tests are green and then add the third caller. KA7 decides which split fits the change.
- Re-inline when a later caller would fork the helper. That is Metz, not a violation of this rule.

### Do Not

- Do not extract the first occurrence into a utility module "for reuse".
- Do not treat two similar blocks that change for different reasons as the second strike.
- Do not wait for a fourth copy once the three copies are the same behavior.
- Do not quote *Refactoring* for a wording the Wikipedia article does not contain. The book was not read.
- Do not apply the production count inside a test as a reason to hide the example.

## Checklist

- [ ] A new helper corresponds to a third copy, or to a second copy whose shared concept is already obvious
- [ ] The copies change for the same reason
- [ ] The helper's name states the intention, and its interface is simpler than the copied body
- [ ] Tests passed before the extraction and pass after it, with the same behavior
- [ ] The helper is tested through its callers; a test-only helper is not treated as a product
- [ ] No fourth copy of the same behavior remains

## See Also

- wiki/tier2-core/design-heuristics/overview.md
- wiki/tier2-core/design-heuristics/wrong-abstraction.md
- wiki/tier2-core/design-heuristics/beck-design-rules.md
- wiki/tier2-core/design-heuristics/yagni.md
- wiki/tier2-core/design-heuristics/deep-modules.md
- wiki/tier1-sources/swebok-v4/ka07-maintenance.md
- wiki/tier3-working/software-design-practices/foord-30-practices.md
- wiki/tier3-working/software-design-practices/wikipedia-coding-practices.md

## Source

Wikipedia contributors, "Rule of three (computer programming)", https://en.wikipedia.org/wiki/Rule_of_three_(computer_programming), last edited 20 November 2026, 05:06 UTC, CC BY-SA 4.0, https://creativecommons.org/licenses/by-sa/4.0/. The article cites Martin Fowler, Kent Beck, John Brant, William Opdyke, and Don Roberts, *Refactoring: Improving the Design of Existing Code*, Addison-Wesley Professional, 1999, ISBN 978-0201485677, and Sandi Metz, "The Wrong Abstraction" (2016). The book was not read. Summary in `references/design-heuristics/wikipedia-rule-of-three.md`.
