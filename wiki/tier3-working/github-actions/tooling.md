# Linting and Testing GitHub Actions (Tier 3)

> **Tier 3** | Source: zizmor, actionlint, pinact, and act documentation, local checks | Authority: working | Derives From: SWEBOK KA5, KA13

## Summary

Run actionlint for correctness and zizmor for security. They overlap little, and neither replaces the other. Test the logic as ordinary scripts. Versions are those current on 2026-12-21. Check for newer ones.

## Key Concepts

### Tools

| Tool | Version | Use | Command |
|------|---------|-----|---------|
| actionlint | 1.7.12 | Syntax, expression types, runner labels, action inputs, ShellCheck on `run:` | `actionlint` |
| zizmor | 1.33.1 | Injection, permissions, triggers, pinning, credentials | `zizmor .` |
| pinact | 5.0.2 | Rewrite tags to SHAs, or fail if any are unpinned | `pinact run`, `pinact run --check` |
| act | 0.2.99 | Smoke-test wiring in Docker | `act pull_request` |

### What each one misses

| Tool | Gap |
|------|-----|
| actionlint | Passed a reusable workflow with `${{ inputs.name }}` in `run:`. zizmor rated the same line High |
| actionlint | Reported nothing about missing `permissions`, an unpinned action, or `pull_request_target` |
| actionlint | Skips ShellCheck without failing if `shellcheck` is not installed |
| actionlint with ShellCheck | Reported nothing for `false \| cat` in a step without `pipefail` |
| zizmor | Does not lint shell. Some audits need `GH_TOKEN` |
| zizmor with `--format=sarif` | Exits 0 with High findings. Gate on another format, or on code scanning |
| zizmor with `actions.lock` | Support is experimental |
| act | Ignores `permissions`, `concurrency`, `timeout-minutes`, and `environment`, and has no OIDC. A pass proves nothing about them |

### Exit codes

actionlint returns 1 for findings, and 2 or 3 for its own failure. zizmor returns 11 to 14 by highest severity (informational, low, medium, high), and 1 to 3 for its own failure.

### Worked example

Both files passed the checks below.

`.github/workflows/ci.yml`:

```yaml
name: ci

on:
  pull_request:
  push:
    branches: [main]

permissions: {}

concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.run_id }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    permissions:
      contents: read # checkout
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - name: Check the pull request title
        if: github.event_name == 'pull_request'
        env:
          PR_TITLE: ${{ github.event.pull_request.title }}
        run: ./scripts/ci/check-title.sh "$PR_TITLE"
```

`scripts/ci/check-title.sh`:

```sh
#!/bin/sh
# Fail if a pull request title is longer than 72 characters.
set -eu

title=${1:?usage: check-title.sh TITLE}

if [ "${#title}" -gt 72 ]; then
  printf 'title is %s characters, the limit is 72: %s\n' "${#title}" "$title" >&2
  exit 1
fi
```

```bash
actionlint
zizmor .
pinact run --check
shellcheck -s sh scripts/ci/check-title.sh
./scripts/ci/check-title.sh '$(touch pwned)'   # exits 0 and creates no file
```

It demonstrates no default permissions, one granted scope, a pinned action, no persisted credentials, an untrusted title passed as data, a pull request group that does not cancel `main`, and logic that runs without GitHub. Resolve the SHA again before copying it. Test a real script with Bats, as on `wiki/tier3-working/shell/testing.md`.

## Agent Guidance

### Do

- Run actionlint and zizmor on every workflow change, and report the versions used.
- Install ShellCheck wherever actionlint runs.
- Try `--persona=pedantic` on a new workflow, and use the default persona for the CI gate.
- Read the diff after `zizmor --fix` or `pinact run`.

### Do Not

- Do not treat a clean actionlint run as a security review.
- Do not use `zizmor --fix=all` without reviewing each change.
- Do not claim a workflow works because act passed.

## Checklist

- [ ] actionlint ran with ShellCheck available, and is clean
- [ ] zizmor is clean, or each suppression has a reason
- [ ] The CI gate fails on findings, and does not depend on SARIF exit codes
- [ ] Scripts under `scripts/ci/` have their own tests

## See Also

- wiki/tier1-sources/swebok-v4/ka05-testing.md
- wiki/tier1-sources/swebok-v4/ka13-security.md
- wiki/tier3-working/github-actions/overview.md
- wiki/tier3-working/github-actions/security.md
- wiki/tier3-working/shell/shellcheck.md
- wiki/tier3-working/shell/testing.md
- wiki/tier3-working/checklists/pre-commit.md

## Source

Summaries in `references/github-actions/zizmor.md` and `references/github-actions/tools.md`, captured 2026-12-21. The gaps marked as passed, reported, or exits come from `references/github-actions/local-checks.md`. The worked example is original to this wiki. act was not run.
