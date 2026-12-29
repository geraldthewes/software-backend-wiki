# Stateful and Model-Based Property Tests (Tier 3)

> **Tier 3** | Source: Hypothesis, PropEr, rapid, fast-check, FsCheck, industry reports | Authority: working | Derives From: SWEBOK KA5, Tier 2 property-based testing

## Summary

A stateful test generates a sequence of operations and checks each step against a model. This is how property testing reaches stores, protocols, caches, and APIs. The Tier 2 "When to Use" table says database integration is No. The appended section on that page records the later sources: a model or stateful property against a disposable environment is in scope, and ordinary integration tests remain.

The model must be simpler than the system. A model that copies the implementation tests the code against itself.

## Key Concepts

### When a state machine is worth it

Hypothesis says a simple case may not need one. `@given` plus `st.data()` can branch and loop. Use a state machine when later operations depend on earlier results, or when the bug is a sequence.

### Library shapes

| Library | Shape |
|---------|--------|
| Hypothesis | `RuleBasedStateMachine`, rules, `Bundle`, `consumes()` |
| rapid | `T.Repeat` and a state machine |
| fast-check | `ICommand` with `check`, `run`, `toString`, and `commands` |
| PropEr | Commands, preconditions, postconditions, next state. State-machine properties when the user can see named states |
| FsCheck | Model-based testing in an Experimental namespace |
| Schemathesis | Stateful phase chains operations with real ids from earlier responses |

### Rules that keep the test honest

- Clean up after each sequence. PropEr tips: leftover side effects make the next test non-deterministic.
- Preconditions should generate legal sequences. For parallel PropEr tests, move strict preconditions to postconditions so an interleaving does not raise by accident.
- Check the model as well as the code. Hughes 2016: many first failures are model bugs.
- For concurrency, generate the schedule. Pusher generated a node order and mocked the network. Zeebe used a deterministic scheduler, a controllable network, and a controlled clock. Dropbox serialized the engine and drove every random choice from one seed.
- An unseeded race is still a poor property test. The Tier 2 "No" for non-deterministic operations applies to that case.

### What industry checked

| System | Model or invariant |
|--------|--------------------|
| Dropbox Mysteries | User-visible sync observations, hidden actions for non-determinism |
| Dropbox CanopyCheck | Planner termination, no panics, trees converge, remote-only files survive |
| Dropbox Trinity | Concurrency: filesystem edits, reordered replies, injected failures, simulated crashes, one seed |
| Zeebe Raft | Election safety, log matching, liveness with no failures |
| Pusher Raft | The five Raft properties, 14 bugs |
| sled | Model tests, failpoints, crash recovery, linearizability |

## Agent Guidance

### Do

- Model the observable state, not the private fields.
- Generate operation sequences, including sequences that delete or reject.
- Run against a disposable store or process. Reset or clean up after each sequence.
- Seed the schedule when the system is concurrent, and print the seed on failure.
- Keep integration tests. A model test does not replace a test against the real boundary.

### Do Not

- Do not copy the implementation into the model.
- Do not leave files, rows, or processes behind for the next example.
- Do not claim exhaustive coverage of interleavings. Zeebe's report is practical coverage over many CI runs.
- Do not point Schemathesis stateful tests at an environment whose data must be kept.

## Checklist

- [ ] The model is simpler than the system and checks observable behaviour
- [ ] Each sequence cleans up
- [ ] A concurrent test is deterministic under a recorded seed
- [ ] Integration tests for the real boundary remain

## See Also

- wiki/tier3-working/property-based-testing/overview.md
- wiki/tier3-working/property-based-testing/properties.md
- wiki/tier3-working/property-based-testing/industry.md
- wiki/tier3-working/property-based-testing/libraries.md
- wiki/tier2-core/testing-strategies/property-based-testing.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md

## Source

Hypothesis stateful docs. Hebert, PropEr state-machine chapter. PropEr tips. rapid docs. fast-check model-based testing. FsCheck docs. Schemathesis stateful docs. Hughes 2016. Dropbox, Zeebe, Pusher, and sled reports. Summaries in `references/property-based-testing/`.
