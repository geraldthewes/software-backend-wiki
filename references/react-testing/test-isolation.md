# Test isolation with React

> Captured: 2026-12-03 from https://kentcdodds.com/blog/test-isolation-with-react
> Kent C. Dodds, 2018-07-02. © Kent C. Dodds. All rights reserved.
> Structured summary. Not a reproduction. The Counter listings were not copied.
> The post imports `@testing-library/jest-dom/extend-expect` and calls `userEvent.click` with no `setup()` and no `await`. Those calls are the 2018 API.

Read-only after ingest. Re-synthesize `wiki/tier3-working/react-testing/test-isolation.md` from this summary.

## Shared render

Rendering once at module scope and letting later tests click the same component couples the tests. Coverage can be complete and each title can be true, and deleting or skipping an earlier click still breaks the later tests. You cannot run one test alone. The post notes that since `@testing-library/react` 9 this module-scope style does not work properly anyway.

## beforeEach

Rendering in `beforeEach` gives each test its own instance. React Testing Library unmounts after the test. The post accepts the extra milliseconds. Watch mode means you rarely run the whole suite while editing. The post still dislikes `beforeEach` because the test body hides the setup. It links "Avoid Nesting When You're Testing".

## Setup function called inside the test

A `renderCounter(props)` helper called at the start of each test keeps isolation and makes the props visible. The post treats the extra lines as worth it.

## One use case

The post then collapses the click, disable, and reset checks into one test whose title is the use case: clicks work until the max, then a reset is required. Several assertions live in that test. Separate tests remain for real separate cases and for edge cases. The reason to split used to be a bad failure message. The post says the current failure output, including the code frame, shows which assertion broke.

The conclusion: isolate tests from each other, and test use cases rather than each function in the component.
