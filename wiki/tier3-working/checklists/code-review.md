# Code Review Checklist

> **Tier 3** | Enforces: wiki/tier1-sources/swebok-v4/ka04-construction.md, wiki/tier1-sources/swebok-v4/ka12-quality.md, wiki/tier1-sources/python-peps/pep-008-style.md, wiki/tier1-sources/python-peps/pep-484-type-hints.md, wiki/tier2-core/solid-principles/overview.md, wiki/tier2-core/code-review-method/overview.md

Scan invariants first (Correctness > Performance > Complexity > Style). Style findings never block a merge that fails an invariant. Method: wiki/tier2-core/code-review-method/overview.md. Triggers: wiki/tier2-core/code-review-method/triggers.md.

## Invariants and precedence (Linus review method)

- [ ] No fatal abort (`panic`, `sys.exit`, `os.Exit`, `assert` as control flow) on a recoverable, user-reachable condition
- [ ] No public API / ABI / CLI / schema change without a deprecation or versioned migration path
- [ ] New endpoints or exported functions run the same authz and validation as existing paths
- [ ] Every resource (lock, file, connection) is released on all error paths; no cleanup-while-held
- [ ] Copies, format strings, and indexes are bounded; no untrusted data used as a format string
- [ ] Error-return convention is consistent inside the module; no mixed `None` / `-1` / exception / errno contracts
- [ ] Shared mutable state uses atomic/happens-before semantics; lock order is consistent; no read-to-write lock upgrade
- [ ] Special-case branches have a data-structure justification — not a one-off `if is_head`
- [ ] No new abstraction used only once; no copy-paste of a non-trivial algorithm
- [ ] Commit message explains *why*; comments match the code they annotate
- [ ] Every non-approval finding is [REASON] → [ACT] with a named principle and a suggested fix
- [ ] Findings are technically direct; no personal attacks (ACM/IEEE Principle 7)

## Correctness

- [ ] Logic handles all edge cases: `None`, empty collections, zero, max values, negative numbers
- [ ] Error paths tested and return or raise something meaningful
- [ ] No silent exception swallowing — bare `except: pass` or `except Exception: pass` without logging
- [ ] Recursive functions have a base case and respect Python's recursion limit (default 1000)
- [ ] Off-by-one errors checked in loops, slices, and pagination
- [ ] Concurrent code: no race conditions; proper synchronization via mutex, channel, or atomic
- [ ] All return values from fallible functions are checked (Go: no `_` discarding errors)

## Style (PEP 8 / PEP 484 / Effective Go)

- [ ] Type hints present on all public function signatures (Python)
- [ ] `snake_case` for Python functions/variables; `PascalCase` for classes; `camelCase` for Go unexported names; `PascalCase` for Go exported names
- [ ] No line exceeds 79 characters (Python) or `gofmt`-compliant (Go)
- [ ] Import order correct (stdlib → third-party → local for Python)
- [ ] No unused imports or variables
- [ ] No commented-out code without an explanation comment

## TypeScript and React

Standard: `wiki/tier3-working/typescript-react-frontend/overview.md`. Apply when the change includes TypeScript or React UI. KA4, OWASP, and the WCAG 2.2 Recommendation win. Tests stay on `wiki/tier3-working/typescript-frontend-testing/overview.md`.

- [ ] Compiler `strict` was not loosened, and it was not confused with a typescript-eslint `strict` preset
- [ ] Render stays pure. Derived state and click handlers are not in an effect
- [ ] Controls are native elements with accessible names. ARIA was not added to restyle a native control
- [ ] Untrusted HTML and CSP were left intact
- [ ] Google TypeScript musts were applied only to a repository under that guide

## Shell Scripts

Standard: `wiki/tier3-working/shell/overview.md`. Lookup table: `wiki/tier3-working/shell/bash-pitfalls.md`. Apply when the change includes a shell script.

- [ ] No untrusted data in `eval`, `sh -c "...$var..."`, a `printf` format, or arithmetic. `"$@"` is used, not `$*`
- [ ] No status is swallowed by a pipeline, `local x=$(...)`, `export x=$(...)`, or an unchecked `cd`
- [ ] No token is a command argument, and `set -x` does not cover a secret
- [ ] Non-POSIX flags (`sed -i`, `grep -P`, `date -d`, `readlink -f`) were tested on every target system
- [ ] Temporary files come from `mktemp`, are removed on error and on a signal, and a second run is safe
- [ ] The script should still be a shell script. Over 100 lines or structured data means Python or Go was considered

## GitHub Actions Workflows

Standard: `wiki/tier3-working/github-actions/overview.md`. Security rules: `wiki/tier3-working/github-actions/security.md`. Apply when the change includes a workflow or an action.

- [ ] No `${{ }}` in `run:` or a `github-script` body, including `inputs.*`, which actionlint does not report
- [ ] `pull_request_target`, `workflow_run`, and `issue_comment` never run untrusted code or trust its artifacts
- [ ] Permissions start from `{}`, and every action is locked or pinned to a full SHA
- [ ] Every job has `timeout-minutes`. Stale pull request runs are cancelled, and deployments are not
- [ ] Non-trivial logic is in a tested script, not inline

## Design (SOLID)

