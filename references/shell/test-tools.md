# Shell test and format tools

> Captured: 2026-12-21 from the pages listed in `references/shell/SOURCE.txt`, item 7.
> Structured summary. Not a reproduction. Release dates are from the GitHub API on the same day.

Read-only after ingest. Re-synthesize `wiki/tier3-working/shell/testing.md` from this summary.

## Releases

| Tool | Latest release | Published | Last push seen |
|------|----------------|-----------|----------------|
| ShellCheck | 0.12.0 | 2026-12-02 (changelog) | not recorded |
| shfmt | 3.15.0 | 2026-12-01 | 2026-12-20 |
| bats-core | 1.14.0 | 2026-07-21 | 2026-12-17 |
| ShellSpec | 0.28.1 | 2021-01-11 | 2025-11-24 |
| shUnit2 | 2.1.8 | 2020-03-29 | 2026-03-15 |

## bats-core

Tests are written in Bash with `@test`. Each test runs in its own process. `run` executes in a subshell, always returns 0, and sets `$status`, `$output`, and `$lines`. `run -N cmd` asserts the status, and `run ! cmd` asserts failure. Both need `bats_require_minimum_version 1.5.0`. `--separate-stderr` fills `$stderr`. `setup`, `teardown`, `setup_file`, and `teardown_file` are the hooks. `BATS_TEST_TMPDIR` is a per-test directory.

Gotchas: a bare `! cmd` does not fail the test unless it is last. `run a | b` pipes the output of `run`. Use `bats_pipe`, or a function. Variables set under `run` are lost. A background job that keeps descriptor 3 open hangs the run. `[[ ]]` failures are missed before Bash 4.1, which includes macOS 3.2.

## ShellSpec

A BDD framework. It runs under dash, BusyBox ash, bash, ksh variants, mksh, yash, zsh, and BSD `sh`, chosen with `--shell`. It has function mocks and command mocks. Coverage uses kcov and works only with bash, zsh, and ksh.

## shUnit2

An xUnit-style library. Functions named `test*` run automatically. It has `setUp`, `tearDown`, `oneTimeSetUp`, and `oneTimeTearDown`. Tested shells are sh, bash, dash, ksh, mksh, and zsh. No mocking or coverage is described.

## shfmt

`-l` lists, `-w` writes, `-d` prints a diff and fails. `-ln` selects `posix`, `bash`, `mksh`, `bats`, or `zsh`. `-i 2 -ci -bn` matches the Google style. EditorConfig is used only when no parser or printer flag is given.
