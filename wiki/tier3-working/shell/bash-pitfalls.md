# Bash Pitfalls (Tier 3)

> **Tier 3** | Source: Greg's Wiki, BashPitfalls | Authority: working | Derives From: SWEBOK KA4, OWASP A03

## Summary

A lookup table of common wrong forms and their replacements. Scan it when reviewing a script. Many entries apply to `sh` as well as Bash. The number is the source page's own, so a reviewer can cite it.

## Key Concepts

### Splitting, globs, and filenames

| # | Wrong | Right |
|---|-------|-------|
| 1 | `for f in $(ls *.mp3)` | `for f in ./*.mp3; do [ -e "$f" ] \|\| continue; ...` |
| 2, 3 | `cp $file $target` | `cp -- "$file" "$target"` |
| 14 | `echo $foo` | `printf '%s\n' "$foo"` |
| 24 | `for arg in $*` | `for arg in "$@"` |
| 26 | `"~/dir"` | `"$HOME/dir"` |
| 50 | `hosts=( $(cmd) )` | `readarray -t hosts < <(cmd)` (Bash 4) |
| 56 | `find . \| xargs wc` | `find . -type f -exec wc {} +` |

### Conditions

| # | Wrong | Right |
|---|-------|-------|
| 4, 36 | `[ -n $foo ]` | `[ -n "$foo" ]` |
| 6 | `[ a = b && c = d ]` | `[ a = b ] && [ c = d ]` |
| 7 | `[[ $n > 7 ]]` | `[ "$n" -gt 7 ]` |
| 20 | `[ a == b ]` in `sh` | `[ a = b ]` |
| 22 | `a && b \|\| c` | `if a; then b; else c; fi` |
| 34 | `[[ $a = $b ]]` for equality | `[[ $a = "$b" ]]`. Unquoted is a pattern |
| 35 | `[[ $a =~ 're' ]]` | `re='...'; [[ $a =~ $re ]]` |
| 37 | `[ -e "$link" ]` for a broken link | `[ -e "$link" ] \|\| [ -L "$link" ]` |

### Status and state

| # | Wrong | Right |
|---|-------|-------|
| 8 | `cmd \| while read -r x; do n=...; done` | `while IFS= read -r x; do ...; done < <(cmd)` in Bash, or a file in `sh` |
| 19 | `cd /foo; bar` | `cd /foo && bar` |
| 27 | `local v=$(cmd)` | `local v; v=$(cmd)` |
| 48 | `export CDPATH=...` | Do not export it. `unset CDPATH` in a script that uses relative `cd` |
| 58 | Two `date` calls | One call, split afterwards |

### Redirection

| # | Wrong | Right |
|---|-------|-------|
| 13 | `sed ... f > f` | Temporary file, then `mv` |
| 43 | `cmd 2>&1 >>log` | `cmd >>log 2>&1` |
| 53 | `sudo cmd > /file` | `cmd \| sudo tee /file >/dev/null` |
| 55 | `cmd 2>&-` | `cmd 2>/dev/null`, or a log |

### Code injection

| # | Wrong | Right |
|---|-------|-------|
| 29 | `sed "s/$input/x/"` | Validate the input, or use a tool that takes data as an argument |
| 32 | `printf "$input"` | `printf '%s\n' "$input"` |
| 45, 46 | `$((input + 1))` | Check for digits first. In Bash, `a[$(cmd)]` runs `cmd` |
| 52 | `find -exec sh -c 'use {}' \;` | `find -exec sh -c 'use "$1"' sh {} \;` |

A digits check that works in `sh`: `case $n in ''|*[!0-9]*) exit 2 ;; esac`.

Pitfall 60, on `set -euo pipefail`, is on `wiki/tier3-working/shell/error-handling.md`.

## Agent Guidance

### Do

- Cite the pitfall number and the right form in a review comment.
- Treat the injection table as a security finding under OWASP A03.

### Do Not

- Do not apply a Bash-only replacement (`< <( )`, `[[ ]]`, `readarray`) to a `#!/bin/sh` script.
- Do not copy the `eval "$(date ...)"` idiom from pitfall 58. Read one timestamp and split it.

## Checklist

- [ ] No form from a "Wrong" column is in the change
- [ ] Input used in arithmetic was checked for digits

## See Also

- wiki/tier3-working/shell/overview.md
- wiki/tier3-working/shell/error-handling.md
- wiki/tier3-working/shell/shellcheck.md
- wiki/tier1-sources/owasp/a03-injection.md

## Source

Structured summary in `references/shell/bash-pitfalls.md`, captured 2026-12-21 from https://mywiki.wooledge.org/BashPitfalls. The page states no license. Pitfalls 62 to 65 were not read. The digits check is not from the page.
