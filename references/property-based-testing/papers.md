# Property-based testing papers

> Captured: 2026-12-29. Structured summaries. Not reproductions.
> Read-only after ingest.

## QuickCheck: A Lightweight Tool for Random Testing of Haskell Programs

Koen Claessen and John Hughes, ICFP 2000.
https://www.cs.tufts.edu/~nr/cs257/archive/john-hughes/quick.pdf
© ACM. Summary only.

- A property is a Haskell function. QuickCheck generates arguments and checks the property. The paper's default run is 100 tests in the interactive example; the implementation note says 1001.
- Properties live next to the code and serve as checkable documentation.
- Distribution is under the tester's control through a generator language. For reusable units the real input distribution is unknown, so a uniform distribution is often used, and for infinite sets a uniform distribution is not even meaningful.
- Custom generators can enforce arbitrarily complex invariants.
- Conditional laws use implication. Discarded cases from a failed precondition are a pitfall: too many discards hide bugs.
- Polymorphic properties must be tested at a monomorphic type. Associativity of `+` holds for `Int` and fails for `Double`.
- Function values print as `<<function>>`, so a failed function property may not show why.
- Properties in the paper quantify over finite, total values.

## Testing Telecoms Software with Quviq QuickCheck

Thomas Arts, John Hughes, Joakim Johansson, and Ulf Wiger, ACM SIGPLAN Erlang Workshop 2006.
Catalog URL: https://research.chalmers.se/en/publication/61961
PDF used: https://www.quviq.com/wp-content/uploads/erlang001-arts.pdf
© ACM. Summary only. The Chalmers record had no abstract or PDF.

- Case study of Quviq QuickCheck on Ericsson's Megaco / H.248 media proxy. Black-box: send protocol messages, inspect replies. Shrinking is a Quviq extension.
- After about six days of writing the specification, five faults were found in the proxy itself.
- First fault: encode-decode of generated messages failed. ASN.1 allows a `StreamParms` with zero fields; ABNF in the same standard requires at least one. The text encoder accepted empty stream parameters and the decoder rejected them.
- Other faults were crashes from minimal command sequences: modify after adding one termination; add then subtract; modify when the two terminations have different stream counts; a longer add/subtract sequence.
- Negative testing sent invalid sequences (third termination in a context; arbitrary termination id) and expected an error reply. Both invalid cases caused faults.
- Testing an older release estimated that QuickCheck would have found faults earlier. The authors guessed it could have caught at least half of the trouble-report faults.
- Failures were often first in the specification, not the proxy. Distinguishing the two was hard.

## Experiences with QuickCheck: Testing the Hard Stuff and Staying Sane

John Hughes, LNCS 9600, 2016.
https://publications.lib.chalmers.se/records/fulltext/232550/local_232550.pdf
Summary only.

- Experience paper, not a new method. Stateful testing is shown on a C circular-buffer queue: generate operation sequences, model state as a list, check postconditions.
- Lessons from the queue: one property finds many bugs; errors are often in the model; shrinking extracts the signal from noisy random tests.
- The same failing test, after shrinking, can isolate the same bug across runs.
- Volvo Cars AUTOSAR acceptance tests: the largest QuickCheck project at the time. Competing suppliers of the same standard.
- Klarna: a race-detection method found a notorious concurrency bug.
- Bugs are found by comparing two independent descriptions: the implementation and the specification. Inconsistencies reveal errors.
- The specification is the hard part. Synthesizing code from a specification would replace buggy code with buggy specifications.

## Mysteries of Dropbox: Property-Based Testing of a Distributed Synchronization Service

John Hughes, Benjamin Pierce, Thomas Arts, and Ulf Norell. Catalogued as ICST 2016; the ingested file is the author-hosted talk PDF.
https://www.cis.upenn.edu/~bcpierce/papers/ICST-2015-mysteries.pdf
Summary only. The file is slide text, not a conventional paper.

