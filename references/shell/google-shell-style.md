# Google Shell Style Guide

> Captured: 2026-12-21 from https://google.github.io/styleguide/shellguide.html
> © Google. CC BY 3.0. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/shell/google-shell-style.md` from this summary.

## Scope

Bash is the only shell allowed for executables at Google, with `#!/bin/bash` and minimal flags. Options go in `set`. POSIX portability is not a goal unless the target forces it. Shell is for small utilities and simple wrappers. A script over 100 lines, or with control flow that is not straightforward, should be rewritten in a structured language now. SUID and SGID are forbidden.

## Files and comments

Executables use `.sh` or no extension. Libraries use `.sh` and are not executable. Every file has a header comment. A function that is not both obvious and short, and every library function, documents its globals, arguments, outputs, and returns. Errors go to stderr.

## Formatting

Two-space indent, no tabs except in a `<<-` body. 80 columns. `; then` and `; do` stay on the opening line. A long pipeline puts one stage per line, with the pipe first. `"${var}"` is preferred over `"$var"`, except for single-character special and positional parameters.

## Features

Run ShellCheck on every script. Use `$(...)`, not backticks. Use `[[ ]]`, `-z`, `-n`, `==`, and `(( ))`. Use `./*`, not `*`. Avoid `eval`. Use arrays for argument lists. Use process substitution or `readarray`, not a pipe into `while`. Do not use `let`, `expr`, or `$[ ]`. A standalone `(( ))` can exit under `set -e`. Use functions, not aliases.

## Naming and structure

Functions and variables are lower case with underscores. Constants and exported names are upper case, at the top. Use `local`, and separate the declaration from an assignment that runs a command. Functions sit together below the constants. A script with at least one other function has `main`, and its last line is `main "$@"`.

## Calling commands

Check return values. Copy `PIPESTATUS` at once, because the next command overwrites it. Prefer builtins to external processes.
