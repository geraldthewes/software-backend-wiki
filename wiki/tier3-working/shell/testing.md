# Testing Shell Scripts (Tier 3)

> **Tier 3** | Source: bats-core, ShellSpec, shUnit2, and shfmt documentation; field notes | Authority: working | Derives From: SWEBOK KA5, `wiki/tier2-core/testing-strategies/test-pyramid.md`

## Summary

Test a script as a black box: run it with real arguments, replace its external commands with fakes on `PATH`, and assert the status, the output, and the files. Run the suite under the shell in the shebang, because dash and Bash differ. KA5 and the Tier 2 testing pages win on levels and coverage.

## Key Concepts

### Tools (checked 2026-12-21)

| Tool | Latest release | Choose it when | Limits |
|------|----------------|----------------|--------|
| bats-core | 1.14.0, July 2026 | Default for a new suite | Tests are Bash. The script under test can be any shell |
| ShellSpec | 0.28.1, January 2021 | The test code itself must run in `sh`, or functions need mocks | Coverage uses kcov, under bash, zsh, and ksh only |
| shUnit2 | 2.1.8, March 2020 | One dependency-free file is required | No mocking or coverage described |
| shfmt | 3.15.0, December 2026 | Formatting | `-ln posix`, `bash`, or `bats`. Any format flag turns EditorConfig off |

All three frameworks' repositories had commits within about 13 months of the capture. The last two have not had a release in over five years.

### Bats rules

- `run -N cmd` asserts the status. Plain `run` always succeeds, so check `$status`.
- Use `run ! cmd` for an expected failure. A bare `! cmd` passes unless it is the last line.
- `run a | b` pipes the output of `run`. Put the pipeline in a function.
- Variables set under `run` are lost.
- Put files in `$BATS_TEST_TMPDIR`.

### Inputs to cover

A name with a space, a name with a leading dash, a glob character, an empty string, a missing variable, a failing dependency, and a signal in the middle.

### Worked example

This script and suite passed ShellCheck 0.12.0 (script only) and shfmt 3.15.0. The three tests passed with Bats 1.14.0 under dash, BusyBox, and Bash.

`publish.sh`:

```sh
#!/bin/sh
# Fetch a URL and install the body at a path in one step.
set -eu

err() { printf '%s\n' "$*" >&2; }

tmp=
cleanup() { [ -z "$tmp" ] || rm -f -- "$tmp"; }

main() {
  if [ "$#" -ne 2 ]; then
    err "usage: publish.sh URL DEST"
    exit 2
  fi
  url=$1
  dest=$2

  trap cleanup EXIT
  trap 'exit 129' HUP
  trap 'exit 130' INT
  trap 'exit 143' TERM

  dir=$(dirname -- "$dest")
  tmp=$(mktemp -- "$dir/.publish.XXXXXX")
  if ! curl -fsS -o "$tmp" -- "$url"; then
    err "fetch failed: $url"
    exit 1
  fi
  chmod 0644 "$tmp"
  mv -f -- "$tmp" "$dest"
  tmp=
}

main "$@"
```

`publish.bats`:

```bash
#!/usr/bin/env bats

setup() {
  bats_require_minimum_version 1.5.0
  mkdir "$BATS_TEST_TMPDIR/bin" "$BATS_TEST_TMPDIR/out"
  PATH="$BATS_TEST_TMPDIR/bin:$PATH"
  script="$BATS_TEST_DIRNAME/publish.sh"
  # Unquoted on purpose below: "busybox sh" is two words.
  sh=${SHELL_UNDER_TEST:-sh}
}

fake_curl() {
  printf '#!/bin/sh\n%s\n' "$1" >"$BATS_TEST_TMPDIR/bin/curl"
  chmod +x "$BATS_TEST_TMPDIR/bin/curl"
}

@test "installs the body at a path with a space and a leading dash" {
  fake_curl 'printf body >"$3"'
  cd "$BATS_TEST_TMPDIR/out"
  run -0 $sh "$script" https://example.test/a "-a b"
  [ "$(cat ./"-a b")" = body ]
}

@test "a failed fetch keeps the old file and leaves no temp file" {
  fake_curl 'exit 22'
  printf old >"$BATS_TEST_TMPDIR/out/f"
  run -1 $sh "$script" https://example.test/a "$BATS_TEST_TMPDIR/out/f"
  [ "$(cat "$BATS_TEST_TMPDIR/out/f")" = old ]
  [ "$(ls -A "$BATS_TEST_TMPDIR/out")" = f ]
}

@test "SIGTERM stops the script and removes the temp file" {
  fake_curl 'kill -TERM "$PPID"'
  run -143 $sh "$script" https://example.test/a "$BATS_TEST_TMPDIR/out/f"
  [ -z "$(ls -A "$BATS_TEST_TMPDIR/out")" ]
}
```

Run it once per target shell:

```bash
shellcheck -s sh publish.sh
shfmt -ln posix -i 2 -ci -d publish.sh
SHELL_UNDER_TEST=dash bats publish.bats
SHELL_UNDER_TEST='busybox sh' bats publish.bats
```

It demonstrates one job per script, an exit trap with separate signal exits, an atomic write, a fake on `PATH`, and a test of the old file surviving a failure.

## Agent Guidance

### Do

- Fake `curl`, `git`, or `nomad` with a small executable in a directory at the front of `PATH`.
- Make a fake fail, and assert that nothing was half written.
- Run a `#!/bin/sh` suite under dash and BusyBox in CI.

### Do Not

- Do not test an `sh` script only under Bash.
- Do not let a test reach a real external system.
- Do not migrate a working suite to change frameworks.

## Checklist

- [ ] The suite ran under each target shell
- [ ] Failure, hostile filenames, and cleanup are covered
- [ ] External commands are fakes on `PATH`
- [ ] Expected failures use `run -N` or `run !`

## See Also

- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier2-core/testing-strategies/test-pyramid.md
- wiki/tier3-working/shell/overview.md
- wiki/tier3-working/shell/error-handling.md
- wiki/tier3-working/shell/shellcheck.md
- wiki/tier3-working/checklists/testing-review.md

## Source

Structured summary in `references/shell/test-tools.md`, captured 2026-12-21. The ShellSpec mocking and coverage details come from an extracted summary of a truncated README. The worked example is original to this wiki. Its results are in `references/shell/local-checks.md`.
