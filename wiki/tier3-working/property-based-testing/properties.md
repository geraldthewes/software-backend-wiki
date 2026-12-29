# Choosing Properties (Tier 3)

> **Tier 3** | Source: Hughes 2020, Wlaschin 2014, Wayne 2019, Jane Street interviews | Authority: working | Derives From: SWEBOK KA5, Tier 2 property-based testing

## Summary

The hard part of a property test is the property. This page collects the catalogues that practitioners actually use. The Tier 2 identification table remains the short list for serialization, sorting, and validation. Use the catalogues here when that table does not name the rule.

A property is a second description of the behaviour. If the test recomputes the result the same way the code does, it cannot catch a shared mistake.

## Key Concepts

### Hughes: five approaches for a pure function

| Approach | Question | Watch for |
|----------|----------|-----------|
| Invariant | Does the result still satisfy the datatype rule? | Weak alone. Always returning empty can preserve a BST invariant |
| Postcondition | What must be true of this call's result? | Do not reimplement the function to predict the result. Build a case whose answer is known, such as find after insert |
| Metamorphic | Do related calls return related results? | The first version is often wrong. Compare observations, not incidental structure |
| Inductive | Does the result on a constructed value follow from the parts? | Every value must be reachable from those constructors. Test that reachability |
| Model | Does the operation match a simpler model? | The model must stay simpler than the code. On Hughes's BST bugs, model properties found faults fastest |

Also test that generators and shrinkers produce valid values. An invalid generator makes other properties fail for the wrong reason.

### Wlaschin: seven patterns

| Pattern | Example shape |
|---------|----------------|
| Different paths, same destination | Two orders of operations agree |
| There and back again | `decode(encode(x)) == x` |
| Some things never change | Sort keeps the same elements |
| Idempotence | `f(f(x)) == f(x)` |
| Structural induction | The result on `x :: xs` follows from the result on `xs` |
| Hard to prove, easy to verify | Check a candidate solution |
| Test oracle | Compare with a slower or trusted implementation |

### High-leverage uses from practice

The Jane Street interviews found most uses in a small set: classical mathematical properties, round-trips, catastrophic failures, and differential or model comparison. Properties also served as documentation of the intended semantics.

Wayne's `mode` example: generate non-empty lists, including lists whose mode is `0`. A property taken from the contract finds the falsy-zero bug that a few obvious examples miss.

### How to pick

1. If two functions are inverses, write the round-trip.
2. If a trusted or slower implementation exists, compare with it.
3. If the type has an invariant, check that every operation preserves it, and add a stronger property so "return empty" cannot pass.
4. If the result is hard to predict, look for a metamorphic relation or a model.
5. If the operation is easy to check, check the result instead of recomputing it.
6. Add a crash or exception property only as one property among others, unless the contract really is "never crashes".

## Agent Guidance

### Do

- Name the pattern in the test name or a comment when the rule is not obvious.
- Write more than one property when the contract has more than one rule. The Tier 2 page already requires this.
- Compare with a model or oracle that is independent of the implementation.
- When a metamorphic property fails, check whether the property was wrong before changing production code.

### Do Not

- Do not stop at an invariant.
- Do not use the function under test as its own oracle.
- Do not weaken a property with a precondition that discards most generated cases. Hughes 2000 already warns that discards hide bugs. Prefer generating values that satisfy the precondition.

## Checklist

- [ ] Each property matches a named pattern or a stated contract
- [ ] The oracle is independent of the implementation
- [ ] Invariant checks are paired with a stronger property
- [ ] Generator validity is tested when the type has an invariant

## See Also

- wiki/tier3-working/property-based-testing/overview.md
- wiki/tier3-working/property-based-testing/generators.md
- wiki/tier3-working/property-based-testing/papers.md
- wiki/tier2-core/testing-strategies/property-based-testing.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier3-working/property-based-testing/stateful.md

## Source

John Hughes, "How to Specify It!", LNCS 12053, 2020. Scott Wlaschin, "Choosing properties for property-based testing", 2014. Hillel Wayne, "Finding Property Tests", 2019. Goldstein et al., "Property-Based Testing in Practice", ICSE 2024. Summaries in `references/property-based-testing/`.
