# actionlint, pinact, act, and checkout

> Captured: 2026-12-21 from the pages listed in `SOURCE.txt`, items 5, 7, and 8.
> Structured summary. Not a reproduction. Release dates are from the GitHub API on the same day.

Read-only after ingest.

## Releases

| Tool | Latest release | Published | License |
|------|----------------|-----------|---------|
| actionlint | 1.7.12 | 2026-03-30 | MIT |
| zizmor | 1.33.1 | 2026-11-22 | MIT |
| pinact | 5.0.2 | 2026-10-25 | MIT |
| act | 0.2.99 | 2026-11-28 | MIT |
| actions/checkout | 7.0.1 | 2026-07-20 | not recorded |

## actionlint

Checks syntax, expression types, contexts, `needs`, matrix values, runner labels, action inputs, permissions names, and reusable workflow calls. It reports known untrusted fields in `run:` and in `github-script` scripts. It uses `shellcheck` and `pyflakes` **only if they are found on the system**, and ShellCheck only for `bash` and `sh` steps. The Docker image includes both. Ubuntu runners have ShellCheck. Exit: 0 clean, 1 findings, 2 bad option, 3 fatal.

## pinact

`pinact run` rewrites tags to SHAs with a version comment. `pinact run --check` fails if anything is unpinned. `--verify-comment` checks that comments match. If `actions.lock` exists, pinact leaves those actions to the lockfile and still pins reusable workflows.

## act

Runs workflows in Docker. It ignores `concurrency`, `permissions`, `timeout-minutes`, `continue-on-error`, and `environment`. It has no OIDC URL, and its `github` context is incomplete.

## actions/checkout

From v7.0.0 it refuses to check out fork pull request code under `pull_request_target` and `workflow_run`, unless `allow-unsafe-pr-checkout: true`. From v6.0.0 the persisted token is under `$RUNNER_TEMP`, not in `.git/config`. `persist-credentials` still defaults to true.
