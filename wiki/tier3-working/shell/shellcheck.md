# ShellCheck (Tier 3)

> **Tier 3** | Source: ShellCheck wiki | Authority: working | Derives From: SWEBOK KA4, KA12

## Summary

ShellCheck is the linter for `sh` and Bash. Run it on every script, in CI and before a commit. It reads the shebang to choose the dialect. A clean result does not mean the script is correct: the gaps below need a reviewer or a test.

## Key Concepts

### Codes to know

| Code | Meaning | Fix |
|------|---------|-----|
| SC2086 | Unquoted expansion | Quote it. For a list, use an array, or `set --` in `sh` |
| SC2115 | `rm -rf "$v/"*` may become `/*` | `"${v:?}/"*` |
| SC2155 | `local`, `export`, or `readonly` hides a status | Declare, then assign |
| SC2164 | Unchecked `cd` | `cd ... \|\| exit`, or `\|\| return` |
| SC3043 | `local` in `sh` | See the overview's authority table |
| SC2310 | A function in a condition runs without `set -e` | Optional check. `enable=check-set-e-suppressed` |

SC1xxx codes are syntax, SC2xxx are semantics, and SC3xxx are features POSIX `sh` lacks.

### What it misses

- Any `set -e` in the file suppresses SC2164, though `set -e` may be off where the `cd` runs. Check `cd` by eye.
- `trap '...' EXIT INT TERM`, which continues after the signal, is not reported (0.12.0).
- `set -o pipefail` in an `sh` script is not reported (0.12.0), and dash rejects it.
- Non-POSIX flags are not all reported. Run the script on the target.

### Directives

```sh
# The list is split on purpose. Each entry is a flag set in this file.
# shellcheck disable=SC2086
make $flags
```

A directive covers the next complete command. At the top of the file it covers the whole file. It cannot precede `else` or one `case` branch. `source=path` and `source-path=SCRIPTDIR` tell it where a sourced file is.

A repository-wide `.shellcheckrc` is a reasonable place for `enable=check-set-e-suppressed,check-extra-masked-returns`. Do not use `enable=all`. Its checks conflict.

## Agent Guidance

### Do

- Pin the version in CI. New releases add checks.
- Fix the finding. If it is a false positive, disable that one code on that one command, with a reason.

### Do Not

- Do not disable a code for the whole repository to pass a build.
- Do not read a clean run as proof of portability.

## Checklist

- [ ] ShellCheck runs in CI at a pinned version
- [ ] Every `disable` names one code and a reason
- [ ] `cd`, `trap`, and `pipefail` were reviewed by eye

## See Also

- wiki/tier3-working/shell/overview.md
- wiki/tier3-working/shell/error-handling.md
- wiki/tier3-working/shell/testing.md
- wiki/tier1-sources/swebok-v4/ka12-quality.md

## Source

Structured summary in `references/shell/shellcheck-wiki.md`, captured 2026-12-21 from https://www.shellcheck.net/wiki/. Only eight of its pages and the index were read. The `trap` and `pipefail` gaps are from `references/shell/local-checks.md`.
