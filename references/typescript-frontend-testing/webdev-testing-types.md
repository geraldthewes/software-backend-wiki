# web.dev — Types of automated testing

> Captured: 2026-12-03 from https://web.dev/learn/testing
> The fetched page is the course page "Types of automated testing".
> © Google. The fetched markdown did not include a license line. Structured summary. Not a reproduction.
> Later modules named on the page were not fetched.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-frontend-testing/webdev-testing-types.md` from this summary.

## Names are not rigorous

The course gives guidelines. Other sources define the same words differently. It shows several shapes: pyramid, cut diamond, ice cream cone, hexagon, and trophy. Unit and component tests sit low because they are small and fast, and they may tell you less than an integration test.

## Types named on the page

| Type | What the page says |
|------|--------------------|
| Unit | Small or stateless. Given inputs, expect outputs. No network and no hidden calls into other functions. Fast to write, and often too small to reduce risk. |
| Component | A testable chunk with dependencies mocked or skipped. On the web this often means a React or Web Component. Easy to assign to an owner. Hard when the dependencies are complex. |
| Integration | A small group of components or modules, sometimes with a real test database rather than a pure mock. One action can have many checkable effects. A hand-written fake must stay faithful to the real dependency. |
| Smoke | Fast check that the project is usable, such as login. A candidate for the `test` script. Manual testing can be a smoke test. |
| Regression | A smoke-style check that old behavior and old bugs stay fixed. A test written to reproduce a bug is a regression test after the fix. The page says real codebases often fail this ideal. |
| Visual | Screenshots or video against a known image. Needs a real browser. Prefer a harness of one component at several sizes over a full end-to-end screenshot. Failures often come from unrelated UI or from emoji rendering. Tests that must change whenever the code changes are too prescriptive. |
| End to end | A whole experience in a browser driven by an agent (the page names WebdriverIO, Selenium, and Puppeteer). Powerful and often flaky, and they leave rows behind. Shrink the scope, or skip login with a test flag when login is not the feature. |
| API | The contract between systems, without running them together. Can be a precursor to integration. Live APIs are flaky. |
| Other | Manual. Acceptance (Agile: the product meets the user's need). Chaos (random data). Failure (simulated network loss). Build (artifacts exist). The quiz also names stress or load testing as a production concern, not a typical codebase test. "Fire testing" is not a type. |

## Coverage

Do not aim for 100% coverage. It produces overhead and shallow tests that miss the main use cases. Coverage is still useful as a map of what one test executed, especially for an integration test. The page links "Four common types of code coverage" and does not set a percentage.
