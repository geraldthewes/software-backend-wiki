# Shell field notes

> Supplied by the repository owner on 2026-12-21. Verbatim below the line. The notes name no author.
> Read-only after ingest. Corrections are in `wiki/tier3-working/shell/overview.md`.

---

Yes. Most shell bugs come from quoting, word splitting, swallowed errors, and mixing POSIX `sh` with Bash features, so good shell practice is mostly about eliminating those classes of mistakes and testing against the actual target shell.

**Programming**
- **Declare your target shell and stick to it.** Use `#!/bin/sh` only if you want strict POSIX portability (e.g., Debian `dash` or Alpine/BusyBox `ash`), and avoid bashisms (`[[ ]]`, arrays, `local`, `set -o pipefail`). If you want those features, use `#!/usr/bin/env bash` explicitly.
- **Fail fast, knowing the edge cases.** Start with `set -eu` (plus `set -o pipefail` in Bash). Watch out for `set -e` traps: it is ignored inside `if`/`&&`/`||` conditions, and `local x=$(cmd)` hides `cmd`'s exit status (split it into `local x; x=$(cmd)`).
- **Quote almost everything.** Always write `"$var"`, `"$@"`, and `"$(cmd)"` so spaces and globs don't split arguments.
- **Use `printf '%s\n' "$x"` instead of `echo`,** and `command -v tool` instead of `which`. Both `echo` and `which` behave inconsistently across shells and OSes.
- **Guard arguments and paths.** Pass `--` before filenames (`rm -- "$file"`, `grep -- "$pat" "$path"`) and prefix globs with `./` (`for f in ./*.log`) so names starting with `-` aren't parsed as flags. Never parse `ls`.
- **Clean up with `mktemp` and `trap`.** Create temp files/dirs with `mktemp` and remove them in `trap 'rm -rf -- "$tmp"' EXIT INT TERM`. Write files atomically by writing to a temp file on the same filesystem and `mv`ing it into place.
- **Keep `cd` safe.** Always check it (`cd -- "$dir" || exit 1`) or isolate it in a subshell `(cd -- "$dir" && ...)`.
- **Structure like real code.** Put logic in small functions with a `main "$@"` entrypoint. Use `lowercase` for script variables and `UPPERCASE` only for exported environment variables.
- **Know when to stop.** Once a script needs structured data, complex error handling, or grows past ~100–150 lines, switch to Python or Go.

**Testing**
- **Lint and format first.** Run [ShellCheck](https://www.shellcheck.net/) (with `-s sh` for POSIX scripts) and `shfmt` in CI; ShellCheck catches the majority of real shell bugs before a line runs.
- **Test frameworks:**
  - **bats-core** is the most common choice for black-box CLI/script testing with TAP output.
  - **ShellSpec** is POSIX-native, runs your tests across `dash`, `ash`, `ksh`, `bash`, and `zsh`, and supports mocking and coverage. It's the strongest pick if you care about true `#!/bin/sh` portability.
  - **shUnit2** is a lightweight xUnit-style option if you want minimal dependencies.
- **Mock via `PATH`.** Put tiny fake executables (`curl`, `git`, `nomad`) in a temp directory prepended to `PATH` so tests verify real script behavior without hitting external systems.
- **Test hostile inputs and target shells.** Include filenames with spaces, leading dashes (`-f`), globs (`*`), empty strings, missing env vars, and failing dependencies. If the shebang is `#!/bin/sh`, run the suite under `dash` or BusyBox `ash`, not just Bash.

**Code review checklist**
- **Linting:** Does `shellcheck` pass cleanly, and does every `# shellcheck disable=...` comment explain why?
- **Injection and quoting:** Any unquoted expansions, `$*` instead of `"$@"`, `eval`, or `sh -c "...$var..."` with untrusted data?
- **Error handling:** Are exit codes accidentally swallowed (pipelines without `pipefail`, `local x=$(...)`, unchecked `cd`)?
- **Secrets:** Are tokens passed on the command line (visible in `ps`), or could `set -x` leak credentials into logs?
- **Portability:** Any GNU-only flags (`sed -i`, `grep -P`, `date -d`, `readlink -f`) in a script meant to run on Alpine/BusyBox or macOS?
- **State and cleanup:** Are temp files created with `mktemp` and cleaned up on error/interrupt, and is the script idempotent if re-run?
- **Scope:** Should this still be a shell script, or has it outgrown shell?

**Good references**
- [ShellCheck Wiki](https://www.shellcheck.net/wiki/) (essentially a catalog of shell bugs and fixes)
- [Greg's BashPitfalls](https://mywiki.wooledge.org/BashPitfalls) (the best reference on subtle shell gotchas)
- [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html) (Bash-oriented conventions)
- [POSIX Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html) (the spec for strict `#!/bin/sh`)
