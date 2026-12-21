# Google Shell Style (Tier 3)

> **Tier 3** | Source: Google Shell Style Guide (CC BY 3.0) | Authority: working | Derives From: SWEBOK KA4

## Summary

The guide sets layout, naming, and comment rules for Bash. Its musts bind code at Google. Elsewhere it is a sensible default for a new Bash script, and existing style in the file wins. It does not aim at POSIX, so its feature advice does not apply to `#!/bin/sh`.

## Key Concepts

| Topic | Rule |
|-------|------|
| When to use shell | Small utilities and wrappers. Over 100 lines, or complicated control flow, rewrite it |
| Files | `.sh` or no extension for executables. Libraries end in `.sh` and are not executable |
| Privilege | SUID and SGID are forbidden. Use `sudo` |
| Layout | Two spaces, 80 columns, `; then` and `; do` on the opening line |
| Pipelines | One stage per line when long, pipe first |
| Names | `lower_case` for functions and variables. `UPPER_CASE` for constants and exports |
| Structure | Constants, then functions, then `main "$@"` as the last line |
| Comments | A file header. Globals, arguments, outputs, and returns for any function that is not obvious and short |
| Errors | To stderr, through one helper |
| Bash features | `[[ ]]`, `(( ))`, arrays, `$(...)`, process substitution |
| Avoid | `eval`, backticks, `let`, `expr`, aliases, a pipe into `while` |

`shfmt -i 2 -ci -bn` produces this layout.

A standalone `(( i++ ))` exits under `set -e` when the value is 0. Copy `PIPESTATUS` immediately, because the next command overwrites it.

## Agent Guidance

### Do

- Match the existing file first.
- Document what a function reads, prints, and returns.

### Do Not

- Do not fail a review over 80 columns or `"${var}"` in a repository that has not adopted the guide.
- Do not add `[[ ]]` or arrays to an `sh` script to satisfy it.

## Checklist

- [ ] Functions precede `main "$@"`, with no code between them
- [ ] Errors go to stderr
- [ ] Constants and exports are upper case. Everything else is lower case

## See Also

- wiki/tier3-working/shell/overview.md
- wiki/tier3-working/shell/shellcheck.md
- wiki/tier3-working/shell/testing.md
- wiki/tier1-sources/swebok-v4/ka04-construction.md

## Source

Structured summary in `references/shell/google-shell-style.md`, captured 2026-12-21 from https://google.github.io/styleguide/shellguide.html. © Google, CC BY 3.0.
