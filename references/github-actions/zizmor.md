# zizmor

> Captured: 2026-12-21 from https://docs.zizmor.sh/audits/ and https://docs.zizmor.sh/usage/
> zizmor project, MIT. Structured summary. Not a reproduction.
> About a third of the audits page and most of the usage page were read as original text. The other audit meanings come from an extracted summary.

Read-only after ingest.

## Audits most relevant to review

| Audit | Finds |
|-------|-------|
| `template-injection` | `${{ }}` expanded into code |
| `dangerous-triggers` | `pull_request_target`, `workflow_run`, `issue_comment` |
| `dangerous-checkout` | `allow-unsafe-pr-checkout: true` |
| `excessive-permissions` | Broad or default permissions |
| `unpinned-uses` | Refs not pinned to the required level, SHA by default |
| `unpinned-images` | Container images without a digest |
| `impostor-commit` | A pinned commit that exists only in a fork |
| `ref-version-mismatch` | A version comment that does not match the SHA |
| `known-vulnerable-actions` | Actions with advisories |
| `artipacked` | Checkout credentials left on disk |
| `cache-poisoning` | Caches used in release workflows |
| `github-env` | Writes to `GITHUB_ENV` or `GITHUB_PATH` under risky triggers |
| `bot-conditions` | Spoofable `github.actor` checks |
| `secrets-inherit`, `overprovisioned-secrets` | More secrets passed than needed |
| `secrets-outside-env` | Secrets used outside a protected environment |
| `self-hosted-runner` | Self-hosted runners. Auditor persona only |
| `use-trusted-publishing` | Stored tokens where OIDC publishing exists |

43 audits were listed in total.

## Usage

- Input: a file, a directory, `owner/repo`, or `-`.
- Offline without a token or with `--offline`. Some audits need `GH_TOKEN`.
- Personas: regular (default), `--persona=pedantic`, `--persona=auditor`.
- `--fix` applies safe fixes in place. `--fix=all` includes unsafe ones, which need review.
- Suppress with `# zizmor: ignore[rule]` or `zizmor.yml`.
- Exit: 0 clean, 1 error, 2 bad arguments, 3 no inputs, 11 to 14 by highest severity. **SARIF output does not use 11 to 14.**
- `--format=github` annotations show only the first 10 findings per step.
- Lockfile support is experimental, from 1.32.0.
- `artipacked`: `actions/checkout` below v6.0.0 stores the token in `.git/config`. From v6.0.0 it is under `$RUNNER_TEMP`, and the finding is less severe.
