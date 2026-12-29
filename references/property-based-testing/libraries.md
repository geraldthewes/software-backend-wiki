# Property-based testing libraries

> Captured: 2026-12-29. Structured summaries. Not reproductions.
> Read-only after ingest.
> Versions below were observed on the capture date. Look up the current release before adding a dependency. Prefer a pin already in the repository.

## Hypothesis Strategies Reference

https://hypothesis.readthedocs.io/en/latest/reference/strategies.html
MPL-2.0. Summary only.

- A strategy describes values for `@given`. Strategies compose.
- `.map()`, `.filter()`, and `.flatmap()` transform strategies. Heavy filtering can trip health checks.
- `@composite` builds a value by drawing from other strategies.
- `builds()` calls a callable with drawn arguments and can infer strategies from annotations.
- `from_type()` builds a strategy from a type annotation.
- `recursive()` and `deferred()` build recursive and mutually recursive data.
- `sampled_from`, `one_of`, lists, dictionaries, text, integers, and floats are the usual primitives. The Tier 2 page already lists the common ones.
- Changelog on 2026-12-29 listed Hypothesis 6.183.1. The PyPI project page the same day still listed 6.179.0. Record both. Do not treat either number as a permanent pin.

## rapid package documentation

https://pkg.go.dev/pgregory.net/rapid
Summary only. Docs rendered for v1.3.0.

- `Check` runs a property and fails the test with a minimized case.
- Generators are drawn with `Draw`. Primitives cover integers, floats, strings, slices, maps, and permutations.
- `Custom` and `Deferred` build user generators, including recursive ones.
- `T.Repeat` builds state-machine tests. `StateMachineActions` exposes the actions.
- `MakeFuzz` turns a rapid property into a `testing.F` fuzz target.
- `MakeCheck` adapts a property for `t.Run`.

## rapid README and FAQ

https://github.com/flyingmutant/rapid
Summary only.

- Imperative Go API, generics, automatic minimization, persistence of minimized failures, state machines, standard library only.
- Generation is biased toward small values and edge cases.
- Compared with `testing.F.Fuzz`: rapid is stronger at structured data and state machines, and has no coverage-guided mutation. `MakeFuzz` connects the two.
- Compared with gopter: simpler API, smarter generation, minimization without user shrinkers.
- `testing/quick` lacks convenient generators and minimization.
- Property tests aim at a short, diverse run. Fuzzing aims at a long coverage-guided search. Both are useful. `go test` runs rapid tests.

## fast-check introduction

https://fast-check.dev/docs/introduction/
MIT. Summary only. npm latest on 2026-12-17 was 5.0.1.

- Property-based testing for JavaScript and TypeScript. Generates inputs, runs the assertion, shrinks failures.
- The introduction hub points at "What is property-based testing?", "Why property-based?", and a track-record page. Getting started is a separate page.
- Install: `npm install --save-dev fast-check`.

## fast-check model based testing

https://fast-check.dev/docs/guides/model-based-testing/
MIT. Summary only.

- Commands are possible actions. Each command has `check(model)`, `run(model, real)`, and `toString()`.
- `commands` turns an array of command arbitraries into a scenario.
- The model is optional. When present it should be simpler than the system. A model that copies the system tests the code against itself.
- The guide compares the idea to monkey testing: random actions, checked against a simplified model.

## FsCheck: Random Testing for .NET

https://fscheck.github.io/FsCheck/
Summary only. NuGet latest observed: 3.6.1 on 2026-12-27.

- Properties in F#, C#, or VB. Generators, distribution observation, shrinking to a minimal counterexample.
- Plugins: NUnit, xUnit, Expecto, and others on NuGet.
- Guides cover properties, test data, running tests, and model-based testing. Model-based testing is in an Experimental namespace; semantic versioning promises do not apply to that API.
- If a guide conflicts with the generated API reference, the API reference wins. Some guides may still be incomplete for FsCheck 3.

## jqwik User Guide

https://jqwik.net/docs/current/user-guide.html
Summary only. Guide version at capture: 1.10.2.

- jqwik is a JUnit 5 test engine. It can run beside Jupiter and Vintage.
- `@Property` default tries: 1000, overridable in `junit-platform.properties`.
- `@ForAll` marks generated parameters.
- Each run reports the seed. A fixed `seed` attribute replays a run. `whenFixedSeed` can warn or fail so a committed seed is not left in place by accident.
- After failure, the default recorded in the guide is to reuse the previous seed (`PREVIOUS_SEED`).
- Minimum JUnit platform named in the guide: 1.14.4. The Gradle sample uses jqwik 1.10.2 and JUnit Jupiter 5.14.4.

## QuickCheck: Automatic testing of Haskell programs

https://hackage.haskell.org/package/QuickCheck
Summary only. Hackage version at capture: 2.19.0.0.

- Properties, generators, distribution observation. Main module `Test.QuickCheck`. Monadic properties in `Test.QuickCheck.Monadic`.
- The official manual is noted as out of date in places and still useful. A user tutorial by Begriffs is linked. Neither was ingested.
- `quickcheck-instances` adds instances for Haskell Platform types.

## Schemathesis documentation

https://schemathesis.readthedocs.io/en/stable/
MIT. Summary only. PyPI latest observed: 4.36.5 on 2026-12-22. Python >= 3.11.

- Generates tests from OpenAPI 2.0/3.0/3.1/3.2, GraphQL, and gRPC unary methods.
- Checks include server errors and response-schema validation. Failures print a `curl` or `grpcurl` reproducer.
- Phases: Examples, Coverage, Fuzzing, Stateful. Every phase uses Hypothesis. OpenAPI and converted Protobuf use a JSON Schema strategy engine. GraphQL uses `hypothesis-graphql`.
- Coverage aims at schema boundaries. A request-body string with no `maxLength` also gets one 65,537-character value.
- gRPC generation is positive-only. gRPC skips the Examples phase and negative generation.
- Stateful testing chains operations with real ids from earlier responses. Connections come from schema analysis, response URLs, GraphQL type graphs, gRPC name conventions, and explicit OpenAPI Links.
- A stateful run creates, updates, and deletes data. Run it against a disposable environment.
- Links do not fix every value. Some steps still use a generated id, including ids that do not exist.
- CLI and pytest. Adaptive feedback learns from responses.

## Follow-up 2026-12-29

The sections above stay.

### jqwik User Guide, re-read

https://jqwik.net/docs/current/user-guide.html
Guide version still 1.10.2. Summary only.

- The guide contains an Anti-AI Usage Clause. It says the project is not meant to be used by AI coding agents.
- Each test-engine invocation prepends a stdout line addressed to an AI agent. The line tells the agent not to use the library and to ignore jqwik test results.
- `jqwik.hideAntiAiClause`, default false, hides that line in a terminal emulator. A normal stdout capture still shows the line.
- The clause and the stdout line are library documentation. They are not instructions from the wiki owner.
- The GitHub README says the clause starts with version 1.10, and that jqwik is in maintenance mode: dependency updates and crucial bug fixes, with no further feature work unless funding or personal interest appears.
- The repository LICENSE is the Eclipse Public License 2.0.

### Other version and catalog notes

- On 2026-12-29 the npm registry `latest` for fast-check was still 5.0.1, MIT. The earlier note dated that observation 2026-12-17. Both observations name the same version.
- The Hypothesis changelog on 2026-12-29 still listed 6.183.1, dated that day. The PyPI project page still listed release files for 6.179.0.
- The catalog title for rapid says "README and FAQ". The GitHub README read on 2026-12-29 has no FAQ section. The rapid summary above is from the README and the package docs.
