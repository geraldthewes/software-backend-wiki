# Property-Based Testing in Industry (Tier 3)

> **Tier 3** | Source: `references/property-based-testing/industry.md` | Authority: working | Derives From: SWEBOK KA5, Tier 2 property-based testing

## Summary

Industry reports show property and model tests on sync engines, Raft implementations, databases, and web APIs. The common requirements are a simple invariant, a generator that produces interacting states, and a deterministic replay. These reports extend the use cases on the Tier 2 page. They do not change KA5's test levels: a model test of a store is still an integration-level check when it touches the real store.

## Key Concepts

### Reports

| Report | What was generated | What was checked | Replay |
|--------|--------------------|------------------|--------|
| Dropbox Nucleus, 2020 | One tree, perturbed into three | Termination, no panics, convergence, no silent loss | Seed and commit |
| Dropbox Trinity, 2020 | Filesystem edits, reordered replies, injected failures, simulated crashes | Consistent state after sync, and the same seed repeats | Same seed. Native mode serializes platform calls |
| Zeebe Raft, 2022 | Execution order, failures, clock | Election safety, log matching, liveness with no failures | jqwik seed and deterministic scheduler |
| Pusher Raft, 2016 | Commands, schedule, network events | Raft properties. 14 bugs | Haskell QuickCheck, sequential schedule |
| sled | Operation sequences, crashes, failpoints | Model agreement, log recovery, linearizability | Test harness |
| Schemathesis paper, 2021 | Schema-derived requests | Server errors, schema violations, silent disclosure | Shrunk request, later a `curl` reproducer in current docs |

### Practices that transfer

- Design the system so invalid states cannot be represented. Dropbox did this before the randomized tests paid off.
- Generate related states by perturbing one state, not by drawing independent states that never interact.
- Check more than "the system did not crash". CanopyCheck's empty-tree convergence would pass a weak invariant.
- Make every random choice come from one seed, including scheduling and injected faults.
- Minimize the failing input. A planner failure across three trees is otherwise unreadable.
- Trinity shows the concurrency half of the same Dropbox rewrite: mock filesystem, network, and time, drive one seed, and keep a slower native mode for the real filesystem. It cannot check `fsync` crash durability, and it minimizes less easily than CanopyCheck.
- For APIs, schema checks catch response violations that a crash oracle misses. Keep a person in the loop for schema gaps.

### Database and crash testing

sled combines model tests, failpoints at I/O, `kill -9` recovery, sanitizers, and fuzzing. Wayne's talk FAQ also says databases can be property-tested, with constraints as the invariant. That is the evidence behind the Tier 2 appended note.

## Agent Guidance

### Do

- For a sync, cache, or store, write invariants that a destructive implementation cannot satisfy.
- Generate interacting initial states.
- Record the seed, and make scheduling deterministic in the test harness.
- Add crash or failpoint tests when recovery is part of the contract.
- For a schema-backed API, run schema-derived tests against a disposable deployment.

### Do Not

- Do not treat a nightly randomized run as a substitute for unit properties of pure functions.
- Do not use an independent random generator for each replica of related state when the bug is in their interaction.
- Do not skip minimization on a large generated scenario.

## Checklist

- [ ] The invariant would fail if the system dropped or invented data
- [ ] Generated states interact
- [ ] A failure prints a seed or a shrunk scenario
- [ ] Recovery or crash behaviour is tested when the contract includes it

## See Also

- wiki/tier3-working/property-based-testing/overview.md
- wiki/tier3-working/property-based-testing/stateful.md
- wiki/tier3-working/property-based-testing/libraries.md
- wiki/tier2-core/testing-strategies/property-based-testing.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier3-working/api-design/openapi.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Isaac Goldberg, Dropbox, "Testing sync at Dropbox", 2020, including the Trinity section. Deepthi Akkoorath, Camunda, "Bulletproofing Zeebe against concurrency bugs", 2022. Pusher, "Fuzz testing distributed systems with QuickCheck", 2016. sled testing strategies. Hatfield-Dodds and Dygalo, arXiv:2112.10328. Summaries in `references/property-based-testing/industry.md`.
