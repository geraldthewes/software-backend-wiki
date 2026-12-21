# Shell Error Handling and Cleanup (Tier 3)

> **Tier 3** | Source: POSIX.1-2024, BashFAQ/105, BashPitfalls 60, local checks | Authority: working | Derives From: SWEBOK KA4

## Summary

The shell keeps going after a failure unless told otherwise, and `set -e` has enough exceptions that it cannot be the only defense. This page covers what `set -e`, `set -u`, and `pipefail` catch, and how to clean up without swallowing a signal.

Use `set -eu` as a backstop. Write an explicit check wherever continuing would do damage. The contributors to BashFAQ/105 disagree about using `set -e` at all, and agree that it does not replace error handling.

## Key Concepts

### Where set -e does not stop the script

| Code | Result | Write |
|------|--------|-------|
| `local x=$(cmd)`, `export x=$(cmd)` | The status is lost | Declare, then assign |
| `if f; then`, `f \|\| handle`, `f && next`, `! f` | `set -e` is off **inside all of `f`** | `cmd \|\| return` inside `f` |
| `cmd \| cat` | Only the last status counts | `pipefail`, or a temporary file |
| `echo "$(cmd)"` | The status is lost | `x=$(cmd)` first |
| `cat <(cmd)` (Bash) | The status is lost | A temporary file |

It also stops scripts that did nothing wrong: `((i++))` returns 1 when `i` is 0. Write `i=$((i + 1))`.

The dangerous case is a function that is safe until someone handles its error:

```sh
cleanup_dir() {
  cd "$1"      # fails, and the function continues when called as: cleanup_dir "$d" || warn
  rm -f ./*    # deletes files in the wrong directory
}
```

`cd -- "$1" || return` is correct in every calling context.

### pipefail

It returns the status of the rightmost failing command. A reader that exits early kills the writer with SIGPIPE, so `yes foo | grep -q foo` fails under `pipefail` although it found a match. Enable it for pipelines whose later stages read everything. dash 0.5.12 does not have it.

### trap

A trap action runs, and then the script **continues**. This common form does not stop on Ctrl-C or TERM:

```sh
trap 'rm -rf -- "$tmp"' EXIT INT TERM   # WRONG: cleans up, then keeps running without $tmp
```

Without the signal traps, dash and BusyBox skip the EXIT trap when a signal kills them. POSIX permits that. This form cleaned up once and returned 143 for TERM in dash, Bash, and BusyBox:

```sh
trap cleanup EXIT
trap 'exit 129' HUP
trap 'exit 130' INT
trap 'exit 143' TERM
```

ShellCheck 0.12.0 does not report the wrong form. Cleanup never runs on SIGKILL. A trap waits for the foreground command to finish.

### Atomic writes

Create the temporary file in the destination's directory, write it, set its mode, and `mv` it over the destination. A reader sees the old file or the new one. `mktemp` creates the file with mode 0600, so `chmod` it before the move when others must read it. The complete script is in `wiki/tier3-working/shell/testing.md`.

## Agent Guidance

### Do

- Check `cd`, `mktemp`, and anything before a delete or an overwrite.
- Return a status from functions, and print the reason to stderr.
- Set the traps before creating the temporary file, with the variable empty at first.
- Use `"${var:?}"` in a destructive path.

### Do Not

- Do not trust `set -e` in a function another script may call in a condition.
- Do not append `|| true` without a comment that says why failure is acceptable.
- Do not read `$?` after another command has run.

## Checklist

- [ ] The script is correct with `set -e` removed at every destructive step
- [ ] Cleanup is on `EXIT` only, and `HUP`, `INT`, and `TERM` exit with 129, 130, and 143
- [ ] No pipeline under `pipefail` ends in `grep -q` or `head`
- [ ] A replaced file is written next to its destination and moved

## See Also

- wiki/tier3-working/shell/overview.md
- wiki/tier3-working/shell/posix-shell-language.md
- wiki/tier3-working/shell/bash-pitfalls.md
- wiki/tier3-working/shell/testing.md
- wiki/tier1-sources/swebok-v4/ka04-construction.md

## Source

Structured summaries in `references/shell/posix-shell-language.md`, `references/shell/bashfaq-105.md`, and `references/shell/bash-pitfalls.md`. Trap, `pipefail`, and masking results are from `references/shell/local-checks.md`, run 2026-12-21.
