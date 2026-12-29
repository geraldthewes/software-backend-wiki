# Agents Writing Property-Based Tests (Tier 3)

> **Tier 3** | Source: `references/property-based-testing/agents.md` | Authority: working | Derives From: SWEBOK KA5, Tier 2 property-based testing

## Summary

Agents can propose properties and write Hypothesis tests. The papers show real bugs and a large false-alarm rate. An agent-written property is a draft. A person, or a later review pass that actually reads the property, still decides whether the rule is the contract. These papers do not override KA5, and they do not make property tests optional.

## Key Concepts

### What the studies measured

| Study | Result an agent should remember |
|-------|----------------------------------|
| Agentic PBT, 2025 | 100 Python packages. 56% of reports were valid bugs. 32% were bugs the authors would report. A ranking rubric raised the top 21 to 86% valid and 81% reportable |
| PBT-Bench, 2026 | 100 problems, bugs that generic random inputs rarely hit. Recall with a PBT prompt: 42.1% to 83.4%. Two bugs were never found in two of three runs by any model |
| Multi-domain study, 2026 | 180 reports. 109 confirmed, including 44 duplicates; 65 of the non-duplicates were confirmed and 23 of those fixed; 3 rejected; 68 pending. Low observability hid documented properties. Fuzzers and property writers found different faults |

### How to use an agent without trusting it

1. Ask for the property in words, the domain, and why the documentation supports the rule.
2. Require a Hypothesis, rapid, or fast-check test, not a single example.
3. Run the test. Read a failure before filing it. Many failures are bad properties or bad generators.
4. Keep properties that state a contract. Discard properties that restate the implementation.
5. Do not treat a passing agent test as proof. PBT-Bench bugs were designed so a weak generator misses them.

### Limits

- PBT-Bench defines a PBT-testable bug narrowly: documented invariant, expressible strategy, deterministic failure. That definition excludes many UI and timing bugs. It does not forbid stateful tests elsewhere in this wiki.
- The multi-domain study needed a harness for programs whose inputs are queries, configs, or source text. The model still had to write the generator and the oracle.
- Crash-finding fuzzers covered more of GCC, Clang, and PostgreSQL in that study. Property writers found wrong results. Use both when both apply.

## Agent Guidance

### Do

- Ground each proposed property in documentation, a type, or a stated invariant.
- Prefer a few high-value properties: round-trip, invariant, oracle, metamorphic.
- Triage every failure. A false alarm is a bad test until shown otherwise.
- Report the property, the shrunk input, and why the behaviour violates the contract.

### Do Not

- Do not file a bug from a failing property without checking the property.
- Do not stop after the first bug if the task is to test the contract. PBT-Bench saw that failure mode.
- Do not claim the studies show agents replace review.

## Checklist

- [ ] Each agent-written property is tied to a documented or stated rule
- [ ] The generator can produce the inputs the rule talks about
- [ ] Failures were triaged, and false alarms were fixed or dropped
- [ ] A human-readable report includes the shrunk case

## See Also

- wiki/tier3-working/property-based-testing/overview.md
- wiki/tier3-working/property-based-testing/properties.md
- wiki/tier3-working/property-based-testing/generators.md
- wiki/tier2-core/testing-strategies/property-based-testing.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier1-sources/swebok-v4/ka12-quality.md
- wiki/tier3-working/checklists/testing-review.md

## Source

Maaz, DeVoe, Hatfield-Dodds, and Carlini, arXiv:2510.09907. Jing, Wang, Zhang, and Du, arXiv:2605.15229. Naziri, Qin, Patel, and d'Amorim, arXiv:2610.34487. Summaries in `references/property-based-testing/agents.md`.
