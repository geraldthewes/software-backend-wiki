# Property-based testing references

Curated for software-backend-wiki. Links already present in the wiki are omitted.

## Foundational and influential papers (11)

- [QuickCheck: A Lightweight Tool for Random Testing of Haskell Programs](https://www.cs.tufts.edu/~nr/cs257/archive/john-hughes/quick.pdf), Koen Claessen and John Hughes, ICFP 2000, The original QuickCheck paper, introducing properties and random generators. Free PDF copy.
- [Testing Telecoms Software with Quviq QuickCheck](https://research.chalmers.se/en/publication/61961), Thomas Arts, John Hughes, Joakim Johansson, and Ulf Wiger, ACM SIGPLAN Erlang Workshop 2006, Early industrial account of QuickCheck on telecom software. Chalmers publication record; the ACM full text is paywalled.
- [Experiences with QuickCheck: Testing the Hard Stuff and Staying Sane](https://publications.lib.chalmers.se/records/fulltext/232550/local_232550.pdf), John Hughes, LNCS 9600, 2016, Industrial experience with stateful, concurrent, and distributed testing, including shrinking and state-machine models.
- [Mysteries of Dropbox: Property-Based Testing of a Distributed Synchronization Service](https://www.cis.upenn.edu/~bcpierce/papers/ICST-2015-mysteries.pdf), John Hughes, Benjamin Pierce, Thomas Arts, and Ulf Norell, ICST 2016, Model-based QuickCheck of Dropbox's sync service, including bugs found in production behavior. Author-hosted PDF.
- [Targeted Property-Based Testing](https://proper-testing.github.io/papers/issta2017.pdf), Andreas Löscher and Konstantinos Sagonas, ISSTA 2017, Search-based generation that steers tests toward a target instead of relying only on uniform random sampling. Author/project PDF.
- [Test-Case Reduction via Test-Case Generation: Insights from the Hypothesis Reducer](https://www.doc.ic.ac.uk/~afd/papers/2020/ECOOP_Hypothesis.pdf), David R. MacIver and Alastair F. Donaldson, ECOOP 2020, Explains internal/integrated shrinking, the design behind Hypothesis reduction. Author-hosted PDF.
- [How to Specify It!: A Guide to Writing Properties of Pure Functions](https://research.chalmers.se/publication/517894/file/517894_Fulltext.pdf), John Hughes, LNCS 12053, 2020, A practical catalogue of ways to find properties: invariants, postconditions, model-based, and metamorphic properties.
- [Reflecting on Random Generation](https://harrisongoldste.in/papers/icfp23-reflective.pdf), Harrison Goldstein, Samantha Frohlich, Meng Wang, and Benjamin C. Pierce, ICFP 2023, Distinguished paper on generator design and the tension between generation and checking. Author-hosted PDF.
- [Property-Based Testing in Practice](https://harrisongoldste.in/papers/icse24-pbt-in-practice.pdf), Harrison Goldstein, Joseph W. Cutler, Daniel Dickstein, Benjamin C. Pierce, and Andrew Head, ICSE 2024, Distinguished paper, an interview study of how practitioners actually write and maintain property tests.
- [Programmable Property-Based Testing](https://arxiv.org/abs/2602.18545), Alperen Keles, Justine Frank, Ceren Mert, Harrison Goldstein, and Leonidas Lampropoulos, ICFP 2026, Distinguished paper on making the testing process itself programmable rather than fixed by library options. arXiv preprint.
- [Fail Faster: Staging and Fast Randomness for High-Performance PBT](https://arxiv.org/abs/2503.19797), Cynthia Richey, Joseph W. Cutler, Harrison Goldstein, and Benjamin C. Pierce, OOPSLA 2026, Measures and removes generator overhead, relevant when property tests are run at high volume.

## Tutorials and introductions (7)

- [The Property Based Testing series](https://fsharpforfunandprofit.com/series/property-based-testing/), Scott Wlaschin, 2014, Index of the six-part series, the clearest general introduction regardless of language.
- [The Enterprise Developer from Hell](https://fsharpforfunandprofit.com/posts/property-based-testing/), Scott Wlaschin, 2014, Series part 1: why example tests miss cases, told through a maliciously literal implementation.
- [Property-Based Testing with PropEr, Erlang, and Elixir](https://propertesting.com/), Fred Hebert, draft of the Pragmatic Bookshelf book, Author's free draft of the friendliest book-length introduction. Older than the published book and Erlang-only.
- [Finding Property Tests](https://www.hillelwayne.com/post/contract-examples/), Hillel Wayne, 2019, Short guide to recognizing properties from contracts and examples.
- [Beyond Unit Tests: Taking Your Testing to the Next Level](https://www.hillelwayne.com/talks/beyond-unit-tests/), Hillel Wayne, PyCon 2018, Talk page with slides and video introducing property-based testing to working engineers.
- [What is Property Based Testing?](https://hypothesis.works/articles/what-is-property-based-testing/), David R. MacIver, Hypothesis blog, 2016, Concise explanation from the Hypothesis project of properties versus examples.
- [Introduction to Hypothesis](https://hypothesis.readthedocs.io/en/latest/tutorial/introduction.html), Hypothesis documentation, Official hands-on tutorial for the Python library the wiki already treats as the default.

## Best practices: properties, generators, shrinking, and stateful testing (10)

- [Choosing properties for property-based testing](https://fsharpforfunandprofit.com/posts/property-based-testing-2/), Scott Wlaschin, 2014, The standard checklist of property patterns: invariants, round trips, idempotence, test oracle, and model comparison.
- [Property Testing with Complex Inputs](https://hillelwayne.com/post/property-testing-complex-inputs/), Hillel Wayne, Hypothesis blog, 2020, How to generate structured inputs and how to choose properties once the basics are in place.
- [Generating the right data](https://hypothesis.works/articles/generating-the-right-data/), David R. MacIver, Hypothesis blog, 2016, Pitfalls of generators that are too narrow or too unconstrained for the property.
- [Domain and distribution](https://hypothesis.readthedocs.io/en/latest/explanation/domain.html), Hypothesis documentation, Official explanation of which inputs a strategy actually covers and how often.
- [Integrated vs type based shrinking](https://hypothesis.works/articles/integrated-shrinking/), David R. MacIver, Hypothesis blog, 2016, Why shrinking tied to generation produces better counterexamples than type-based shrinking.
- [Shrinking](https://propertesting.com/book_shrinking.html), Fred Hebert, PropEr Testing draft, Book chapter on how shrinking works and how to write shrinkers.
- [Stateful tests](https://hypothesis.readthedocs.io/en/latest/stateful.html), Hypothesis documentation, Official guide to RuleBasedStateMachine for APIs, stores, and other stateful systems.
- [State Machine Properties](https://propertesting.com/book_state_machine_properties.html), Fred Hebert, PropEr Testing draft, Book chapter on modeling commands, preconditions, and postconditions for stateful properties.
- [Tips on the effective use of PropEr](https://proper-testing.github.io/tips.html), PropEr project, Short official tips, including cleanup so stateful tests stay deterministic.
- [Replaying failed tests](https://hypothesis.readthedocs.io/en/latest/tutorial/replaying-failures.html), Hypothesis documentation, How stored failures and the example database make counterexamples reproducible.

## Official library documentation (9)

- [Hypothesis Strategies Reference](https://hypothesis.readthedocs.io/en/latest/reference/strategies.html), Hypothesis documentation, Python strategy reference: composite strategies, filtering, flatmap, and recursive data.
- [rapid package documentation](https://pkg.go.dev/pgregory.net/rapid), rapid, Go property-based testing library, Official API docs for the Go library the wiki names for property tests.
- [rapid README and FAQ](https://github.com/flyingmutant/rapid), rapid, Go property-based testing library, Project README with examples, advice on which properties to test, and how rapid relates to Go fuzzing.
- [fast-check introduction](https://fast-check.dev/docs/introduction/), fast-check documentation, Official entry point for the TypeScript/JavaScript property-based testing library.
- [fast-check model based testing](https://fast-check.dev/docs/guides/model-based-testing/), fast-check documentation, Official guide to command-based model testing in TypeScript.
- [FsCheck: Random Testing for .NET](https://fscheck.github.io/FsCheck/), FsCheck documentation, Official docs for property-based testing on .NET, which the wiki covers for microservices.
- [jqwik User Guide](https://jqwik.net/docs/current/user-guide.html), jqwik documentation, Official guide for the JVM property-based testing engine used in backend experience reports such as Zeebe.
- [QuickCheck: Automatic testing of Haskell programs](https://hackage.haskell.org/package/QuickCheck), Hackage, Canonical package page for the original QuickCheck library.
- [Schemathesis documentation](https://schemathesis.readthedocs.io/en/stable/), Schemathesis documentation, Property-based testing of OpenAPI and GraphQL APIs, directly relevant to backend services.

## Industry experience and backend applications (8)

- [Testing sync at Dropbox](https://dropbox.tech/infrastructure/-testing-our-new-sync-engine), Isaac Goldberg, Dropbox, 2020, Engineering report on randomized, QuickCheck-style testing (CanopyCheck) used while rewriting the sync engine.
- [Bulletproofing Zeebe against concurrency bugs](https://camunda.com/blog/2022/12/bulletproofing-zeebe-concurrency-bugs/), Deepthi Akkoorath, Camunda, 2022, Uses jqwik to generate execution orders and check Raft properties in a workflow engine.
- [Fuzz testing distributed systems with QuickCheck](https://pusher.com/blog/fuzz-testing-distributed-systems-with-quickcheck/), Pusher engineering blog, 2016, Stateful QuickCheck of a Raft implementation with a deterministic scheduler and mocked IO.
- [sled testing strategies](https://docs.rs/sled/latest/sled/doc/testing_strategies/index.html), sled documentation, Database testing notes on QuickCheck and proptest model testing, crash testing, and failpoints.
- [Deriving Semantics-Aware Fuzzers from Web API Schemas](https://arxiv.org/abs/2112.10328), Zac Hatfield-Dodds and Dmitry Dygalo, 2021, The Schemathesis paper: property-based testing applied to OpenAPI and GraphQL APIs.
- [Agentic Property-Based Testing: Finding Bugs Across the Python Ecosystem](https://arxiv.org/abs/2510.09907), Muhammad Maaz, Liam DeVoe, Zac Hatfield-Dodds, and Nicholas Carlini, 2025, Paper behind the Anthropic report already cited by the wiki; agents infer properties and write Hypothesis tests.
- [PBT-Bench: Benchmarking AI Agents on Property-Based Testing](https://arxiv.org/abs/2605.15229), Lucas Jing, Xinqi Wang, Liao Zhang, and Simon S. Du, 2026, Benchmark of whether agents can identify invariants and write targeted Hypothesis tests for injected bugs.
- [A Multi-Domain Study on the Effectiveness of LLMs at Writing Property-Based Tests](https://arxiv.org/abs/2610.34487), M M Abid Naziri, Feiran (Alex) Qin, Khush Patel, and Marcelo d'Amorim, 2026, Evaluates LLM-written property tests on databases, compilers, systems software, and other domains beyond Python libraries.

