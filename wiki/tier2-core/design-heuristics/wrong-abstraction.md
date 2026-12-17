# The Wrong Abstraction (Tier 2)

> **Tier 2** | Source: Sandi Metz, "The Wrong Abstraction", 2016-01-20 | Authority: established | Derives From: SWEBOK KA3, SWEBOK KA7

## Summary

Duplication is far cheaper than the wrong abstraction. Metz's repair, once a shared function is no longer one behavior, is to put the copies back, delete the parts each caller does not run, and only then extract what is actually shared. She calls that rewind the fastest way forward.

The post dates from 2016-01-20 and restates a claim she made in the RailsConf 2014 talk "all the little things". The talk was not ingested. This page uses the claim and the repair the post itself states.

The rule of three is why the original extraction often happened too early. Beck's "no duplication" is why a real shared shape should be extracted again after the rewind. Yagni is why the replacement must not be a more elaborate framework. KA7 is why the rewind is its own change, with tests green on both sides.

## Key Concepts

### How the abstraction goes wrong

| Stage | What happens |
|-------|----------------|
| Extract | Someone sees copies, names a method or a type, and replaces the copies. At that moment the name fits |
| Almost | A new requirement is close to the shared behavior and is not the same behavior |
| Bend | The next edit keeps the abstraction, adds a parameter, and adds a conditional so this caller can differ |
| Tangle | Each later requirement adds another parameter or another conditional. One procedure now interleaves several ideas. It is hard to read and easy to break |

The pressure to keep bending it is the sunk-cost fallacy, which is her explanation: the code represents effort, and the more confusing it is, the more necessary it feels. Existing code argues for itself by being there. That argument is not evidence that the callers still share one behavior.

A few conditionals, kept briefly, can be how the real split becomes visible. "Briefly" ends at the next requirement that wants another branch. Do not leave the bent function as the design.

### The repair

Do this while the current tests pass, and do not mix the new behavior into these steps. KA7.

1. Inline the shared function into every caller.
2. In each caller, see which part of that inlined code this caller actually runs. The arguments it passed are the evidence.
3. Delete the unused part of the inlined code from that caller.
4. Delete the old shared function. It no longer has a caller.
5. Look at the copies that remain. Where they are actually the same, extract that smaller piece, name it, and test it. Where they differ, leave them.

She says the usual discovery is that the callers were not running one behavior. The parameters were papering over the difference.

After the inline, the new requirement lands in the caller that needs it, as a straight change to that caller's code. If that caller then matches another caller, the rule of three applies to those copies. It does not apply to the deleted abstraction.

### What the preference for duplication does not mean

| Reading | Decision |
|---------|----------|
| Three copies of the same behavior, no per-caller fork | Extract. Metz is not a reason to keep them |
| Two copies, shared shape not yet clear | Leave them. The rule of three agrees |
| Shared function, next caller needs a conditional | Inline. Do not add the parameter |
| Test setup repeated so the case stays readable | Leave the repetition. Beck's note on tests, not this post |
| The rewind feels wasteful | Do it anyway. The sunk cost is the trap she describes |

A deep module is not a wrong abstraction merely because it is large. It is wrong when callers no longer share the behavior the interface promises. A shallow wrapper that only forwards is a depth problem, not this one, unless it has also grown conditionals.

## Agent Guidance

### Do

- Treat a new parameter whose only job is to select a branch as the signal to inline.
- Separate the inline from the feature. Tests stay green across the inline. The feature is the next change, in the caller that needs it.
- After the inline, extract only the code the callers still share.
- Name the new extraction for the behavior that remains, not for the old function's name.
- Prefer an early inline over a larger pile of conditionals. She allows a short pause to see the pattern. She does not allow a home for it.

### Do Not

- Do not add a boolean, a mode enum, or a caller-name flag so one helper can serve two behaviors.
- Do not keep the helper because removing it would discard earlier work.
- Do not inline and change the result in the same edit.
- Do not replace the bent helper with a strategy hierarchy for variants that have one caller each. That is a second wrong abstraction, and it fails yagni.
- Do not cite this page as permission to copy a security check, a permission decision, or a schema rule into several places and leave it there. Those are one behavior. Extract them. If the copies have already diverged, inline only to see the divergence, then put the single rule back in one module.

## Checklist

- [ ] A shared function that branches on a caller-specific parameter was inlined instead of extended
- [ ] Each caller retains only the inlined code it executes
- [ ] The old function has no remaining caller
- [ ] Tests passed before the inline and pass after it, with behavior unchanged
- [ ] The new requirement was added after the inline, in the caller that needs it
- [ ] A fresh extraction, if any, covers only code the callers still share
- [ ] A security, authorization, or schema rule still has one implementation

## See Also

- wiki/tier2-core/design-heuristics/overview.md
- wiki/tier2-core/design-heuristics/rule-of-three.md
- wiki/tier2-core/design-heuristics/beck-design-rules.md
- wiki/tier2-core/design-heuristics/yagni.md
- wiki/tier2-core/design-heuristics/deep-modules.md
- wiki/tier1-sources/swebok-v4/ka07-maintenance.md
- wiki/tier1-sources/swebok-v4/ka03-design.md
- wiki/tier3-working/software-design-practices/foord-30-practices.md
- wiki/tier1-sources/owasp/a01-broken-access-control.md

## Source

Sandi Metz, "The Wrong Abstraction", 2016-01-20, https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction, © Sandi Metz. She attributes the claim "duplication is far cheaper than the wrong abstraction" and the advice to prefer duplication over the wrong abstraction to her RailsConf 2014 talk "all the little things", https://youtu.be/8bZh5LMaSmE. The talk was not ingested. The post's book notice for *99 Bottles of OOP* was not used. Summary in `references/design-heuristics/metz-wrong-abstraction.md`.