- [ ] Each class/function has a single, clearly stated responsibility (SRP)
- [ ] Dependencies injected via constructor or parameter — not instantiated inside logic (DIP)
- [ ] No `isinstance()` chains that replace polymorphism — use Protocol/interface dispatch (OCP violation)
- [ ] Interfaces / Protocols are small and focused — no more than 5 methods (ISP)
- [ ] Subtypes do not break the parent contract — no `NotImplementedError` for inherited methods (LSP)
- [ ] Cyclomatic complexity ≤ 10 per function (count branches: `if`, `for`, `while`, `except`, `and`, `or`)
- [ ] New abstractions have clear names that explain their purpose without requiring the reader to inspect the implementation

## Security (OWASP / ka13)

- [ ] No hardcoded secrets, credentials, API keys, or private URLs
- [ ] All SQL uses parameterized queries — no string formatting or f-string interpolation in SQL
- [ ] No `shell=True` with any user-derived input (command injection)
- [ ] No `pickle.loads()`, `eval()`, or `exec()` on untrusted external input
- [ ] Log statements free of PII, passwords, session tokens, and API keys
- [ ] All inputs from external sources validated at the system boundary (not assumed safe inside)
- [ ] File paths from user input validated before use (path traversal)

## Testing

- [ ] All public functions have at least one unit test
- [ ] Error paths explicitly tested — not only the happy path
- [ ] Property-based tests used for data transformation, encoding, and parsing logic
- [ ] Tests have descriptive names: `test_raises_ValueError_when_email_is_empty`
- [ ] No test makes real network calls without `@pytest.mark.integration` or equivalent marker
- [ ] Test doubles (fakes, mocks) are at the right level — mock the I/O boundary, not the business logic

## Google engineering practices (code health)

Standard: wiki/tier2-core/google-eng-practices/review-standard.md. Lookup list: wiki/tier2-core/google-eng-practices/what-to-look-for.md. Read order: wiki/tier2-core/google-eng-practices/navigating-a-cl.md.

- [ ] The change definitely improves code health, or it was rejected for worsening it (emergency exception only)
- [ ] Polish that is not required is labeled `Nit:`, `Optional:`/`Consider:`, or `FYI:` and does not block
- [ ] Design was judged before a line-by-line pass; a wrong direction was rejected with an alternative
- [ ] Functionality, complexity (including over-engineering), tests, naming, comments, style, and docs were each considered
- [ ] Tests for the new behavior are in this change unless it is an emergency
- [ ] Every assigned human-written line was understood in file and system context
- [ ] Style-guide violations block; personal style preferences do not
- [ ] Major reformats and renames are not mixed with the functional change
- [ ] Comments discuss the code, explain why, and do not attack the author
- [ ] A change too large to review was sent back to be split
- [ ] Partial review scope is written on the change

## Review conduct (good to better)

Standard: wiki/tier2-core/code-review-good-to-better/overview.md. The approval bar stays in the Google section above. A follow-up change does not carry a health regression.

- [ ] Title, description, and the reason for the change were read before the diff
- [ ] Open questions that could change the verdict are resolved or still blocking; other comments are marked non-blocking
- [ ] Approval or a change request is stated in words
- [ ] Nits use `nit:` and do not block; a nit that keeps recurring is handed to a linter or a written standard
- [ ] A long thread, or a first pass with many comments, moved to a conversation and the outcome was recorded on the change
- [ ] A new joiner got explanation and pointers to the guides, on the same bar as every other author
- [ ] Cross-time-zone review used overlap hours; a dependency that keeps crossing zones was raised as a design question
- [ ] Urgent work was reviewed faster; it was not merged with no review unless the emergency rule applies

## Documentation

- [ ] Complex logic has inline comments explaining WHY a decision was made, not just WHAT the code does
- [ ] Public APIs and non-obvious functions have docstrings
- [ ] README updated if setup steps, configuration, or visible behavior changed
- [ ] Breaking API changes documented in CHANGELOG or migration guide

## See Also

- wiki/tier2-core/google-eng-practices/overview.md
- wiki/tier2-core/google-eng-practices/review-standard.md
- wiki/tier2-core/google-eng-practices/what-to-look-for.md
- wiki/tier2-core/code-review-method/overview.md
- wiki/tier2-core/code-review-good-to-better/overview.md
- wiki/tier2-core/code-review-method/triggers.md
- wiki/tier3-working/checklists/security-review.md
- wiki/tier3-working/checklists/testing-review.md
- wiki/tier3-working/code-review-guidelines/overview.md
- wiki/tier1-sources/swebok-v4/ka12-quality.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/shell/overview.md
- wiki/tier3-working/github-actions/overview.md
- wiki/tier2-core/solid-principles/overview.md

## Source

SWEBOK V4, KA4 (Construction), KA12 (Quality). PEP 8, PEP 484. OWASP Top 10. Effective Go. "Clean Code" (Martin, 2008). Linus Torvalds review method: wiki/tier2-core/code-review-method/overview.md (Mte90/linus-torvalds-skill, CC0). Google engineering practices: wiki/tier2-core/google-eng-practices/overview.md (google/eng-practices, CC BY 3.0). Good-to-better conduct: wiki/tier2-core/code-review-good-to-better/overview.md (Gergely Orosz, Stack Overflow Blog, 2019-09-30). TypeScript and React checks summarize `references/typescript-react-frontend/`. Shell checks summarize `references/shell/`. GitHub Actions checks summarize `references/github-actions/`.
