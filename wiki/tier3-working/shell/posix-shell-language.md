# POSIX Shell Command Language (Tier 3)

> **Tier 3** | Source: IEEE Std 1003.1-2024 (Issue 8), XCU chapter 2 | Authority: working | Derives From: SWEBOK KA4

## Summary

This is the specification behind `#!/bin/sh`. Use it to decide whether a feature is portable. Inside the shell pages it wins on what `sh` guarantees. It does not say what an installed shell supports: dash 0.5.12 rejects `pipefail`, which Issue 8 includes.

It is an IEEE standard, but this page is a Tier 3 summary. Moving it to Tier 1 needs human approval.

## Key Concepts

### Portable or not

| Feature | Status in Issue 8 | In `sh`, use |
|---------|-------------------|--------------|
| `[[ ]]`, `function`, `select` | Unspecified | `[ ]`, `name() { ...; }` |
| `local`, `declare`, `typeset` | Unspecified | Prefixed names, or a subshell body `f() ( ... )` |
| `source`, `let`, `mapfile`, `readarray` | Unspecified | `.`, `$(( ))`, `while IFS= read -r` |
| Arrays | Not provided | `set -- a b`, then `"$@"` |
| `set -o pipefail` | **New in Issue 8** | Not where dash may run it |
| `$'...'` | **New in Issue 8** | Test the target first, or use `printf` |
| `readlink`, `realpath`, `timeout` | Listed utilities | `readlink` has only `-n`. `-f` is an extension |
| `mktemp`, `which` | Not listed | `mktemp` is widely installed. Replace `which` with `command -v` |
| `sed -i` | Not specified | Write a temporary file, then `mv` |

### Status rules

- 127 is not found, 126 is not executable, and above 128 is a signal.
- `x=$(cmd)` keeps the status. `export x=$(cmd)` does not.
- A pipeline returns its last command's status, unless `pipefail` is on.

### Subshells

`( )`, `$( )`, and background lists run in a copy of the environment. Variable changes are lost, and traps that are not ignored reset to the default.

`${10}` needs braces. `$10` is `$1` followed by `0`.

## Agent Guidance

### Do

- Check a doubtful feature against the table, then run it under dash and BusyBox.
- Use `set --` to build an argument list in `sh`.

### Do Not

- Do not treat "it is in POSIX.1-2024" as "it works in `/bin/sh`".
- Do not expect a variable set in a subshell or a piped loop to survive.

## Checklist

- [ ] A `#!/bin/sh` script uses no unspecified name from the table
- [ ] A feature new in Issue 8 was run on every target shell

## See Also

- wiki/tier3-working/shell/overview.md
- wiki/tier3-working/shell/error-handling.md
- wiki/tier3-working/shell/shellcheck.md
- wiki/tier1-sources/swebok-v4/ka04-construction.md

## Source

Structured summary in `references/shell/posix-shell-language.md`, captured 2026-12-21 from https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html. © IEEE and The Open Group. Observed behavior is from `references/shell/local-checks.md`.
