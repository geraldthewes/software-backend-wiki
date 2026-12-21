# Local checks

> Run: 2026-12-21, on dash 0.5.12, Bash 5.2.21, and BusyBox 1.36.1 (`busybox sh`), with ShellCheck 0.12.0.
> These are observations of those versions, not third-party text.

Read-only after ingest.

| Command | dash | Bash | BusyBox |
|---------|------|------|---------|
| `trap 'echo cleanup' EXIT INT TERM; kill -TERM $$; echo running` | cleans up, **continues**, cleans up again, exits 0 | same | same |
| `trap 'echo cleanup' EXIT; kill -TERM $$` | no cleanup, 143 | cleanup, 143 | no cleanup, 143 |
| EXIT trap plus `trap 'exit 143' TERM`, then TERM | one cleanup, 143 | same | same |
| `set -o pipefail` | `Illegal option`, script stops | works | works |
| `set -e; f() { local x=$(false); echo survived; }; f` | survives | survives | survives |
| `set -e; export X=$(false); echo survived` | survives | survives | survives |
| `set -e; f() { false; echo survived; }; if f; then :; fi` | survives | survives | survives |
| `echo "a\tb"` | prints a tab | prints `a\tb` | prints `a\tb` |

- Bash, `set -eo pipefail; if yes foo | grep -q foo; then ...`: took the else branch.
- Bash, `set -e; i=0; ((i++))`: exited 1.
- BusyBox 1.36.1 supports `sed -i`, `readlink -f`, and `date -d` with an ISO date. It rejects `grep -P` and `date -d yesterday`.
- ShellCheck 0.12.0 with `-s sh` reported nothing for `set -o pipefail`, and nothing for `trap '...' EXIT INT TERM`.
- The script and Bats file on `wiki/tier3-working/shell/testing.md` passed ShellCheck 0.12.0 (script only) and shfmt 3.15.0. Their three tests passed with Bats 1.14.0 under dash, BusyBox, and Bash.
