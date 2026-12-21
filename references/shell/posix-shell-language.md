# POSIX.1-2024 Shell Command Language

> Captured: 2026-12-21 from https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html
> IEEE Std 1003.1-2024, Issue 8. © IEEE and The Open Group. All rights reserved.
> Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/shell/posix-shell-language.md` from this summary.

## Unspecified names

`[[`, `]]`, `function`, `namespace`, `select`, and `time` may be recognized as reserved words, and then the results are unspecified (2.4). Section 2.9.1.4 lists command names with unspecified results. The list includes `local`, `declare`, `typeset`, `let`, `source`, `shopt`, `mapfile`, `readarray`, `pushd`, `popd`, and `disown`.

## Quoting

Single quotes cannot contain a single quote. Inside double quotes, `$`, backquote, and backslash stay special. `$'...'` is standard in Issue 8 (2.2.4), with `\n`, `\t`, `\e`, `\xXX`, octal, and similar escapes.

## Parameters

`${10}` needs braces. `$10` is `$1` followed by `0`. `var=$(cmd)` leaves `cmd`'s status in `$?`. `export X=$(false)` leaves 0, even under `set -e`.

## Pipelines and pipefail

`set -o pipefail` is in Issue 8 (Austin Group Defect 789). Without it a pipeline returns the status of its last command. With it, the pipeline returns the status of the rightmost command that failed, or zero. The shell uses the setting in force when the pipeline starts. A leading `!` inverts the result.

## set -e

The shell exits when a command fails, with these exceptions:

- Only the pipeline's own status counts, not one command inside it. A failed command substitution during word expansion does not count.
- `-e` is ignored in the list after `while`, `until`, `if`, or `elif`, in a pipeline that begins with `!`, and in every command of an AND-OR list except the last.
- A compound command, other than a subshell, that failed while `-e` was being ignored does not trigger it.
- Each subshell applies the rule separately.

## trap

Conditions are `EXIT` (or `0`) and signal names without the `SIG` prefix. The EXIT condition occurs when the shell exits normally. It *may* occur when a signal with the default action kills the shell. The specification leaves that to the implementation. A trap action runs as if by `eval`, and execution then continues. Entering a subshell resets traps that are not ignored. Signals ignored on entry to a non-interactive shell cannot be trapped.

## Exit status

127 is command not found. 126 is found and not executable. Above 128 is terminated by a signal.

## Utilities

The Issue 8 utilities index includes `command`, `readlink`, `realpath`, and `timeout`. It does not include `mktemp` or `which`. `readlink` has only `-n`, so `readlink -f` is an extension. `sed` has `-E` and `-n`, so `sed -i` is an extension.
