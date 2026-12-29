# Wiki Change Log

Append-only record of all ingest, creation, and update events. Never edit or delete existing rows.

## Format

```
| Date | Action | File(s) | Source | Agent | Notes |
```

**Actions**: `INGEST` (raw source added), `CREATE` (new wiki page), `UPDATE` (existing page materially changed), `DELETE` (page removed — requires human approval for Tier 1)

---

## Log

| Date | Action | File | Source | Agent | Notes |
|------|--------|------|--------|-------|-------|
| 2026-04-14 | INGEST | references/Software Development Best Practices for Agent.md | — | human | Initial research document; primary synthesis source for all wiki pages |
| 2026-04-14 | CREATE | AGENTS.md | references/Software Development Best Practices for Agent.md | claude-sonnet-4-6 | Wiki protocol and navigation schema |
| 2026-04-14 | CREATE | index.md | — | claude-sonnet-4-6 | Master catalog stub |
| 2026-04-14 | CREATE | log.md | — | claude-sonnet-4-6 | This file |
| 2026-04-14 | CREATE | KNOWLEDGE_GRAPH.md | — | claude-sonnet-4-6 | Entity relationship map stub |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/overview.md | SWEBOK V4, IEEE Computer Society 2024 | claude-sonnet-4-6 | SWEBOK orientation page |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka01-requirements.md | SWEBOK V4 KA1 | claude-sonnet-4-6 | Software Requirements knowledge area |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka02-architecture.md | SWEBOK V4 KA2 | claude-sonnet-4-6 | Software Architecture knowledge area (new in V4) |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka03-design.md | SWEBOK V4 KA3 | claude-sonnet-4-6 | Software Design knowledge area |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka04-construction.md | SWEBOK V4 KA4 | claude-sonnet-4-6 | Software Construction knowledge area |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka05-testing.md | SWEBOK V4 KA5 | claude-sonnet-4-6 | Software Testing knowledge area — deepest page |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka06-operations.md | SWEBOK V4 KA6 | claude-sonnet-4-6 | Software Engineering Operations (new in V4) |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka07-maintenance.md | SWEBOK V4 KA7 | claude-sonnet-4-6 | Software Maintenance |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka08-config-management.md | SWEBOK V4 KA8 | claude-sonnet-4-6 | Software Configuration Management |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka09-engineering-management.md | SWEBOK V4 KA9 | claude-sonnet-4-6 | Software Engineering Management |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka10-process.md | SWEBOK V4 KA10 | claude-sonnet-4-6 | Software Engineering Process |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka11-models-methods.md | SWEBOK V4 KA11 | claude-sonnet-4-6 | Software Engineering Models and Methods |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka12-quality.md | SWEBOK V4 KA12 | claude-sonnet-4-6 | Software Quality |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka13-security.md | SWEBOK V4 KA13 | claude-sonnet-4-6 | Software Security and Privacy (new in V4) — deepest page |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka14-professional-practice.md | SWEBOK V4 KA14 | claude-sonnet-4-6 | Software Engineering Professional Practice |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka15-economics.md | SWEBOK V4 KA15 | claude-sonnet-4-6 | Software Engineering Economics |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka16-computing-foundations.md | SWEBOK V4 KA16 | claude-sonnet-4-6 | Computing Foundations |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka17-mathematical-foundations.md | SWEBOK V4 KA17 | claude-sonnet-4-6 | Mathematical Foundations |
| 2026-04-14 | CREATE | wiki/tier1-sources/swebok-v4/ka18-engineering-foundations.md | SWEBOK V4 KA18 | claude-sonnet-4-6 | Engineering Foundations |
| 2026-04-14 | CREATE | wiki/tier1-sources/owasp/top10-2021-overview.md | OWASP Top 10:2021 | claude-sonnet-4-6 | OWASP overview page |
| 2026-04-14 | CREATE | wiki/tier1-sources/owasp/a01-broken-access-control.md | OWASP A01:2021 | claude-sonnet-4-6 | Broken Access Control |
| 2026-04-14 | CREATE | wiki/tier1-sources/owasp/a02-cryptographic-failures.md | OWASP A02:2021 | claude-sonnet-4-6 | Cryptographic Failures |
| 2026-04-14 | CREATE | wiki/tier1-sources/owasp/a03-injection.md | OWASP A03:2021 | claude-sonnet-4-6 | Injection |
| 2026-04-14 | CREATE | wiki/tier1-sources/owasp/a04-insecure-design.md | OWASP A04:2021 | claude-sonnet-4-6 | Insecure Design |
| 2026-04-14 | CREATE | wiki/tier1-sources/owasp/a05-security-misconfiguration.md | OWASP A05:2021 | claude-sonnet-4-6 | Security Misconfiguration |
| 2026-04-14 | CREATE | wiki/tier1-sources/owasp/a06-vulnerable-components.md | OWASP A06:2021 | claude-sonnet-4-6 | Vulnerable and Outdated Components |
| 2026-04-14 | CREATE | wiki/tier1-sources/owasp/a07-auth-failures.md | OWASP A07:2021 | claude-sonnet-4-6 | Identification and Authentication Failures |
| 2026-04-14 | CREATE | wiki/tier1-sources/owasp/a08-software-integrity-failures.md | OWASP A08:2021 | claude-sonnet-4-6 | Software and Data Integrity Failures |
| 2026-04-14 | CREATE | wiki/tier1-sources/owasp/a09-logging-monitoring.md | OWASP A09:2021 | claude-sonnet-4-6 | Security Logging and Monitoring Failures |
| 2026-04-14 | CREATE | wiki/tier1-sources/owasp/a10-ssrf.md | OWASP A10:2021 | claude-sonnet-4-6 | Server Side Request Forgery |
| 2026-04-14 | CREATE | wiki/tier1-sources/python-peps/overview.md | python.org/dev/peps | claude-sonnet-4-6 | PEP index page |
| 2026-04-14 | CREATE | wiki/tier1-sources/python-peps/pep-008-style.md | PEP 8 | claude-sonnet-4-6 | Python style guide |
| 2026-04-14 | CREATE | wiki/tier1-sources/python-peps/pep-020-zen.md | PEP 20 | claude-sonnet-4-6 | Zen of Python |
| 2026-04-14 | CREATE | wiki/tier1-sources/python-peps/pep-484-type-hints.md | PEP 484 | claude-sonnet-4-6 | Type hints |
| 2026-04-14 | CREATE | wiki/tier1-sources/python-peps/pep-443-singledispatch.md | PEP 443 | claude-sonnet-4-6 | Single-dispatch generic functions |
| 2026-04-14 | CREATE | wiki/tier1-sources/acm-ieee-ethics/code-of-ethics.md | ACM/IEEE-CS Software Engineering Code of Ethics | claude-sonnet-4-6 | Professional ethics for software engineers |
| 2026-04-14 | CREATE | wiki/tier2-core/solid-principles/overview.md | Robert C. Martin / SWEBOK KA3 | claude-sonnet-4-6 | SOLID overview |
| 2026-04-14 | CREATE | wiki/tier2-core/solid-principles/srp.md | SOLID-S | claude-sonnet-4-6 | Single Responsibility Principle |
| 2026-04-14 | CREATE | wiki/tier2-core/solid-principles/ocp.md | SOLID-O | claude-sonnet-4-6 | Open/Closed Principle |
| 2026-04-14 | CREATE | wiki/tier2-core/solid-principles/lsp.md | SOLID-L | claude-sonnet-4-6 | Liskov Substitution Principle |
| 2026-04-14 | CREATE | wiki/tier2-core/solid-principles/isp.md | SOLID-I | claude-sonnet-4-6 | Interface Segregation Principle |
| 2026-04-14 | CREATE | wiki/tier2-core/solid-principles/dip.md | SOLID-D | claude-sonnet-4-6 | Dependency Inversion Principle |
| 2026-04-14 | CREATE | wiki/tier2-core/twelve-factor-app/overview.md | 12factor.net | claude-sonnet-4-6 | 12-Factor methodology overview |
| 2026-04-14 | CREATE | wiki/tier2-core/twelve-factor-app/factors.md | 12factor.net | claude-sonnet-4-6 | All 12 factors detailed |
| 2026-04-14 | CREATE | wiki/tier2-core/distributed-systems/overview.md | various | claude-sonnet-4-6 | Distributed systems overview |
| 2026-04-14 | CREATE | wiki/tier2-core/distributed-systems/cap-pacelc.md | CAP/PACELC theorems | claude-sonnet-4-6 | CAP and PACELC theorems |
| 2026-04-14 | CREATE | wiki/tier2-core/distributed-systems/fallacies.md | Peter Deutsch 1994 | claude-sonnet-4-6 | 8 Fallacies of Distributed Computing |
| 2026-04-14 | CREATE | wiki/tier2-core/distributed-systems/resilience-patterns.md | various | claude-sonnet-4-6 | Retry, circuit breaker, bulkhead, timeout patterns |
| 2026-04-14 | CREATE | wiki/tier2-core/testing-strategies/overview.md | SWEBOK KA5 | claude-sonnet-4-6 | Testing strategies overview |
| 2026-04-14 | CREATE | wiki/tier2-core/testing-strategies/test-pyramid.md | Mike Cohn | claude-sonnet-4-6 | Test pyramid |
| 2026-04-14 | CREATE | wiki/tier2-core/testing-strategies/property-based-testing.md | Hypothesis library | claude-sonnet-4-6 | Property-based testing |
| 2026-04-14 | CREATE | wiki/tier2-core/testing-strategies/mutation-testing.md | mutmut tool | claude-sonnet-4-6 | Mutation testing |
| 2026-04-14 | CREATE | wiki/tier2-core/design-patterns/overview.md | GoF 1994 | claude-sonnet-4-6 | Design patterns overview |
| 2026-04-14 | CREATE | wiki/tier2-core/design-patterns/creational.md | GoF 1994 | claude-sonnet-4-6 | Creational patterns |
| 2026-04-14 | CREATE | wiki/tier2-core/design-patterns/structural.md | GoF 1994 | claude-sonnet-4-6 | Structural patterns |
| 2026-04-14 | CREATE | wiki/tier2-core/design-patterns/behavioral.md | GoF 1994 | claude-sonnet-4-6 | Behavioral patterns |
| 2026-04-14 | CREATE | wiki/tier2-core/security-practices/overview.md | SWEBOK KA13 + Pyscg | claude-sonnet-4-6 | Security practices overview |
| 2026-04-14 | CREATE | wiki/tier2-core/security-practices/python-pyscg.md | Python Secure Coding Guidelines | claude-sonnet-4-6 | Pyscg rules |
| 2026-04-14 | CREATE | wiki/tier2-core/security-practices/threat-modeling.md | STRIDE model | claude-sonnet-4-6 | Threat modeling with STRIDE |
| 2026-04-14 | CREATE | wiki/tier2-core/security-practices/zero-trust.md | NIST SP 800-207 | claude-sonnet-4-6 | Zero Trust architecture |
| 2026-04-14 | CREATE | wiki/tier3-working/python/overview.md | PEP 8/20/484 + references doc | claude-sonnet-4-6 | Python best practices index |
| 2026-04-14 | CREATE | wiki/tier3-working/python/idioms.md | Pythonic patterns | claude-sonnet-4-6 | Python idioms and anti-patterns |
| 2026-04-14 | CREATE | wiki/tier3-working/python/type-system.md | PEP 484 + typing module | claude-sonnet-4-6 | Python type system guide |
| 2026-04-14 | CREATE | wiki/tier3-working/python/functional-core.md | Gary Bernhardt | claude-sonnet-4-6 | Functional core / imperative shell |
| 2026-04-14 | CREATE | wiki/tier3-working/python/async-patterns.md | asyncio | claude-sonnet-4-6 | Python async patterns |
| 2026-04-14 | CREATE | wiki/tier3-working/golang/overview.md | Effective Go | claude-sonnet-4-6 | Go best practices index |
| 2026-04-14 | CREATE | wiki/tier3-working/golang/idioms.md | Effective Go | claude-sonnet-4-6 | Go idioms and error handling |
| 2026-04-14 | CREATE | wiki/tier3-working/golang/concurrency.md | Go memory model | claude-sonnet-4-6 | Go concurrency patterns |
| 2026-04-14 | CREATE | wiki/tier3-working/golang/toolchain.md | go toolchain | claude-sonnet-4-6 | go build/test/lint/mod |
| 2026-04-14 | CREATE | wiki/tier3-working/database-patterns/overview.md | SWEBOK KA4 | claude-sonnet-4-6 | Database patterns index |
| 2026-04-14 | CREATE | wiki/tier3-working/database-patterns/repository-pattern.md | DDD / Martin Fowler | claude-sonnet-4-6 | Repository pattern |
| 2026-04-14 | CREATE | wiki/tier3-working/database-patterns/migrations.md | alembic/golang-migrate | claude-sonnet-4-6 | Database migrations |
| 2026-04-14 | CREATE | wiki/tier3-working/database-patterns/query-optimization.md | DB indexing/N+1 | claude-sonnet-4-6 | Query optimization |
| 2026-04-14 | CREATE | wiki/tier3-working/api-design/overview.md | REST/OpenAPI | claude-sonnet-4-6 | API design index |
| 2026-04-14 | CREATE | wiki/tier3-working/api-design/rest-conventions.md | RFC 7231 + best practices | claude-sonnet-4-6 | REST naming, status codes, versioning |
| 2026-04-14 | CREATE | wiki/tier3-working/api-design/openapi.md | OpenAPI 3.1 | claude-sonnet-4-6 | Contract-first API design |
| 2026-04-14 | CREATE | wiki/tier3-working/api-design/grpc.md | gRPC / protobuf | claude-sonnet-4-6 | gRPC service design |
| 2026-04-14 | CREATE | wiki/tier3-working/observability/overview.md | SWEBOK KA6 | claude-sonnet-4-6 | Observability index |
| 2026-04-14 | CREATE | wiki/tier3-working/observability/structured-logging.md | OpenTelemetry | claude-sonnet-4-6 | Structured logging guide |
| 2026-04-14 | CREATE | wiki/tier3-working/observability/metrics.md | Prometheus model | claude-sonnet-4-6 | Metrics: counters, gauges, histograms |
| 2026-04-14 | CREATE | wiki/tier3-working/observability/slo-sli-sla.md | SRE Book | claude-sonnet-4-6 | SLO/SLI/SLA definitions |
| 2026-04-14 | CREATE | wiki/tier3-working/checklists/pre-commit.md | various | claude-sonnet-4-6 | Pre-commit checklist |
| 2026-04-14 | CREATE | wiki/tier3-working/checklists/code-review.md | SWEBOK KA12 | claude-sonnet-4-6 | Code review checklist |
| 2026-04-14 | CREATE | wiki/tier3-working/checklists/design-review.md | SWEBOK KA2/KA3 | claude-sonnet-4-6 | Design review checklist |
| 2026-04-14 | CREATE | wiki/tier3-working/checklists/testing-review.md | SWEBOK KA5 | claude-sonnet-4-6 | Testing review checklist |
| 2026-04-14 | CREATE | wiki/tier3-working/checklists/security-review.md | SWEBOK KA13 + OWASP | claude-sonnet-4-6 | Security review checklist |
| 2026-04-14 | CREATE | wiki/tier3-working/worked-examples/repository-pattern.md | DDD | claude-sonnet-4-6 | Repository pattern worked example (Python) |
| 2026-04-14 | CREATE | wiki/tier3-working/worked-examples/dependency-injection.md | SOLID-D | claude-sonnet-4-6 | Dependency injection worked example (Python) |
| 2026-04-14 | CREATE | wiki/tier3-working/worked-examples/error-handling.md | PEP 20 | claude-sonnet-4-6 | Error handling worked example (Python) |
| 2026-04-14 | CREATE | wiki/tier4-archive/README.md | — | claude-sonnet-4-6 | Archive policy |
| 2026-04-22 | INGEST | https://www.conventionalcommits.org/en/v1.0.0/ | conventionalcommits.org | human | Conventional Commits 1.0.0 specification; source for new Tier 2 pages |
| 2026-04-22 | CREATE | wiki/tier2-core/conventional-commits/overview.md | conventionalcommits.org 1.0.0 | claude-sonnet-4-6 | Conventional Commits overview: format, type taxonomy, SemVer mapping, agent guidance |
| 2026-04-22 | CREATE | wiki/tier2-core/conventional-commits/specification.md | conventionalcommits.org 1.0.0 | claude-sonnet-4-6 | Full normative 16-rule spec with examples and FAQ |
| 2026-04-22 | UPDATE | index.md | — | claude-sonnet-4-6 | Added Conventional Commits entries to Quick Reference, Tier 2 table, and keyword index |
| 2026-04-22 | UPDATE | AGENTS.md | — | claude-sonnet-4-6 | Added "Write commit messages" row to Task Routing Table and Quick Reference |
| 2026-04-22 | UPDATE | KNOWLEDGE_GRAPH.md | — | claude-sonnet-4-6 | Added Conventional Commits relationships and "Write a Commit Message" navigation path |
| 2026-04-22 | INGEST | https://microsoft.github.io/code-with-engineering-playbook/ | Microsoft ISE | human | Microsoft Engineering Fundamentals Playbook; source for new Tier 2 engineering-playbook section |
| 2026-04-22 | CREATE | wiki/tier2-core/engineering-playbook/overview.md | Microsoft ISE Playbook | claude-sonnet-4-6 | Playbook orientation: coverage map, core philosophy, tier relationships |
| 2026-04-22 | CREATE | wiki/tier2-core/engineering-playbook/source-control.md | Microsoft ISE Playbook — Source Control / Git Guidance / Pull Requests | claude-sonnet-4-6 | Branch naming, commit best practices, PR workflow, merge strategies, rollback, secrets |
| 2026-04-22 | CREATE | wiki/tier2-core/engineering-playbook/agile-development.md | Microsoft ISE Playbook — Agile Development / Backlog Management | claude-sonnet-4-6 | 8 essential elements, DoR, DoD, backlog management, working agreements, sprint ceremonies, AI tooling |
| 2026-04-22 | CREATE | wiki/tier2-core/engineering-playbook/developer-experience.md | Microsoft ISE Playbook — Developer Experience | claude-sonnet-4-6 | F5 Contract, essential tasks, DevEx metrics, organizational roles, implementation strategies |
| 2026-04-22 | CREATE | wiki/tier2-core/engineering-playbook/documentation-practices.md | Microsoft ISE Playbook — Documentation | claude-sonnet-4-6 | 8 anti-patterns, 7 doc types, quality standards, README minimum, OpenAPI requirement |
| 2026-04-22 | UPDATE | index.md | — | claude-sonnet-4-6 | Added engineering-playbook entries to Quick Reference, Tier 2 table, and keyword index |
| 2026-04-22 | UPDATE | AGENTS.md | — | claude-sonnet-4-6 | Added source control, agile, DevEx, and documentation rows to Task Routing Table |
| 2026-04-22 | UPDATE | KNOWLEDGE_GRAPH.md | — | claude-sonnet-4-6 | Added 16 engineering-playbook relationships and 3 new navigation paths |
| 2026-04-22 | CREATE | wiki/tier3-working/python/logging.md | Python Logging HOWTO, docs.python.org/3/howto/logging.html | claude-sonnet-4-6 | Logging module: levels, handlers, formatters, dictConfig, NullHandler for libraries |
| 2026-04-22 | CREATE | wiki/tier3-working/python/logging-cookbook.md | Python Logging Cookbook, docs.python.org/3/howto/logging-cookbook.html | claude-sonnet-4-6 | Advanced logging: QueueHandler, LoggerAdapter, contextvars, multiprocessing, rotation |
| 2026-04-22 | CREATE | wiki/tier3-working/python/regex.md | Python Regex HOWTO, docs.python.org/3/howto/regex.html | claude-sonnet-4-6 | re module: pattern syntax, groups, flags, compilation, ReDoS security |
| 2026-04-22 | CREATE | wiki/tier3-working/python/enum.md | Python Enum HOWTO, docs.python.org/3/howto/enum.html | claude-sonnet-4-6 | Enum, IntEnum, StrEnum, Flag, auto(), @unique, comparison rules |
| 2026-04-22 | CREATE | wiki/tier3-working/python/sorting.md | Python Sorting HOWTO, docs.python.org/3/howto/sorting.html | claude-sonnet-4-6 | sorted(), key functions, operator module, stability, multi-pass sorts |
| 2026-04-22 | CREATE | wiki/tier3-working/python/annotations.md | Python Annotations HOWTO, docs.python.org/3/howto/annotations.html | claude-sonnet-4-6 | __annotations__, inspect.get_annotations(), version-safe access, PEP 563 |
| 2026-04-22 | CREATE | wiki/tier3-working/python/descriptors.md | Python Descriptor HOWTO, docs.python.org/3/howto/descriptor.html | claude-sonnet-4-6 | __get__/__set__/__delete__, property, classmethod, staticmethod, __slots__ |
| 2026-04-22 | CREATE | wiki/tier3-working/python/unicode.md | Python Unicode HOWTO, docs.python.org/3/howto/unicode.html | claude-sonnet-4-6 | str vs bytes, encode/decode, normalization (NFC/NFD/NFKC/NFKD), security |
| 2026-04-22 | CREATE | wiki/tier3-working/python/argparse.md | Python Argparse HOWTO, docs.python.org/3/howto/argparse.html | claude-sonnet-4-6 | ArgumentParser, positional/optional args, type conversion, subcommands, testing |
| 2026-04-22 | CREATE | wiki/tier3-working/python/urllib.md | Python urllib2 HOWTO, docs.python.org/3/howto/urllib2.html | claude-sonnet-4-6 | urllib.request, error handling, SSRF considerations, when to use requests/httpx |
| 2026-04-22 | CREATE | wiki/tier3-working/python/sockets.md | Python Sockets HOWTO, docs.python.org/3/howto/sockets.html | claude-sonnet-4-6 | TCP sockets, reliable send/recv loops, message framing, select, IPC |
| 2026-04-22 | CREATE | wiki/tier3-working/python/ipaddress.md | Python ipaddress HOWTO, docs.python.org/3/howto/ipaddress.html | claude-sonnet-4-6 | IPv4/IPv6 addresses, CIDR networks, containment tests, SSRF prevention |
| 2026-04-22 | CREATE | wiki/tier3-working/python/mro.md | Python MRO HOWTO, docs.python.org/3/howto/mro.html | claude-sonnet-4-6 | C3 linearization, MRO, super(), cooperative multiple inheritance |
| 2026-04-22 | CREATE | wiki/tier3-working/python/curses.md | Python Curses HOWTO, docs.python.org/3/howto/curses.html | claude-sonnet-4-6 | Terminal UI: wrapper(), windows, colors, keyboard input, noutrefresh/doupdate |
| 2026-04-22 | CREATE | wiki/tier3-working/python/free-threading.md | Python Free-Threading HOWTO, docs.python.org/3/howto/free-threading-python.html | claude-sonnet-4-6 | GIL removal, CPython 3.13 free-threaded build, thread safety, migration guide |
| 2026-04-22 | CREATE | wiki/tier3-working/python/isolating-extensions.md | Python Isolating Extensions HOWTO, docs.python.org/3/howto/isolating-extensions.html | claude-sonnet-4-6 | C extension per-module state, heap types, multi-phase init, subinterpreters |
| 2026-04-22 | UPDATE | wiki/tier3-working/python/functional-core.md | Python Functional HOWTO, docs.python.org/3/howto/functional.html | claude-sonnet-4-6 | Added itertools, functools, operator module section with code examples |
| 2026-04-22 | UPDATE | wiki/tier3-working/python/async-patterns.md | Python asyncio concepts | claude-sonnet-4-6 | Added concurrency model concepts: awaitables, tasks, cancellation, sync primitives |
| 2026-04-22 | UPDATE | wiki/tier3-working/python/overview.md | — | claude-sonnet-4-6 | Added 16 new sub-page rows to Sub-Pages table |
| 2026-04-22 | UPDATE | wiki/tier3-working/checklists/pre-commit.md | — | claude-sonnet-4-6 | Added Python Logging checklist section |
| 2026-04-22 | UPDATE | index.md | — | claude-sonnet-4-6 | Added 16 new Tier 3 Python pages to table and 14+ keyword index entries |
| 2026-05-07 | INGEST | references/architecture-patterns-with-python.md | https://github.com/cosmicpython/book (CC-BY-ND) | claude-opus-4-7 | Architecture Patterns with Python (Percival & Gregory, O'Reilly 2020); reference summary with chapter-to-wiki map |
| 2026-05-07 | CREATE | wiki/tier2-core/architecture-patterns/overview.md | references/architecture-patterns-with-python.md | claude-opus-4-7 | Overview: layering philosophy, pattern catalog table, coupling interlude (Ch 3), project structure (App B) |
| 2026-05-07 | CREATE | wiki/tier2-core/architecture-patterns/domain-model.md | references/architecture-patterns-with-python.md Ch 1 | claude-opus-4-7 | Domain Model: entities, value objects, domain service, allocation domain example, test patterns |
| 2026-05-07 | CREATE | wiki/tier2-core/architecture-patterns/repository.md | references/architecture-patterns-with-python.md Ch 2 | claude-opus-4-7 | Repository Pattern (Tier 2 conceptual): classical ORM mapping, Protocol-based interface, fake repository |
| 2026-05-07 | CREATE | wiki/tier2-core/architecture-patterns/service-layer.md | references/architecture-patterns-with-python.md Ch 4 | claude-opus-4-7 | Service Layer: fetch-operate-commit, Flask as thin adapter, testing without HTTP |
| 2026-05-07 | CREATE | wiki/tier2-core/architecture-patterns/unit-of-work.md | references/architecture-patterns-with-python.md Ch 6 | claude-opus-4-7 | Unit of Work: context manager, FakeUoW, repository.seen, event collection |
| 2026-05-07 | CREATE | wiki/tier2-core/architecture-patterns/aggregates.md | references/architecture-patterns-with-python.md Ch 7 | claude-opus-4-7 | Aggregates: consistency boundary, optimistic concurrency via version_number, bounded context |
| 2026-05-07 | CREATE | wiki/tier2-core/architecture-patterns/domain-events-message-bus.md | references/architecture-patterns-with-python.md Ch 8–9 | claude-opus-4-7 | Domain Events + Message Bus: event dataclasses, in-process bus, bus as primary entrypoint, cascading dispatch |
| 2026-05-07 | CREATE | wiki/tier2-core/architecture-patterns/commands-vs-events.md | references/architecture-patterns-with-python.md Ch 10 | claude-opus-4-7 | Commands vs Events: routing rules, error propagation semantics, bus dispatch differences |
| 2026-05-07 | CREATE | wiki/tier2-core/architecture-patterns/event-driven-integration.md | references/architecture-patterns-with-python.md Ch 11 | claude-opus-4-7 | External events: Redis pub/sub, choreography vs orchestration, Distributed Ball of Mud, idempotency |
| 2026-05-07 | CREATE | wiki/tier2-core/architecture-patterns/cqrs.md | references/architecture-patterns-with-python.md Ch 12 | claude-opus-4-7 | CQRS: N+1 write-model read problem, raw-SQL read model, event-fed denormalized views |
| 2026-05-07 | CREATE | wiki/tier2-core/architecture-patterns/dependency-injection-bootstrap.md | references/architecture-patterns-with-python.md Ch 13 | claude-opus-4-7 | DI + Bootstrap: composition root, bootstrap.py, DI style comparison, MessageBus class |
| 2026-05-07 | CREATE | wiki/tier2-core/architecture-patterns/ports-and-adapters.md | references/architecture-patterns-with-python.md Preface + Ch 2,4 | claude-opus-4-7 | Ports and Adapters: hexagonal = onion = clean, inbound/outbound ports, functional core comparison |
| 2026-05-07 | CREATE | wiki/tier2-core/architecture-patterns/validation.md | references/architecture-patterns-with-python.md App E | claude-opus-4-7 | Validation placement: syntactic at edge, semantic in domain, pragmatic in service layer |
| 2026-05-07 | CREATE | wiki/tier2-core/architecture-patterns/legacy-migration.md | references/architecture-patterns-with-python.md Epilogue | claude-opus-4-7 | Legacy migration: Strangler Fig, architecture tax, incremental adoption, Django notes |
| 2026-05-07 | UPDATE | index.md | — | claude-opus-4-7 | Added Quick Reference rows, 13 Tier 2 catalog rows, source mapping; added/updated 25+ keyword index entries |
| 2026-05-07 | UPDATE | KNOWLEDGE_GRAPH.md | — | claude-opus-4-7 | Added 19 adjacency rows and 2 named navigation paths: "Build a Domain-Driven Service", "Build an Event-Driven Service" |
| 2026-05-07 | UPDATE | AGENTS.md | — | claude-opus-4-7 | Added 3 Task Routing Table rows + 3 Quick Reference paths for domain-driven, event-driven, and legacy-migration tasks |
| 2026-05-07 | UPDATE | wiki/tier3-working/database-patterns/repository-pattern.md | — | claude-opus-4-7 | Added tier2-core/architecture-patterns/repository.md to See Also (Tier 2 conceptual companion) |
| 2026-05-19 | CREATE | wiki/tier3-working/database-patterns/database-design.md | Synthesized from Redgate, Microsoft, AWS, MongoDB, Neo4j, InfluxData, TimescaleDB | nemotron-3-super | Database design best practices covering relational, NoSQL, graph, time-series, and object storage systems |
| 2026-05-19 | CREATE | wiki/tier1-sources/w3c/skos-primer.md | references/w3c-skos-primer.md | nemotron-3-super | W3C SKOS Primer for semantic web concept schemes and mappings |
| 2026-05-19 | CREATE | wiki/tier1-sources/martin-fowler/bounded-context.md | references/martin-fowler-bounded-context.md | nemotron-3-super | Martin Fowler's Bounded Context article for Domain-Driven Design |
| 2026-05-19 | CREATE | wiki/tier1-sources/eric-evans/ddd-reference.md | references/domainlanguage-ddd-reference.md | nemotron-3-super | Eric Evans' DDD Reference - condensed guide to DDD patterns and definitions |
| 2026-05-19 | CREATE | wiki/tier2-core/data-mesh/overview.md | references/martin-fowler-data-mesh-principles.md | nemotron-3-super | Data Mesh Principles and Logical Architecture by Martin Fowler |
| 2026-05-19 | CREATE | wiki/tier3-working/ddd/overview.md | references/ddd-crew-welcome-to-ddd.md | nemotron-3-super | Domain-Driven Design Crew resources: Welcome to DDD, starter modelling, bounded context canvas |
| 2026-05-19 | CREATE | wiki/tier3-working/awesome-ddd/overview.md | references/awesome-ddd.md | nemotron-3-super | Awesome Domain-Driven Design by heynickc - curated list of DDD, CQRS, Event Sourcing, and Event Storming resources |
| 2026-05-19 | CREATE | wiki/tier3-working/dotnet/overview.md | https://learn.microsoft.com/en-us/dotnet/architecture/microservices/ | nemotron-3-super | .NET Microservices Architecture for Containerized .NET Applications from Microsoft Learn |
| 2026-07-09 | INGEST | references/xdg-basedir-spec-0.8.md | https://specifications.freedesktop.org/basedir/latest/ | claude-fable-5 | Raw capture of XDG Base Directory Specification v0.8 (freedesktop.org, 2021-05-08) |
| 2026-07-09 | CREATE | wiki/tier2-core/xdg-base-directory/overview.md | references/xdg-basedir-spec-0.8.md | claude-fable-5 | XDG Base Directory Specification: 7 env vars with defaults, precedence, category selection, XDG_RUNTIME_DIR rules, read/write rules |
| 2026-07-09 | UPDATE | index.md | — | claude-fable-5 | Added Quick Reference row, Tier 2 catalog row, 7 keyword index entries, source mapping row for xdg-base-directory |
| 2026-07-09 | UPDATE | KNOWLEDGE_GRAPH.md | — | claude-fable-5 | Added 3 adjacency rows for xdg-base-directory (twelve-factor-app/factors, ka06-operations, owasp/a05) |
| 2026-07-09 | UPDATE | wiki/tier2-core/twelve-factor-app/factors.md | — | claude-fable-5 | Added xdg-base-directory/overview.md to See Also (file placement complements config factor) |
| 2026-07-09 | UPDATE | README.md | — | claude-fable-5 | Added Freedesktop.org XDG Base Directory Specification to Third-Party Copyright Notice |
| 2026-08-26 | INGEST | references/linus-torvalds-skill/SKILL.md | https://github.com/Mte90/linus-torvalds-skill | grok-4.6 | Raw capture of distilled Linus Torvalds review skill (SKILL.md, README.md, CC0 LICENSE) from 38,293 LKML review moves |
| 2026-08-26 | CREATE | wiki/tier2-core/code-review-method/overview.md | references/linus-torvalds-skill/SKILL.md | grok-4.6 | Review method: mindset, Correctness>Performance>Complexity>Style, definitions, [REASON]→[ACT]; ACM/IEEE ethics override on tone |
| 2026-08-26 | CREATE | wiki/tier2-core/code-review-method/triggers.md | references/linus-torvalds-skill/SKILL.md | grok-4.6 | Trigger catalog (Level 1 invariants + Level 2 themes A–J), severity tree, anti-patterns, Python/Go translations |
| 2026-08-26 | UPDATE | wiki/tier3-working/checklists/code-review.md | references/linus-torvalds-skill/SKILL.md | grok-4.6 | Added invariant/precedence checklist section; linked method + triggers |
| 2026-08-26 | UPDATE | wiki/tier3-working/code-review-guidelines/overview.md | — | grok-4.6 | Cross-linked method; documented Google-approve vs say-no-early combined rule |
| 2026-08-26 | UPDATE | wiki/tier3-working/owasp-code-review/overview.md | — | grok-4.6 | Cross-linked method for invariant-level security triggers |
| 2026-08-26 | UPDATE | wiki/tier2-core/engineering-playbook/overview.md | — | grok-4.6 | Code Reviews coverage row now includes code-review-method |
| 2026-08-26 | UPDATE | wiki/tier2-core/engineering-playbook/source-control.md | — | grok-4.6 | See Also: code-review-method/overview.md |
| 2026-08-26 | UPDATE | wiki/tier2-core/conventional-commits/overview.md | — | grok-4.6 | See Also: method supplies commit *why*; CC supplies format |
| 2026-08-26 | UPDATE | wiki/tier3-working/checklists/pre-commit.md | — | grok-4.6 | Self-review item: invariant scan from the review method |
| 2026-08-26 | UPDATE | AGENTS.md | — | grok-4.6 | Code review task routing + "Review a PR" path now include method and triggers |
| 2026-08-26 | UPDATE | index.md | — | grok-4.6 | Quick Reference, Tier 2 catalog, keyword index, source mapping for linus-torvalds-skill |
| 2026-08-26 | UPDATE | KNOWLEDGE_GRAPH.md | — | grok-4.6 | Adjacency rows + expanded "Review a Pull Request" navigation path |
| 2026-08-26 | UPDATE | README.md | — | grok-4.6 | Third-party notice: linus-torvalds-skill CC0; tone override noted |
| 2026-10-01 | INGEST | references/google-eng-practices/ | https://google.github.io/eng-practices/ | grok-4.7 | Raw snapshot of archived google/eng-practices at 3bb3ec25 (README, LICENSE, review guide). CC BY 3.0. SOURCE.txt is wiki provenance, not upstream |
| 2026-10-01 | CREATE | wiki/tier2-core/google-eng-practices/overview.md | references/google-eng-practices/README.md, review/index.md | grok-4.7 | Terminology, coverage map, authority resolution against Tier 1, the Linus method, and Conventional Commits |
| 2026-10-01 | CREATE | wiki/tier2-core/google-eng-practices/review-standard.md | references/google-eng-practices/review/reviewer/standard.md | grok-4.7 | Senior principle: approve once the change definitely improves code health |
| 2026-10-01 | CREATE | wiki/tier2-core/google-eng-practices/what-to-look-for.md | references/google-eng-practices/review/reviewer/looking-for.md | grok-4.7 | Design through documentation, every line, context, partial-review scope |
| 2026-10-01 | CREATE | wiki/tier2-core/google-eng-practices/navigating-a-cl.md | references/google-eng-practices/review/reviewer/navigate.md | grok-4.7 | Broad view, main file first, send design comments immediately |
| 2026-10-01 | CREATE | wiki/tier2-core/google-eng-practices/review-speed.md | references/google-eng-practices/review/reviewer/speed.md | grok-4.7 | One-business-day response, LGTM-with-comments, do not interrupt flow |
| 2026-10-01 | CREATE | wiki/tier2-core/google-eng-practices/review-comments.md | references/google-eng-practices/review/reviewer/comments.md | grok-4.7 | Courtesy, severity labels, explanations belong in the code |
| 2026-10-01 | CREATE | wiki/tier2-core/google-eng-practices/handling-pushback.md | references/google-eng-practices/review/reviewer/pushback.md | grok-4.7 | Who is right, clean it up now, strictness fades when reviews are fast |
| 2026-10-01 | CREATE | wiki/tier2-core/google-eng-practices/small-cls.md | references/google-eng-practices/review/developer/small-cls.md | grok-4.7 | One self-contained change; splitting strategies; tests stay with the change |
| 2026-10-01 | CREATE | wiki/tier2-core/google-eng-practices/cl-descriptions.md | references/google-eng-practices/review/developer/cl-descriptions.md | grok-4.7 | What and why; Conventional Commits keeps the subject format |
| 2026-10-01 | CREATE | wiki/tier2-core/google-eng-practices/handling-comments.md | references/google-eng-practices/review/developer/handling-comments.md | grok-4.7 | Author side: fix the code, disagree on the tradeoff, no angry replies |
| 2026-10-01 | CREATE | wiki/tier2-core/google-eng-practices/emergencies.md | references/google-eng-practices/review/emergencies.md | grok-4.7 | Narrow emergency exception, hard vs soft deadlines, follow-up review |
| 2026-10-01 | UPDATE | index.md | — | grok-4.7 | Quick Reference, Tier 2 catalog, keyword index, source mapping for google-eng-practices |
| 2026-10-01 | UPDATE | KNOWLEDGE_GRAPH.md | — | grok-4.7 | Adjacency rows; expanded Review a Pull Request; added Prepare a Change for Review |
| 2026-10-01 | UPDATE | AGENTS.md | — | grok-4.7 | Code review and commit-message routing; new prepare-a-change task and path |
| 2026-10-01 | UPDATE | wiki/tier3-working/code-review-guidelines/overview.md | — | grok-4.7 | Pointed Google rules at the Tier 2 synthesis; size rule defers to small-cls |
| 2026-10-01 | UPDATE | wiki/tier3-working/checklists/code-review.md | — | grok-4.7 | Added Google code-health checklist section |
| 2026-10-01 | UPDATE | wiki/tier2-core/code-review-method/overview.md | — | grok-4.7 | See Also: google-eng-practices overview and review standard |
| 2026-10-01 | UPDATE | wiki/tier2-core/conventional-commits/overview.md | — | grok-4.7 | See Also: cl-descriptions supplies what/why beside the CC subject |
| 2026-10-01 | UPDATE | wiki/tier2-core/engineering-playbook/source-control.md | — | grok-4.7 | See Also: small-cls and cl-descriptions |
| 2026-10-01 | UPDATE | wiki/tier2-core/engineering-playbook/overview.md | — | grok-4.7 | Code Reviews coverage row includes google-eng-practices |
| 2026-10-01 | UPDATE | README.md | — | grok-4.7 | Third-party notice: Google eng-practices CC BY 3.0; coverage row |
| 2026-10-01 | INGEST | references/orosz-how-to-make-good-code-reviews-better.md | https://stackoverflow.blog/2019/09/30/how-to-make-good-code-reviews-better/ | grok-4.7 | Structured summary of Gergely Orosz, "How to Make Good Code Reviews Better" (The Pragmatic Engineer; Stack Overflow Blog, 2019-09-30). Summary, not a reproduction |
| 2026-10-01 | CREATE | wiki/tier2-core/code-review-good-to-better/overview.md | references/orosz-how-to-make-good-code-reviews-better.md | grok-4.7 | Good-vs-better conduct ladder; Google keeps the approval bar; Tier 1 still wins |
| 2026-10-01 | UPDATE | index.md | — | grok-4.7 | Quick Reference, Tier 2 catalog, keyword index, source mapping for Orosz good-to-better reviews |
| 2026-10-01 | UPDATE | KNOWLEDGE_GRAPH.md | — | grok-4.7 | Adjacency rows; Review a Pull Request path includes code-review-good-to-better |
| 2026-10-01 | UPDATE | AGENTS.md | — | grok-4.7 | Code review routing and Review a PR path include code-review-good-to-better |
| 2026-10-01 | UPDATE | wiki/tier3-working/checklists/code-review.md | — | grok-4.7 | Added good-to-better conduct checklist section |
| 2026-10-01 | UPDATE | wiki/tier3-working/code-review-guidelines/overview.md | — | grok-4.7 | Pointed the Orosz ladder at the Tier 2 page; Google still wins on the approval bar |
| 2026-10-01 | UPDATE | wiki/tier2-core/google-eng-practices/overview.md | — | grok-4.7 | Authority row: Google keeps approval; Orosz supplies conduct |
| 2026-10-01 | UPDATE | wiki/tier2-core/code-review-method/overview.md | — | grok-4.7 | See Also: code-review-good-to-better |
| 2026-10-01 | UPDATE | wiki/tier2-core/engineering-playbook/overview.md | — | grok-4.7 | Code Reviews coverage row includes code-review-good-to-better |
| 2026-10-01 | UPDATE | wiki/tier2-core/engineering-playbook/developer-experience.md | — | grok-4.7 | See Also: new-joiner reviews on the good-to-better page |
| 2026-10-01 | UPDATE | README.md | — | grok-4.7 | Third-party notice for Orosz / Stack Overflow Blog; coverage row |
| 2026-11-09 | INGEST | references/python-testing/SOURCE.txt | six testing URLs | grok-4.7 | Provenance for the Python testing ingest. Summaries, not reproductions |
| 2026-11-09 | INGEST | references/python-testing/realpython-code-testing.md | https://realpython.com/ref/best-practices/code-testing/ | grok-4.7 | Structured summary of Leodanis Pozo Ramos, Real Python code-testing card, updated 2026-08-14 |
| 2026-11-09 | INGEST | references/python-testing/madhu-deepak-unit-tests.md | https://madhudeepak.medium.com/best-practices-for-writing-unit-tests-in-python-cd1da23d3b79 | grok-4.7 | Structured summary of Madhu Deepak, Medium, 2025-01-20. Unrelated Medium sidebar posts excluded |
| 2026-11-09 | INGEST | references/python-testing/realpython-getting-started.md | https://realpython.com/python-testing/ | grok-4.7 | Structured summary of Anthony Shaw, Real Python, updated 2018-10-22. nose2, Travis, and Python 2.7 marked historical |
| 2026-11-09 | INGEST | references/python-testing/hitchhikers-guide-testing.md | https://docs.python-guide.org/writing/tests/ | grok-4.7 | Structured summary of Hitchhiker's Guide testing chapter. CC BY-NC-SA 3.0. Guide samples not copied |
| 2026-11-09 | INGEST | references/python-testing/thea-flowers-style-guide.md | https://blog.thea.codes/my-python-testing-style-guide/ | grok-4.7 | Structured summary of Stargirl Flowers, 2017-07-15 |
| 2026-11-09 | INGEST | references/python-testing/async-squad-best-practices.md | https://asyncsquadlabs.com/blog/python-testing-best-practices/ | grok-4.7 | Structured summary of Async Squad Labs, 2025-10-29. 80% coverage gate and sync async-mock sample rejected |
| 2026-11-09 | CREATE | wiki/tier3-working/python-testing/overview.md | references/python-testing/ | grok-4.7 | Reconciled Python testing practices. KA5 and Tier 2 win on levels, coverage, properties, and mutation score |
| 2026-11-09 | CREATE | wiki/tier3-working/python/pytest-patterns.md | references/python-testing/ | grok-4.7 | pytest mechanics. Fills the page KA5 already linked |
| 2026-11-09 | CREATE | wiki/tier3-working/python-testing/realpython-code-testing.md | references/python-testing/realpython-code-testing.md | grok-4.7 | Eight-practice card with authority notes |
| 2026-11-09 | CREATE | wiki/tier3-working/python-testing/madhu-unit-tests.md | references/python-testing/madhu-deepak-unit-tests.md | grok-4.7 | AAA, edges, cadence, CI. Mock sample that never calls production code is rejected |
| 2026-11-09 | CREATE | wiki/tier3-working/python-testing/realpython-getting-started.md | references/python-testing/realpython-getting-started.md | grok-4.7 | Suite layout, assertions, integration fixtures, matrix, bandit. Dated tools rejected |
| 2026-11-09 | CREATE | wiki/tier3-working/python-testing/hitchhikers-guide.md | references/python-testing/hitchhikers-guide-testing.md | grok-4.7 | Independence, speed, bug-first tests, doctest role, tool map |
| 2026-11-09 | CREATE | wiki/tier3-working/python-testing/thea-style-guide.md | references/python-testing/thea-flowers-style-guide.md | grok-4.7 | Outcome assertions, autospec, stubs, fakes, spies, factories. Pyramid levels kept |
| 2026-11-09 | CREATE | wiki/tier3-working/python-testing/async-squad.md | references/python-testing/async-squad-best-practices.md | grok-4.7 | Plugin set, async tests, anti-patterns. Coverage number loses to KA5 |
| 2026-11-09 | UPDATE | index.md | — | grok-4.7 | Quick Reference, Tier 3 catalog, keyword index, source mapping for python-testing |
| 2026-11-09 | UPDATE | KNOWLEDGE_GRAPH.md | — | grok-4.7 | Adjacency rows; Test a Module path includes python-testing overview and pytest-patterns |
| 2026-11-09 | UPDATE | AGENTS.md | — | grok-4.7 | Write-tests routing and Test a Module path include the new Python testing pages |
| 2026-11-09 | UPDATE | wiki/tier3-working/checklists/testing-review.md | references/python-testing/ | grok-4.7 | Appended Python test-style checks |
| 2026-11-09 | UPDATE | wiki/tier2-core/testing-strategies/overview.md | — | grok-4.7 | See Also: python-testing overview and pytest-patterns |
| 2026-11-09 | UPDATE | wiki/tier2-core/testing-strategies/test-pyramid.md | — | grok-4.7 | See Also: python-testing overview and Flowers style guide |
| 2026-11-09 | UPDATE | wiki/tier2-core/testing-strategies/property-based-testing.md | — | grok-4.7 | See Also: Hitchhiker's Guide page and pytest-patterns |
| 2026-11-09 | UPDATE | wiki/tier2-core/testing-strategies/mutation-testing.md | — | grok-4.7 | See Also: Async Squad page and python-testing overview |
| 2026-11-09 | UPDATE | wiki/tier3-working/python/overview.md | — | grok-4.7 | Sub-page table and See Also include pytest-patterns and python-testing overview |
| 2026-11-09 | UPDATE | README.md | — | grok-4.7 | Third-party notices for the six testing sources; coverage row. Hitchhiker's Guide is CC BY-NC-SA 3.0 |
| 2026-11-09 | INGEST | references/software-design-practices/SOURCE.txt | eight design URLs | grok-4.7 | Provenance for the software-design ingest. Summaries, not reproductions. Refactoring.Guru URL was listed twice |
| 2026-11-09 | INGEST | references/software-design-practices/realpython-best-practices-index.md | https://realpython.com/tutorials/best-practices/ | grok-4.7 | Structured summary of the category index and its FAQ. Linked tutorial bodies not fetched |
| 2026-11-09 | INGEST | references/software-design-practices/ist-python-guide.md | https://gist.github.com/ruimaranhao/4e18cbe3dad6f68040c32ed6709090a3 | grok-4.7 | Structured summary of Rui Maranhão's IST gist, revision f410e2be. No license stated. PEP 8 conflicts marked |
| 2026-11-09 | INGEST | references/software-design-practices/nsls-ii-guiding-design-principles.md | https://nsls-ii.github.io/scientific-python-cookiecutter/guiding-design-principles.html | grok-4.7 | Structured summary of the ten principles. BSD 3-Clause, BNL 2019. Travis CI chapter excluded |
| 2026-11-09 | INGEST | references/software-design-practices/hitchhikers-guide-style.md | https://docs.python-guide.org/writing/style/ | grok-4.7 | Structured summary of the Code Style chapter. CC BY-NC-SA 3.0. Guide samples not copied |
| 2026-11-09 | INGEST | references/software-design-practices/manning-mak-software-design.md | https://www.manning.com/books/software-design-for-python-programmers | grok-4.7 | Product-page claims only. Book text and sample repo not ingested. ISBN 9781633439498 |
| 2026-11-09 | INGEST | references/software-design-practices/refactoring-guru-python-catalog.md | https://refactoring.guru/design-patterns/python | grok-4.7 | Catalog name map only. Usage pages and code examples not ingested |
| 2026-11-09 | INGEST | references/software-design-practices/foord-30-best-practices.md | https://opensource.com/article/17/5/30-best-practices-software-development-and-testing | grok-4.7 | Structured summary of Michael Foord's 30 points. CC BY-SA 4.0. 100% coverage gate rejected |
| 2026-11-09 | INGEST | references/software-design-practices/wikipedia-coding-best-practices.md | https://en.wikipedia.org/wiki/Coding_best_practices | grok-4.7 | Structured summary. CC BY-SA 4.0. Citation and tone banners preserved. SWEBOK wins |
| 2026-11-09 | CREATE | wiki/tier3-working/software-design-practices/overview.md | references/software-design-practices/ | grok-4.7 | Reconciled design practices. Class vs function is split by invariant. PEPs, KA5, SOLID, and GoF win conflicts |
| 2026-11-09 | CREATE | wiki/tier3-working/software-design-practices/nsls-ii-principles.md | references/software-design-practices/nsls-ii-guiding-design-principles.md | grok-4.7 | I/O split, strict core, keyword-only arguments, stable returns. Stop-writing-classes scoped to scientific data |
| 2026-11-09 | CREATE | wiki/tier3-working/software-design-practices/foord-30-practices.md | references/software-design-practices/foord-30-best-practices.md | grok-4.7 | YAGNI, rule of three, fail fast, injection, generators. Coverage number loses to KA5 |
| 2026-11-09 | CREATE | wiki/tier3-working/software-design-practices/hitchhikers-style.md | references/software-design-practices/hitchhikers-guide-style.md | grok-4.7 | Explicit signatures, early error returns, underscore privacy. ruff wins over named formatters |
| 2026-11-09 | CREATE | wiki/tier3-working/software-design-practices/ist-python-guide.md | references/software-design-practices/ist-python-guide.md | grok-4.7 | Teaching guide. Indent, line length, import ban, and __ privacy lose to PEP 8 |
| 2026-11-09 | CREATE | wiki/tier3-working/software-design-practices/wikipedia-coding-practices.md | references/software-design-practices/wikipedia-coding-best-practices.md | grok-4.7 | Order of work and named quality goals. Names, comments, and deploy defer to existing pages |
| 2026-11-09 | CREATE | wiki/tier3-working/software-design-practices/realpython-catalog.md | references/software-design-practices/realpython-best-practices-index.md | grok-4.7 | Index FAQ and a map from unread tutorial titles onto existing pages |
| 2026-11-09 | CREATE | wiki/tier3-working/software-design-practices/manning-mak.md | references/software-design-practices/manning-mak-software-design.md | grok-4.7 | Bibliographic pointer. No chapter rules invented |
| 2026-11-09 | CREATE | wiki/tier3-working/software-design-practices/refactoring-guru-python.md | references/software-design-practices/refactoring-guru-python-catalog.md | grok-4.7 | 22 catalog names mapped to Tier 2. Python substitutes repeated. Examples excluded |
| 2026-11-09 | UPDATE | index.md | — | grok-4.7 | Quick Reference, Tier 3 catalog, keywords, source mapping for software-design-practices |
| 2026-11-09 | UPDATE | KNOWLEDGE_GRAPH.md | — | grok-4.7 | Adjacency rows; Design a New Service, Write Production Python, and Design a Python Module paths |
| 2026-11-09 | UPDATE | AGENTS.md | — | grok-4.7 | Detailed-design and write-Python routing include the design-practices overview |
| 2026-11-09 | UPDATE | wiki/tier3-working/checklists/design-review.md | references/software-design-practices/ | grok-4.7 | Appended Python and module-design checks |
| 2026-11-09 | UPDATE | wiki/tier3-working/python/overview.md | — | grok-4.7 | Sub-page table and See Also include software-design-practices overview |
| 2026-11-09 | UPDATE | wiki/tier2-core/design-patterns/overview.md | — | grok-4.7 | See Also: design-practices overview and Refactoring.Guru map |
| 2026-11-09 | UPDATE | wiki/tier2-core/solid-principles/overview.md | — | grok-4.7 | See Also: software-design-practices overview |
| 2026-11-09 | UPDATE | wiki/tier3-working/python/functional-core.md | — | grok-4.7 | See Also: design-practices overview and NSLS-II principles |
| 2026-11-09 | UPDATE | README.md | — | grok-4.7 | Third-party notices for the eight design sources. Book and catalog examples excluded |
| 2026-12-03 | INGEST | references/golang-testing/SOURCE.txt | golang-testing-references.txt | grok-4.7 | Provenance for the Go testing ingest. Sixteen URLs. Summaries, not reproductions |
| 2026-12-03 | INGEST | references/golang-testing/test-comments.md | https://go.dev/wiki/TestComments | grok-4.7 | Structured summary of Go Wiki Test Comments. BSD-3-Clause |
| 2026-12-03 | INGEST | references/golang-testing/table-driven-tests.md | https://go.dev/wiki/TableDrivenTests | grok-4.7 | Structured summary. Loop-variable capture marked as Go before 1.22 |
| 2026-12-03 | INGEST | references/golang-testing/subtests.md | https://go.dev/blog/subtests | grok-4.7 | Structured summary of Marcel van Lohuizen, 2016-10-03. Range capture is historical on Go 1.22+ |
| 2026-12-03 | INGEST | references/golang-testing/testing-package.md | https://pkg.go.dev/testing | grok-4.7 | Contract summary of package testing rendered for go1.27.4. Method index not copied |
| 2026-12-03 | INGEST | references/golang-testing/faq-assertions.md | https://go.dev/doc/faq#assertions | grok-4.7 | Structured summary of the assertions and testing-framework answers. Rest of the FAQ excluded |
| 2026-12-03 | INGEST | references/golang-testing/google-useful-test-failures.md | https://google.github.io/styleguide/go/decisions#useful-test-failures | grok-4.7 | Testing sections only. CC BY 3.0. Remainder of the decisions document excluded |
| 2026-12-03 | INGEST | references/golang-testing/google-style-tests.md | https://google.github.io/styleguide/go/best-practices#tests | grok-4.7 | Tests chapter plus test-double package naming. CC BY 3.0. Remainder excluded |
| 2026-12-03 | INGEST | references/golang-testing/uber-test-tables.md | https://github.com/uber-go/guide/blob/master/src/test-table.md | grok-4.7 | Structured summary. Apache-2.0. testify assertions marked as rejected |
| 2026-12-03 | INGEST | references/golang-testing/fuzzing.md | https://go.dev/doc/security/fuzz/ | grok-4.7 | Structured summary of native fuzzing since Go 1.18. Fuzz tutorial body not fetched |
| 2026-12-03 | INGEST | references/golang-testing/race-detector.md | https://go.dev/doc/articles/race_detector | grok-4.7 | Structured summary. Legacy // +build !race line marked historical |
| 2026-12-03 | INGEST | references/golang-testing/testing-time.md | https://go.dev/blog/testing-time | grok-4.7 | Structured summary of Damien Neil, 2025-08-26. synctest.Sleep is on the package page |
| 2026-12-03 | INGEST | references/golang-testing/synctest.md | https://pkg.go.dev/testing/synctest | grok-4.7 | API summary rendered for go1.27.4. Test since 1.25.0, Sleep since 1.27.0 |
| 2026-12-03 | INGEST | references/golang-testing/go-cmp.md | https://pkg.go.dev/github.com/google/go-cmp/cmp | grok-4.7 | Equality rules and options. cmpopts links at v0.7.0. Examples not copied |
| 2026-12-03 | INGEST | references/golang-testing/add-a-test.md | https://go.dev/doc/tutorial/add-a-test | grok-4.7 | Structured summary of the tutorial page. Surrounding module steps excluded |
| 2026-12-03 | INGEST | references/golang-testing/testable-examples.md | https://go.dev/blog/examples | grok-4.7 | Structured summary of Andrew Gerrand, 2015-05-07. Unordered output is on the package page |
| 2026-12-03 | INGEST | references/golang-testing/cover.md | https://go.dev/blog/cover | grok-4.7 | Structured summary of Rob Pike, 2013-12-02. 42.9% is the post's weak suite, not a target |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-testing/overview.md | references/golang-testing/ | grok-4.7 | Reconciled Go testing practices. KA5 and Tier 2 win on levels, coverage, properties, and mutation score |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-testing/test-comments.md | references/golang-testing/test-comments.md | grok-4.7 | Failure text, cmp.Diff(want, got), keep going, no assert libraries |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-testing/table-driven-tests.md | references/golang-testing/table-driven-tests.md | grok-4.7 | Slice tables and subtests. Per-iteration capture omitted on Go 1.22+ |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-testing/subtests.md | references/golang-testing/subtests.md | grok-4.7 | t.Run, -run filters, grouped parallelism. Cleanup preferred over the 2016 teardown |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-testing/testing-package.md | references/golang-testing/testing-package.md | grok-4.7 | Signatures, b.Loop, isolation helpers, examples, TestMain |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-testing/faq-assertions.md | references/golang-testing/faq-assertions.md | grok-4.7 | No assert in the language and no assert helper in tests |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-testing/google-useful-test-failures.md | references/golang-testing/google-useful-test-failures.md | grok-4.7 | Failure bar, errors.Is, package placement, protocmp. cmp.Diff order standardized by this wiki |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-testing/google-style-tests.md | references/golang-testing/google-style-tests.md | grok-4.7 | Helpers, real clients, Fatal only on the test goroutine |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-testing/uber-test-tables.md | references/golang-testing/uber-test-tables.md | grok-4.7 | give/want and split tables kept. testify samples rejected |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-testing/fuzzing.md | references/golang-testing/fuzzing.md | grok-4.7 | FuzzXxx, seeds, bounded -fuzztime. Does not replace property tests |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-testing/race-detector.md | references/golang-testing/race-detector.md | grok-4.7 | -race, cost, typical races. New files use //go:build !race |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-testing/testing-time.md | references/golang-testing/testing-time.md | grok-4.7 | Why real-clock waits fail. Go 1.25 bubble. Go 1.24 experiment rejected |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-testing/synctest.md | references/golang-testing/synctest.md | grok-4.7 | Current API: Test, Wait, Sleep. No real network inside the bubble |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-testing/go-cmp.md | references/golang-testing/go-cmp.md | grok-4.7 | Tests-only comparison. Unexported fields panic unless ignored or exported |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-testing/add-a-test.md | references/golang-testing/add-a-test.md | grok-4.7 | Tutorial entry point for file names and go test. Not the style bar |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-testing/testable-examples.md | references/golang-testing/testable-examples.md | grok-4.7 | Example functions and output comments. Package docs win on Unordered output |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-testing/cover.md | references/golang-testing/cover.md | grok-4.7 | Statement coverage via source rewrite. KA5 branch target still applies |
| 2026-12-03 | UPDATE | index.md | — | grok-4.7 | Quick Reference, Tier 3 catalog, keyword index, source mapping for golang-testing |
| 2026-12-03 | UPDATE | KNOWLEDGE_GRAPH.md | — | grok-4.7 | Adjacency rows; Write Production Go and Test a Go Module paths |
| 2026-12-03 | UPDATE | AGENTS.md | — | grok-4.7 | Write Go tests routing and Test a Go module path |
| 2026-12-03 | UPDATE | wiki/tier3-working/checklists/testing-review.md | references/golang-testing/ | grok-4.7 | Appended Go test-style checks. Python checks kept |
| 2026-12-03 | UPDATE | wiki/tier3-working/golang/overview.md | — | grok-4.7 | Sub-page table and See Also include golang-testing overview |
| 2026-12-03 | UPDATE | wiki/tier3-working/golang/toolchain.md | — | grok-4.7 | Pointer to golang-testing overview. go test command sample unchanged |
| 2026-12-03 | UPDATE | wiki/tier2-core/testing-strategies/overview.md | — | grok-4.7 | See Also: golang-testing overview |
| 2026-12-03 | UPDATE | wiki/tier2-core/testing-strategies/test-pyramid.md | — | grok-4.7 | See Also: golang-testing overview |
| 2026-12-03 | UPDATE | wiki/tier2-core/testing-strategies/property-based-testing.md | — | grok-4.7 | See Also: Go fuzzing as a complement, not a replacement |
| 2026-12-03 | UPDATE | wiki/tier2-core/testing-strategies/mutation-testing.md | — | grok-4.7 | See Also: cover story and golang-testing overview |
| 2026-12-03 | UPDATE | README.md | — | grok-4.7 | Third-party notices for Go, Google style, Uber tables, and go-cmp. Coverage row. Total recounts wiki markdown files |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/SOURCE.txt | typescript-frontend-testing-references.txt | grok-4.7 | Provenance for the TypeScript and frontend testing ingest. Seventeen URLs. Summaries, not reproductions |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/testing-library-principles.md | https://testing-library.com/docs/guiding-principles/ | grok-4.7 | Structured summary. DOM nodes, not component instances |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/testing-library-queries.md | https://testing-library.com/docs/queries/about/ | grok-4.7 | Query variants and priority. Per-query API pages excluded |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/write-tests.md | https://kentcdodds.com/blog/write-tests | grok-4.7 | Structured summary. The 70% coverage figure is marked as made up |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/testing-trophy.md | https://kentcdodds.com/blog/static-vs-unit-vs-integration-vs-e2e-tests | grok-4.7 | Structured summary of the testing trophy. Jest examples are historical where Vitest is the runner |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/rtl-common-mistakes.md | https://kentcdodds.com/blog/common-mistakes-with-react-testing-library | grok-4.7 | Structured summary of the 2020 mistake list |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/testing-implementation-details.md | https://kentcdodds.com/blog/testing-implementation-details | grok-4.7 | Structured summary. Enzyme listings not copied |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/webdev-testing-types.md | https://web.dev/learn/testing | grok-4.7 | Structured summary of the types page. Later modules not fetched |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/webdev-what-to-test.md | https://web.dev/learn/testing/get-started/what-to-test | grok-4.7 | Structured summary. Linked articles not fetched |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/webdev-component-testing.md | https://web.dev/learn/testing/get-started/component-testing | grok-4.7 | Structured summary. fetch stub marked as a sketch that loses to MSW |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/webdev-static-analysis.md | https://web.dev/learn/testing/get-started/static-analysis | grok-4.7 | Structured summary of ESLint and TypeScript static checks |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/vitest-testing-in-practice.md | https://vitest.dev/guide/learn/testing-in-practice | grok-4.7 | Summary from docs source markdown. Rendered page had no body. TodoList listing not copied |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/vitest-testing-types.md | https://vitest.dev/guide/testing-types | grok-4.7 | Summary from docs source markdown. toMatchTypeOf marked deprecated |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/tsd.md | https://github.com/tsdjs/tsd | grok-4.7 | README summary of assertion kinds and file discovery |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/playwright.md | https://playwright.dev/docs/best-practices | grok-4.7 | Structured summary. Linked locator and CI pages not ingested |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/cypress.md | https://docs.cypress.io/app/core-concepts/best-practices | grok-4.7 | Structured summary truncated after baseUrl. data-cy default marked as losing outside Cypress |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/msw.md | https://mswjs.io/guides/best-practices/ | grok-4.7 | Hub returned no body. Summary uses the child guides and the avoid-request-assertions docs page |
| 2026-12-03 | INGEST | references/typescript-frontend-testing/storybook-interaction-tests.md | https://storybook.js.org/docs/writing-tests/interaction-testing | grok-4.7 | Structured summary. Sample getByTestId loses to the page's query priority |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/overview.md | references/typescript-frontend-testing/ | grok-4.7 | Reconciled frontend testing practices. KA5 and the pyramid win on levels, coverage, properties, and mutation score |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/testing-library-principles.md | references/typescript-frontend-testing/testing-library-principles.md | grok-4.7 | DOM nodes, not component instances |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md | references/typescript-frontend-testing/testing-library-queries.md | grok-4.7 | get, query, find, and role-first priority |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/write-tests.md | references/typescript-frontend-testing/write-tests.md | grok-4.7 | Mock less. 70% is not a gate |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/testing-trophy.md | references/typescript-frontend-testing/testing-trophy.md | grok-4.7 | Trophy bands and what each band cannot see |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/rtl-common-mistakes.md | references/typescript-frontend-testing/rtl-common-mistakes.md | grok-4.7 | screen, user-event, query only for absence |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/testing-implementation-details.md | references/typescript-frontend-testing/testing-implementation-details.md | grok-4.7 | Two users. Enzyme rejected |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/webdev-testing-types.md | references/typescript-frontend-testing/webdev-testing-types.md | grok-4.7 | Loose names. Smoke, visual, and regression |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/webdev-what-to-test.md | references/typescript-frontend-testing/webdev-what-to-test.md | grok-4.7 | Use cases, opaque box, bug-first |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/webdev-component-testing.md | references/typescript-frontend-testing/webdev-component-testing.md | grok-4.7 | Providers and children. fetch stub rejected |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/webdev-static-analysis.md | references/typescript-frontend-testing/webdev-static-analysis.md | grok-4.7 | ESLint, strict, untrusted input still needs a test |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/vitest-testing-in-practice.md | references/typescript-frontend-testing/vitest-testing-in-practice.md | grok-4.7 | Contract, one behavior, fast-check, MSW |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/vitest-testing-types.md | references/typescript-frontend-testing/vitest-testing-types.md | grok-4.7 | test-d.ts and --typecheck. toExtend replaces toMatchTypeOf |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/tsd.md | references/typescript-frontend-testing/tsd.md | grok-4.7 | Public .d.ts checks. expectType is strict |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/playwright.md | references/typescript-frontend-testing/playwright.md | grok-4.7 | Role locators, web-first assertions, traces on first retry |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/cypress.md | references/typescript-frontend-testing/cypress.md | grok-4.7 | Secrets, isolation, no numeric wait. Not the default new runner |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/msw.md | references/typescript-frontend-testing/msw.md | grok-4.7 | Happy-path handlers, use, reset, unhandled requests error |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-frontend-testing/storybook-interaction-tests.md | references/typescript-frontend-testing/storybook-interaction-tests.md | grok-4.7 | play and canvas. Test id sample rejected |
| 2026-12-03 | UPDATE | index.md | — | grok-4.7 | Quick Reference, Tier 3 catalog, keyword index, source mapping for typescript-frontend-testing |
| 2026-12-03 | UPDATE | KNOWLEDGE_GRAPH.md | — | grok-4.7 | Adjacency rows and Test a TypeScript or Frontend Module path |
| 2026-12-03 | UPDATE | AGENTS.md | — | grok-4.7 | Write TypeScript or frontend tests routing and named path |
| 2026-12-03 | UPDATE | wiki/tier3-working/checklists/testing-review.md | references/typescript-frontend-testing/ | grok-4.7 | Appended TypeScript and frontend checks. Python and Go checks kept |
| 2026-12-03 | UPDATE | wiki/tier2-core/testing-strategies/overview.md | — | grok-4.7 | See Also: typescript-frontend-testing overview |
| 2026-12-03 | UPDATE | wiki/tier2-core/testing-strategies/test-pyramid.md | — | grok-4.7 | See Also: typescript-frontend-testing overview |
| 2026-12-03 | UPDATE | wiki/tier2-core/testing-strategies/property-based-testing.md | — | grok-4.7 | See Also: Vitest practice page for fast-check |
| 2026-12-03 | UPDATE | wiki/tier2-core/testing-strategies/mutation-testing.md | — | grok-4.7 | See Also: typescript-frontend-testing overview |
| 2026-12-03 | UPDATE | README.md | — | grok-4.7 | Third-party notices for the frontend testing sources. Coverage row. Total is 205 wiki markdown files |
| 2026-12-03 | INGEST | references/golang-production/SOURCE.txt | golang-production-references.txt | grok-4.7 | Provenance for the Go production ingest. Twenty-one URLs. Summaries, not reproductions |
| 2026-12-03 | INGEST | references/golang-production/effective-go.md | https://go.dev/doc/effective_go | grok-4.7 | Structured summary. The 2009 note is kept. Not actively updated |
| 2026-12-03 | INGEST | references/golang-production/code-review-comments.md | https://go.dev/wiki/CodeReviewComments | grok-4.7 | Structured summary. Useful Test Failures points at the testing ingest |
| 2026-12-03 | INGEST | references/golang-production/google-style.md | https://google.github.io/styleguide/go/ | grok-4.7 | Index. Guide is canonical. Decisions are normative. Best practices are neither. CC BY 3.0 |
| 2026-12-03 | INGEST | references/golang-production/google-style-guide.md | https://google.github.io/styleguide/go/guide | grok-4.7 | Structured summary of the canonical guide. No fixed line length |
| 2026-12-03 | INGEST | references/golang-production/google-style-decisions.md | https://google.github.io/styleguide/go/decisions | grok-4.7 | Non-testing sections. Normative, not canonical. Testing sections already ingested |
| 2026-12-03 | INGEST | references/golang-production/google-style-best-practices.md | https://google.github.io/styleguide/go/best-practices | grok-4.7 | Non-testing sections. Neither normative nor canonical. %w is not the default |
| 2026-12-03 | INGEST | references/golang-production/uber-style.md | https://github.com/uber-go/guide/blob/master/style.md | grok-4.7 | Structured summary. Apache-2.0. 99 columns and underscore globals marked as losing |
| 2026-12-03 | INGEST | references/golang-production/go-proverbs.md | https://go-proverbs.github.io/ | grok-4.7 | One-line proverbs. No text license on the page. Talk not reproduced |
| 2026-12-03 | INGEST | references/golang-production/module-layout.md | https://go.dev/doc/modules/layout | grok-4.7 | Guidelines by project kind. No required tree. src/ and pkg/ not discussed |
| 2026-12-03 | INGEST | references/golang-production/package-names.md | https://go.dev/blog/package-names | grok-4.7 | Structured summary of Sameer Ajmani, 2015-02-04 |
| 2026-12-03 | INGEST | references/golang-production/doc-comments.md | https://go.dev/doc/comment | grok-4.7 | Current doc-comment syntax. Examples not copied |
| 2026-12-03 | INGEST | references/golang-production/gofmt.md | https://go.dev/blog/gofmt | grok-4.7 | Structured summary of Andrew Gerrand, 2013-01-23. 70% is not a target |
| 2026-12-03 | INGEST | references/golang-production/error-handling.md | https://go.dev/blog/error-handling-and-go | grok-4.7 | Structured summary of Andrew Gerrand, 2011-07-12. Wrapping patterns marked historical |
| 2026-12-03 | INGEST | references/golang-production/errors-are-values.md | https://go.dev/blog/errors-are-values | grok-4.7 | Structured summary of Rob Pike, 2015-01-12. errWriter is not required |
| 2026-12-03 | INGEST | references/golang-production/go1-13-errors.md | https://go.dev/blog/go1.13-errors | grok-4.7 | Structured summary of Neil and Amsterdam, 2019-10-17. %w, Is, and As |
| 2026-12-03 | INGEST | references/golang-production/error-value-faq.md | https://go.dev/wiki/ErrorValueFAQ | grok-4.7 | FAQ summary. xerrors is only for Go before 1.13 |
| 2026-12-03 | INGEST | references/golang-production/context.md | https://go.dev/blog/context | grok-4.7 | Structured summary of Sameer Ajmani, 2014-07-29. Standard library context |
| 2026-12-03 | INGEST | references/golang-production/context-and-structs.md | https://go.dev/blog/context-and-structs | grok-4.7 | Structured summary of Barkhuysen and Proud, 2021-02-24. Rare retrofit only |
| 2026-12-03 | INGEST | references/golang-production/pipelines.md | https://go.dev/blog/pipelines | grok-4.7 | Structured summary of Sameer Ajmani, 2014-03-13. New cancellation uses context |
| 2026-12-03 | INGEST | references/golang-production/slog.md | https://go.dev/blog/slog | grok-4.7 | Structured summary of Jonathan Amsterdam, 2023-08-22. log/slog in Go 1.21 |
| 2026-12-03 | INGEST | references/golang-production/practical-go.md | https://dave.cheney.net/practical-go/presentations/qcon-china.html | grok-4.7 | Structured summary. No license and no date on the page. Loses on conflict |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/overview.md | references/golang-production/ | grok-4.7 | Reconciled production Go. KA4 wins. Style guide is canonical. Uber 99 and underscore globals lose |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/effective-go.md | references/golang-production/effective-go.md | grok-4.7 | Core language. 2009 text does not cover generics, modules, or later libraries |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/code-review-comments.md | references/golang-production/code-review-comments.md | grok-4.7 | Review laundry list. gofmt first. Tests stay on the testing pages |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/google-style.md | references/golang-production/google-style.md | grok-4.7 | Normative and canonical labels for the three Google documents |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/google-style-guide.md | references/golang-production/google-style-guide.md | grok-4.7 | Principles, gofmt, MixedCaps, no fixed line length |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/google-style-decisions.md | references/golang-production/google-style-decisions.md | grok-4.7 | Names, imports, errors, context, any, crypto/rand. No test contract restated |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/google-style-best-practices.md | references/golang-production/google-style-best-practices.md | grok-4.7 | Encouraged patterns. %w at the end, or a sentinel category first |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/uber-style.md | references/golang-production/uber-style.md | grok-4.7 | Habits kept. 99 columns, underscore globals, and testify rejected |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/go-proverbs.md | references/golang-production/go-proverbs.md | grok-4.7 | Orientation. A proverb is not an exception |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/module-layout.md | references/golang-production/module-layout.md | grok-4.7 | Layout by project kind. internal and cmd are not required for a basic module |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/package-names.md | references/golang-production/package-names.md | grok-4.7 | Short names, no stutter, no grab-bag package |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/doc-comments.md | references/golang-production/doc-comments.md | grok-4.7 | Doc links and Deprecated: |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/gofmt.md | references/golang-production/gofmt.md | grok-4.7 | gofmt -w and -r. The post does not mention goimports |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/error-handling.md | references/golang-production/error-handling.md | grok-4.7 | Error interface. 2011 wrapping patterns are historical |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/errors-are-values.md | references/golang-production/errors-are-values.md | grok-4.7 | Handle an error once. Do not hide the check |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/go1-13-errors.md | references/golang-production/go1-13-errors.md | grok-4.7 | Wrapping contract. Do not wrap an implementation detail |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/error-value-faq.md | references/golang-production/error-value-faq.md | grok-4.7 | When to wrap. Standard library errors and fmt |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/context.md | references/golang-production/context.md | grok-4.7 | Deadline, cancel, and request values. Package context |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/context-and-structs.md | references/golang-production/context-and-structs.md | grok-4.7 | Do not store a Context. Rare compatibility retrofit only |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/pipelines.md | references/golang-production/pipelines.md | grok-4.7 | Pipeline stages. New code cancels with context |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/slog.md | references/golang-production/slog.md | grok-4.7 | log/slog for a new service. Does not weaken OWASP A09 |
| 2026-12-03 | CREATE | wiki/tier3-working/golang-production/practical-go.md | references/golang-production/practical-go.md | grok-4.7 | Cheney's advice. Package-size default loses to the module and Google pages |
| 2026-12-03 | UPDATE | index.md | — | grok-4.7 | Quick Reference, Tier 3 catalog, keyword index, source mapping for golang-production |
| 2026-12-03 | UPDATE | KNOWLEDGE_GRAPH.md | — | grok-4.7 | Adjacency rows and Write Production Go path |
| 2026-12-03 | UPDATE | AGENTS.md | — | grok-4.7 | Write Go code routing and Write production Go path |
| 2026-12-03 | UPDATE | wiki/tier3-working/checklists/pre-commit.md | references/golang-production/ | grok-4.7 | Appended Go production checks. Python and existing Go checks kept |
| 2026-12-03 | UPDATE | wiki/tier3-working/golang/overview.md | — | grok-4.7 | Sub-page table and See Also include golang-production overview |
| 2026-12-03 | UPDATE | wiki/tier3-working/golang/idioms.md | — | grok-4.7 | See Also: golang-production overview |
| 2026-12-03 | UPDATE | wiki/tier3-working/golang/concurrency.md | — | grok-4.7 | See Also: context and pipelines |
| 2026-12-03 | UPDATE | wiki/tier3-working/golang/toolchain.md | — | grok-4.7 | See Also: golang-production overview and gofmt |
| 2026-12-03 | UPDATE | wiki/tier3-working/observability/structured-logging.md | — | grok-4.7 | See Also: slog |
| 2026-12-03 | UPDATE | wiki/tier3-working/observability/overview.md | — | grok-4.7 | See Also: slog |
| 2026-12-03 | UPDATE | README.md | — | grok-4.7 | Third-party notices for the Go production sources. Coverage row. Total is 227 wiki markdown files |
| 2026-12-04 | UPDATE | wiki/tier1-sources/swebok-v4/ka02-architecture.md | — | grok-4.7 | See Also: cap-pacelc, fallacies, twelve-factor-app/factors, design-review. Removed adr-template; the ADR template is in this page |
| 2026-12-04 | UPDATE | wiki/tier1-sources/swebok-v4/ka03-design.md | — | grok-4.7 | See Also: protocols and ABCs retargeted to python/type-system; dataclasses retargeted to python/idioms |
| 2026-12-04 | UPDATE | wiki/tier1-sources/swebok-v4/ka04-construction.md | — | grok-4.7 | See Also: pep8-style retargeted to pep-008-style; type-hints retargeted to python/type-system |
| 2026-12-04 | UPDATE | wiki/tier1-sources/swebok-v4/ka05-testing.md | — | grok-4.7 | See Also: definition-of-done retargeted to engineering-playbook/agile-development |
| 2026-12-04 | UPDATE | wiki/tier1-sources/swebok-v4/ka12-quality.md | — | grok-4.7 | See Also: definition-of-done retargeted to engineering-playbook/agile-development |
| 2026-12-04 | UPDATE | wiki/tier1-sources/swebok-v4/ka13-security.md | — | grok-4.7 | See Also: owasp/top10 retargeted to top10-2021-overview; secure-coding retargeted to python-pyscg |
| 2026-12-04 | UPDATE | wiki/tier1-sources/swebok-v4/ka14-professional-practice.md | — | grok-4.7 | See Also: ethics path corrected to acm-ieee-ethics/code-of-ethics |
| 2026-12-04 | UPDATE | wiki/tier2-core/data-mesh/overview.md | — | grok-4.7 | See Also: DDD paths corrected to the files on disk |
| 2026-12-04 | UPDATE | wiki/tier1-sources/martin-fowler/martin-fowler-bounded-context.md | — | grok-4.7 | Template sections added. Abstract kept. The 2026-05-19 CREATE row names a path this file never had |
| 2026-12-04 | UPDATE | wiki/tier1-sources/eric-evans/domainlanguage-ddd-reference.md | — | grok-4.7 | Template sections added. Abstract kept. The 2026-05-19 CREATE row names a path this file never had. references/domainlanguage-ddd-reference.md was never committed |
| 2026-12-04 | UPDATE | wiki/tier3-working/ddd/overview.md | references/ddd-crew-welcome-to-ddd.md | grok-4.7 | Template sections added. Abstract kept. Identical duplicate removed |
| 2026-12-04 | DELETE | wiki/tier3-working/ddd/ddd-crew-welcome-to-ddd.md | references/ddd-crew-welcome-to-ddd.md | grok-4.7 | Byte-identical to ddd/overview.md. Overview kept as the directory entry |
| 2026-12-04 | UPDATE | wiki/tier3-working/awesome-ddd/overview.md | references/awesome-ddd.md | grok-4.7 | Template sections added. Abstract kept |
| 2026-12-04 | UPDATE | index.md | — | grok-4.7 | DDD catalog paths, keyword rows, and source map now match the files on disk. Fowler and Evans raw reference files are not in references/ |
| 2026-12-04 | UPDATE | KNOWLEDGE_GRAPH.md | — | grok-4.7 | Adjacency rows for Evans, Fowler bounded context, DDD Crew, awesome-ddd, and data mesh |
| 2026-12-04 | UPDATE | references/golang-testing/SOURCE.txt | references/golang-testing/golang-testing-references.txt | grok-4.7 | URL list moved from the repository root into references/golang-testing/ |
| 2026-12-04 | UPDATE | README.md | — | grok-4.7 | Wiki markdown total is 226 after the duplicate DDD page was removed |
| 2026-12-03 | INGEST | references/typescript-react-frontend/SOURCE.txt | typescript-react-frontend-production-references.txt | grok-4.7 | Provenance for the TypeScript and React production ingest. Twenty-three URLs. Summaries, not reproductions |
| 2026-12-03 | INGEST | references/typescript-react-frontend/google-style.md | https://google.github.io/styleguide/tsguide.html | grok-4.7 | Structured summary. CC BY 3.0. Empty column and formatter anchors. Applies to code meant to import into Google |
| 2026-12-03 | INGEST | references/typescript-react-frontend/tsconfig-strict.md | https://www.typescriptlang.org/tsconfig/strict | grok-4.7 | Nine family flags. Not the typescript-eslint preset of the same name |
| 2026-12-03 | INGEST | references/typescript-react-frontend/declaration-files.md | https://www.typescriptlang.org/docs/handbook/declaration-files/do-s-and-don-ts.html | grok-4.7 | .d.ts rules. Not an application-code any ban |
| 2026-12-03 | INGEST | references/typescript-react-frontend/narrowing.md | https://www.typescriptlang.org/docs/handbook/2/narrowing.html | grok-4.7 | Handbook narrowing. Truncated HTML was completed from the website source |
| 2026-12-03 | INGEST | references/typescript-react-frontend/typescript-eslint-configs.md | https://typescript-eslint.io/users/configs/ | grok-4.7 | Preset names. Rule sources were not read. Do not extend all |
| 2026-12-03 | INGEST | references/typescript-react-frontend/typed-linting.md | https://typescript-eslint.io/getting-started/typed-linting/ | grok-4.7 | projectService and a type-checked preset. Linked FAQs were not ingested |
| 2026-12-03 | INGEST | references/typescript-react-frontend/rules-of-react.md | https://react.dev/reference/rules | grok-4.7 | Idempotent render and top-level hooks. CC BY 4.0 |
| 2026-12-03 | INGEST | references/typescript-react-frontend/thinking-in-react.md | https://react.dev/learn/thinking-in-react | grok-4.7 | Minimal state in the closest common parent. No store |
| 2026-12-03 | INGEST | references/typescript-react-frontend/keeping-components-pure.md | https://react.dev/learn/keeping-components-pure | grok-4.7 | Same inputs, same JSX. Effects are a last resort |
| 2026-12-03 | INGEST | references/typescript-react-frontend/you-might-not-need-an-effect.md | https://react.dev/learn/you-might-not-need-an-effect | grok-4.7 | Derive in render. Fetch Effect is allowed when there is no framework data API |
| 2026-12-03 | INGEST | references/typescript-react-frontend/choosing-state-structure.md | https://react.dev/learn/choosing-the-state-structure | grok-4.7 | One status, no derived copies, store an id |
| 2026-12-03 | INGEST | references/typescript-react-frontend/sharing-state.md | https://react.dev/learn/sharing-state-between-components | grok-4.7 | Lift state. The page does not mention context |
| 2026-12-03 | INGEST | references/typescript-react-frontend/strict-mode.md | https://react.dev/reference/react/StrictMode | grok-4.7 | Development-only extra render and effect setup |
| 2026-12-03 | INGEST | references/typescript-react-frontend/eslint-plugin-react-hooks.md | https://raw.githubusercontent.com/facebook/react/main/packages/eslint-plugin-react-hooks/README.md | grok-4.7 | README from the raw URL. MIT. Preset membership of rule ids is not stated |
| 2026-12-03 | INGEST | references/typescript-react-frontend/react-typescript.md | https://react.dev/learn/typescript | grok-4.7 | Props, events, state, context. No useRef or React.FC lesson |
| 2026-12-03 | INGEST | references/typescript-react-frontend/modern-web-guidance.md | https://developer.chrome.com/docs/modern-web-guidance/guides | grok-4.7 | Hub plus 213 guides. Samples are not dependencies. No Vitals bands |
| 2026-12-03 | INGEST | references/typescript-react-frontend/webdev-accessibility.md | https://web.dev/learn/accessibility | grok-4.7 | 21 modules. Quizzes and videos skipped. Criterion count loses to the quick reference |
| 2026-12-03 | INGEST | references/typescript-react-frontend/wcag-22.md | https://www.w3.org/WAI/WCAG22/quickref/ | grok-4.7 | 87 headings with number, name, and level. Techniques not copied. 4.1.1 is not 2.2 |
| 2026-12-03 | INGEST | references/typescript-react-frontend/mdn-html-accessibility.md | https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML | grok-4.7 | Semantic HTML. CC BY-SA |
| 2026-12-03 | INGEST | references/typescript-react-frontend/mdn-css-javascript-accessibility.md | https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/CSS_and_JavaScript | grok-4.7 | Focus, color, keyboard. The page does not mention prefers-reduced-motion |
| 2026-12-03 | INGEST | references/typescript-react-frontend/aria-apg.md | https://www.w3.org/WAI/ARIA/apg/ | grok-4.7 | Informative guide. 30 pattern names. Pattern pages were not opened |
| 2026-12-03 | INGEST | references/typescript-react-frontend/webdev-performance.md | https://web.dev/learn/performance | grok-4.7 | Course modules. No LCP, INP, or CLS good bands |
| 2026-12-03 | INGEST | references/typescript-react-frontend/web-vitals.md | https://web.dev/articles/vitals | grok-4.7 | LCP 2.5s, INP 200ms, CLS 0.1 at p75. Child metric pages read. No Lighthouse score gate |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/overview.md | references/typescript-react-frontend/ | grok-4.7 | Reconciled production UI. KA4, OWASP, WCAG 2.2, React docs, and compiler strict win |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/google-style.md | references/typescript-react-frontend/google-style.md | grok-4.7 | Google musts stay inside that guide. No column gate |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/tsconfig-strict.md | references/typescript-react-frontend/tsconfig-strict.md | grok-4.7 | Family flags. Explicit any is not a noImplicitAny error |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/declaration-files.md | references/typescript-react-frontend/declaration-files.md | grok-4.7 | Declaration files only |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/narrowing.md | references/typescript-react-frontend/narrowing.md | grok-4.7 | Narrow unions. Not a validator for untrusted input |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/typescript-eslint-configs.md | references/typescript-react-frontend/typescript-eslint-configs.md | grok-4.7 | recommended or recommended-type-checked. all is rejected |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/typed-linting.md | references/typescript-react-frontend/typed-linting.md | grok-4.7 | projectService. Not compiler strict |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/rules-of-react.md | references/typescript-react-frontend/rules-of-react.md | grok-4.7 | Pure render and hook call rules |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/thinking-in-react.md | references/typescript-react-frontend/thinking-in-react.md | grok-4.7 | Split the UI. No context added |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/keeping-components-pure.md | references/typescript-react-frontend/keeping-components-pure.md | grok-4.7 | Purity. Last resort is not a fetch ban |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/you-might-not-need-an-effect.md | references/typescript-react-frontend/you-might-not-need-an-effect.md | grok-4.7 | Effect catalog. setState-during-render stays inside the page's limits |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/choosing-state-structure.md | references/typescript-react-frontend/choosing-state-structure.md | grok-4.7 | State shape. Immer is optional |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/sharing-state.md | references/typescript-react-frontend/sharing-state.md | grok-4.7 | Lift state. Do not invent a store |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/strict-mode.md | references/typescript-react-frontend/strict-mode.md | grok-4.7 | Dev-only double invoke |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/eslint-plugin-react-hooks.md | references/typescript-react-frontend/eslint-plugin-react-hooks.md | grok-4.7 | Plugin enforces. React docs define |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/react-typescript.md | references/typescript-react-frontend/react-typescript.md | grok-4.7 | Typing patterns the page teaches. No invented useRef section |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/modern-web-guidance.md | references/typescript-react-frontend/modern-web-guidance.md | grok-4.7 | Agent-facing rules. Catalog stays in the reference file |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/webdev-accessibility.md | references/typescript-react-frontend/webdev-accessibility.md | grok-4.7 | Course habits. Does not set the criterion list |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/wcag-22.md | references/typescript-react-frontend/wcag-22.md | grok-4.7 | Grouped agent actions. No invented AA mandate |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/mdn-html-accessibility.md | references/typescript-react-frontend/mdn-html-accessibility.md | grok-4.7 | Native HTML before ARIA |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/mdn-css-javascript-accessibility.md | references/typescript-react-frontend/mdn-css-javascript-accessibility.md | grok-4.7 | Focus and color. Recommendation still wins |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/aria-apg.md | references/typescript-react-frontend/aria-apg.md | grok-4.7 | APG is not a specification |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/webdev-performance.md | references/typescript-react-frontend/webdev-performance.md | grok-4.7 | Course rules. Bands stay on the Vitals page |
| 2026-12-03 | CREATE | wiki/tier3-working/typescript-react-frontend/web-vitals.md | references/typescript-react-frontend/web-vitals.md | grok-4.7 | Field bands. Does not waive OWASP |
| 2026-12-03 | UPDATE | index.md | — | grok-4.7 | Quick Reference, Tier 3 catalog, keyword index, source mapping for typescript-react-frontend |
| 2026-12-03 | UPDATE | KNOWLEDGE_GRAPH.md | — | grok-4.7 | Adjacency rows and Write Production TypeScript or React path |
| 2026-12-03 | UPDATE | AGENTS.md | — | grok-4.7 | Write TypeScript or React routing and named path |
| 2026-12-03 | UPDATE | wiki/tier3-working/checklists/pre-commit.md | references/typescript-react-frontend/ | grok-4.7 | Appended TypeScript and React checks. Existing checks kept |
| 2026-12-03 | UPDATE | wiki/tier3-working/checklists/code-review.md | references/typescript-react-frontend/ | grok-4.7 | Appended a TypeScript and React review section |
| 2026-12-03 | UPDATE | wiki/tier3-working/typescript-frontend-testing/overview.md | — | grok-4.7 | See Also: typescript-react-frontend overview |
| 2026-12-03 | UPDATE | wiki/tier3-working/typescript-frontend-testing/webdev-static-analysis.md | — | grok-4.7 | See Also: tsconfig strict and typescript-eslint configs |
| 2026-12-03 | UPDATE | README.md | — | grok-4.7 | Third-party notices. Coverage row. Wiki markdown total is 250 |
| 2026-12-03 | INGEST | references/react-testing/SOURCE.txt | react-testing-references.txt | grok-4.7 | Provenance for the React testing ingest. Fourteen URLs. Summaries, not reproductions |
| 2026-12-03 | INGEST | references/react-testing/rtl-intro.md | https://testing-library.com/docs/react-testing-library/intro/ | grok-4.7 | Structured summary. DOM nodes. Not a runner |
| 2026-12-03 | INGEST | references/react-testing/rtl-faq.md | https://testing-library.com/docs/react-testing-library/faq/ | grok-4.7 | Structured summary. fireEvent samples marked as losing to user-event |
| 2026-12-03 | INGEST | references/react-testing/migrate-from-enzyme.md | https://testing-library.com/docs/react-testing-library/migrate-from-enzyme/ | grok-4.7 | Structured summary. Welcome listing not copied |
| 2026-12-03 | INGEST | references/react-testing/rtl-setup.md | https://testing-library.com/docs/react-testing-library/setup/ | grok-4.7 | Structured summary. data-cy factory marked as losing. Jest 24 note historical |
| 2026-12-03 | INGEST | references/react-testing/rtl-api.md | https://testing-library.com/docs/react-testing-library/api/ | grok-4.7 | Structured summary of render, renderHook, and configure |
| 2026-12-03 | INGEST | references/react-testing/user-event.md | https://testing-library.com/docs/user-event/intro/ | grok-4.7 | v14 summary. Setup, options, and utility pages included because the intro requires them |
| 2026-12-03 | INGEST | references/react-testing/jest-dom.md | https://testing-library.com/docs/ecosystem-jest-dom/ | grok-4.7 | Ecosystem page plus README. Matcher bodies after toHaveAccessibleDescription not read |
| 2026-12-03 | INGEST | references/react-testing/eslint-plugin-testing-library.md | https://github.com/testing-library/eslint-plugin-testing-library | grok-4.7 | README summary. React preset membership from the table. Per-rule docs excluded |
| 2026-12-03 | INGEST | references/react-testing/react-act.md | https://react.dev/reference/react/act | grok-4.7 | Structured summary. await act. Sync form marked for removal |
| 2026-12-03 | INGEST | references/react-testing/react-dom-test-utils.md | https://react.dev/warnings/react-dom-test-utils | grok-4.7 | Structured summary. act moved to react. Other APIs removed |
| 2026-12-03 | INGEST | references/react-testing/test-isolation.md | https://kentcdodds.com/blog/test-isolation-with-react | grok-4.7 | Structured summary. 2018 user-event calls marked historical |
| 2026-12-03 | INGEST | references/react-testing/act-warning.md | https://kentcdodds.com/blog/fix-the-not-wrapped-in-act-warning | grok-4.7 | Structured summary. Sync act and react-dom/test-utils import marked historical |
| 2026-12-03 | INGEST | references/react-testing/custom-hooks.md | https://kentcdodds.com/blog/how-to-test-custom-react-hooks | grok-4.7 | Structured summary. useUndo reducer not copied |
| 2026-12-03 | INGEST | references/react-testing/nextjs-testing.md | https://nextjs.org/docs/app/guides/testing | grok-4.7 | Overview only. Linked Cypress, Jest, Playwright, and Vitest guides not fetched |
| 2026-12-03 | CREATE | wiki/tier3-working/react-testing/overview.md | references/react-testing/ | grok-4.7 | Reconciled React component tests. KA5, the pyramid, and the frontend testing pages win on conflict |
| 2026-12-03 | CREATE | wiki/tier3-working/react-testing/rtl-intro.md | references/react-testing/rtl-intro.md | grok-4.7 | DOM nodes. Vitest remains the new runner |
| 2026-12-03 | CREATE | wiki/tier3-working/react-testing/rtl-api.md | references/react-testing/rtl-api.md | grok-4.7 | render, renderHook, Strict Mode option |
| 2026-12-03 | CREATE | wiki/tier3-working/react-testing/rtl-setup.md | references/react-testing/rtl-setup.md | grok-4.7 | Providers and cleanup. data-cy factory rejected |
| 2026-12-03 | CREATE | wiki/tier3-working/react-testing/rtl-faq.md | references/react-testing/rtl-faq.md | grok-4.7 | Boundaries, mocks, tree height. selectOptions replaces the select sample |
| 2026-12-03 | CREATE | wiki/tier3-working/react-testing/migrate-from-enzyme.md | references/react-testing/migrate-from-enzyme.md | grok-4.7 | Incremental port. No instance or state |
| 2026-12-03 | CREATE | wiki/tier3-working/react-testing/user-event.md | references/react-testing/user-event.md | grok-4.7 | setup before render. advanceTimers. delay null rejected |
| 2026-12-03 | CREATE | wiki/tier3-working/react-testing/jest-dom.md | references/react-testing/jest-dom.md | grok-4.7 | Runner imports and matcher choice. Deprecated names rejected |
| 2026-12-03 | CREATE | wiki/tier3-working/react-testing/eslint-plugin-testing-library.md | references/react-testing/eslint-plugin-testing-library.md | grok-4.7 | React preset plus the two user-event rules the preset omits |
| 2026-12-03 | CREATE | wiki/tier3-working/react-testing/react-act.md | references/react-testing/react-act.md | grok-4.7 | await act. Direct calls only outside RTL helpers |
| 2026-12-03 | CREATE | wiki/tier3-working/react-testing/react-dom-test-utils.md | references/react-testing/react-dom-test-utils.md | grok-4.7 | Import path retired |
| 2026-12-03 | CREATE | wiki/tier3-working/react-testing/test-isolation.md | references/react-testing/test-isolation.md | grok-4.7 | One render per test. One use case may hold several assertions |
| 2026-12-03 | CREATE | wiki/tier3-working/react-testing/act-warning.md | references/react-testing/act-warning.md | grok-4.7 | The warning is a missing assertion |
| 2026-12-03 | CREATE | wiki/tier3-working/react-testing/custom-hooks.md | references/react-testing/custom-hooks.md | grok-4.7 | Example component first. renderHook for a published hook |
| 2026-12-03 | CREATE | wiki/tier3-working/react-testing/nextjs-testing.md | references/react-testing/nextjs-testing.md | grok-4.7 | Async Server Components use end-to-end tests |
| 2026-12-03 | UPDATE | index.md | — | grok-4.7 | Quick Reference, Tier 3 catalog, keyword index, source mapping for react-testing |
| 2026-12-03 | UPDATE | KNOWLEDGE_GRAPH.md | — | grok-4.7 | Adjacency rows and TypeScript or React navigation paths |
| 2026-12-03 | UPDATE | AGENTS.md | — | grok-4.7 | React testing added to TypeScript and frontend test routing |
| 2026-12-03 | UPDATE | wiki/tier3-working/checklists/testing-review.md | references/react-testing/ | grok-4.7 | Appended React component checks. Existing checks kept |
| 2026-12-03 | UPDATE | wiki/tier3-working/typescript-frontend-testing/overview.md | — | grok-4.7 | See Also: react-testing overview |
| 2026-12-03 | UPDATE | wiki/tier3-working/typescript-react-frontend/overview.md | — | grok-4.7 | See Also: react-testing overview |
| 2026-12-03 | UPDATE | wiki/tier2-core/testing-strategies/overview.md | — | grok-4.7 | See Also: react-testing overview |
| 2026-12-03 | UPDATE | README.md | — | grok-4.7 | Third-party notices. Coverage row. Wiki markdown total is 265 |
| 2026-12-17 | INGEST | references/design-heuristics/SOURCE.txt | five requested URLs plus two Ousterhout course pages | grok-4.7 | Provenance. Book text not ingested. Summaries, not reproductions |
| 2026-12-17 | INGEST | references/design-heuristics/ousterhout-book-page.md | https://web.stanford.edu/~ouster/cgi-bin/book.php | grok-4.7 | Second-edition notice only. Extract PDF not fetched. Chapter titles named, chapter text not read |
| 2026-12-17 | INGEST | references/design-heuristics/ousterhout-modular-design.md | https://web.stanford.edu/~ouster/cgi-bin/cs190-winter18/lecture.php?topic=modularDesign | grok-4.7 | Winter 2018 notes. Public statement of deep and shallow modules. Course files not opened |
| 2026-12-17 | INGEST | references/design-heuristics/ousterhout-aposd-discussion-2024.md | https://web.stanford.edu/~ouster/cs190-winter24/lectures/aposd/ | grok-4.7 | Agenda only. Define-errors warning recorded. Topic names are not chapter rules |
| 2026-12-17 | INGEST | references/design-heuristics/metz-wrong-abstraction.md | https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction | grok-4.7 | Structured summary. Talk and 99 Bottles not ingested |
| 2026-12-17 | INGEST | references/design-heuristics/fowler-yagni.md | https://martinfowler.com/bliki/Yagni.html | grok-4.7 | Four costs and the malleability boundary. Kohavi fraction is a citation, not a gate |
| 2026-12-17 | INGEST | references/design-heuristics/fowler-beck-design-rules.md | https://martinfowler.com/bliki/BeckDesignRules.html | grok-4.7 | Four rules in priority order. White Book cited, not read |
| 2026-12-17 | INGEST | references/design-heuristics/wikipedia-rule-of-three.md | https://en.wikipedia.org/wiki/Rule_of_three_(computer_programming) | grok-4.7 | CC BY-SA 4.0. Count and Don Roberts attribution. Refactoring (1999) not read |
| 2026-12-17 | CREATE | wiki/tier2-core/design-heuristics/overview.md | references/design-heuristics/ | grok-4.7 | Order of application. KA3, KA7, and SOLID win |
| 2026-12-17 | CREATE | wiki/tier2-core/design-heuristics/deep-modules.md | references/design-heuristics/ousterhout-modular-design.md | grok-4.7 | Depth test from the 2018 notes. Book body excluded. Line counts are not gates |
| 2026-12-17 | CREATE | wiki/tier2-core/design-heuristics/yagni.md | references/design-heuristics/fowler-yagni.md | grok-4.7 | Presumptive features and the four costs. Refactoring and tests are not violations |
| 2026-12-17 | CREATE | wiki/tier2-core/design-heuristics/beck-design-rules.md | references/design-heuristics/fowler-beck-design-rules.md | grok-4.7 | Passes the tests, reveals intention, no duplication, fewest elements |
| 2026-12-17 | CREATE | wiki/tier2-core/design-heuristics/rule-of-three.md | references/design-heuristics/wikipedia-rule-of-three.md | grok-4.7 | Two copies do not require extraction. The third copy does |
| 2026-12-17 | CREATE | wiki/tier2-core/design-heuristics/wrong-abstraction.md | references/design-heuristics/metz-wrong-abstraction.md | grok-4.7 | Inline a helper that has grown per-caller conditionals |
| 2026-12-17 | UPDATE | index.md | — | grok-4.7 | Quick Reference, Tier 2 catalog, keywords, source mapping for design-heuristics |
| 2026-12-17 | UPDATE | KNOWLEDGE_GRAPH.md | — | grok-4.7 | Adjacency rows. Design a New Service, Design a Python Module, and Write Production Python include the overview |
| 2026-12-17 | UPDATE | AGENTS.md | — | grok-4.7 | Service, detailed-design, and write-Python routing include design-heuristics |
| 2026-12-17 | UPDATE | wiki/tier3-working/checklists/design-review.md | references/design-heuristics/ | grok-4.7 | Appended module-depth checks. Existing checks kept |
| 2026-12-17 | UPDATE | wiki/tier3-working/software-design-practices/overview.md | — | grok-4.7 | Yagni, extraction, and depth defer to the Tier 2 pages |
| 2026-12-17 | UPDATE | wiki/tier3-working/software-design-practices/foord-30-practices.md | — | grok-4.7 | See Also and a pointer. Foord's Python consequences kept |
| 2026-12-17 | UPDATE | wiki/tier3-working/software-design-practices/nsls-ii-principles.md | — | grok-4.7 | Wide-over-deep disambiguated from a deep module |
| 2026-12-17 | UPDATE | wiki/tier3-working/software-design-practices/hitchhikers-style.md | — | grok-4.7 | Yagni sentence points at the Tier 2 page |
| 2026-12-17 | UPDATE | wiki/tier3-working/software-design-practices/wikipedia-coding-practices.md | — | grok-4.7 | Reuse row points at yagni and the rule of three |
| 2026-12-17 | UPDATE | wiki/tier2-core/solid-principles/overview.md | — | grok-4.7 | See Also: design-heuristics overview |
| 2026-12-17 | UPDATE | wiki/tier2-core/design-patterns/overview.md | — | grok-4.7 | See Also: design-heuristics overview |
| 2026-12-17 | UPDATE | wiki/tier3-working/golang-production/practical-go.md | — | grok-4.7 | See Also: deep-modules. Define-errors credit already on the page |
| 2026-12-17 | UPDATE | README.md | — | grok-4.7 | Third-party notices. Coverage row. Wiki markdown total is 271 |
| 2026-12-21 | INGEST | references/shell/SOURCE.txt | shell-references.txt | claude-opus-5-5 | Provenance for the shell ingest. Summaries, except the verbatim field notes |
| 2026-12-21 | INGEST | references/shell/field-notes.md | user message | claude-opus-5-5 | Verbatim. Author not stated. Errors corrected in the wiki, not in this file |
| 2026-12-21 | INGEST | references/shell/posix-shell-language.md | https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html | claude-opus-5-5 | Issue 8. pipefail and dollar-single-quotes are new. Expansion and grammar sections not read closely |
| 2026-12-21 | INGEST | references/shell/bash-pitfalls.md | https://mywiki.wooledge.org/BashPitfalls | claude-opus-5-5 | Pitfalls 1 to 61. 62 to 65 by title only |
| 2026-12-21 | INGEST | references/shell/bashfaq-105.md | https://mywiki.wooledge.org/BashFAQ/105 | claude-opus-5-5 | set -e cases. Answers page not ingested |
| 2026-12-21 | INGEST | references/shell/google-shell-style.md | https://google.github.io/styleguide/shellguide.html | claude-opus-5-5 | Structured summary. Bash only |
| 2026-12-21 | INGEST | references/shell/shellcheck-wiki.md | https://www.shellcheck.net/wiki/ | claude-opus-5-5 | Index and eight pages. Other per-code pages excluded |
| 2026-12-21 | INGEST | references/shell/test-tools.md | references/shell/SOURCE.txt | claude-opus-5-5 | bats-core, ShellSpec, shUnit2, shfmt. ShellSpec README truncated |
| 2026-12-21 | INGEST | references/shell/local-checks.md | — | claude-opus-5-5 | Claims run on dash 0.5.12, Bash 5.2.21, BusyBox 1.36.1, ShellCheck 0.12.0 |
| 2026-12-21 | CREATE | wiki/tier3-working/shell/overview.md | references/shell/ | claude-opus-5-5 | Reconciled shell practice. Corrects the field notes on trap, pipefail, coverage, and BusyBox flags |
| 2026-12-21 | CREATE | wiki/tier3-working/shell/posix-shell-language.md | references/shell/posix-shell-language.md | claude-opus-5-5 | Kept at Tier 3. Promotion to Tier 1 needs human approval |
| 2026-12-21 | CREATE | wiki/tier3-working/shell/error-handling.md | references/shell/bashfaq-105.md | claude-opus-5-5 | set -e exceptions, signal traps that exit, atomic writes |
| 2026-12-21 | CREATE | wiki/tier3-working/shell/bash-pitfalls.md | references/shell/bash-pitfalls.md | claude-opus-5-5 | Wrong and right forms by pitfall number |
| 2026-12-21 | CREATE | wiki/tier3-working/shell/google-shell-style.md | references/shell/google-shell-style.md | claude-opus-5-5 | Default for new Bash. Musts bind only at Google |
| 2026-12-21 | CREATE | wiki/tier3-working/shell/shellcheck.md | references/shell/shellcheck-wiki.md | claude-opus-5-5 | Key codes, directives, and three gaps |
| 2026-12-21 | CREATE | wiki/tier3-working/shell/testing.md | references/shell/test-tools.md | claude-opus-5-5 | Tool choice and an executed worked example |
| 2026-12-21 | UPDATE | index.md | — | claude-opus-5-5 | Quick Reference, Tier 3 catalog, keywords, source mapping for shell |
| 2026-12-21 | UPDATE | KNOWLEDGE_GRAPH.md | — | claude-opus-5-5 | Adjacency rows and the Write or Test a Shell Script path |
| 2026-12-21 | UPDATE | AGENTS.md | — | claude-opus-5-5 | Shell script and shell test routing |
| 2026-12-21 | UPDATE | wiki/tier3-working/checklists/pre-commit.md | references/shell/ | claude-opus-5-5 | Appended shell checks. Existing checks kept |
| 2026-12-21 | UPDATE | wiki/tier3-working/checklists/code-review.md | references/shell/ | claude-opus-5-5 | Appended shell checks. Existing checks kept |
| 2026-12-21 | UPDATE | wiki/tier3-working/checklists/testing-review.md | references/shell/ | claude-opus-5-5 | Appended shell test checks. Existing checks kept |
| 2026-12-21 | UPDATE | wiki/tier2-core/testing-strategies/overview.md | — | claude-opus-5-5 | See Also: shell testing |
| 2026-12-21 | UPDATE | README.md | — | claude-opus-5-5 | Third-party notices. Coverage row. Wiki markdown total is 278 |
| 2026-12-21 | INGEST | references/github-actions/SOURCE.txt | github-actions-references.txt | claude-opus-5-5 | Provenance. Summaries, except the verbatim field notes |
| 2026-12-21 | INGEST | references/github-actions/field-notes.md | user message | claude-opus-5-5 | Verbatim. Author not stated. Corrections are in the wiki, not in this file |
| 2026-12-21 | INGEST | references/github-actions/github-docs.md | https://docs.github.com/en/actions/reference/security/secure-use | claude-opus-5-5 | Plus the lockfile, pull_request_target, syntax, and events pages. Syntax and events searched, not read whole |
| 2026-12-21 | INGEST | references/github-actions/untrusted-input.md | https://securitylab.github.com/resources/github-actions-untrusted-input/ | claude-opus-5-5 | Structured summary. Published 2021 |
| 2026-12-21 | INGEST | references/github-actions/zizmor.md | https://docs.zizmor.sh/audits/ | claude-opus-5-5 | Audits and usage. Part read through an extracted summary |
| 2026-12-21 | INGEST | references/github-actions/scorecard.md | https://github.com/ossf/scorecard/blob/main/docs/checks.md | claude-opus-5-5 | Three workflow checks only |
| 2026-12-21 | INGEST | references/github-actions/tools.md | references/github-actions/SOURCE.txt | claude-opus-5-5 | actionlint, pinact, act, and checkout |
| 2026-12-21 | INGEST | references/github-actions/local-checks.md | — | claude-opus-5-5 | Claims run with actionlint 1.7.12, zizmor 1.33.1, pinact 5.0.2 |
| 2026-12-21 | CREATE | wiki/tier3-working/github-actions/overview.md | references/github-actions/ | claude-opus-5-5 | Reconciled practice. Corrects the field notes on lockfiles, privileged triggers, the checkout token, and concurrency |
| 2026-12-21 | CREATE | wiki/tier3-working/github-actions/security.md | references/github-actions/github-docs.md | claude-opus-5-5 | Injection, triggers, dependency locking, credentials, runners |
| 2026-12-21 | CREATE | wiki/tier3-working/github-actions/tooling.md | references/github-actions/tools.md | claude-opus-5-5 | Tool gaps and a checked worked example |
| 2026-12-21 | UPDATE | index.md | — | claude-opus-5-5 | Quick Reference, Tier 3 catalog, keywords, source mapping for GitHub Actions |
| 2026-12-21 | UPDATE | KNOWLEDGE_GRAPH.md | — | claude-opus-5-5 | Adjacency rows and the Write or Review a GitHub Actions Workflow path |
| 2026-12-21 | UPDATE | AGENTS.md | — | claude-opus-5-5 | GitHub Actions routing |
| 2026-12-21 | UPDATE | wiki/tier3-working/checklists/pre-commit.md | references/github-actions/ | claude-opus-5-5 | Added GitHub Actions checks. Existing checks kept |
| 2026-12-21 | UPDATE | wiki/tier3-working/checklists/code-review.md | references/github-actions/ | claude-opus-5-5 | Added GitHub Actions checks. Existing checks kept |
| 2026-12-21 | UPDATE | wiki/tier3-working/checklists/security-review.md | references/github-actions/ | claude-opus-5-5 | Added GitHub Actions checks. Existing checks kept |
| 2026-12-21 | UPDATE | README.md | — | claude-opus-5-5 | Third-party notices. Coverage row. Wiki markdown total is 281 |
| 2026-12-29 | INGEST | references/property-based-testing/SOURCE.txt | property-based-testing-references.txt | grok-4.7 | Provenance. Summaries only. KA5 and the Tier 2 page win |
| 2026-12-29 | INGEST | references/property-based-testing/property-based-testing-references.txt | /home/gerald/Documents/cluster/property-based-testing-references.txt | grok-4.7 | 45 source URLs. Copy also kept at the repository root |
| 2026-12-29 | INGEST | references/property-based-testing/property-based-testing-references-annotated.md | /home/gerald/Documents/cluster/property-based-testing-references-annotated.md | grok-4.7 | Annotated catalog. Copy also kept at the repository root |
| 2026-12-29 | INGEST | references/property-based-testing/papers.md | references/property-based-testing/SOURCE.txt | grok-4.7 | Eleven papers and talk slides. Telecoms PDF from the Quviq copy |
| 2026-12-29 | INGEST | references/property-based-testing/tutorials.md | references/property-based-testing/SOURCE.txt | grok-4.7 | Seven introductions. Wlaschin series has six posts |
| 2026-12-29 | INGEST | references/property-based-testing/practices.md | references/property-based-testing/SOURCE.txt | grok-4.7 | Properties, generators, shrinking, stateful tests, replay |
| 2026-12-29 | INGEST | references/property-based-testing/libraries.md | references/property-based-testing/SOURCE.txt | grok-4.7 | Nine library docs. Versions observed 2026-12-29 |
| 2026-12-29 | INGEST | references/property-based-testing/industry.md | references/property-based-testing/SOURCE.txt | grok-4.7 | Dropbox, Zeebe, Pusher, sled, and the Schemathesis paper |
| 2026-12-29 | INGEST | references/property-based-testing/agents.md | references/property-based-testing/SOURCE.txt | grok-4.7 | Three papers on agents and LLMs writing property tests |
| 2026-12-29 | CREATE | wiki/tier3-working/property-based-testing/overview.md | references/property-based-testing/ | grok-4.7 | Working map. KA5 and the Tier 2 page win |
| 2026-12-29 | CREATE | wiki/tier3-working/property-based-testing/papers.md | references/property-based-testing/papers.md | grok-4.7 | Research record. Not a default tool choice |
| 2026-12-29 | CREATE | wiki/tier3-working/property-based-testing/tutorials.md | references/property-based-testing/tutorials.md | grok-4.7 | On-ramp. Tier 2 remains the Python default |
| 2026-12-29 | CREATE | wiki/tier3-working/property-based-testing/properties.md | references/property-based-testing/practices.md | grok-4.7 | Hughes's five approaches and Wlaschin's seven patterns |
| 2026-12-29 | CREATE | wiki/tier3-working/property-based-testing/generators.md | references/property-based-testing/practices.md | grok-4.7 | Domain, dependent data, generator checks |
| 2026-12-29 | CREATE | wiki/tier3-working/property-based-testing/shrinking.md | references/property-based-testing/practices.md | grok-4.7 | Integrated shrinking and replay |
| 2026-12-29 | CREATE | wiki/tier3-working/property-based-testing/stateful.md | references/property-based-testing/practices.md | grok-4.7 | Models, cleanup, deterministic schedules |
| 2026-12-29 | CREATE | wiki/tier3-working/property-based-testing/libraries.md | references/property-based-testing/libraries.md | grok-4.7 | Hypothesis, rapid, fast-check, and the other libraries |
| 2026-12-29 | CREATE | wiki/tier3-working/property-based-testing/industry.md | references/property-based-testing/industry.md | grok-4.7 | Sync, Raft, store, and API reports |
| 2026-12-29 | CREATE | wiki/tier3-working/property-based-testing/agents.md | references/property-based-testing/agents.md | grok-4.7 | Agent-written properties are drafts |
| 2026-12-29 | UPDATE | wiki/tier2-core/testing-strategies/property-based-testing.md | references/property-based-testing/ | grok-4.7 | Kept the When to Use table. Appended later store, API, and concurrent uses |
| 2026-12-29 | UPDATE | wiki/tier2-core/testing-strategies/overview.md | — | grok-4.7 | See Also: property-based testing practices |
| 2026-12-29 | UPDATE | wiki/tier3-working/python-testing/overview.md | — | grok-4.7 | See Also: property-based testing practices |
| 2026-12-29 | UPDATE | wiki/tier3-working/golang-testing/overview.md | — | grok-4.7 | See Also: property-based testing practices |
| 2026-12-29 | UPDATE | wiki/tier3-working/golang-testing/fuzzing.md | — | grok-4.7 | See Also: property-based testing libraries |
| 2026-12-29 | UPDATE | wiki/tier3-working/typescript-frontend-testing/overview.md | — | grok-4.7 | See Also: property-based testing libraries |
| 2026-12-29 | UPDATE | wiki/tier3-working/api-design/overview.md | — | grok-4.7 | See Also: property-based testing libraries |
| 2026-12-29 | UPDATE | wiki/tier3-working/api-design/openapi.md | — | grok-4.7 | See Also: property-based testing libraries |
| 2026-12-29 | UPDATE | wiki/tier3-working/checklists/testing-review.md | references/property-based-testing/ | grok-4.7 | Appended property checks. Existing checks kept |
| 2026-12-29 | UPDATE | index.md | — | grok-4.7 | Quick Reference, Tier 3 catalog, keywords, source mapping |
| 2026-12-29 | UPDATE | KNOWLEDGE_GRAPH.md | — | grok-4.7 | Adjacency rows and the Write Property-Based Tests path |
| 2026-12-29 | UPDATE | AGENTS.md | — | grok-4.7 | Test routing and the property-based testing path |
| 2026-12-29 | UPDATE | README.md | — | grok-4.7 | Third-party notices. Coverage row. Wiki markdown total is 291 |
| 2026-12-29 | UPDATE | references/property-based-testing/papers.md | https://www.cis.upenn.edu/~bcpierce/papers/mysteriesofdropbox.pdf | grok-4.7 | Appended the ICST paper summary. Catalog URL remains the slides. Programmable PBT venue not confirmed from the preprint |
| 2026-12-29 | UPDATE | references/property-based-testing/libraries.md | https://jqwik.net/docs/current/user-guide.html | grok-4.7 | Appended jqwik Anti-AI clause, EPL 2.0, maintenance mode, and version rechecks |
| 2026-12-29 | UPDATE | references/property-based-testing/industry.md | https://dropbox.tech/infrastructure/-testing-our-new-sync-engine | grok-4.7 | Appended the Trinity summary. CanopyCheck summary kept |
| 2026-12-29 | UPDATE | references/property-based-testing/agents.md | https://arxiv.org/html/2610.34487v2 | grok-4.7 | Confirmed the bug sentence and appended the status-table totals |
| 2026-12-29 | UPDATE | references/property-based-testing/SOURCE.txt | references/property-based-testing/ | grok-4.7 | Follow-up note. Earlier provenance kept |
| 2026-12-29 | UPDATE | wiki/tier3-working/property-based-testing/papers.md | references/property-based-testing/papers.md | grok-4.7 | Added the Dropbox paper row. Slides row kept |
| 2026-12-29 | UPDATE | wiki/tier3-working/property-based-testing/libraries.md | references/property-based-testing/libraries.md | grok-4.7 | Recorded the jqwik clause as library documentation. JVM library choice unchanged |
| 2026-12-29 | UPDATE | wiki/tier3-working/property-based-testing/industry.md | references/property-based-testing/industry.md | grok-4.7 | Added Trinity |
| 2026-12-29 | UPDATE | wiki/tier3-working/property-based-testing/agents.md | references/property-based-testing/agents.md | grok-4.7 | Added the multi-domain bug counts |
| 2026-12-29 | UPDATE | wiki/tier3-working/property-based-testing/stateful.md | references/property-based-testing/industry.md | grok-4.7 | Added Trinity to the industry model table |
| 2026-12-29 | UPDATE | index.md | — | grok-4.7 | Catalog keywords for Trinity and Mysteries of Dropbox |
| 2026-12-29 | UPDATE | README.md | — | grok-4.7 | Third-party notices for the Dropbox paper, jqwik clause, and Trinity |
