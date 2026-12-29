# Agents and LLMs writing property-based tests

> Captured: 2026-12-29. Structured summaries. Not reproductions.
> Read-only after ingest.
> These papers measure tools. They do not authorize an agent to skip review, and they do not replace a human-written property.

## Agentic Property-Based Testing: Finding Bugs Across the Python Ecosystem

Muhammad Maaz, Liam DeVoe, Zac Hatfield-Dodds, and Nicholas Carlini, 2025.
https://arxiv.org/abs/2510.09907
Summary only.

- An agent on Claude Code reads a Python target, proposes properties, writes Hypothesis tests, runs them, and triages failures.
- Six steps: analyze the target; read docs and code; propose properties grounded in that reading; write Hypothesis tests; run and triage, refining false alarms; report a bug with the test and a short reproducer.
- The prompt asks for properties supported by evidence, a small set of high-value properties, and a rubric before calling a failure a bug.
- Evaluation: 100 Python packages (15 stdlib, 15 well-known PyPI, 70 from the top 5,000 by downloads).
- After manual review, 56% of bug reports were valid bugs, and 32% were valid bugs the authors would report to maintainers.
- A ranking rubric surfaced 21 top-scoring bugs: 86% valid, 81% reportable.
- Five bugs were reported, four with patches, including NumPy and cloud SDKs. Three patches were merged.
- Failure modes named: serialization, numerical precision, flawed caches.
- The paper's own limit: identifying meaningful properties is why PBT is less common than example tests. The agent is an aid, and 44% of reports were not valid bugs.

## PBT-Bench: Benchmarking AI Agents on Property-Based Testing

Lucas Jing, Xinqi Wang, Liao Zhang, and Simon S. Du, 2026.
https://arxiv.org/abs/2605.15229
Summary only.

- 100 problems across 40 Python libraries. 365 injected semantic bugs, mean 3.65 per problem. Bugs are built so generic random inputs almost never trigger them.
- The agent must read documentation, name the invariant, and write a Hypothesis test whose generator reaches the rare case.
- Difficulty L1 to L3: single-constraint boundaries through stateful, cross-function protocol violations.
- Eight models, two prompts (open-ended vs explicit Hypothesis scaffolding), three runs. Claude Opus 4.8 also evaluated.
- Bug recall under the PBT-guided prompt: 42.1% to 83.4%. Opus 4.8 reached 81.2% and did not beat the best original model. Two bugs were never found in two of three runs by any model.
- The PBT prompt changed recall by −8 to +42 points, not monotonically with model strength. Under the open-ended prompt, Opus 4.8 sometimes stopped after one bug.
- For Opus 4.8, the framework instructions accounted for essentially all of the gain. A property taxonomy helped mid-capability models.
- A bug is treated as PBT-testable only if a semantic invariant is violated, a Hypothesis strategy can express the input, and the failure is deterministic. UI, database state, and network order often fail that test. That is a benchmark definition, not a ban on stateful or database properties.

## A Multi-Domain Study on the Effectiveness of LLMs at Writing Property-Based Tests

M M Abid Naziri, Feiran (Alex) Qin, Khush Patel, and Marcelo d'Amorim, 2026.
https://arxiv.org/abs/2610.34487
Summary only.

- Two writers, Proptest-AI and Agentic-PBT, on ten programs in five domains: deep learning (JAX, PyTorch), databases (PostgreSQL, ArangoDB), system software (OpenSSH, cronie), compilers (GCC, Clang), and LLM serving (vLLM, SGLang).
- Databases, system software, and compilers were reached through a thin harness that runs the program and returns output. The harness does not check the result. The model writes generators, properties, and oracles.
- Agentic-PBT covered more branches than Proptest-AI on 7 of 10 programs with Opus 5, and on all 10 with GLM-5.3-Flash.
- Over 12 hours, domain fuzzers covered more of the compilers and PostgreSQL. Agentic-PBT reached 73% to 85% of the leading tool's coverage there, and 1.1 to 1.4 times the PyTorch coverage of FlashFuzz and Centaur.
- On compilers, MetaMut and GrayC found 23 and 4 crashes; Agentic-PBT found 4, none in common.
- Documentation stated the property for 78% of tests. 41% of oracles compared the output with another run or implementation.
- 180 bug reports. 44 were duplicates of reports filed after the model's knowledge cutoff. Of the other 136, maintainers confirmed 65, fixed 23, and rejected 3. Confirmations appeared in every domain.
- Lessons: low observability hurts, because a documented property can be hard to check when the program does not show the relevant behavior. Mature fuzzers and LLM-written properties catch different faults. Most Agentic-PBT bugs were wrong results that a crash oracle would miss.

## Follow-up 2026-12-29

The multi-domain paper HTML, arXiv:2610.34487v2, was re-read. The bug sentence above matches the paper body: of the 136 reports that were not duplicates, maintainers confirmed 65, fixed 23, and rejected 3. The rest of those 136 were still waiting.

The same paper's status table adds: 180 reported, 109 confirmed, 3 rejected, 68 pending. Of the 109 confirmed, 44 are duplicates, 23 are fixed, and 42 are awaiting a fix. 36 of the 44 duplicates are in LLM serving. Only 24 of the 180 reports are crashes, uncaught exceptions, or hangs. The other 156 are wrong results.
