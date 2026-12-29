# Generators and Strategies (Tier 3)

> **Tier 3** | Source: Hypothesis docs, MacIver, Wayne, PropEr tips, Hughes 2020 | Authority: working | Derives From: SWEBOK KA5, Tier 2 property-based testing

## Summary

A property is only as good as the inputs it sees. The generator defines the domain. Hypothesis then chooses the distribution. Other libraries often expose size or frequency; Hypothesis does not, by design. Generate the most general values the domain allows, and build dependent data from the value it depends on.

The Tier 2 page lists the common Hypothesis strategies. This page is the rule for choosing and checking a generator.

## Key Concepts

### Domain and distribution

| Term | Meaning | Who controls it in Hypothesis |
|------|---------|-------------------------------|
| Domain | Values that may be generated | The test author |
| Distribution | How often each value appears | Hypothesis |

Use the most general strategy that still matches the domain. Limit size only after a substantial slowdown, and prefer `max_examples` or phases before weakening the domain. People overtune distributions toward bugs they already suspect.

### Building structured data

| Need | Approach |
|------|----------|
| A dataclass or record | `builds`, `from_type`, or the language equivalent |
| A field with a constraint | Constrain that field. Keep Unicode unless the domain forbids it |
| One value depends on another | `flatmap`, `@composite`, or draw the first value and then the second |
| Recursive data | `recursive` or `deferred` in Hypothesis; `Deferred` in rapid |
| A rare but legal shape | Generate it on purpose. Do not hope uniform noise will hit it |

Independent generation of an exam and an exam instance produces answer lists of the wrong length. Draw the exam first, then the instance.

### Check the generator

- If the type has an invariant, write a property that generated values satisfy it.
- Inspect samples at more than one size. PropEr's tips use `proper_gen:pick/2` and, after tests pass, `proper:aggregate/2`.
- Heavy `.filter()` discards work and can trip Hypothesis health checks. Generate valid values instead of filtering invalid ones, when that is practical.
- Targeted generation is for a search objective, such as a rare failure region. It is not the default for a unit property.

### Language notes

| Library | Generator shape |
|---------|-----------------|
| Hypothesis | Strategies. `@composite`, `builds`, `from_type`, `flatmap` |
| rapid | `Generator` values drawn with `Draw`. `Custom` and `Deferred` |
| fast-check | Arbitraries |
| jqwik | `@ForAll` and arbitraries |
| FsCheck | `Arb` generators. Size grows with the test |
| QuickCheck | `Gen` and `Arbitrary` |

## Agent Guidance

### Do

- Start from the domain of the contract, including empty and boundary values.
- Construct dependent fields together.
- Test the generator when invalid data would make the property meaningless.
- Keep Hypothesis distribution under the library. Do not invent a `frequency` API the docs say is absent.

### Do Not

- Do not generate two related objects independently when one must match the other.
- Do not shrink the domain to the examples already in the unit tests.
- Do not treat a temporary tutorial alphabet limit as a reason to avoid Unicode.

## Checklist

- [ ] The generator's domain matches the contract
- [ ] Dependent data is built from the value it depends on
- [ ] Empty, boundary, and Unicode or equivalent edge values remain possible unless the domain excludes them
- [ ] A datatype invariant is checked on generated values

## See Also

- wiki/tier3-working/property-based-testing/overview.md
- wiki/tier3-working/property-based-testing/properties.md
- wiki/tier3-working/property-based-testing/shrinking.md
- wiki/tier3-working/property-based-testing/libraries.md
- wiki/tier2-core/testing-strategies/property-based-testing.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Hypothesis, "Domain and distribution" and "Strategies Reference". David R. MacIver, "Generating the right data" (2016). Hillel Wayne, "Property Testing with Complex Inputs" (2020). Hughes, "How to Specify It!" (2020). PropEr tips. Summaries in `references/property-based-testing/`.
