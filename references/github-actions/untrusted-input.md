# GitHub Security Lab: untrusted input

> Captured: 2026-12-21 from https://securitylab.github.com/resources/github-actions-untrusted-input/
> © GitHub. Published 2021. Structured summary. Not a reproduction.

Read-only after ingest.

## Untrusted fields

`github.head_ref`, and under `github.event`: `issue.title`, `issue.body`, `pull_request.title`, `pull_request.body`, `comment.body`, `review.body`, `pages.*.page_name`, `commits.*.message`, `commits.*.author.email`, `commits.*.author.name`, `head_commit.message`, `head_commit.author.email`, `head_commit.author.name`, `pull_request.head.ref`, `pull_request.head.label`, `pull_request.head.repo.default_branch`.

## Points

- Branch names cannot contain spaces, but `zzz";echo${IFS}"hello";#` is a valid branch name and an injection. Email addresses can carry backquotes.
- Quoting inside the script does not help, because substitution happens first.
- An action that evaluates its input as a template can be injected through `with:` as well. The example is a lodash template in `gajira-comment`.
- Impact: secrets and the repository token can be read from the runner and sent out.
- Fix: an action input, or an intermediate environment variable.
