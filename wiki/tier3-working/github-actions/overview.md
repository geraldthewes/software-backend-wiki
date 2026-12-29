# GitHub Actions (Tier 3)

> **Tier 3** | Source: field notes, third-party sources, and local checks in `references/github-actions/` | Authority: working | Derives From: SWEBOK KA6, KA8, KA13, OWASP A01, A03, A08

## Summary

This page is the working guide for writing and reviewing GitHub Actions workflows. It reconciles the repository owner's field notes with GitHub Docs, the GitHub Security Lab, OpenSSF Scorecard, and the documentation of zizmor, actionlint, pinact, and act, all captured on 2026-12-21.

A workflow is code that runs with credentials. Its usual faults are untrusted text pasted into a script, more permission than a job needs, dependencies that can change underneath it, and logic that can be tested only by pushing. Keep the YAML thin, put logic in tested scripts, start from no permissions, and lock every action.

SWEBOK KA13 and OWASP win on security. `wiki/tier3-working/shell/overview.md` governs the shell inside a step.

## Key Concepts

### Source map

| Page | Read it for |
|------|-------------|
| `wiki/tier3-working/github-actions/security.md` | Injection, privileged triggers, permissions, dependency locking, secrets, runners |
| `wiki/tier3-working/github-actions/tooling.md` | actionlint, zizmor, pinact, act, what each one misses, a worked example |

### Behavior that surprises

| Setting | Behavior |
|---------|----------|
| `timeout-minutes` | A job defaults to 360 minutes |
| `permissions` | Setting any scope sets every unlisted scope to `none`. `{}` sets all to `none` |
| `run:` with no `shell` | `bash -e`, **without `pipefail`**. `shell: bash` adds `pipefail` |
| `concurrency` | One run may wait. A newer one replaces it, even without `cancel-in-progress` |
| Concurrency group name | Shared by the whole repository. Include `github.workflow` |

### Authority resolution

| Conflict | Winner | Rule an agent applies |
|----------|--------|-----------------------|
| The field notes pin actions by SHA. GitHub Docs say a lockfile supersedes that | GitHub Docs | Use `actions.lock` where the repository has adopted it. Otherwise pin full SHAs. Reusable workflow calls need a SHA in both cases. Adopting a lockfile is the owner's decision |
| The field notes pin third-party actions. zizmor's default also requires a SHA for `actions/*` | zizmor | Pin all of them |
| The field notes say `pull_request_target` and `workflow_run` run with write tokens and secrets. GitHub Docs say they *can* | Both | Treat them as privileged. An explicit `permissions` block limits the token, and does not limit secrets |
| The field notes locate the persisted token in `.git/config` | The checkout README | True before v6. From v6 it is under `$RUNNER_TEMP`, where later steps can still read it. Set `persist-credentials: false` in both cases |
| The field notes start from `permissions: {}`. Scorecard suggests `contents: read` | The field notes | `{}` is stricter. Grant `contents: read` on each job that checks out |
| The field notes group `concurrency` by ref | Local reasoning | If the workflow also runs on `push` to `main`, that cancels runs on `main`. Use the pull request number, and fall back to `github.run_id` |
| The field notes never cancel a running deployment. GitHub Docs state no such rule | The field notes | A cancelled deployment can stop halfway. Use `queue: max` when every deployment must run |
| The field notes say actionlint runs ShellCheck automatically | The actionlint docs | Only if `shellcheck` is installed. Confirm it is |

## Agent Guidance

### Do

- Keep triggers, matrix, permissions, and caching in YAML. Put branching or parsing in `scripts/ci/`, with tests.
- Set `timeout-minutes` on every job, a little above its normal duration.
- Set `shell: bash` for a step with a pipeline whose first command can fail. See the shell pages for `grep -q` and `head`.
- Set `concurrency` with `cancel-in-progress: true` on pull request workflows:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.run_id }}
  cancel-in-progress: true
```

- Extract a reusable workflow or composite action when a second repository copies the same setup.
- Look up the current release of an action before adding it, and match the pinning style already in the repository.

### Do Not

- Do not set `cancel-in-progress: true` on a deployment.
- Do not put a long Bash or Python program in `run:`.
- Do not debug logic by pushing commits when a script can run locally.
- Do not adopt a lockfile, change repository policy, or add an environment without asking the owner.

## Checklist

- [ ] The security page's checklist is applied
- [ ] Every job has `timeout-minutes`
- [ ] Pull request runs cancel stale runs. Runs on `main` and deployments are not cancelled
- [ ] A pipeline that can fail has `shell: bash`
- [ ] Non-trivial logic is in a script with tests
- [ ] actionlint, with ShellCheck installed, and zizmor pass

## See Also

- wiki/tier1-sources/swebok-v4/ka06-operations.md
- wiki/tier1-sources/swebok-v4/ka08-config-management.md
- wiki/tier1-sources/swebok-v4/ka13-security.md
- wiki/tier1-sources/owasp/a08-software-integrity-failures.md
- wiki/tier2-core/engineering-playbook/source-control.md
- wiki/tier3-working/github-actions/security.md
- wiki/tier3-working/github-actions/tooling.md
- wiki/tier3-working/shell/overview.md
- wiki/tier3-working/checklists/code-review.md

## Source

`references/github-actions/field-notes.md` (verbatim), the summaries in `references/github-actions/`, and `references/github-actions/local-checks.md`, captured 2026-12-21. Provenance and unread sections are in `references/github-actions/SOURCE.txt`. The concurrency group expression is original to this wiki.
