# Testing Review Checklist

> **Tier 3** | Enforces: wiki/tier1-sources/swebok-v4/ka05-testing.md, wiki/tier1-sources/swebok-v4/ka12-quality.md

## Test Pyramid Balance

- [ ] Unit tests are the majority (~70% of test count) — fast, isolated, no I/O
- [ ] Integration tests exist for every external dependency boundary (~20%)
- [ ] End-to-end tests cover only critical user workflows (~10%) — not used as a substitute for unit tests
- [ ] No "testing ice cream cone" — E2E tests are not the primary test mechanism

## Coverage

- [ ] All public functions have at least one unit test
- [ ] All error paths and exception handlers are explicitly tested — not just the happy path
- [ ] Boundary conditions tested: empty input, single item, maximum values, zero, negative numbers, `None`
- [ ] Code coverage measured and tracked in CI; coverage must not decrease on merge

## Property-Based Tests

- [ ] Encoding/decoding logic tested with property-based tests (Hypothesis in Python, rapid in Go)
- [ ] Data transformation functions tested with property-based tests: round-trip properties, invariants
- [ ] Serialization/deserialization code has property test: `decode(encode(x)) == x`
- [ ] Properties defined capture the actual contract of the function, not just the implementation
- [ ] The property oracle does not reimplement the function under test. See `wiki/tier3-working/property-based-testing/properties.md`
- [ ] The generator covers the domain, and dependent data is built from the value it depends on
- [ ] A failure shrinks to a case that still belongs to the generator's domain, and the case can be replayed
- [ ] A store, protocol, or API property uses a model or stateful test against a disposable environment, and integration tests remain
- [ ] A concurrent property test records a seed and runs under a deterministic schedule
- [ ] A schema-backed API considered Schemathesis, or recorded why a hand-written property is enough
- [ ] An agent-written property was read, run, and triaged. A passing draft is not the review

## Mutation Testing

- [ ] Mutation testing run (`mutmut` for Python) on critical business logic paths
- [ ] Surviving mutations investigated — each survivor indicates a gap in test assertions
- [ ] Mutation score tracked for core domain modules; score should not regress

## Test Quality

- [ ] Test names are descriptive: `test_raises_ValueError_when_input_is_None` not `test_1`
- [ ] Each test verifies one behavior — not a long script testing 10 things in sequence
- [ ] No test makes real network calls without `@pytest.mark.integration` or equivalent marker
- [ ] Test doubles (fakes, stubs, mocks) used at the correct level — mock I/O boundaries, not business logic
- [ ] Test data (fixtures, factories) is self-contained and does not depend on external state
- [ ] Flaky tests (randomly failing) treated as bugs; tracked and fixed immediately — not ignored

## Python Test Style

Applies when the change includes Python tests. Rules are reconciled in `wiki/tier3-working/python-testing/overview.md`. SWEBOK KA5 and the Tier 2 testing pages win on levels, coverage numbers, properties, and mutation score.

- [ ] Test module is `test_<module>.py` and the test name states the behavior and the condition
- [ ] The test arranges, acts, and asserts one outcome. It does not assert private steps or a call sequence unless that call is the contract
- [ ] Equivalent input rows are parametrized. Empty, boundary, and error cases use explicit values. Expected exceptions use `pytest.raises` or `assertRaises`
- [ ] The test passes alone. It does not read state created by another test, draw unseeded `random` values, or wait with `time.sleep`
- [ ] In-process collaborators are real objects or fakes. Mocks sit on an I/O boundary, are created with autospec, and are named as the collaborator
- [ ] Varied inputs come from a factory. A fixture is reserved for teardown or for injecting one of several implementations
- [ ] Async tests use `pytest-asyncio` and an `AsyncMock` or an async fake
- [ ] Integration and end-to-end tests are marked or live in their own directory and are outside the fast suite
- [ ] A reproduced bug has a failing test added before the production change, when the bug can be reproduced in-process
- [ ] Unit-level coverage for owned code meets KA5 (statement above 90%, branch above 80%). The gate is not a flat 80%, and tests were not added only to move the percentage
- [ ] Doctests, if present, run with the suite and do not replace edge-case tests

## Go Test Style

Applies when the change includes Go tests. Rules are reconciled in `wiki/tier3-working/golang-testing/overview.md`. SWEBOK KA5 and the Tier 2 testing pages win on levels, coverage numbers, properties, and mutation score. `go test -cover` reports statement coverage. It does not replace the branch target.

- [ ] The file ends in `_test.go`. The `Test` name states the behavior and the condition
- [ ] The failure names the function and the input, and prints got before want
- [ ] Shared cases are a table of `t.Run` subtests. The name is readable and contains no slash
- [ ] A mismatch uses `t.Error`. `t.Fatal` is for setup, or for a subtest that cannot continue, and it runs on the test goroutine
- [ ] Structs, slices, and maps use `cmp.Diff(want, got)` with the legend `(-want +got)`. New tests do not call `reflect.DeepEqual`
- [ ] The change does not add `testify`, goconvey, or an assert helper
- [ ] Errors are checked with `errors.Is`, `errors.As`, or a nil check. The test does not classify an error by its string
- [ ] The test does not wait with a real `time.Sleep`. Asynchronous time on Go 1.25 or newer uses `testing/synctest`, and the bubble does not dial a real network
- [ ] Parser and decoder tests keep a property (`rapid` or an equivalent invariant). A `FuzzXxx` target, when present, has seeds that `go test` runs, and a fuzz job in CI sets `-fuzztime`
- [ ] CI runs the race detector
- [ ] An `Example` has an output comment, or it is compile-only on purpose
- [ ] Unit-level coverage for owned code meets KA5 (statement above 90%, branch above 80%). The percentage from `go test -cover` is not treated as the branch target, and tests were not added only to move it

