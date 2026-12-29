# Property-Based Testing Papers (Tier 3)

> **Tier 3** | Source: `references/property-based-testing/papers.md` | Authority: working | Derives From: SWEBOK KA5, Tier 2 property-based testing

## Summary

These papers are the research record behind the practice pages. They explain why properties, generators, and shrinking exist, and what industrial QuickCheck found when the system was stateful, concurrent, or distributed. They do not override KA5 or the Tier 2 page. A research runner, a staged generator, or a targeted search is not the default tool for a service test.

## Key Concepts

### What the papers establish

| Source | Point an agent uses |
|--------|---------------------|
| Claessen and Hughes, 2000 | A property is a function. The tester controls generation. Too many discarded preconditions hide bugs. Test a polymorphic law at a concrete type |
| Arts et al., 2006 | Encode-decode found an ASN.1 versus ABNF inconsistency. Minimal command sequences found proxy crashes. Negative tests belong when invalid input must return an error |
| Hughes, 2016 | One model finds many bugs. The model is often wrong. Shrinking extracts the relevant part of a noisy test. Bugs appear as disagreements between two independent descriptions |
| Dropbox Mysteries slides | A model with hidden actions can explain a non-deterministic sync service. Minimal failures refine the model, then reveal data-loss and conflict bugs |
| Dropbox Mysteries paper, ICST 2016 | The catalog URL is the slides. The paper tests one file through the filesystem, explains hidden actions, and found unexpected behaviour in Dropbox and ownCloud. Google Drive matched the model in the cases tried |
| Löscher and Sagonas, 2017 | When failures are rare, search-guided generation can beat uniform sampling. Use it only when a target metric is the point of the test |
| MacIver and Donaldson, 2020 | Shrink the choice sequence and regenerate. The reduced case stays inside the generator's domain |
| Hughes, 2020 | Five ways to specify a pure function. Test generators and shrinkers. Model-based properties found bugs fastest on the BST exercise |
| Goldstein et al., 2023 | A generator can be reused as a shrinker, checker, and mutator. Research foundation, not a required API |
| Goldstein et al., 2024 | At Jane Street, high-leverage uses were classical properties, round-trips, catastrophic failures, and differential or model checks. Generator writing was the main friction |
| Keles et al., 2026 | The testing loop can be made programmable. Production tests still use the library runner. The arXiv preprint does not name a venue |
| Richey et al., 2026 | Generator overhead and a slow RNG delay failure. Up to 13× faster bug finding in their OCaml and Scala setup. Not a Hypothesis, rapid, or fast-check promise |

### Lessons that change a test

- Write two descriptions: the code, and a property that does not copy the code.
- Expect the first failures to be in the generator or the model.
- Keep shrinking. A large random case is a poor bug report.
- For a protocol, generate command sequences and check replies, including invalid commands that must be rejected.
- For a pure data structure, add a model property when postconditions are awkward.

## Agent Guidance

### Do

- Cite a paper for the method, then write the test with the language library.
- Test the generator when a datatype has an invariant.
- Treat a disagreement between model and code as a question: which description is wrong?
- Use the ICST paper summary for the Dropbox model, the three synchronizers, and the bugs. The catalog URL is the slide deck.

### Do Not

- Do not adopt targeted search, reflective generators, or a custom runner unless the task asks for that research tool.
- Do not quote the 13× figure as the speedup of the project's test suite.
- Do not treat the Dropbox slides as a full paper. They are talk slides.

## Checklist

- [ ] The property is a second description of the behaviour, not a copy of the code
- [ ] Generator and shrinker validity are considered when the type has an invariant
- [ ] A research technique is used only when the task needs it

## See Also

- wiki/tier3-working/property-based-testing/overview.md
- wiki/tier3-working/property-based-testing/properties.md
- wiki/tier3-working/property-based-testing/shrinking.md
- wiki/tier3-working/property-based-testing/stateful.md
- wiki/tier3-working/property-based-testing/industry.md
- wiki/tier2-core/testing-strategies/property-based-testing.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Structured summaries in `references/property-based-testing/papers.md`. Claessen and Hughes, ICFP 2000. Arts, Hughes, Johansson, and Wiger, Erlang Workshop 2006. Hughes, LNCS 9600, 2016. Hughes, Pierce, Arts, and Norell, Dropbox talk slides, and the ICST 2016 paper at https://www.cis.upenn.edu/~bcpierce/papers/mysteriesofdropbox.pdf. Löscher and Sagonas, ISSTA 2017. MacIver and Donaldson, ECOOP 2020. Hughes, LNCS 12053, 2020. Goldstein, Frohlich, Wang, and Pierce, ICFP 2023. Goldstein, Cutler, Dickstein, Pierce, and Head, ICSE 2024. Keles et al., arXiv:2602.18545. Richey, Cutler, Goldstein, and Pierce, arXiv:2503.19797.
