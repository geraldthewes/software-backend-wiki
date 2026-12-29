# Property-based testing tutorials

> Captured: 2026-12-29. Structured summaries. Not reproductions.
> Read-only after ingest.

## The Property Based Testing series

Scott Wlaschin, 2014.
https://fsharpforfunandprofit.com/series/property-based-testing/
Summary only.

Six posts:

1. The Enterprise Developer from Hell — https://fsharpforfunandprofit.com/posts/property-based-testing/
2. Understanding FsCheck — https://fsharpforfunandprofit.com/posts/property-based-testing-1/
3. Choosing properties — https://fsharpforfunandprofit.com/posts/property-based-testing-2/
4. Choosing properties in practice, part 1 (list functions) — https://fsharpforfunandprofit.com/posts/property-based-testing-3/
5. Choosing properties in practice, part 2 (roman numerals) — https://fsharpforfunandprofit.com/posts/property-based-testing-4/
6. Choosing properties in practice, part 3 (a dollar object) — https://fsharpforfunandprofit.com/posts/property-based-testing-5/

A guessed `property-based-testing-6` URL returned 404. A follow-up series, "The Return of the Enterprise Developer From Hell", is linked from the index and was not ingested. A talk based on the posts is at https://fsharpforfunandprofit.com/pbt/ and was not ingested.

## The Enterprise Developer from Hell

Scott Wlaschin, 2014. Series part 1.
https://fsharpforfunandprofit.com/posts/property-based-testing/
Summary only.

- Example tests of `add` (`1+2=3`, `2+2=4`) do not show that other inputs work.
- The Enterprise Developer from Hell implements the letter of each new example and still violates the intended contract. Malicious compliance is the teaching device.
- The question the post leaves open is how many examples are enough. Property tests answer by stating a rule that must hold for generated inputs.

## Understanding FsCheck

Scott Wlaschin, 2014. Series part 2. Not in the URL list; summarized because the series index includes it.
https://fsharpforfunandprofit.com/posts/property-based-testing-1/
Summary only.

- FsCheck generates inputs from a generator associated with a type (`Arb`).
- `size` controls generation: max int magnitude, list length, tree depth, depending on the type.
- Shrinking reduces a failing case toward a simpler one.
- The post is an explanation of FsCheck mechanics, not a second property catalogue.

## Property-Based Testing with PropEr, Erlang, and Elixir

Fred Hebert. Free draft of the Pragmatic Bookshelf book.
https://propertesting.com/
Summary only.

- The site says it is an older draft: unedited, Erlang only, not kept up to date, and missing later PropEr features such as targeted properties. Those are in the published book, which was not ingested.
- The draft covers generators, shrinking, stateful properties, and state-machine properties. Chapter summaries used here are shrinking and state-machine properties, ingested under practices.md.

## Finding Property Tests

Hillel Wayne, 2019.
https://www.hillelwayne.com/post/contract-examples/
Summary only.

- A `mode` function fails on `[0, 0, 1]` because `0` is falsy. Example tests that never pick a falsy mode miss it.
- The post looks for a property that finds the bug, stays simple, and is obvious without already knowing the bug.
- Contracts are offered as a source of properties: the invariant can be "the contract is not broken".
- Tools named: Hypothesis, dpcontracts, pytest.

## Beyond Unit Tests: Taking Your Testing to the Next Level

Hillel Wayne, PyCon 2018. Talk page.
https://www.hillelwayne.com/talks/beyond-unit-tests/
Summary only. Slides and video were not transcribed.

- Property-based testing with Hypothesis, and contracts with dpcontracts, as the next step after pytest and mypy.
- FAQ: databases can be property-tested. Hypothesis has Django strategies; SQLAlchemy plugins exist. Database constraints can serve as the invariant.
- Contracts in production: mixed advice. Some stay on, some turn off. Full-specification contracts that brute-force a result are a production cost.
- Java libraries named: QuickTheories and junit-quickcheck. jqwik is the JVM library used later in this ingest.

## What is Property Based Testing?

David R. MacIver, Hypothesis blog, 2016.
https://hypothesis.works/articles/what-is-property-based-testing/
Summary only.

- Historical definition: "the thing that QuickCheck does". MacIver wants a definition that separates essential features from accidents of implementation.
- Not essential: referential transparency, types, randomization, any particular library.
- SmallCheck, and testing against a large generated corpus, can count. A handful of fixed examples does not.
- Fuzzing, in this essay, is feeding a system data from a large corpus to see whether it fails. Property-based testing is constructing tests such that, when those tests are fuzzed, failures reveal problems that direct fuzzing of the system would not. MacIver is unsure about the last clause.
- Crash-on-random-input with Hypothesis is useful and, in this essay, probably not property-based testing.

## Introduction to Hypothesis

Hypothesis documentation, latest at capture.
https://hypothesis.readthedocs.io/en/latest/tutorial/introduction.html
MPL-2.0. Summary only.

- A test uses `@given` and a strategy. Hypothesis supplies the argument.
- Default example count is 100, set by `max_examples`.
- Property-based testing is an addition to unit testing, not always a replacement.
- A large `@pytest.mark.parametrize` range is sometimes a hint to use a strategy instead.
- Calling code with random inputs of the right shape often finds crashes. Useful, especially behind one entry point.
- Worked tutorial: selection sort, with properties that the result is sorted and is a permutation of the input.
