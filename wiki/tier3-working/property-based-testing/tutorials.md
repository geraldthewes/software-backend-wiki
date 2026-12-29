# Property-Based Testing Tutorials (Tier 3)

> **Tier 3** | Source: `references/property-based-testing/tutorials.md` | Authority: working | Derives From: SWEBOK KA5, Tier 2 property-based testing

## Summary

These introductions teach the difference between an example and a property, and they show the first Hypothesis test. They are the on-ramp. The Tier 2 page remains the Python default for strategies and `max_examples`. Wlaschin's series is the clearest language-neutral introduction. The PropEr site is an older Erlang draft of a published book.

## Key Concepts

### Introductions

| Source | Use it for |
|--------|------------|
| Wlaschin series, six posts, 2014 | Why examples miss cases; FsCheck generation, size, and shrinking; seven property patterns; worked list, roman-numeral, and money examples |
| Hebert, PropEr draft | Book-length generators, shrinking, and stateful tests. Erlang only. Targeted properties are not in the draft |
| Wayne, "Finding Property Tests" | A falsy `0` bug that obvious examples miss. Contracts as a source of properties |
| Wayne, PyCon 2018 talk page | Hypothesis plus contracts. Databases can be property-tested. Constraints can be the invariant |
| MacIver, 2016 | A definition: tests whose failures under broad input reveal problems that fuzzing the system directly would not. Crash checks are useful and, in that essay, probably not PBT |
| Hypothesis introduction | `@given`, strategies, default 100 examples, PBT as an addition to unit tests |

### Wlaschin series

1. Enterprise Developer from Hell — malicious compliance with each new example.
2. Understanding FsCheck — generators, size, shrinking.
3. Choosing properties — seven patterns. Detail is on `properties.md`.
4. List functions.
5. Roman numerals.
6. A dollar object.

The series index lists those six. There is no seventh post at the guessed URL.

### MacIver's boundary

Referential transparency, types, randomization, and a particular library are not required. A large generated corpus can count. Ten hand-written examples do not. Fuzzing asks whether the system fails on a large corpus. A property test states how the system should behave, then searches that claim.

## Agent Guidance

### Do

- Read the Tier 2 page and the Hypothesis introduction before writing the first Python property.
- Use Wlaschin's patterns when the property is not obvious.
- Keep example tests for documented cases, and add a property for the rule those cases illustrate.
- Treat "it did not crash" as a starting check, then add a property of the result when the contract has one.

### Do Not

- Do not treat the PropEr draft as current PropEr documentation.
- Do not skip unit tests because a property exists. The Hypothesis tutorial says PBT is an addition.
- Do not copy tutorial sample code into production tests without matching the project's types and domain.

## Checklist

- [ ] The test states a property, or the crash check is labeled as a crash check
- [ ] Example tests for known cases remain
- [ ] The introduction used matches the language library

## See Also

- wiki/tier3-working/property-based-testing/overview.md
- wiki/tier3-working/property-based-testing/properties.md
- wiki/tier3-working/property-based-testing/libraries.md
- wiki/tier2-core/testing-strategies/property-based-testing.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier3-working/python/pytest-patterns.md

## Source

Structured summaries in `references/property-based-testing/tutorials.md`. Scott Wlaschin, property-based testing series, 2014. Fred Hebert, PropEr draft, https://propertesting.com/. Hillel Wayne, "Finding Property Tests" (2019) and PyCon 2018 talk page. David R. MacIver, "What is Property Based Testing?" (2016). Hypothesis, "Introduction to Hypothesis".
