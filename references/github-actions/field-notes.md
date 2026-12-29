# GitHub Actions field notes

> Supplied by the repository owner on 2026-12-21. Verbatim below the line. The notes name no author.
> Read-only after ingest. Corrections are in `wiki/tier3-working/github-actions/overview.md`.

---

Yes. GitHub Actions has the same two failure modes as shell scripts—subtle quoting/injection bugs and hard-to-test glue code—plus supply-chain and permission pitfalls specific to CI.

**Writing maintainable workflows and scripts**
- **Keep YAML thin.** Use the workflow for triggers, matrix, permissions, and caching, and move any non-trivial logic into checked-in scripts (e.g., `scripts/ci/`). That lets you run, lint, and unit-test the logic locally instead of debugging by pushing commits.
- **Set explicit `timeout-minutes` on every job.** The default is 6 hours, so a hung step quietly burns runner minutes.
- **Add `concurrency` to PR workflows.** Group by workflow and ref with `cancel-in-progress: true` so a new push cancels the stale run (never cancel-in-progress on deploy workflows).
- **Use `actions/checkout` with `persist-credentials: false`** unless the job actually needs to push, so a compromised step can't reuse the token from `.git/config`.
- **Prefer reusable workflows or composite actions** once you copy the same setup across repos, rather than duplicating YAML.

**Security (where most real bugs live)**
- **Default to zero permissions.** Put `permissions: {}` at the top of the workflow and grant only the exact scopes each job needs (`contents: read`, `pull-requests: write`, etc.).
- **Never interpolate untrusted `${{ ... }}` expressions inside `run:` blocks.** Values like `github.event.pull_request.title`, `head_ref`, or comment bodies are attacker-controlled and expanded before the shell runs, which is direct command injection. Pass them through `env:` and reference `"$VAR"` in shell instead.
- **Pin third-party actions to full 40-char commit SHAs** (with a `# v4.2.0` comment for readability) and let Renovate or Dependabot update them. Mutable tags like `@v4` can be moved to malicious commits.
- **Treat `pull_request_target` and `workflow_run` as dangerous.** They run with write tokens and secrets; never check out and execute untrusted PR code inside them.
- **Use OIDC for cloud auth** instead of long-lived static secrets whenever the target supports it, and gate deployments with GitHub Environments and required reviewers.

**Linting and testing**
- **Static analysis:** [actionlint](https://github.com/rhysd/actionlint) validates workflow syntax, expressions, runner labels, and automatically runs `shellcheck` over inline `run:` blocks.
- **Security auditing:** [zizmor](https://docs.zizmor.sh/) is the best dedicated static analyzer for GitHub Actions security issues (template injection, over-broad permissions, unpinned actions, dangerous triggers, artifact poisoning).
- **SHA pinning:** [pinact](https://github.com/suzuki-shunsuke/pinact) automatically rewrites action tags to pinned SHAs with version comments.
- **Local runs:** [act](https://github.com/nektos/act) runs workflows locally in Docker—handy for smoke-testing wiring, though keeping logic in standalone scripts is usually faster and more reliable.

**Code review checklist**
- Top-level `permissions: {}` set, with minimal per-job grants?
- Any `${{ github.event.* }}` or `${{ inputs.* }}` interpolated directly into `run:` instead of `env:`?
- All third-party actions pinned to full commit SHAs?
- `pull_request_target` or `workflow_run` used safely (no untrusted code execution with privileged tokens)?
- `timeout-minutes` and `concurrency` configured appropriately?
- Do `actionlint` and `zizmor` pass cleanly?
- Is complex inline bash/Python better off in a tested script under `scripts/`?

**Good references**
Here are the strongest guides and rule catalogs to bookmark or feed into a review catalog:
- [GitHub Docs: Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use), official hardening guide covering tokens, OIDC, pinning, and untrusted input
- [GitHub Security Lab: Untrusted input in Actions](https://securitylab.github.com/resources/github-actions-untrusted-input/), deep dive on script injection and `pull_request_target` pitfalls
- [zizmor documentation](https://docs.zizmor.sh/), clear catalog of Actions security audits with concrete bad/good examples
- [actionlint](https://github.com/rhysd/actionlint), static linter that integrates `shellcheck` for inline workflow scripts
- [OpenSSF Scorecard checks](https://github.com/ossf/scorecard/blob/main/docs/checks.md), explains the rationale behind pinned dependencies, token permissions, and dangerous workflow checks
