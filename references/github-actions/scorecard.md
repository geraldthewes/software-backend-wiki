# OpenSSF Scorecard: workflow checks

> Captured: 2026-12-21 from https://github.com/ossf/scorecard/blob/main/docs/checks.md
> OpenSSF, Apache-2.0. Structured summary of three checks. Not a reproduction.

Read-only after ingest.

| Check | Risk | Rule |
|-------|------|------|
| Dangerous-Workflow | Critical | No untrusted checkout under `pull_request_target` or `workflow_run`. No untrusted context in a script |
| Token-Permissions | High | Read-only at top level (`read-all` or `contents: read`). Write scopes per job |
| Pinned-Dependencies | Medium | Dependencies pinned by hash in workflows, Dockerfiles, and shell scripts |

A stolen write token lets an attacker push code. A mutable reference lets a compromised upstream reach the build.
