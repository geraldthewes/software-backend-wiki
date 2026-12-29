# Property-based testing practices

> Captured: 2026-12-29. Structured summaries. Not reproductions.
> Read-only after ingest.

## Choosing properties for property-based testing

Scott Wlaschin, 2014. Series part 3.
https://fsharpforfunandprofit.com/posts/property-based-testing-2/
Summary only.

Seven patterns:

| Pattern | Idea |
|---------|------|
| Different paths, same destination | Two sequences of operations commute or otherwise agree |
| There and back again | An operation and its inverse restore the input (serialize/parse, write/read) |
| Some things never change | An invariant holds after the operation (sort keeps the same elements) |
| The more things change, the more they stay the same | Idempotence: doing it twice equals doing it once |
| Solve a smaller problem first | Structural induction: the result on a constructed value follows from the result on the parts |
| Hard to prove, easy to verify | The result is easy to check even when computing it is hard (a solver, a sort) |
| The test oracle | Compare with a simpler, slower, or previously trusted implementation |

The post also points at the Microsoft Pex property patterns. That Pex list was not ingested.

## Property Testing with Complex Inputs

Hillel Wayne, Hypothesis blog, 2020.
https://hillelwayne.com/post/property-testing-complex-inputs/
Summary only.

- After the basics, two hard parts remain: which properties, and how to generate structured inputs.
- Worked domain: an exam and an exam instance whose answer list must match the exam.
- `from_type` can generate a dataclass from annotations. Dependent data needs `flatmap` or `@composite` so the instance is built from the exam it belongs to.
- Independent generation of related objects produces invalid pairs. Build the dependent value from the first.

## Generating the right data

David R. MacIver, Hypothesis blog, 2016.
https://hypothesis.works/articles/generating-the-right-data/
Summary only.

- Build a domain object by generating each field, then assembling with `builds` or a composite.
- Constrain a field when the domain requires it (`min_size=1` for a non-empty name). Do not treat the example's temporary alphabet limits as a reason to avoid Unicode in real tests. The post itself says the system should handle full Unicode.
- Related fields, such as start and end dates, must be generated together so the end is not before the start.

## Domain and distribution

Hypothesis documentation.
https://hypothesis.readthedocs.io/en/latest/explanation/domain.html
MPL-2.0. Summary only.

- Domain: which values a strategy can generate. Distribution: how often each value appears.
- Hypothesis lets the user choose the domain. It does not expose distribution controls such as `size` or `frequency`. The library chooses the distribution.
- Use the most general strategy that still matches the domain. Narrowing size or variety can exclude the bug.
- Size limits are for substantial slowdowns, after trying `max_examples` or phases.
- Reasons given for hiding distribution: people overtune for known bugs; one strategy is reused by properties that want different distributions; distribution is an internal detail that Hypothesis changes.
- Alternative backends such as HypoFuzz and CrossHair are named as the place for other search strategies.

## Integrated vs type based shrinking

David R. MacIver, Hypothesis blog, 2016.
https://hypothesis.works/articles/integrated-shrinking/
Summary only.

- Haskell QuickCheck shrinks by type: every value of a type shrinks the same way, regardless of how it was generated.
- Hypothesis, test.check, and Erlang QuickCheck integrate shrinking with generation. The generator controls how its values shrink.
- Integrated shrinking composes, and a reduced value still satisfies the generator's invariants.
- Type-based shrinking can turn an even number into an odd one, so the failure no longer matches the test that failed.
- Many libraries copied the type-based design. The post treats that as a failure mode the user must know.

## Shrinking

Fred Hebert, PropEr Testing draft, chapter 8.
https://propertesting.com/book_shrinking.html
Summary only.

- Shrinking simplifies a failing case toward a minimal one.
- Default direction: numbers toward 0, binaries and lists toward empty, `elements([A,B,C])` toward `A`. Custom generators inherit shrinking from their parts.
- Some types have no good zero: fixed-length vectors, tuples, some recursive structures.
- Statically typed libraries that generate from type declarations often need extra shrink rules for constraints the type does not encode.
- `?SHRINK(Generator, [AltGenerators])` supplies alternative generators used while reducing.
- A meaningful zero can be chosen, for example the Unix epoch for a timestamp.

## Stateful tests

Hypothesis documentation.
https://hypothesis.readthedocs.io/en/latest/stateful.html
MPL-2.0. Summary only.

- Stateful testing generates sequences of actions, not only data. Hypothesis searches for a failing sequence.
- A simple case may not need a state machine. `@given` plus `st.data()` can branch and loop. The state-machine explorer is built on that internally.
- `RuleBasedStateMachine`: rules are actions. Unlike `@given` tests, rules in one run can interact.
- A `Bundle` holds values produced by earlier rules. `target=` adds a return value to a bundle. `consumes()` draws and removes a value.
- Bundles can be filtered and mapped.

## State Machine Properties

Fred Hebert, PropEr Testing draft, chapter 11.
https://propertesting.com/book_state_machine_properties.html
Summary only.

- Use a state-machine property when the user-visible model has named states. If the user cannot see distinct states, a regular stateful property is enough.
- The model has data, an initial state name, and transitions.
- Command generation is per state: each state lists symbolic calls and the next state. Preconditions say whether a call makes sense in the current model state.
- This is the PropEr shape of the same idea as Hypothesis rules and fast-check commands.

## Tips on the effective use of PropEr

PropEr project.
https://proper-testing.github.io/tips.html
Summary only.

- Stateful tests need cleanup after a command sequence. Leftover side effects make later tests non-deterministic.
- Inspect generated cases at different sizes (`proper_gen:pick/2`). After tests pass, collect distribution statistics (`proper:aggregate/2`).
- Parallel testing is not fully automated. The Erlang scheduler is too deterministic. Race detection needs instrumentation such as `erlang:yield/0`.
- Parallel state machines should not use very strict preconditions. A precondition that fails in some interleaving can raise during parallel execution. Move such constraints to postconditions and expect the error.

## Replaying failed tests

Hypothesis documentation.
https://hypothesis.readthedocs.io/en/latest/tutorial/replaying-failures.html
MPL-2.0. Summary only.

- Failures are saved to the example database and replayed before new generation. Default store: a directory database in `.hypothesis`.
- `database=None` disables the database.
- `@example` always runs a specific input, in addition to generated cases.
- `@reproduce_failure` replays a failure from a blob printed in the failure output. The page treats this as a manual replay path beside the database.
