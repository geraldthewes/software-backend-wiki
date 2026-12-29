# Local checks

> Run: 2026-12-21, with actionlint 1.7.12, zizmor 1.33.1, pinact 5.0.2, ShellCheck 0.9.0, and Bash.
> These are observations of those versions, not third-party text. No workflow ran on GitHub. act was not run.

Read-only after ingest.

| Input | actionlint | zizmor |
|-------|------------|--------|
| `${{ github.event.pull_request.title }}` in `run:` | reported | `template-injection`, High |
| `${{ github.head_ref }}` in `run:` | reported | `template-injection`, High |
| `${{ inputs.name }}` in `run:`, declared under `workflow_call` | **nothing, exit 0** | `template-injection`, High |
| `pull_request_target` | nothing | `dangerous-triggers`, High |
| No `permissions` | nothing | `excessive-permissions`, Medium |
| `actions/checkout@v7` | nothing | `unpinned-uses`, High |
| Checkout without `persist-credentials: false` | nothing | `artipacked`, Low |
| Unquoted `rm $x` | SC2086, only with ShellCheck available | nothing |
| `false \| cat` in a step without `shell` | nothing | nothing |

- zizmor with High findings exited 14. The same input with `--format=sarif` exited 0.
- `pinact run --check` exited 1 on `actions/checkout@v7`, and printed the SHA and `# v7.0.1`.
- A script of `false | cat` then `echo reached` printed `reached` under `bash -e`, and stopped with 1 under `bash --noprofile --norc -eo pipefail`.
- The worked example on `wiki/tier3-working/github-actions/tooling.md` was extracted from the page. The workflow passed actionlint, zizmor (online), and `pinact run --check`. The script passed ShellCheck. Under dash, BusyBox, and Bash it accepted the title `$(touch pwned)` without creating a file, and rejected a 73-character title.