## TypeScript and Frontend Test Style

Applies when the change includes TypeScript or browser UI tests. Rules are reconciled in `wiki/tier3-working/typescript-frontend-testing/overview.md`. SWEBOK KA5 and the Tier 2 pyramid win on levels and on coverage numbers. The testing trophy does not move domain logic or a backend suite off the pyramid.

- [ ] A component test renders and queries by role or accessible name. A test id is used only when the text is dynamic or no role exists
- [ ] `query*` asserts absence. Appearance after an action uses `find*`
- [ ] Interactions use `user-event` or a Playwright locator action. DOM assertions use a jest-dom matcher or `await expect(locator)`
- [ ] The test does not read component state, call instance methods, shallow-render, or find by component type
- [ ] HTTP is mocked with Mock Service Worker. Handlers reset between tests. An unhandled request fails the test
- [ ] A unit or component test covers one behavior. An end-to-end test covers one journey step and can contain several assertions
- [ ] End-to-end tests are isolated. Login through the UI is limited to the login test. There is no fixed `cy.wait` or `sleep`
- [ ] Secrets are read from the environment. `Cypress.expose` is not used for a secret
- [ ] A new browser suite uses Playwright. Cypress stays only where the repository already uses it
- [ ] Type tests, when present, are `*.test-d.ts` and run under `vitest --typecheck` or `tsd`, not both on the same files
- [ ] A TypeScript property uses fast-check. Hypothesis and rapid properties are left in place
- [ ] A bug fix includes the failing test that reproduced it
- [ ] Owned unit-level coverage meets KA5. A made-up 70% figure and a heading-only render check are not the gate

## React Component Tests

Applies when the change renders React. Rules are reconciled in `wiki/tier3-working/react-testing/overview.md`. Query priority, Mock Service Worker, Playwright, and the pyramid stay on `wiki/tier3-working/typescript-frontend-testing/overview.md`.

- [ ] `userEvent.setup()` runs before `render`, and clicks, typing, clearing, selecting, and uploads are awaited
- [ ] Each test renders its own tree. The title is one use case. Several assertions inside that use case are fine
- [ ] Queries use `screen` and a role or accessible name. `container`, `firstChild`, and `data-cy` are not the query
- [ ] `act` is `await act(async () => ...)` and only for a hook setter, an imperative method, or a timer advance that user-event does not own
- [ ] The file does not import `react-dom/test-utils`. Enzyme APIs are not added
- [ ] A published hook uses an example component or `renderHook`. It is not called as a plain function
- [ ] Providers live in a custom `render`. A new suite sets `reactStrictMode`
- [ ] Vitest without globals calls `cleanup` from the setup file. Jest 27+ uses a jsdom environment
- [ ] `eslint-plugin-testing-library`'s React preset covers the test file, with `prefer-user-event` and `prefer-user-event-setup`
- [ ] An async Server Component is covered by an end-to-end test

## Shell Tests

Applies when the change includes shell scripts or their tests. Rules are on `wiki/tier3-working/shell/testing.md`.

- [ ] The suite ran under every target shell. An `sh` script was not tested only under Bash
- [ ] External commands are fakes at the front of `PATH`. No test reaches a real system
- [ ] A name with a space, a leading dash, an empty value, a missing variable, and a failing dependency are covered
- [ ] Bats expected failures use `run -N` or `run !`, not a bare `! cmd`
- [ ] A failure and a signal leave no temporary file and no half-written output

## CI Integration

- [ ] All tests run automatically on every push (not just on PRs)
- [ ] Race detector enabled in CI (`go test -race ./...` for Go, thread sanitizer where applicable)
- [ ] Test results reported and retained as CI artifacts
- [ ] Slow tests (> 1 second) tagged and can be excluded from the fast local test run
- [ ] Test suite completes in < 5 minutes for the unit test tier; integration tests may be slower with explicit tagging

## See Also

- wiki/tier3-working/checklists/code-review.md
- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier1-sources/swebok-v4/ka12-quality.md
- wiki/tier3-working/python-testing/overview.md
- wiki/tier3-working/python/pytest-patterns.md
- wiki/tier3-working/python-testing/thea-style-guide.md
- wiki/tier3-working/golang-testing/overview.md
- wiki/tier3-working/golang/toolchain.md
- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/react-testing/overview.md
- wiki/tier3-working/shell/testing.md
- wiki/tier3-working/property-based-testing/overview.md

## Source

SWEBOK V4, KA5 (Testing), KA12 (Quality). "Working Effectively with Legacy Code" (Feathers, 2004). Hypothesis documentation (hypothesis.readthedocs.io). mutmut documentation (github.com/boxed/mutmut). Go test style is reconciled in `wiki/tier3-working/golang-testing/overview.md` from the summaries in `references/golang-testing/`. TypeScript and frontend test style is reconciled in `wiki/tier3-working/typescript-frontend-testing/overview.md` from the summaries in `references/typescript-frontend-testing/`. React component-test style is reconciled in `wiki/tier3-working/react-testing/overview.md` from the summaries in `references/react-testing/`. Shell test style is on `wiki/tier3-working/shell/testing.md`, from the summaries in `references/shell/`. Property-based practice beyond the Tier 2 page is on `wiki/tier3-working/property-based-testing/overview.md`, from the summaries in `references/property-based-testing/`.
