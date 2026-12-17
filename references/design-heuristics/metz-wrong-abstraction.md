# Sandi Metz — The Wrong Abstraction

> Captured: 2026-12-17 from https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction
> Sandi Metz. The URL dates the post 2016-01-20. She says this version was lightly edited from her Chainline Newsletter.
> The site footer on the captured page reads "Copyright © 2026 Sandi Metz". No license granting reuse appears on the page.
> Structured summary. Not a reproduction. The RailsConf talk and *99 Bottles of OOP* were not ingested.

Read-only after ingest. Re-synthesize `wiki/tier2-core/design-heuristics/wrong-abstraction.md` from this summary.

## The claim

In her RailsConf 2014 talk "all the little things" she argued that duplication is far cheaper than the wrong abstraction, and she advised preferring duplication over the wrong abstraction. The 2016 post is her account of why that reaction was so strong and what to do once the abstraction is wrong. The post links the talk at https://youtu.be/8bZh5LMaSmE. The talk was not ingested. Only the two claims she attributes to it are used here.

## How the wrong abstraction accumulates

She describes a repeated sequence:

1. One programmer sees duplication, extracts it, names it, and replaces the copies. The new abstraction may be a method or a class. At that moment the shape looks right.
2. Time passes. A new requirement is almost what the abstraction does, and is not quite the same.
3. The next programmer keeps the abstraction, adds a parameter, and adds a conditional so this caller does something different. The shared code is no longer one behavior.
4. Further requirements add further parameters and further conditionals. The procedure interleaves several loosely related ideas. It is hard to understand and easy to break.

She explains the reluctance to delete it as the sunk-cost fallacy: code represents effort, and the more confusing it is, the more necessary it feels. Wikipedia's sunk-cost page is the link she gives. That page was not ingested.

## The repair

When the shared code is in that state, she says the fastest way forward is back:

1. Inline the abstraction into every caller, so the duplication is visible again.
2. In each caller, use the arguments that caller passed to see which part of the inlined code that caller actually runs.
3. Delete the rest of the inlined code from that caller.

The conditionals and the old abstraction both go away. Each caller keeps only its own path. She says it is common to discover that the callers were not running one shared behavior. After the old abstraction is gone, look again for real duplication and extract that.

She allows accumulating a few conditionals briefly if that is how you see the pattern. She says the pain is smaller if the wrong abstraction is abandoned sooner.

The post's close: once an abstraction is shown to be wrong, reintroduce duplication and let the copies show the next extraction. She treats that rewind as forward motion.

The newsletter plug for *99 Bottles of OOP* is a book advertisement. The book was not ingested. No design rule is taken from it.

## Conflicts to keep visible

| Post says | Wiki rule |
|-----------|-----------|
| Prefer duplication over the wrong abstraction | This is the escape when a shared function has grown per-caller conditionals. It is not permission to leave three copies of the same behavior in production. The rule of three and Beck's "no duplication" still extract a real common shape. See `wikipedia-rule-of-three.md` and `fowler-beck-design-rules.md` |
| Inline and delete | That rewind is a refactoring. SWEBOK KA7: tests pass before it, the rewind does not smuggle a behavior change, tests pass after it |
| A few conditionals may be kept briefly | "Briefly" is not a resting place. The next change that needs another conditional is the time to inline |
