# BashFAQ/105: why set -e does not do what you expected

> Captured: 2026-12-21 from https://mywiki.wooledge.org/BashFAQ/105
> Greg's Wiki. The page states no license. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/shell/error-handling.md` from this summary.

## Argument

The shell sees only an exit status, and many nonzero statuses are answers rather than errors. Exemptions were added so ordinary conditions work. The resulting rules are convoluted, and differ between Bash versions and in POSIX mode.

## Cases

- `((i++))` or `let i++` with `i=0` returns 1.
- `local var=$(failing)` does not exit. `local var; var=$(failing)` does.
- A function called as `if f` or `f && ...` runs with `set -e` off for its whole body.
- `failing | cat` does not exit without `pipefail`.
- `somecmd | head -n1` under `pipefail` may or may not exit, depending on buffering.
- Bash command substitutions turn `set -e` off unless `inherit_errexit` (4.4+) is set.
- Process substitution loses the exit status.

## Recommendations on the page

The contributors disagree. GreyCat says not to use `set -e` and to write error checks. rking uses it and accepts the gotchas. geirha says to handle errors properly and not rely on it. The page calls `set -euo pipefail` "dubious at best".
