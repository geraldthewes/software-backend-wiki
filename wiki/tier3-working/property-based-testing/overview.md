# Property-Based Testing Practices (Tier 3)

> **Tier 3** | Source: papers, tutorials, library docs, and industry reports in `references/property-based-testing/` | Authority: working | Derives From: SWEBOK KA5, `wiki/tier2-core/testing-strategies/property-based-testing.md`

## Summary

This page is the working guide for writing property-based tests. A property is a rule that must hold for every input in a stated domain. The library generates inputs, checks the rule, and shrinks a failure to a small counterexample. Example tests stay. A property test adds the cases a person did not write down.

SWEBOK KA5 wins on testing strategy. The Tier 2 page owns the Python Hypothesis default, the property identification table, and `max_examples=500` for critical Python. This directory adds how to choose a property, how to generate and shrink, how to test stateful systems, which library to use, and what industry reports and agent papers actually showed. Captured 2026-12-29.

## Key Concepts

### Source map

| Page | Read it for |
|------|-------------|
| `wiki/tier3-working/property-based-testing/papers.md` | QuickCheck, industrial QuickCheck, specification methods, shrinking research |
| `wiki/tier3-working/property-based-testing/tutorials.md` | Introductions, MacIver's definition, Hypothesis tutorial |
| `wiki/tier3-working/property-based-testing/properties.md` | Hughes's five approaches and Wlaschin's seven patterns |
| `wiki/tier3-working/property-based-testing/generators.md` | Domain, dependent data, testing the generator |
| `wiki/tier3-working/property-based-testing/shrinking.md` | Integrated shrinking, replay, seeds |
| `wiki/tier3-working/property-based-testing/stateful.md` | Models, rules, commands, cleanup, deterministic schedules |
| `wiki/tier3-working/property-based-testing/libraries.md` | Hypothesis, rapid, fast-check, FsCheck, jqwik, QuickCheck, Schemathesis |
| `wiki/tier3-working/property-based-testing/industry.md` | Dropbox, Zeebe, Pusher, sled, API schema testing |
| `wiki/tier3-working/property-based-testing/agents.md` | What agents and LLMs did and did not achieve |

### Authority resolution

| Conflict | Winner | Rule an agent applies |
|----------|--------|-----------------------|
| KA5 names Hypothesis and the ~50× mutant claim | KA5 | Keep that claim. Do not replace it with a later paper's number |
| Tier 2 says `max_examples=500` for critical Python | Tier 2 | Keep 500. Hypothesis's own default remains 100 |
| Tier 2 "When to Use" says database integration is No | The appended section on the Tier 2 page | Pure-function unit tests still follow the table. A store, API, or protocol uses a model or stateful property against a disposable environment, plus the usual integration tests |
| Tier 2 says non-deterministic operations are No | The appended section on the Tier 2 page | An unseeded race stays out. A harness that seeds the schedule, clock, and network can check a property |
| MacIver: crash-on-random-input is probably not PBT | Both | A crash check is useful. It does not replace a stated property |
| rapid vs `go test -fuzz` | Both, as the Go testing pages already say | A stated Go property uses rapid. Fuzzing searches by coverage. `MakeFuzz` can wrap a rapid property |
| A TypeScript property | Existing Tier 3 frontend pages | Use fast-check. Hypothesis and rapid stay in their languages |
| An agent wrote a Hypothesis test | Human review, and this page | Agent output is a draft. PBT-Bench recall under a PBT prompt was 42.1% to 83.4%. Invalid reports were common in the agentic study |

### What a property test contains

| Part | Job |
|------|-----|
| Domain | Which inputs are in scope |
| Generator or strategy | How those inputs are produced |
| Property | The rule, independent of the implementation |
| Shrinker | How a failure is reduced. Prefer a library that shrinks through the generator |
| Replay | Seed, example database, or `@example`, so the failure runs again |

## Agent Guidance

### Do

- Start from KA5 and the Tier 2 page. Use this directory for the property, the generator, shrinking, and the library.
- Write the property from the contract: round-trip, invariant, oracle, model, or metamorphic relation. See `properties.md`.
- Generate the most general inputs the domain allows. Build dependent data from the value it depends on.
- Keep the shrunk counterexample and a way to replay it.
- For a store, protocol, or API, write a model or stateful property and run it where leftover state cannot leak into the next test.
- Use Hypothesis in Python, rapid in Go, and fast-check in TypeScript.

### Do Not

- Do not copy the implementation into the oracle.
- Do not treat a passing crash check as a property of the result.
- Do not narrow the generator to the cases you already thought of.
- Do not accept an agent-written property without reading the property, the generator, and a failing run.
- Do not run Schemathesis stateful tests against data you need to keep.

## Checklist

- [ ] The property states a contract, and the oracle does not reimplement the function
- [ ] The generator covers the domain, including empty, boundary, and dependent values
- [ ] A failure shrinks, and the shrunk case can be replayed
- [ ] The language library matches the table on `libraries.md`
- [ ] Stateful or model tests clean up, and a concurrent test is deterministic under a seed

## See Also

- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier2-core/testing-strategies/property-based-testing.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier2-core/testing-strategies/mutation-testing.md
- wiki/tier3-working/property-based-testing/properties.md
- wiki/tier3-working/property-based-testing/libraries.md
- wiki/tier3-working/golang-testing/fuzzing.md
- wiki/tier3-working/checklists/testing-review.md

## Source

Structured summaries in `references/property-based-testing/`, captured 2026-12-29 from the 45 sources listed in `property-based-testing-references.txt`. SWEBOK KA5 and the Tier 2 property-based testing page win on conflict, except where that Tier 2 page's appended section records a later use case.
