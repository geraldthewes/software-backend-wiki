# Pre-Commit / Pre-Push Checklist

> **Tier 3** | Enforces: wiki/tier1-sources/swebok-v4/ka04-construction.md, wiki/tier1-sources/python-peps/pep-008-style.md, wiki/tier1-sources/python-peps/pep-484-type-hints.md, wiki/tier1-sources/swebok-v4/ka13-security.md

## Before Every Commit

### Secrets and Sensitive Data

- [ ] No secrets, API keys, or credentials in staged files (use `git-secrets` or `trufflehog` scan)
- [ ] No `.env` files staged (only `.env.template`)
- [ ] No TODO comments hiding security issues (e.g., `# TODO: add auth`)
- [ ] No hardcoded connection strings, database URLs, or IP addresses

### Code Style (Python)

- [ ] `ruff check .` or `flake8` passes with no errors
- [ ] `ruff format --check .` or `black --check .` — no formatting changes needed
- [ ] `mypy --strict` (or project config) passes with no new errors
- [ ] Import order correct: stdlib → third-party → local (enforced by ruff/isort)
- [ ] No unused imports or variables

### Code Style (Go)

- [ ] `gofmt` / `goimports` applied — `diff <(gofmt -d .) /dev/null` shows no output
- [ ] `go vet ./...` passes
- [ ] `golangci-lint run ./...` passes
- [ ] Names are MixedCaps. No underscore prefix on an unexported global, and no snake_case identifier
- [ ] No column-count gate. A long line was shortened by changing names or structure, not by wrapping to hit 99
- [ ] Errors are checked. `%w` is used only when the caller may use `errors.Is` or `errors.As`. The code does not classify an error by its string
- [ ] `context.Context` is the first parameter and is not stored on a long-lived struct
- [ ] A new goroutine has a way to stop
- [ ] New logging uses `log/slog`. An existing zap or logrus logger was not swapped in an unrelated change
- [ ] No secrets, tokens, or credentials in a log message
- [ ] Keys and other secret material use `crypto/rand`, not `math/rand`
- [ ] Exported names have a doc comment. A deprecation starts with `Deprecated:`

### Code Style (TypeScript and React)

Applies when the change includes TypeScript or React UI. Rules are reconciled in `wiki/tier3-working/typescript-react-frontend/overview.md`. SWEBOK KA4 wins on construction. The WCAG 2.2 Recommendation wins on conformance. Do not invent an AA mandate. Google style musts apply only when the repository is under that guide.

- [ ] Compiler `strict` stays on. It was not loosened. A typescript-eslint `strict` preset was not described as that flag
- [ ] New lint starts from `recommended` or `recommended-type-checked`. The config does not extend `all`. Typed linting sets `parserOptions.projectService`
- [ ] Hooks follow the Rules of React. An effect is not used to derive state or to handle an event that belongs in a handler
- [ ] React Strict Mode's extra effect run is not treated as production behavior
- [ ] Shared state is lifted to the closest common parent. No global store was added because a page exists
- [ ] Untrusted HTML is not assigned to `innerHTML` or `dangerouslySetInnerHTML`. CSP is not weakened for a metric
- [ ] Hiding a control is not the authorization check
- [ ] Native HTML comes before ARIA. A custom widget follows the APG only when the native element cannot express it
- [ ] No column-count gate was added from the Google guide. Google musts were not applied to a repository outside that guide
- [ ] A cited WCAG failure has a number, a short name, a level, and the product's chosen target
- [ ] A field performance claim uses the Web Vitals bands (LCP within 2.5 seconds, INP at or under 200 milliseconds, CLS at or under 0.1, at the 75th percentile). No Lighthouse score was invented
- [ ] Tests, if any, follow the TypeScript and frontend testing overview

### Code Style (Shell)

Applies when the change includes an `sh` or Bash script. Rules are reconciled in `wiki/tier3-working/shell/overview.md`.

