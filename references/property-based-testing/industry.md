# Property-based testing in industry

> Captured: 2026-12-29. Structured summaries. Not reproductions.
> Read-only after ingest.

## Testing sync at Dropbox

Isaac Goldberg, Dropbox, 2020.
https://dropbox.tech/infrastructure/-testing-our-new-sync-engine
Summary only.

- Nucleus, the rewritten sync engine, was designed to be testable. Invalid states that the old protocol allowed were designed out.
- Data model: Remote Tree, Local Tree, and Synced Tree. Sync is complete when the trees converge. Nodes have ids, so a move is one update.
- Nearly all code runs on one control thread. Tests can serialize the system. Determinism is required for randomized tests.
- Every randomized framework: generate a seed, drive all random choices from that seed, print the seed on failure. Nightly runs are tens of millions. CI files a task per failing seed.
- `HashMap` hashing is overridden to a deterministic hasher so a seed replays.
- CanopyCheck tests the planner. It generates one tree and perturbs it into the other two, because three independent trees rarely interact.
- The loop asks the planner for a batch, shuffles the batch, and applies operations to the trees without real I/O.
- Invariants: termination (heuristic cutoff of 200 planning iterations), no panics, and correctness beyond "all three trees are equal". A remote-only file must still exist at the end. A local-only file must be uploaded. Smart Sync must not evict a local file too early.
- Minimization removes nodes from the initial trees while the failure remains.
- CanopyCheck found a directory-cycle bug caused by a local move and a remote move together.
- Trinity, the concurrency tester, is named and not summarized here. The post's Trinity section was not ingested.

## Bulletproofing Zeebe against concurrency bugs

Deepthi Akkoorath, Camunda, 2022.
https://camunda.com/blog/2022/12/bulletproofing-zeebe-concurrency-bugs/
Summary only.

- Zeebe's Raft module can lose data or stall if the implementation is wrong. The protocol is proven; the implementation still needs tests.
- jqwik generates an execution order. After each step the test checks properties. Seeds make a failure replayable.
- Safety properties used: election safety (at most one leader per term) and log matching.
- Liveness properties used, with no failures: eventually a leader is elected; eventually all records are committed and replicated.
- A deterministic scheduler, a controllable network, and a controlled clock make the generated order reproducible. Operations include append, snapshot, receive, drop message, restart, and clock update.
- Tests run in CI with a fixed number of tries. Over time they cover more orders.
- Safety tests immediately found a stepdown that left an inconsistent log, and an election of two leaders in one term. Liveness tests reproduced a customer bug and found further issues.
- The post's claim is practical coverage, not exhaustive coverage of every interleaving.

## Fuzz testing distributed systems with QuickCheck

Pusher engineering blog, 2016.
https://pusher.com/blog/fuzz-testing-distributed-systems-with-quickcheck/
Summary only.

- Stateful QuickCheck of a Haskell Raft implementation. The post calls this fuzz testing; the properties are the five Raft properties from the paper.
- Nodes run sequentially. A generated schedule picks which node runs next, so the run is reproducible.
- Network delivery, delay, and disconnect are generated values. Timeouts are mocked. TCP assumptions meant drops and reorders were not mocked.
- Monadic QuickCheck interleaves assertions with effects.
- 14 bugs were found. Examples: Leader Completeness failed because a follower did not bump its term on disconnect; a log-contiguity check fired in a state the code treated as impossible.
- The post says reverse-of-reverse examples are uncommon in practice, except encoders and decoders. That is the author's view, not a reason to skip round-trip properties.

## sled testing strategies

sled documentation.
https://docs.rs/sled/latest/sled/doc/testing_strategies/index.html
Summary only.

- quickcheck model testing on the Tree, PageCache, and Log.
- proptest model testing on the PageTable, using the `model` crate.
- Linearizability testing on the PageTable.
- Deterministic concurrent model testing using Linux realtime priorities.
- ThreadSanitizer and LeakSanitizer on a concurrent workload.
- Failpoints: at every I/O operation a test can simulate a crash.
- Crash testing: start processes, `kill -9` during recovery and writes, then check that recovery replays the log in order and stops at the first torn message or incomplete segment.
- libFuzzer generates operation sequences on the Tree.
- TLA+ has been used for some concurrent algorithms. The page says much more is needed.

## Deriving Semantics-Aware Fuzzers from Web API Schemas

Zac Hatfield-Dodds and Dmitry Dygalo, 2021.
https://arxiv.org/abs/2112.10328
Summary only.

- Schemathesis derives structure-aware API tests from OpenAPI or GraphQL schemas, using property-based testing tools.
- Checks can include schema conformance, missing headers, and silent information disclosure, not only crashes.
- Evaluation: eight fuzzers, sixteen real services. Schemathesis handled more than two-thirds of the targets without a fatal internal error. It found 1.4× to 4.5× more unique defects than the second-best fuzzer on each target, and was the only fuzzer to find defects in four targets.
- Real schemas have a long tail of rare features. Human customization remains necessary: schemas can be unsound, and application constraints may not be in the schema.
- The paper distinguishes PBT from fuzzing by workflow and tooling: structured valid data and integrated shrinking, versus coverage-guided search. Hypothesis is described as a library for constructing fuzzable tests, with a bytestring backend.
- Targeted property-based testing is named as useful for threshold checks such as response size.

## Follow-up 2026-12-29

The Dropbox post's Trinity section was re-read. The CanopyCheck summary above stays.

### Trinity, from the same Dropbox post

https://dropbox.tech/infrastructure/-testing-our-new-sync-engine
Summary only.

- Trinity tests Nucleus concurrency. CanopyCheck tests the planner and skips I/O and concurrency.
- A run starts from external backend and filesystem state, then instantiates Nucleus as if a client had linked an existing folder.
- Until Nucleus reports synced, Trinity alternates with Nucleus on the main thread. It edits local and remote files, reorders asynchronous replies, injects filesystem and network failures, and simulates crashes.
- After sync, Trinity checks a consistent state and re-runs the same seed to check that the final state repeats.
- Filesystem, network, and timer are mocked. The in-memory filesystem is described as about 10 times faster than the native mode.
- Native mode uses the real filesystem and serializes platform calls so a seed can replay. Real users can still interleave system calls.
- Trinity cannot reboot the machine, so it cannot check that `fsync` gives crash durability on each platform.
- A separate suite, Heirloom, talks to a real Dropbox server. The post says it is about 100 times slower than Trinity and trades away some determinism. Heirloom itself was not described further.
- Trinity minimizes less easily than CanopyCheck. A small change to the initial trees can change later scheduling and invalidate the seed.
