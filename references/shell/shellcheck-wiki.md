# ShellCheck Wiki

> Captured: 2026-12-21 from https://www.shellcheck.net/wiki/
> ShellCheck project, GPL-3.0. Structured summary. Not a reproduction.
> Directive and Optional redirect to https://github.com/koalaman/shellcheck/wiki/.

Read-only after ingest. Re-synthesize `wiki/tier3-working/shell/shellcheck.md` from this summary.

## Code ranges

SC1xxx are syntax findings. SC2xxx are semantic findings. SC3xxx are features undefined in POSIX `sh`. Each code has a page at `/wiki/SCnnnn`.

## Codes read

- SC2086: quote to prevent globbing and splitting. For intentional splitting use an array in Bash, or `set --` in a function in `sh`. `${debug:+"-x"}` passes an optional argument.
- SC2115: use `"${var:?}"` so `rm -rf "$var/"*` never becomes `/*`.
- SC2155: declare and assign separately. Applies to `local`, `export`, and `readonly`. Some dash versions also split an unquoted `local e=$1`.
- SC2164: use `cd ... || exit`. **Any `set -e` in the script suppresses this warning**, though that does not always prevent the problem.
- SC2310 (optional): a function used in a condition runs with `set -e` disabled.
- SC3043: `local` is undefined in POSIX `sh`. dash, BusyBox ash, bash, and ksh support it, so a project may ignore the code.

## Directives

`# shellcheck disable=SC2059` goes before a complete command. At the top of the file it covers the whole file. It cannot go before `else` or one `case` branch. Put the reason on the line above or at the end of the directive. Other keys are `enable`, `source`, `source-path` (with `SCRIPTDIR`), `shell`, and `external-sources`, which works only in `.shellcheckrc`. The first `.shellcheckrc` found from the script's directory upward is used.

## Optional checks

Off by default, and described as generally subjective or stylistic. Enable by name with `enable=` or `-o`. `enable=all` is for evaluation, because checks conflict. The page's list is for 0.12.0. It includes `check-set-e-suppressed` (SC2310, SC2311), `check-extra-masked-returns` (SC2312), `deprecate-which` (SC2230), `quote-safe-variables` (SC2248), `add-default-case` (SC2249), `require-variable-braces` (SC2250), and `require-double-brackets` (SC2292).