- [ ] `shellcheck` passes, with `-s sh` for a `#!/bin/sh` script. Each `disable` states a reason
- [ ] `shfmt -d` shows no diff in the project's format
- [ ] Every expansion is quoted, and operands follow `--`
- [ ] Declaration and command substitution are separate (`local x`, then `x=$(cmd)`)
- [ ] `cd` and each command before a delete or overwrite are checked. `set -e` is not the only check
- [ ] Cleanup is on `EXIT`. Trapped `INT` and `TERM` call `exit`
- [ ] A `#!/bin/sh` script ran under dash or BusyBox, not only Bash

### GitHub Actions

Applies when the change includes a workflow or an action. Rules are reconciled in `wiki/tier3-working/github-actions/overview.md`.

- [ ] `actionlint` passes with ShellCheck installed, and `zizmor` passes. Each suppression states a reason
- [ ] No `${{ }}` in `run:`. Values go through `env:` and are quoted
- [ ] `permissions: {}` at the top, with named scopes per job
- [ ] Every action is in `actions.lock` or pinned to a full SHA
- [ ] Every job has `timeout-minutes`

### Type Safety

- [ ] All new public functions/methods have type hints (Python) or explicit types (Go)
- [ ] No new `Any` types without a justification comment
- [ ] No new `interface{}` without justification (Go) — use generics or specific types
- [ ] No `cast()` calls that mask real type errors

### Python Logging

- [ ] No `print()` calls used for operational or diagnostic logging (use `logger.*` instead)
- [ ] Every module defines `logger = logging.getLogger(__name__)` at module level
- [ ] Library packages add only `NullHandler()` to their root logger — no `StreamHandler`
- [ ] No sensitive data (passwords, tokens, PII) in any log message or format string
- [ ] `logger.exception()` used inside `except` blocks (not `logger.error` + manual traceback)
- [ ] `dictConfig`/`basicConfig` called once at startup with `disable_existing_loggers: False`

### Security (pyscg / OWASP)

- [ ] No new hardcoded configuration values — use environment variables
- [ ] No new bare `except:` or `except Exception: pass`
- [ ] No `shell=True` with any user-controlled input
- [ ] No `pickle.loads()`, `eval()`, or `exec()` on untrusted data
- [ ] No new string-formatted SQL — all queries use parameterized form

## Before Every Push / PR

### Testing

- [ ] `pytest` / `go test ./...` passes locally
- [ ] No new public functions without unit tests
- [ ] Error paths explicitly tested (not just the happy path)
- [ ] `go test -race ./...` passes (Go projects)
- [ ] `pip-audit` (Python) or `govulncheck ./...` (Go) passes — no known vulnerabilities

### Self-Review

- [ ] Code review checklist self-applied (wiki/tier3-working/checklists/code-review.md)
- [ ] Invariant scan from the review method applied (wiki/tier2-core/code-review-method/overview.md)
- [ ] Security review checklist applied for any auth, data handling, or external-call changes
- [ ] Design review checklist applied for any new components or services
- [ ] Commit messages describe why, not just what

## See Also

- wiki/tier3-working/checklists/code-review.md
- wiki/tier2-core/code-review-method/overview.md
- wiki/tier3-working/checklists/security-review.md
- wiki/tier1-sources/python-peps/pep-008-style.md
- wiki/tier1-sources/python-peps/pep-484-type-hints.md
- wiki/tier3-working/golang/toolchain.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/shell/overview.md
- wiki/tier3-working/github-actions/overview.md
- wiki/tier3-working/python/logging.md
- wiki/tier3-working/observability/structured-logging.md

## Source

OpenSSF Pyscg secure coding standard. PEP 8, PEP 484. OWASP Top 10. SWEBOK V4, KA13 Security. Go production checks summarize `references/golang-production/`. TypeScript and React checks summarize `references/typescript-react-frontend/`. Shell checks summarize `references/shell/`. GitHub Actions checks summarize `references/github-actions/`.