- Goal: a precise user-facing specification of a synchronization service, checked against Dropbox by generating tests from a model.
- A test is a list of operations. Each operation yields an observation. The model must allow that observation.
- Non-determinism is handled by searching for an explanation, using a model with hidden actions.
- Minimal failing tests were used to refine the model until it matched intended behaviour. After that, a minimal failure reveals unintended system behaviour.
- Observed surprises, all timing-sensitive: a write/delete conflict can undo the delete; Dropbox can briefly delete a newly recreated file; a deleted file can reappear; two clients can keep different values after overlapping writes, and a later write can silently overwrite with no conflict file.
- The synchronization team reproduced the behaviours. They were rare, under special circumstances, and fixes were in progress.
- Directories were listed as remaining work.

## Targeted Property-Based Testing

Andreas Löscher and Konstantinos Sagonas, ISSTA 2017.
https://proper-testing.github.io/papers/issta2017.pdf
Summary only.

- Random PBT covers the input space a bit more with each test. When the failing region is small, uniform sampling can miss it.
- Targeted PBT steers generation with a search strategy instead of relying only on random sampling.
- Target, later integrated in PropEr, lets the tester pick a built-in or custom search strategy.
- Case studies: simulated annealing for high-energy sensor-network topologies; routing trees under energy metrics; noninterference of information-flow abstract machines, compared with a hand-written generator.
- In the examples tried, targeted PBT outperformed random PBT. That is a research result for those domains, not a default for ordinary unit properties.

## Test-Case Reduction via Test-Case Generation: Insights from the Hypothesis Reducer

David R. MacIver and Alastair F. Donaldson, ECOOP 2020.
https://www.doc.ic.ac.uk/~afd/papers/2020/ECOOP_Hypothesis.pdf
CC-BY. Summary only.

- Internal reduction shrinks the sequence of random choices, then regenerates. The reduced case is one the generator could have produced.
- Every generator gets reduction without a hand-written shrinker.
- Reduced cases keep generator invariants, which mitigates the test-case validity problem of external reducers.
- Internal reduction has been Hypothesis's only shrinking method since early 2016.
- Evaluation compared Hypothesis reduction with other reducers, including C-Reduce and delta debugging, on Python formatting, C compilers, and SymPy.

## How to Specify It!: A Guide to Writing Properties of Pure Functions

John Hughes, LNCS 12053, 2020.
https://research.chalmers.se/publication/517894/file/517894_Fulltext.pdf
Summary only.

- Tutorial on the oracle problem: developers struggle to invent properties.
- Five approaches for pure functions: invariants; postconditions; metamorphic properties and preservation of equivalence; inductive properties; model-based properties.
- Generators and shrinkers must themselves be tested. An invalid generator produces false positives. A shrinker can break a datatype invariant.
- Invariants alone are weak: a function that always returns empty can preserve a BST invariant.
- A postcondition that reimplements the function under test is a trap. Construct a case whose outcome is easy to predict, for example find after insert.
- A first metamorphic property often fails because the specification was wrong, not the code. Equivalence may be observational (`toList`) rather than structural.
- Inductive properties can form a complete specification if every value is reachable from the constructors the induction uses. That reachability is itself a property to test.
- On eight buggy BST implementations, validity properties missed five of eight. Every bug was found by at least one postcondition, one metamorphic property, and one model-based property. Model-based properties found bugs fastest in that experiment.
- Do not replicate the implementation in the test.

## Reflecting on Random Generation

Harrison Goldstein, Samantha Frohlich, Meng Wang, and Benjamin C. Pierce, ICFP 2023. Distinguished paper.
https://harrisongoldste.in/papers/icfp23-reflective.pdf
CC BY 4.0. Summary only.

- Expert generators encode what a valid, interesting input is. That work can be reused.
- Hypothesis already reuses generators for shrinking and mutation by operating on the random choices, then regenerating.
- Reflective generators can recover the choices that could have produced a value, including values for which no generation trace is available.
- The same generator can then serve as shrinker, mutator, validity checker, partial completer, and enumerator.
- This is a research foundation. It is not a required API for writing a Hypothesis, rapid, or fast-check test.

## Property-Based Testing in Practice

Harrison Goldstein, Joseph W. Cutler, Daniel Dickstein, Benjamin C. Pierce, and Andrew Head, ICSE 2024. Distinguished paper.
https://harrisongoldste.in/papers/icse24-pbt-in-practice.pdf
Summary only.

