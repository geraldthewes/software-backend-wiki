# Shell Programming (Tier 3)

> **Tier 3** | Source: field notes, seven third-party sources, and local checks in `references/shell/` | Authority: working | Derives From: SWEBOK KA4, KA5, KA13, OWASP A03

## Summary

This page is the working guide for writing, testing, and reviewing Bourne shell and Bash scripts. It reconciles the repository owner's field notes with POSIX.1-2024, Greg's Wiki, the Google Shell Style Guide, the ShellCheck wiki, and the documentation of four test and format tools, all captured on 2026-12-21.

Most shell bugs come from unquoted expansions, hidden exit statuses, and Bash features in a `#!/bin/sh` script. Pick the target shell first, quote every expansion, check every command whose failure matters, and run the tests under the shell that will run the script. Open a source page for that document's rules. Open this page when two of them disagree.

SWEBOK KA4 wins on construction, KA5 and the Tier 2 testing pages win on test levels and coverage, and OWASP A03 wins on command injection.

## Key Concepts

### Source map

| Page | Read it for |
|------|-------------|
| `wiki/tier3-working/shell/posix-shell-language.md` | What `#!/bin/sh` guarantees, and what it does not |
| `wiki/tier3-working/shell/error-handling.md` | `set -e`, `pipefail`, `trap`, cleanup, atomic writes |
| `wiki/tier3-working/shell/bash-pitfalls.md` | A lookup table of wrong and right forms |
| `wiki/tier3-working/shell/google-shell-style.md` | Layout, naming, and comments for Bash |
| `wiki/tier3-working/shell/shellcheck.md` | Lint setup, directives, and what the linter misses |
| `wiki/tier3-working/shell/testing.md` | Bats, ShellSpec, shUnit2, `PATH` fakes, a worked example |

### Choose the shell

| Target | Shebang | Allowed |
|--------|---------|---------|
| Debian `sh` (dash), Alpine or BusyBox `sh`, an unknown `sh` | `#!/bin/sh` | POSIX only. No `[[ ]]`, arrays, or `source`. No `pipefail` if dash may run it |
| A host where Bash is installed | `#!/usr/bin/env bash` | Arrays, `[[ ]]`, `local`, `pipefail`, `readarray` |
| macOS system Bash | `#!/usr/bin/env bash` | Bash 3.2 features only, unless a newer Bash is installed. `readarray` is not in 3.2 |

Bash is the better default when the host has it, because arrays pass argument lists safely. Use `sh` when the image has no Bash.

### Authority resolution

| Conflict | Winner | Rule an agent applies |
|----------|--------|-----------------------|
| The field notes clean up with `trap '...' EXIT INT TERM` | Local checks on dash, Bash, and BusyBox | That form cleans up and then **keeps running** after the signal. Put cleanup on `EXIT` only, and give each signal its own `exit`: `trap 'exit 143' TERM` |
| The field notes call `set -o pipefail` a bashism. POSIX.1-2024 includes it | The target shell | It is standard, and dash 0.5.12 still stops with `Illegal option`. Do not use it in a script dash may run |
| The field notes start Bash scripts with global `pipefail`. BashPitfalls 60 says to enable it per pipeline | BashPitfalls | Use it where every later stage reads all its input. Never with `grep -q` or `head` at the end of the pipeline, which can fail a successful run |
| The field notes start with `set -eu`. BashFAQ/105 contributors disagree on `set -e` | Both | `set -eu` is a backstop. Explicit checks are the error handling. Never rely on `set -e` inside a function |
| The field notes avoid `local` in `sh`. SC3043 says dash, BusyBox, and ksh support it | The declared target | Strict POSIX uses no `local`. A project that targets only dash and BusyBox may allow it, with SC3043 disabled and the reason written down |
| The field notes switch languages at 100 to 150 lines. Google says over 100 | Google | Over 100 lines, or structured data, or complex control flow: use Python or Go. This is a trigger to decide, not a merge gate |
| Google requires `#!/bin/bash`. The field notes use `#!/usr/bin/env bash` | The field notes, outside Google | `env` finds a newer Bash on macOS |
| Google writes `"${var}"`. The field notes write `"$var"` | Existing code | Either. The quotes matter. Do not reformat a file to change it |
| The field notes prefer ShellSpec for `sh` portability and credit it with coverage | Its README and release date | Coverage works only under bash, zsh, and ksh. The last release is from January 2021. See the testing page before choosing |
| The field notes list `sed -i`, `date -d`, and `readlink -f` as GNU-only | Local checks | BusyBox 1.36.1 has all three, though it rejected `date -d yesterday` and has no `grep -P`. None is POSIX, so test each on the target, including macOS |

## Agent Guidance

### Do

- State the target shell in the shebang, and lint with the matching `-s`.
- Quote every expansion: `"$var"`, `"$@"`, `"$(cmd)"`.
- Declare, then assign: `local out`, then `out=$(cmd)`. The same applies to `export` and `readonly`.
- Use `printf '%s\n' "$x"` for data, and `command -v tool` to find a tool.
- Put `--` before operands, and write globs as `./*`.
- Write `cd -- "$dir" || exit 1`, or `( cd -- "$dir" && cmd )`. In a function, use `|| return`.
- Write `rm -rf -- "${dir:?}/cache"` so an empty variable is an error.
- Create temporary files with `mktemp`, in the destination's directory when the file will be moved into place.
- Pass secrets through a file or standard input. `curl -H @file` keeps a header out of `ps`.
- Put logic in functions, with `main "$@"` as the last line. Use lower case for script variables and upper case for exported ones.
- Make a rerun safe: `mkdir -p`, `ln -sfn`, and a check before an append.

### Do Not

- Do not put untrusted data in `eval`, `sh -c "...$var..."`, a `printf` format, a `sed` program, or arithmetic. Pass it as an argument: `sh -c 'use "$1"' sh "$var"`.
- Do not parse `ls`, or loop over `$(find ...)`.
- Do not use `a && b || c` as if/else.
- Do not enable `set -x` around a secret.
- Do not pass a token on a command line.
- Do not silence ShellCheck without a reason in the directive.
- Do not keep adding to a script that needs JSON structures, concurrency, or nested error handling.

## Checklist

- [ ] The shebang matches the shell that will run the script, and every feature exists there
- [ ] ShellCheck and shfmt pass, and each `disable` has a reason
- [ ] Every expansion is quoted, or a comment says why not
- [ ] No untrusted data reaches `eval`, `sh -c`, a format string, or arithmetic
- [ ] `cd`, `mktemp`, and each command whose failure matters are checked. No status is hidden by `local`, `export`, or a pipeline
- [ ] Cleanup is on `EXIT`, and each trapped signal exits
- [ ] No secret is in an argument or in `set -x` output
- [ ] Non-POSIX flags were tested on every target system
- [ ] A second run is safe
- [ ] Tests ran under the target shell, with hostile filenames and failing dependencies
- [ ] The script should still be a shell script

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/owasp/a03-injection.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier2-core/twelve-factor-app/factors.md
- wiki/tier3-working/shell/error-handling.md
- wiki/tier3-working/shell/bash-pitfalls.md
- wiki/tier3-working/shell/testing.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/checklists/code-review.md

## Source

`references/shell/field-notes.md` (verbatim), the summaries in `references/shell/`, and `references/shell/local-checks.md`, captured 2026-12-21. Provenance and unread sections are in `references/shell/SOURCE.txt`. The `curl -H @file`, `ln -sfn`, and Bash 3.2 `readarray` notes are not from those sources.
