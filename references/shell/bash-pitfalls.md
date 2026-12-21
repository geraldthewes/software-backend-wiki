# BashPitfalls

> Captured: 2026-12-21 from https://mywiki.wooledge.org/BashPitfalls
> Greg's Wiki. The page states no license. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/shell/bash-pitfalls.md` from this summary. Numbers are the page's own.

## Filenames, splitting, and globbing

- 1: `for f in $(ls *.mp3)`. Use `for f in ./*.mp3` with an existence check, or `find`.
- 2: `cp $file $target`. Use `cp -- "$file" "$target"`.
- 3: Names with leading dashes. Use `--` or a `./` prefix.
- 5: `cd $(dirname "$f")`. Use `cd -P -- "$(dirname -- "$f")"`.
- 14: `echo $foo`. Use `printf '%s\n' "$foo"`.
- 24: `for arg in $*`. Use `for arg in "$@"` or `for arg`.
- 26, 28: `~` expands only when unquoted. Use `"$HOME/..."`.
- 30: `tr [A-Z] [a-z]`. Use `tr '[:upper:]' '[:lower:]'`.
- 42: A `./*` loop with a `*.*` test matches the `./`. Test `${path##*/}`.
- 50: `hosts=( $(cmd) )` splits and globs. Use `readarray -t hosts < <(cmd)`.
- 56: `xargs` without `-0` splits on whitespace and quotes. Use `find ... -exec cmd {} +` or `-print0 | xargs -0`.
- 57: `unset a[0]` globs. Use `unset -v 'a[0]'`.

## Tests and conditions

- 4: `[ $foo = "bar" ]`. Quote the variable.
- 6, 11: `&&` does not go inside `[ ]`. Use two tests.
- 7: `[[ $foo > 7 ]]` compares strings. Use `-gt` or `(( ))`.
- 9, 10: `[` is a command. It needs spaces, and `if grep -q ...` needs no bracket.
- 20: `==` is not valid in POSIX `[`. Use `=`.
- 22: `cmd1 && cmd2 || cmd3` runs `cmd3` when `cmd2` fails. Use `if`.
- 34, 35: An unquoted right side of `=` in `[[` is a pattern. A quoted right side of `=~` is a literal string.
- 36: `[ -n $foo ]`. Quote the variable.
- 37: `-e` is false for a broken symlink. Also test `-L`.
- 44: Test the command, not `$?`.

## Status, subshells, and options

- 8: `cmd | while read` loses variables set in the loop.
- 19: `cd /foo; bar`. Use `cd /foo && bar` or `cd /foo || exit 1`.
- 25: Do not write `function foo()`. Use `foo()`.
- 27: `local var=$(cmd)` hides the status. The same applies to `export` and `readonly`. Declare, then assign.
- 41: Command substitution removes trailing newlines.
- 48: Do not export `CDPATH`. It redirects a relative `cd`, and makes `cd` print.
- 49: Saving `IFS` in a variable loses "unset". Use `local IFS` or a subshell.
- 60: `set -euo pipefail` has its own pitfalls. `errexit` is off inside any function used as a condition, so `cleanup dir || ...` runs past a failed `cd`. `pipefail` makes `cmd | grep -q x` fail at random, because `grep -q` exits early and the writer gets SIGPIPE. The page says to enable it only for pipelines whose later stages read all input. `nounset` is the least bad of the three.

## Files and redirection

- 13: `cat f | sed ... > f` truncates the file. Write to a temporary file, then `mv`.
- 43: `cmd 2>&1 >>log` leaves stderr on the terminal. Use `>>log 2>&1`.
- 51: Parallel writers can interleave output.
- 53, 54: `sudo cmd > /file` redirects, and `sudo ls /dir/*` globs, as the calling user. Use `sudo tee` or `sudo sh -c`.
- 55: Do not close stderr with `2>&-`. Redirect to `/dev/null`, or better, to a log.

## Code injection

- 29: `sed "s/$foo/x/"` with untrusted data is an injection.
- 32: `printf "$foo"` uses data as a format. Use `printf '%s\n' "$foo"`.
- 45, 46: Arithmetic evaluates array subscripts. An input of `a[$(cmd)]` runs `cmd` in Bash. Validate that input is digits first.
- 52: `find -exec sh -c 'echo {}' \;` runs filenames as code. Use `sh -c 'echo "$1"' x {}`.
- 61: `[[ -v hash[$key] ]]` evaluates the key a second time in most Bash versions. Single-quote the argument on 4.3 and later.

## Time and numbers

- 58: Two `date` calls can straddle midnight. Read the clock once.
- 59: `$(( 10#$i ))` fails for a negative value.

## Titles only

62 `(( hash[$key]++ ))`, 63 `while ... done <<< "$(foo)"`, 64 `cmd > "file$((i++))"`, 65 `IFS= read -r -d '' filename`.