- 30 interviews with experienced PBT users at Jane Street (31 participants, one joint interview).
- Strengths: testing complex code; confidence beyond example tests; properties as persistent documentation of semantics.
- Weaknesses: writing properties and generators; judging whether the tests are effective; lack of visible feedback.
- High-leverage idioms named often: classical mathematical properties; round-trip; catastrophic failures (crash, uncaught exception); differential or model comparison against a reference.
- Generator writing was the main friction. Hand-written generators that satisfy preconditions were called tedious or high-effort by many participants.
- Derived generators from types were common (19/30).
- Future work named by the authors: performance, differential testing, more high-leverage scenarios, better generators, reduction, and methods for evaluating test effectiveness.

## Programmable Property-Based Testing

Alperen Keles, Justine Frank, Ceren Mert, Harrison Goldstein, and Leonidas Lampropoulos, ICFP 2026. Distinguished paper. arXiv preprint.
https://arxiv.org/abs/2602.18545
Summary only.

- Current frameworks shallowly embed properties and bake in one runner: generate, check, shrink.
- Users can configure counts and generators. They cannot replace the testing loop.
- The paper reifies properties as data (deferred binding abstract syntax) and decouples runners. Implemented in Rocq and Racket.
- Alternative runners include coverage-guided mutation loops inspired by fuzzing.
- This is research. Production tests in this wiki still use the library runner.

## Fail Faster: Staging and Fast Randomness for High-Performance PBT

Cynthia Richey, Joseph W. Cutler, Harrison Goldstein, and Benjamin C. Pierce, OOPSLA 2026.
https://arxiv.org/abs/2503.19797
CC BY 4.0. Summary only.

- Practitioners often run property tests often, with a short time budget. Faster failure is better.
- Measured bottlenecks: combinator abstraction overhead, and the cost of the randomness source.
- Allegro uses multi-stage programming to remove generator overhead. Applied to Base_quickcheck in OCaml and ScalaCheck in Scala 3.
- A faster RNG, with generator semantics held fixed, also mattered.
- Together, the interventions found bugs up to 13× faster in their setup. That number is not a promise for Hypothesis, rapid, or fast-check.

## Follow-up 2026-12-29

The sections above stay. This note records sources read after the first ingest pass.

### Mysteries of Dropbox paper

John Hughes, Benjamin C. Pierce, Thomas Arts, and Ulf Norell.
Pierce's papers page lists the work as ICST, April 2016.
Paper: https://www.cis.upenn.edu/~bcpierce/papers/mysteriesofdropbox.pdf
The catalog URL https://www.cis.upenn.edu/~bcpierce/papers/ICST-2015-mysteries.pdf is the slide deck. The slide summary above stays.
Summary only. The author page calls the PDF a short version.

- The paper presents a testable formal model of the core behaviour of a file synchronizer, built with Quviq QuickCheck.
- The synchronizer is a black box. Tests read, write, and delete one file through the filesystem on several clients.
- A test records observations. Hidden synchronizer actions are conjectured. A test passes if some explanation of the observations is accepted by the model.
- A STABILIZE step waits until clients agree, or records that they did not. Conflict files are part of the observation.
- Early failures refined the model: writing the same value on two clients is not treated as a conflict, and a write wins over a concurrent delete.
- After that, testing Dropbox, Google Drive, and ownCloud found unexpected behaviour in two of the three. Google Drive matched the model in the cases tried.
- Dropbox surprises included a newly created file disappearing briefly, a deleted file reappearing, and a lost write when two clients diverged and later writes did not create a conflict file.
- ownCloud could delete newly created directories, and could lose a change when two writes of the same length landed in the same second. The client used modification time and length, and the filesystem timestamp had one-second granularity.
- Timing-dependent failures were provoked with SLEEP operations and by triggering a write when a value appeared. Each test was repeated, more often while shrinking.
- A happens-before specification was tried and set aside. Directories and network partitions were left as future work.
- Dropbox said the issues needed precise timing and matching file size, and that fixes were in progress.

### Programmable Property-Based Testing venue

The annotated catalog lists Keles et al. as an ICFP 2026 Distinguished paper. The arXiv abstract and the arXiv HTML for v2, read on 2026-12-29, do not name a venue or a distinguished-paper award. The technical summary above stays. Do not treat the venue as confirmed from the preprint.
