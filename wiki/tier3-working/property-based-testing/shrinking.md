# Shrinking and Replay (Tier 3)

> **Tier 3** | Source: Hypothesis docs, MacIver, PropEr, rapid, jqwik | Authority: working | Derives From: SWEBOK KA5, Tier 2 property-based testing

## Summary

A random failure is usually large. Shrinking reduces it to a small case that still fails, so the bug is visible. Replay makes that case run again. KA5 and the Tier 2 page already require shrinking. This page records how shrinking should preserve the generator's domain, and how each library replays a failure.

## Key Concepts

### Integrated shrinking

Hypothesis shrinks the sequence of random choices and regenerates. The reduced value is one the generator could have produced, so generator invariants survive. Type-based shrinking, as in classic Haskell QuickCheck, shrinks by type and can leave the domain: an even-number generator can shrink to an odd number, and the failure no longer matches the test.

Prefer a library whose shrinking is integrated with generation. Hypothesis, rapid, and fast-check do this. If a library shrinks by type, check that a reduced case still satisfies the generator.

PropEr shrinks toward a zero: numbers toward 0, lists toward empty. Custom generators inherit shrinking. `?SHRINK` supplies alternative generators. A meaningful zero can be chosen, such as the Unix epoch.

### Replay

| Library | How a failure is replayed |
|---------|---------------------------|
| Hypothesis | Example database, default `.hypothesis`. `@example` for a fixed case. `@reproduce_failure` for a printed blob |
| rapid | Persists minimized failures and reruns them |
| jqwik | Reports the seed. A fixed `seed` replays. `whenFixedSeed` can fail the build if a seed was committed by accident |
| Dropbox CanopyCheck | Prints the seed. The same seed and commit replay the run |
| Zeebe | jqwik seed plus a deterministic scheduler |

Commit a regression example when the failure is a real bug. Keep the property. The example documents the case; the property still searches.

### What shrinking is for

Hughes 2016: shrinking extracts the signal from a noisy random test. The same bug, after shrinking, tends to produce the same small case. CanopyCheck shrinks by removing nodes from the initial trees.

## Agent Guidance

### Do

- Leave shrinking on. Debug the shrunk case.
- Replay with the library's database, seed, or `@example`.
- After a fix, keep the property and add the shrunk case as an explicit example when that case is a useful regression.
- Check that a custom generator's values still satisfy the domain after shrinking.

### Do Not

- Do not disable the Hypothesis database in CI without a reason. Local replay depends on it; CI should still record the failure output.
- Do not commit a jqwik `seed` unless the project intends a fixed seed. Prefer the reported seed in the failure log.
- Do not replace the property with the one shrunk example.

## Checklist

- [ ] A failure reports a shrunk counterexample
- [ ] The shrunk case still belongs to the generator's domain
- [ ] The failure can be replayed from a seed, database, or explicit example
- [ ] The property remains after the regression example is added

## See Also

- wiki/tier3-working/property-based-testing/overview.md
- wiki/tier3-working/property-based-testing/generators.md
- wiki/tier3-working/property-based-testing/libraries.md
- wiki/tier2-core/testing-strategies/property-based-testing.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier3-working/golang-testing/fuzzing.md

## Source

Hypothesis, "Replaying failed tests" and MacIver and Donaldson, ECOOP 2020. MacIver, "Integrated vs type based shrinking" (2016). Hebert, PropEr shrinking chapter. rapid README. jqwik User Guide 1.10.2. Summaries in `references/property-based-testing/`.
