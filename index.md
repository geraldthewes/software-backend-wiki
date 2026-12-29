# Software Engineering Wiki — Master Catalog

> **Start here after reading `AGENTS.md`.** This file maps every wiki page to its topic and lists 200+ searchable keywords. Find what you need, then follow the See Also links within each page.

---

## Quick Reference by Task

| I need to... | Read first | Then apply |
|--------------|-----------|-----------|
| Design a service | `wiki/tier1-sources/swebok-v4/ka02-architecture.md` | `checklists/design-review.md` |
| Design classes/modules | `wiki/tier1-sources/swebok-v4/ka03-design.md` | `checklists/design-review.md` |
| Decide module depth and when to abstract | `wiki/tier2-core/design-heuristics/overview.md` | `checklists/design-review.md` |
| Apply software design practices (Python modules) | `wiki/tier3-working/software-design-practices/overview.md` | `checklists/design-review.md` |
| Write Python | `wiki/tier1-sources/swebok-v4/ka04-construction.md` + `python-peps/pep-008-style.md` | `checklists/pre-commit.md` |
| Write Go | `wiki/tier1-sources/swebok-v4/ka04-construction.md` + `golang-production/overview.md` | `checklists/pre-commit.md` |
| Write tests | `wiki/tier1-sources/swebok-v4/ka05-testing.md` + `property-based-testing/overview.md` | `checklists/testing-review.md` |
| Write Python tests | `wiki/tier3-working/python-testing/overview.md` + `property-based-testing/overview.md` | `checklists/testing-review.md` |
| Write Go tests | `wiki/tier3-working/golang-testing/overview.md` + `property-based-testing/overview.md` | `checklists/testing-review.md` |
| Write TypeScript or frontend tests | `wiki/tier3-working/typescript-frontend-testing/overview.md` + `property-based-testing/overview.md` | `checklists/testing-review.md` |
| Write property-based tests | `wiki/tier2-core/testing-strategies/property-based-testing.md` + `property-based-testing/overview.md` | `checklists/testing-review.md` |
| Write React component tests | `wiki/tier3-working/react-testing/overview.md` | `checklists/testing-review.md` |
| Write TypeScript or React | `wiki/tier1-sources/swebok-v4/ka04-construction.md` + `typescript-react-frontend/overview.md` | `checklists/pre-commit.md` |
| Write a shell script (sh or Bash) | `wiki/tier1-sources/swebok-v4/ka04-construction.md` + `shell/overview.md` | `checklists/pre-commit.md` |
| Write shell tests | `wiki/tier3-working/shell/testing.md` | `checklists/testing-review.md` |
| Write or review a GitHub Actions workflow | `wiki/tier3-working/github-actions/overview.md` + `github-actions/security.md` | `checklists/security-review.md` |
| Security review | `wiki/tier1-sources/swebok-v4/ka13-security.md` + `owasp/top10-2021-overview.md` | `checklists/security-review.md` |
| Code review | `wiki/tier1-sources/swebok-v4/ka12-quality.md` + `wiki/tier2-core/code-review-method/overview.md` | `checklists/code-review.md` |
| Review with Google's engineering practices | `wiki/tier2-core/google-eng-practices/overview.md` | `checklists/code-review.md` |
| Review conduct (tone, nits, new joiners, time zones, org support) | `wiki/tier2-core/code-review-good-to-better/overview.md` | `checklists/code-review.md` |
| Prepare a change for review (size, description, comments) | `wiki/tier2-core/google-eng-practices/small-cls.md` | `checklists/pre-commit.md` |
| Design a distributed system | `wiki/tier2-core/distributed-systems/cap-pacelc.md` | `checklists/design-review.md` |
| Design a database layer | `wiki/tier3-working/database-patterns/database-design.md` | `checklists/security-review.md` |
| Design an API | `wiki/tier3-working/api-design/overview.md` | `checklists/design-review.md` |
| Add observability | `wiki/tier3-working/observability/overview.md` | `checklists/code-review.md` |
| Design a domain-driven service | `wiki/tier2-core/architecture-patterns/overview.md` | `checklists/design-review.md` |
| Build an event-driven service | `wiki/tier2-core/architecture-patterns/domain-events-message-bus.md` | `checklists/design-review.md` |
| Write a commit message | `wiki/tier2-core/conventional-commits/overview.md` | `checklists/pre-commit.md` |
| Decide where a CLI/service stores config, data, cache files | `wiki/tier2-core/xdg-base-directory/overview.md` | `checklists/design-review.md` |
| Set up source control / branching | `wiki/tier2-core/engineering-playbook/source-control.md` | `checklists/pre-commit.md` |
| Plan a sprint / manage backlog | `wiki/tier2-core/engineering-playbook/agile-development.md` | `wiki/tier1-sources/swebok-v4/ka09-engineering-management.md` |
| Improve developer experience | `wiki/tier2-core/engineering-playbook/developer-experience.md` | `checklists/pre-commit.md` |
| Write or review documentation | `wiki/tier2-core/engineering-playbook/documentation-practices.md` | `checklists/code-review.md` |

---

## Tier 1 — Sources of Truth

> These documents are authoritative and immutable. Never contradicted by Tier 2 or 3.

### SWEBOK V4 — 18 Knowledge Areas

| File | Knowledge Area | Status in V4 | Key Terms |
|------|---------------|-------------|-----------|
| `wiki/tier1-sources/swebok-v4/overview.md` | SWEBOK V4 Orientation | — | knowledge areas, SWEBOK, IEEE |
| `wiki/tier1-sources/swebok-v4/ka01-requirements.md` | Software Requirements | Core | elicitation, specification, NFRs, validation |
| `wiki/tier1-sources/swebok-v4/ka02-architecture.md` | Software Architecture | **New in V4** | architectural styles, ADR, fitness functions, quality attributes |
| `wiki/tier1-sources/swebok-v4/ka03-design.md` | Software Design | Core | coupling, cohesion, abstraction, design patterns, SOLID |
| `wiki/tier1-sources/swebok-v4/ka04-construction.md` | Software Construction | Core | coding standards, PEP 8, type hints, defensive programming |
| `wiki/tier1-sources/swebok-v4/ka05-testing.md` | Software Testing | Core | test pyramid, property-based, mutation testing, TDD |
| `wiki/tier1-sources/swebok-v4/ka06-operations.md` | Software Engineering Operations | **New in V4** | CI/CD, monitoring, SLO, DevOps, incident management |
| `wiki/tier1-sources/swebok-v4/ka07-maintenance.md` | Software Maintenance | Core | refactoring, technical debt, change management |
| `wiki/tier1-sources/swebok-v4/ka08-config-management.md` | Software Configuration Management | Core | version control, branching, release, SCM |
| `wiki/tier1-sources/swebok-v4/ka09-engineering-management.md` | Software Engineering Management | Core | estimation, risk, planning, project management |
| `wiki/tier1-sources/swebok-v4/ka10-process.md` | Software Engineering Process | Core | SDLC, Agile, Scrum, DevOps culture, process improvement |
| `wiki/tier1-sources/swebok-v4/ka11-models-methods.md` | Software Engineering Models and Methods | Core | UML, formal methods, modeling |
| `wiki/tier1-sources/swebok-v4/ka12-quality.md` | Software Quality | Core | quality attributes, SQA, reviews, metrics |
| `wiki/tier1-sources/swebok-v4/ka13-security.md` | Software Security and Privacy | **New in V4** | CIA triad, STRIDE, OWASP, threat modeling, Zero Trust |
| `wiki/tier1-sources/swebok-v4/ka14-professional-practice.md` | Professional Practice | Core | ethics, ACM code, communication, responsibility |
| `wiki/tier1-sources/swebok-v4/ka15-economics.md` | Software Engineering Economics | Core | ROI, cost estimation, make-vs-buy, technical debt |
| `wiki/tier1-sources/swebok-v4/ka16-computing-foundations.md` | Computing Foundations | Core | algorithms, data structures, OS, databases, networking |
| `wiki/tier1-sources/swebok-v4/ka17-mathematical-foundations.md` | Mathematical Foundations | Core | logic, set theory, graph theory, probability |
| `wiki/tier1-sources/swebok-v4/ka18-engineering-foundations.md` | Engineering Foundations | Core | measurement, empirical methods, root cause analysis |

### OWASP Top 10:2021

| File | Risk | Key Terms |
|------|------|-----------|
| `wiki/tier1-sources/owasp/top10-2021-overview.md` | All 10 risks overview | OWASP, web security, vulnerabilities |
| `wiki/tier1-sources/owasp/a01-broken-access-control.md` | A01: Broken Access Control | authorization, least privilege, IDOR |
| `wiki/tier1-sources/owasp/a02-cryptographic-failures.md` | A02: Cryptographic Failures | encryption, TLS, hashing, PII |
| `wiki/tier1-sources/owasp/a03-injection.md` | A03: Injection | SQL injection, command injection, parameterized queries |
| `wiki/tier1-sources/owasp/a04-insecure-design.md` | A04: Insecure Design | threat modeling, secure design patterns |
| `wiki/tier1-sources/owasp/a05-security-misconfiguration.md` | A05: Security Misconfiguration | default credentials, hardening, config |
| `wiki/tier1-sources/owasp/a06-vulnerable-components.md` | A06: Vulnerable Components | dependency scanning, CVE, pip-audit, SBOM |
| `wiki/tier1-sources/owasp/a07-auth-failures.md` | A07: Auth Failures | authentication, session management, MFA |
| `wiki/tier1-sources/owasp/a08-software-integrity-failures.md` | A08: Integrity Failures | CI/CD security, deserialization, supply chain |
| `wiki/tier1-sources/owasp/a09-logging-monitoring.md` | A09: Logging/Monitoring Failures | structured logging, alerting, SIEM |
| `wiki/tier1-sources/owasp/a10-ssrf.md` | A10: SSRF | server-side request forgery, URL validation |

### Python PEPs

| File | PEP | Key Terms |
|------|-----|-----------|
| `wiki/tier1-sources/python-peps/overview.md` | PEP Index | Python standards, style, typing |
| `wiki/tier1-sources/python-peps/pep-008-style.md` | PEP 8 — Style Guide | indentation, naming, line length, imports |
| `wiki/tier1-sources/python-peps/pep-020-zen.md` | PEP 20 — Zen of Python | explicit, simple, readability, errors |
| `wiki/tier1-sources/python-peps/pep-484-type-hints.md` | PEP 484 — Type Hints | typing, annotations, mypy, Generic |
| `wiki/tier1-sources/python-peps/pep-443-singledispatch.md` | PEP 443 — singledispatch | polymorphism, functools, dispatch |

### Ethics

| File | Standard | Key Terms |
|------|---------|-----------|
| `wiki/tier1-sources/acm-ieee-ethics/code-of-ethics.md` | ACM/IEEE-CS Code of Ethics | public interest, judgment, profession, reporting risks |

### Martin Fowler

| File | Standard | Key Terms |
|------|---------|-----------|
| `wiki/tier1-sources/martin-fowler/martin-fowler-bounded-context.md` | Bounded Context | domain-driven design, ubiquitous language, strategic design |

### Eric Evans

| File | Standard | Key Terms |
|------|---------|-----------|
| `wiki/tier1-sources/eric-evans/domainlanguage-ddd-reference.md` | Domain-Driven Design Reference | bounded context, ubiquitous language, aggregates, entities, value objects |

### W3C Standards

| File | Standard | Key Terms |
|------|---------|-----------|
| `wiki/tier1-sources/w3c/skos-primer.md` | SKOS Simple Knowledge Organization System Primer | semantic web, concept schemes, mappings, controlled vocabularies |

---

## Tier 2 — Core Knowledge

> Established practices derived from Tier 1 standards. Apply unless Tier 1 overrides.

| File | Topic | Derives From | Key Terms |
|------|-------|-------------|-----------|
| `wiki/tier2-core/solid-principles/overview.md` | SOLID Overview | SWEBOK KA3 | SRP, OCP, LSP, ISP, DIP |
| `wiki/tier2-core/solid-principles/srp.md` | Single Responsibility | SWEBOK KA3 | cohesion, one reason to change |
| `wiki/tier2-core/solid-principles/ocp.md` | Open/Closed Principle | SWEBOK KA3 | extension, ABC, Protocol |
| `wiki/tier2-core/solid-principles/lsp.md` | Liskov Substitution | SWEBOK KA3 | behavioral subtyping, inheritance |
| `wiki/tier2-core/solid-principles/isp.md` | Interface Segregation | SWEBOK KA3 | small interfaces, Protocol |
| `wiki/tier2-core/solid-principles/dip.md` | Dependency Inversion | SWEBOK KA3 | abstractions, dependency injection |
| `wiki/tier2-core/twelve-factor-app/overview.md` | 12-Factor Overview | SWEBOK KA2/KA6 | cloud-native, 12factor |
| `wiki/tier2-core/twelve-factor-app/factors.md` | All 12 Factors | 12factor.net | codebase, config, backing services, stateless |
| `wiki/tier2-core/distributed-systems/overview.md` | Distributed Systems | SWEBOK KA2 | distributed, microservices |
| `wiki/tier2-core/distributed-systems/cap-pacelc.md` | CAP and PACELC | SWEBOK KA2 | consistency, availability, partition, latency |
| `wiki/tier2-core/distributed-systems/fallacies.md` | 8 Fallacies | Peter Deutsch | network reliability, latency, bandwidth |
| `wiki/tier2-core/distributed-systems/resilience-patterns.md` | Resilience Patterns | SWEBOK KA2 | retry, circuit breaker, bulkhead, timeout, backoff |
| `wiki/tier2-core/testing-strategies/overview.md` | Testing Strategies | SWEBOK KA5 | TDD, BDD, test pyramid |
| `wiki/tier2-core/testing-strategies/test-pyramid.md` | Test Pyramid | SWEBOK KA5 | unit, integration, E2E |
| `wiki/tier2-core/testing-strategies/property-based-testing.md` | Property-Based Testing | Hypothesis | invariants, strategies, shrinking |
| `wiki/tier2-core/testing-strategies/mutation-testing.md` | Mutation Testing | mutmut | mutation score, killed mutants |
| `wiki/tier2-core/design-patterns/overview.md` | GoF Design Patterns | SWEBOK KA3 | creational, structural, behavioral |
| `wiki/tier2-core/design-patterns/creational.md` | Creational Patterns | GoF | factory, builder, singleton, prototype |
| `wiki/tier2-core/design-patterns/structural.md` | Structural Patterns | GoF | adapter, facade, decorator, proxy |
| `wiki/tier2-core/design-patterns/behavioral.md` | Behavioral Patterns | GoF | strategy, observer, command, template method |
| `wiki/tier2-core/design-heuristics/overview.md` | Design Heuristics | SWEBOK KA3, KA7 | depth, yagni, rule of three, wrong abstraction, simple design |
| `wiki/tier2-core/design-heuristics/deep-modules.md` | Deep and Shallow Modules | Ousterhout / KA3 | deep module, shallow module, pass-through, information hiding |
| `wiki/tier2-core/design-heuristics/yagni.md` | Yagni | Fowler 2015 / KA7, KA15 | presumptive feature, cost of carry, enabling practices |
| `wiki/tier2-core/design-heuristics/beck-design-rules.md` | Beck's Rules of Simple Design | Fowler 2015 / Beck | passes the tests, reveals intention, no duplication, fewest elements |
| `wiki/tier2-core/design-heuristics/rule-of-three.md` | Rule of Three | Wikipedia / Don Roberts via Fowler | three strikes, extract on the third copy |
| `wiki/tier2-core/design-heuristics/wrong-abstraction.md` | The Wrong Abstraction | Sandi Metz 2016 | inline, per-caller conditional, sunk cost |
| `wiki/tier2-core/security-practices/overview.md` | Security Practices | SWEBOK KA13 | OWASP, Pyscg, threat modeling |
| `wiki/tier2-core/security-practices/python-pyscg.md` | Python Secure Coding | Pyscg | pyscg-0010, parameterized queries, pickle, secrets |
| `wiki/tier2-core/security-practices/threat-modeling.md` | Threat Modeling | STRIDE | STRIDE, attack surface, trust boundaries |
| `wiki/tier2-core/security-practices/zero-trust.md` | Zero Trust Architecture | NIST SP 800-207 | never trust, always verify, microsegmentation |
| `wiki/tier2-core/conventional-commits/overview.md` | Conventional Commits Overview | conventionalcommits.org 1.0.0 / SWEBOK KA8 | commit message, feat, fix, BREAKING CHANGE, SemVer, changelog |
| `wiki/tier2-core/conventional-commits/specification.md` | Conventional Commits Specification | conventionalcommits.org 1.0.0 | 16 rules, RFC 2119, footer format, type prefix, scope |
| `wiki/tier2-core/xdg-base-directory/overview.md` | XDG Base Directory Specification | freedesktop.org basedir-spec 0.8 | XDG_DATA_HOME, XDG_CONFIG_HOME, XDG_STATE_HOME, XDG_CACHE_HOME, XDG_RUNTIME_DIR, dotfiles, config directory |
| `wiki/tier2-core/engineering-playbook/overview.md` | Engineering Playbook Overview | Microsoft ISE / SWEBOK KA8, KA9, KA10, KA12 | playbook, ISE, engineering fundamentals, coverage map |
| `wiki/tier2-core/engineering-playbook/source-control.md` | Source Control Practices | Microsoft ISE / SWEBOK KA8 | git, branch naming, PR workflow, commit hygiene, merge strategy, secrets |
| `wiki/tier2-core/engineering-playbook/agile-development.md` | Agile Development Practices | Microsoft ISE / SWEBOK KA9, KA10 | agile, sprint, backlog, DoR, DoD, retrospective, working agreements, technical debt |
| `wiki/tier2-core/engineering-playbook/developer-experience.md` | Developer Experience (DevEx) | Microsoft ISE / SWEBOK KA6, KA4 | DevEx, F5 contract, onboarding, build, test, start, debug, local mock |
| `wiki/tier2-core/engineering-playbook/documentation-practices.md` | Documentation Practices | Microsoft ISE / SWEBOK KA12 | documentation, README, anti-patterns, OpenAPI, onboarding docs, PR description |
| `wiki/tier2-core/architecture-patterns/overview.md` | Architecture Patterns Overview | "Architecture Patterns with Python" / SWEBOK KA02, KA03, DDD | Cosmic Python, hexagonal, DDD, ports and adapters, event-driven, domain model |
| `wiki/tier2-core/data-mesh/overview.md` | Data Mesh Principles and Logical Architecture | Martin Fowler / DDD | data mesh, domain ownership, data as product, self-serve platform, federated governance |
| `wiki/tier2-core/architecture-patterns/domain-model.md` | Domain Model | "Architecture Patterns with Python" Ch 1 | domain model, entity, value object, domain service, rich model, plain Python |
| `wiki/tier2-core/architecture-patterns/repository.md` | Repository Pattern (Tier 2) | "Architecture Patterns with Python" Ch 2 | repository, classical ORM mapping, SQLAlchemy, collection abstraction |
| `wiki/tier2-core/architecture-patterns/service-layer.md` | Service Layer | "Architecture Patterns with Python" Ch 4 | service layer, orchestration, use case, Flask adapter, thin entrypoint |
| `wiki/tier2-core/architecture-patterns/unit-of-work.md` | Unit of Work | "Architecture Patterns with Python" Ch 6 | unit of work, transaction, context manager, session, event collection |
| `wiki/tier2-core/architecture-patterns/aggregates.md` | Aggregates and Consistency Boundaries | "Architecture Patterns with Python" Ch 7 | aggregate, aggregate root, consistency boundary, invariant, optimistic concurrency, bounded context |
| `wiki/tier2-core/architecture-patterns/domain-events-message-bus.md` | Domain Events and Message Bus | "Architecture Patterns with Python" Ch 8–9 | domain event, message bus, event handler, in-process bus, cascading dispatch |
| `wiki/tier2-core/architecture-patterns/commands-vs-events.md` | Commands vs Events | "Architecture Patterns with Python" Ch 10 | command, event, command handler, fire-and-forget, routing rules |
| `wiki/tier2-core/architecture-patterns/event-driven-integration.md` | Event-Driven Integration | "Architecture Patterns with Python" Ch 11 | external events, Redis pub/sub, choreography, orchestration, distributed ball of mud |
| `wiki/tier2-core/architecture-patterns/cqrs.md` | CQRS | "Architecture Patterns with Python" Ch 12 | CQRS, read model, write model, N+1, raw SQL, denormalized view |
| `wiki/tier2-core/architecture-patterns/dependency-injection-bootstrap.md` | Dependency Injection and Bootstrap | "Architecture Patterns with Python" Ch 13 | composition root, bootstrap, DI, partial application, inject |
| `wiki/tier2-core/architecture-patterns/ports-and-adapters.md` | Ports and Adapters | "Architecture Patterns with Python" / Cockburn 2005 | hexagonal architecture, onion architecture, clean architecture, ports, adapters, functional core |
| `wiki/tier2-core/architecture-patterns/validation.md` | Validation Placement | "Architecture Patterns with Python" App E | validation, syntactic, semantic, pragmatic, Postel's Law |
| `wiki/tier2-core/architecture-patterns/legacy-migration.md` | Legacy Migration | "Architecture Patterns with Python" Epilogue | strangler fig, big ball of mud, architecture tax, incremental adoption, Django |
| `wiki/tier2-core/code-review-method/overview.md` | Linus Torvalds Review Method | Mte90/linus-torvalds-skill / SWEBOK KA12, KA14 | correctness-first, invariants, data-structure-first, say no early, [REASON]→[ACT] |
| `wiki/tier2-core/code-review-method/triggers.md` | Review Triggers and Severity | Mte90/linus-torvalds-skill | invariant-false, API stability, special-case, lock order, severity decision tree |
| `wiki/tier2-core/google-eng-practices/overview.md` | Google Engineering Practices Overview | google/eng-practices (CC BY 3.0) / SWEBOK KA12, KA8, KA14 | CL, LGTM, code health, reviewer selection, authority resolution |
| `wiki/tier2-core/google-eng-practices/review-standard.md` | Standard of Code Review | google/eng-practices `review/reviewer/standard.md` | approve when health improves, Nit, facts over opinions, conflict escalation |
| `wiki/tier2-core/google-eng-practices/what-to-look-for.md` | What to Look For in Review | google/eng-practices `review/reviewer/looking-for.md` | design, functionality, complexity, tests, naming, comments, style, every line |
| `wiki/tier2-core/google-eng-practices/navigating-a-cl.md` | Navigating a Change in Review | google/eng-practices `review/reviewer/navigate.md` | broad view first, main file first, send design comments immediately |
| `wiki/tier2-core/google-eng-practices/review-speed.md` | Speed of Code Reviews | google/eng-practices `review/reviewer/speed.md` | one business day, LGTM with comments, do not interrupt flow |
| `wiki/tier2-core/google-eng-practices/review-comments.md` | How to Write Review Comments | google/eng-practices `review/reviewer/comments.md` | courtesy, Nit/Optional/FYI, explain why, clarify the code |
| `wiki/tier2-core/google-eng-practices/handling-pushback.md` | Handling Pushback | google/eng-practices `review/reviewer/pushback.md` | clean it up now, strictness, code health in small steps |
| `wiki/tier2-core/google-eng-practices/small-cls.md` | Small Changelists | google/eng-practices `review/developer/small-cls.md` | one self-contained change, ~100 lines, stack, split, tests in the CL |
| `wiki/tier2-core/google-eng-practices/cl-descriptions.md` | Change Descriptions | google/eng-practices `review/developer/cl-descriptions.md` | what and why, imperative first line, body context |
| `wiki/tier2-core/google-eng-practices/handling-comments.md` | Handling Reviewer Comments | google/eng-practices `review/developer/handling-comments.md` | fix the code, collaborative disagreement, no angry replies |
| `wiki/tier2-core/google-eng-practices/emergencies.md` | Emergency Changes | google/eng-practices `review/emergencies.md` | hard deadline, production bug, security hole, follow-up review |
| `wiki/tier2-core/code-review-good-to-better/overview.md` | Good and Better Code Reviews | Gergely Orosz, Stack Overflow Blog 2019-09-30 / The Pragmatic Engineer / SWEBOK KA12, KA14, KA9 | good vs better, tone, nit as tooling, new joiner, cross-time zone, org support |

---

## Tier 3 — Working Documents

> Language guides, checklists, and worked examples. Verify alignment with Tier 1/2 before applying.

| File | Topic | Key Terms |
|------|-------|-----------|
| `wiki/tier3-working/python/overview.md` | Python Best Practices | Python, idiomatic, PEP |
| `wiki/tier3-working/ddd/overview.md` | DDD Crew — Welcome to DDD | bounded context, ubiquitous language, entity, value object, aggregate, domain event |
| `wiki/tier3-working/python/idioms.md` | Python Idioms | list comprehension, dataclass, context manager, Pythonic |
| `wiki/tier3-working/python/type-system.md` | Python Type System | typing, Optional, Union, TypeVar, Protocol |
| `wiki/tier3-working/python/functional-core.md` | Functional Core / Imperative Shell | pure functions, side effects, immutability |
| `wiki/tier3-working/python/async-patterns.md` | Python Async | asyncio, await, async def, TaskGroup |
| `wiki/tier3-working/python/logging.md` | Python Logging | logging, handlers, formatters, NullHandler, log levels |
| `wiki/tier3-working/python/logging-cookbook.md` | Python Logging Cookbook | QueueHandler, LoggerAdapter, rotation, multiprocessing logging |
| `wiki/tier3-working/python/regex.md` | Python Regular Expressions | re module, regex, pattern, ReDoS, groups, flags |
| `wiki/tier3-working/python/enum.md` | Python Enumerations | Enum, IntEnum, StrEnum, Flag, auto, unique |
| `wiki/tier3-working/python/sorting.md` | Python Sorting | sorted, key function, attrgetter, itemgetter, stability |
| `wiki/tier3-working/python/annotations.md` | Python Annotations | __annotations__, inspect.get_annotations, PEP 563, type hints |
| `wiki/tier3-working/python/descriptors.md` | Python Descriptors | __get__, __set__, property, classmethod, staticmethod, __slots__ |
| `wiki/tier3-working/python/unicode.md` | Python Unicode | str, bytes, encode, decode, NFC, NFD, normalization, encoding |
| `wiki/tier3-working/python/argparse.md` | Python argparse | ArgumentParser, CLI, subcommands, positional, optional arguments |
| `wiki/tier3-working/python/urllib.md` | Python urllib | HTTP client, urllib.request, requests, httpx, SSRF |
| `wiki/tier3-working/python/sockets.md` | Python Sockets | socket, TCP, recv, send, select, framing, IPC |
| `wiki/tier3-working/python/ipaddress.md` | Python ipaddress | IPv4, IPv6, CIDR, network, address, SSRF prevention |
| `wiki/tier3-working/python/mro.md` | Python MRO | method resolution order, C3, super, multiple inheritance |
| `wiki/tier3-working/python/curses.md` | Python curses | terminal UI, ncurses, window, color, keyboard input |
| `wiki/tier3-working/python/free-threading.md` | Python Free-Threading | GIL, free-threaded, CPython 3.13, thread safety, parallelism |
| `wiki/tier3-working/python/isolating-extensions.md` | Python Extension Isolation | C extension, per-module state, heap types, subinterpreters |
| `wiki/tier3-working/python/pytest-patterns.md` | pytest Patterns | pytest, discovery, parametrize, fixtures, marks, AsyncMock |
| `wiki/tier3-working/python-testing/overview.md` | Python Testing Best Practices | AAA, outcome assertions, autospec, coverage authority, CI |
| `wiki/tier3-working/python-testing/realpython-code-testing.md` | Real Python Code-Testing Card | focused tests, parametrize, deterministic unit tests |
| `wiki/tier3-working/python-testing/madhu-unit-tests.md` | Madhu Deepak Unit-Test Practices | Arrange-Act-Assert, edge cases, pytest-watch, CI |
| `wiki/tier3-working/python-testing/realpython-getting-started.md` | Getting Started With Testing in Python | runners, layout, integration fixtures, tox, bandit |
| `wiki/tier3-working/python-testing/hitchhikers-guide.md` | Hitchhiker's Guide Testing | test independence, doctest, bug-first tests, CC BY-NC-SA |
| `wiki/tier3-working/python-testing/thea-style-guide.md` | Flowers Python Testing Style | outcome vs path, autospec, fake, stub, spy, factories |
| `wiki/tier3-working/python-testing/async-squad.md` | Async Squad Testing Practices | pyramid layout, pytest-asyncio, sleep anti-pattern, coverage gate |
| `wiki/tier3-working/software-design-practices/overview.md` | Software Design Practices | YAGNI, I/O split, keyword-only, class versus function, authority resolution |
| `wiki/tier3-working/software-design-practices/nsls-ii-principles.md` | NSLS-II Design Principles | wide vs deep, duck typing, stop writing classes, stable return type |
| `wiki/tier3-working/software-design-practices/foord-30-practices.md` | Foord's 30 Practices | YAGNI, rule of three, fail fast, dependency injection, generators |
| `wiki/tier3-working/software-design-practices/hitchhikers-style.md` | Hitchhiker's Guide Code Style | explicit signatures, *args, single return, CC BY-NC-SA |
| `wiki/tier3-working/software-design-practices/ist-python-guide.md` | IST Python Guide | teaching gist, PEP 8 conflicts, imports, docstrings |
| `wiki/tier3-working/software-design-practices/wikipedia-coding-practices.md` | Wikipedia Coding Best Practices | prerequisites, quality goals, CC BY-SA, weak citations |
| `wiki/tier3-working/software-design-practices/realpython-catalog.md` | Real Python Best-Practices Index | Pythonic, project layout, unread tutorials |
| `wiki/tier3-working/software-design-practices/manning-mak.md` | Software Design for Python Programmers | Manning product page, cohesion, book text not ingested |
| `wiki/tier3-working/software-design-practices/refactoring-guru-python.md` | Refactoring.Guru Python Catalog | GoF name map, Python substitutes, examples not ingested |
| `wiki/tier3-working/golang/overview.md` | Go Best Practices | Go, Effective Go, idiomatic |
| `wiki/tier3-working/awesome-ddd/overview.md` | Awesome Domain-Driven Design | books, training, CQRS, event sourcing, event storming, sample projects |
| `wiki/tier3-working/golang/idioms.md` | Go Idioms | error wrapping, interfaces, defer, named returns |
| `wiki/tier3-working/golang/concurrency.md` | Go Concurrency | goroutines, channels, WaitGroup, select, context |
| `wiki/tier3-working/golang/toolchain.md` | Go Toolchain | go build, go test, golangci-lint, go mod |
| `wiki/tier3-working/golang-production/overview.md` | Go Production Practices | style authority, gofmt, KA4 wins |
| `wiki/tier3-working/golang-production/effective-go.md` | Effective Go | 2009 baseline, not actively updated |
| `wiki/tier3-working/golang-production/code-review-comments.md` | Go Code Review Comments | gofmt, review laundry list |
| `wiki/tier3-working/golang-production/google-style.md` | Google Go Style index | normative, canonical |
| `wiki/tier3-working/golang-production/google-style-guide.md` | Google Go Style Guide | MixedCaps, no fixed line length |
| `wiki/tier3-working/golang-production/google-style-decisions.md` | Google Go Style Decisions | any, imports, context, crypto/rand |
| `wiki/tier3-working/golang-production/google-style-best-practices.md` | Google Go Style Best Practices | %w placement, not normative |
| `wiki/tier3-working/golang-production/uber-style.md` | Uber Go Style Guide | 99 columns and underscore globals lose |
| `wiki/tier3-working/golang-production/go-proverbs.md` | Go Proverbs | Rob Pike, orientation only |
| `wiki/tier3-working/golang-production/module-layout.md` | Organizing a Go module | internal, cmd, no required tree |
| `wiki/tier3-working/golang-production/package-names.md` | Package names | short, no stutter, no util |
| `wiki/tier3-working/golang-production/doc-comments.md` | Go Doc Comments | doc links, Deprecated: |
| `wiki/tier3-working/golang-production/gofmt.md` | go fmt your code | gofmt -w, 70% is not a target |
| `wiki/tier3-working/golang-production/error-handling.md` | Error handling and Go | 2011 error interface, wrapping historical |
| `wiki/tier3-working/golang-production/errors-are-values.md` | Errors are values | handle once, do not hide the check |
| `wiki/tier3-working/golang-production/go1-13-errors.md` | Errors in Go 1.13 | %w, errors.Is, errors.As |
| `wiki/tier3-working/golang-production/error-value-faq.md` | Error Values FAQ | when to wrap, no xerrors |
| `wiki/tier3-working/golang-production/context.md` | Go Concurrency Patterns: Context | deadline, cancel, request values |
| `wiki/tier3-working/golang-production/context-and-structs.md` | Contexts and structs | do not store a Context |
| `wiki/tier3-working/golang-production/pipelines.md` | Pipelines and cancellation | stages, leaks, context for new code |
| `wiki/tier3-working/golang-production/slog.md` | Structured Logging with slog | log/slog, Go 1.21 |
| `wiki/tier3-working/golang-production/practical-go.md` | Practical Go | Dave Cheney, loses on conflict |
| `wiki/tier3-working/golang-testing/overview.md` | Go Testing Best Practices | tables, cmp, synctest, fuzz, race detector, KA5 wins |
| `wiki/tier3-working/golang-testing/test-comments.md` | Go Test Comments | got before want, cmp.Diff, t.Error, no assert |
| `wiki/tier3-working/golang-testing/table-driven-tests.md` | Table-Driven Tests | slice of cases, t.Run, Go 1.22 loop variables |
| `wiki/tier3-working/golang-testing/subtests.md` | Subtests and Sub-benchmarks | t.Run, -run filter, grouped parallelism |
| `wiki/tier3-working/golang-testing/testing-package.md` | testing Package | Test, Benchmark, Fuzz, Example, b.Loop, TestMain |
| `wiki/tier3-working/golang-testing/faq-assertions.md` | Go FAQ on Assertions | no language assert, no test assert library |
| `wiki/tier3-working/golang-testing/google-useful-test-failures.md` | Google Useful Test Failures | failure text, errors.Is, package foo_test, protocmp |
| `wiki/tier3-working/golang-testing/google-style-tests.md` | Google Go Style Tests | helpers, real clients, t.Fatal and goroutines |
| `wiki/tier3-working/golang-testing/uber-test-tables.md` | Uber Test Tables | give/want, split tables, testify rejected |
| `wiki/tier3-working/golang-testing/fuzzing.md` | Go Fuzzing | FuzzXxx, seeds, -fuzztime, since Go 1.18 |
| `wiki/tier3-working/golang-testing/race-detector.md` | Data Race Detector | go test -race, GORACE, //go:build !race |
| `wiki/tier3-working/golang-testing/testing-time.md` | Testing Time | fake clock, bubble, Go 1.25 synctest |
| `wiki/tier3-working/golang-testing/synctest.md` | testing/synctest | Test, Wait, Sleep, durable block, Go 1.27 |
| `wiki/tier3-working/golang-testing/go-cmp.md` | go-cmp | Equal, Diff, unexported fields, tests only |
| `wiki/tier3-working/golang-testing/add-a-test.md` | Add a Test | _test.go, Test signature, go test -v |
| `wiki/tier3-working/golang-testing/testable-examples.md` | Testable Examples | Example functions, Output comment, whole-file |
| `wiki/tier3-working/golang-testing/cover.md` | The Cover Story | go test -cover, statement coverage, not a branch gate |
| `wiki/tier3-working/typescript-frontend-testing/overview.md` | TypeScript and Frontend Testing | role queries, MSW, Vitest, Playwright, trophy loses to the pyramid |
| `wiki/tier3-working/typescript-frontend-testing/testing-library-principles.md` | Testing Library Principles | DOM nodes, not component instances |
| `wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md` | Testing Library Queries | get, query, find, role first, screen |
| `wiki/tier3-working/typescript-frontend-testing/write-tests.md` | Write Tests, Mostly Integration | mock less, 70% figure is not a gate |
| `wiki/tier3-working/typescript-frontend-testing/testing-trophy.md` | Testing Trophy | static, unit, integration, end to end |
| `wiki/tier3-working/typescript-frontend-testing/rtl-common-mistakes.md` | React Testing Library Mistakes | user-event, query only for absence, jest-dom |
| `wiki/tier3-working/typescript-frontend-testing/testing-implementation-details.md` | Testing Implementation Details | two users, no enzyme, no state() |
| `wiki/tier3-working/typescript-frontend-testing/webdev-testing-types.md` | web.dev Test Types | smoke, visual, regression, names are loose |
| `wiki/tier3-working/typescript-frontend-testing/webdev-what-to-test.md` | web.dev What to Test | use cases, opaque box, bug-first |
| `wiki/tier3-working/typescript-frontend-testing/webdev-component-testing.md` | web.dev Component Testing | providers and MSW, fetch stub rejected |
| `wiki/tier3-working/typescript-frontend-testing/webdev-static-analysis.md` | web.dev Static Analysis | ESLint, strict, noImplicitAny |
| `wiki/tier3-working/typescript-frontend-testing/vitest-testing-in-practice.md` | Vitest Testing in Practice | one behavior, fast-check, contract |
| `wiki/tier3-working/typescript-frontend-testing/vitest-testing-types.md` | Vitest Type Tests | test-d.ts, --typecheck, toExtend |
| `wiki/tier3-working/typescript-frontend-testing/tsd.md` | tsd | public .d.ts, expectType is strict |
| `wiki/tier3-working/typescript-frontend-testing/playwright.md` | Playwright Best Practices | getByRole, web-first expect, traces |
| `wiki/tier3-working/typescript-frontend-testing/cypress.md` | Cypress Best Practices | cy.env, no numeric wait, data-cy is not the default elsewhere |
| `wiki/tier3-working/typescript-frontend-testing/msw.md` | Mock Service Worker | happy path, server.use, resetHandlers |
| `wiki/tier3-working/typescript-frontend-testing/storybook-interaction-tests.md` | Storybook Interaction Tests | play, canvas, Vitest addon |
| `wiki/tier3-working/react-testing/overview.md` | React Testing | user-event setup, render per test, await act, Enzyme port |
| `wiki/tier3-working/react-testing/rtl-intro.md` | React Testing Library Introduction | DOM nodes, not a test runner |
| `wiki/tier3-working/react-testing/rtl-api.md` | React Testing Library API | render, renderHook, reactStrictMode |
| `wiki/tier3-working/react-testing/rtl-setup.md` | React Testing Library Setup | provider wrapper, Vitest cleanup, jsdom |
| `wiki/tier3-working/react-testing/rtl-faq.md` | React Testing Library FAQ | error boundaries, no shallow, selectOptions |
| `wiki/tier3-working/react-testing/migrate-from-enzyme.md` | Migrate from Enzyme | side by side, no instance or state |
| `wiki/tier3-working/react-testing/user-event.md` | user-event v14 | setup, advanceTimers, selectOptions |
| `wiki/tier3-working/react-testing/jest-dom.md` | jest-dom | matchers, Vitest import, deprecated names |
| `wiki/tier3-working/react-testing/eslint-plugin-testing-library.md` | eslint-plugin-testing-library | React preset on test files only |
| `wiki/tier3-working/react-testing/react-act.md` | React act | await act, sync form goes away |
| `wiki/tier3-working/react-testing/react-dom-test-utils.md` | react-dom/test-utils | act moved to react, other APIs removed |
| `wiki/tier3-working/react-testing/test-isolation.md` | React Test Isolation | one render per test, one use case |
| `wiki/tier3-working/react-testing/act-warning.md` | act Warning | missing assertion, fake timers |
| `wiki/tier3-working/react-testing/custom-hooks.md` | Testing Custom Hooks | example component, then renderHook |
| `wiki/tier3-working/react-testing/nextjs-testing.md` | Next.js Testing | async Server Components use end to end |
| `wiki/tier3-working/shell/overview.md` | Shell Programming | sh, Bash, target shell, quoting, authority resolution |
| `wiki/tier3-working/shell/posix-shell-language.md` | POSIX Shell Command Language | POSIX.1-2024, dash, unspecified names, bashism |
| `wiki/tier3-working/shell/error-handling.md` | Shell Error Handling and Cleanup | set -e, pipefail, trap, mktemp, atomic write |
| `wiki/tier3-working/shell/bash-pitfalls.md` | Bash Pitfalls | wrong and right forms, word splitting, code injection |
| `wiki/tier3-working/shell/google-shell-style.md` | Google Shell Style | Bash layout, naming, main, 100 lines |
| `wiki/tier3-working/shell/shellcheck.md` | ShellCheck | SC2086, SC2155, directives, what it misses |
| `wiki/tier3-working/shell/testing.md` | Testing Shell Scripts | Bats, ShellSpec, shUnit2, shfmt, PATH fakes, worked example |
| `wiki/tier3-working/github-actions/overview.md` | GitHub Actions | workflow, CI, timeout-minutes, concurrency, authority resolution |
| `wiki/tier3-working/github-actions/security.md` | GitHub Actions Security | script injection, pull_request_target, permissions, actions.lock, SHA pinning, OIDC |
| `wiki/tier3-working/github-actions/tooling.md` | Linting and Testing GitHub Actions | actionlint, zizmor, pinact, act, what each misses, worked example |
| `wiki/tier3-working/property-based-testing/overview.md` | Property-Based Testing Practices | property, generator, shrinking, authority resolution |
| `wiki/tier3-working/property-based-testing/papers.md` | Property-Based Testing Papers | QuickCheck, How to Specify It, integrated shrinking, Dropbox Mysteries |
| `wiki/tier3-working/property-based-testing/tutorials.md` | Property-Based Testing Tutorials | Wlaschin, MacIver, Hypothesis introduction |
| `wiki/tier3-working/property-based-testing/properties.md` | Choosing Properties | invariant, metamorphic, model, round-trip, oracle |
| `wiki/tier3-working/property-based-testing/generators.md` | Generators and Strategies | domain, distribution, dependent data, flatmap |
| `wiki/tier3-working/property-based-testing/shrinking.md` | Shrinking and Replay | integrated shrinking, seed, example database |
| `wiki/tier3-working/property-based-testing/stateful.md` | Stateful and Model-Based Property Tests | RuleBasedStateMachine, commands, deterministic schedule |
| `wiki/tier3-working/property-based-testing/libraries.md` | Property-Based Testing Libraries | Hypothesis, rapid, fast-check, FsCheck, jqwik, Schemathesis |
| `wiki/tier3-working/property-based-testing/industry.md` | Property-Based Testing in Industry | CanopyCheck, Trinity, Zeebe, Pusher Raft, sled |
| `wiki/tier3-working/property-based-testing/agents.md` | Agents Writing Property-Based Tests | Agentic PBT, PBT-Bench, triage |
| `wiki/tier3-working/typescript-react-frontend/overview.md` | TypeScript and React Production | strict, Rules of React, WCAG 2.2, Web Vitals |
| `wiki/tier3-working/typescript-react-frontend/google-style.md` | Google TypeScript Style | Google-only musts, no column gate |
| `wiki/tier3-working/typescript-react-frontend/tsconfig-strict.md` | TypeScript strict | nine family flags, not the lint preset |
| `wiki/tier3-working/typescript-react-frontend/declaration-files.md` | TypeScript Do's and Don'ts | .d.ts, unknown, overloads |
| `wiki/tier3-working/typescript-react-frontend/narrowing.md` | TypeScript Narrowing | typeof, discriminants, never |
| `wiki/tier3-working/typescript-react-frontend/typescript-eslint-configs.md` | typescript-eslint Configs | recommended, do not extend all |
| `wiki/tier3-working/typescript-react-frontend/typed-linting.md` | Typed Linting | projectService, type-checked preset |
| `wiki/tier3-working/typescript-react-frontend/rules-of-react.md` | Rules of React | pure render, hooks at top level |
| `wiki/tier3-working/typescript-react-frontend/thinking-in-react.md` | Thinking in React | minimal state, closest parent |
| `wiki/tier3-working/typescript-react-frontend/keeping-components-pure.md` | Keeping Components Pure | same inputs, same JSX |
| `wiki/tier3-working/typescript-react-frontend/you-might-not-need-an-effect.md` | You Might Not Need an Effect | derive in render, sync outside |
| `wiki/tier3-working/typescript-react-frontend/choosing-state-structure.md` | Choosing the State Structure | one status, store an id |
| `wiki/tier3-working/typescript-react-frontend/sharing-state.md` | Sharing State | lift state, no store |
| `wiki/tier3-working/typescript-react-frontend/strict-mode.md` | React Strict Mode | development-only extra render |
| `wiki/tier3-working/typescript-react-frontend/eslint-plugin-react-hooks.md` | eslint-plugin-react-hooks | enforces the rules, does not redefine them |
| `wiki/tier3-working/typescript-react-frontend/react-typescript.md` | Using TypeScript with React | props, events, context typing |
| `wiki/tier3-working/typescript-react-frontend/modern-web-guidance.md` | Modern Web Guidance | platform patterns, samples are not dependencies |
| `wiki/tier3-working/typescript-react-frontend/webdev-accessibility.md` | web.dev Learn Accessibility | course habits, criterion names from the quick reference |
| `wiki/tier3-working/typescript-react-frontend/wcag-22.md` | WCAG 2.2 Quick Reference | number, name, level, Recommendation wins |
| `wiki/tier3-working/typescript-react-frontend/mdn-html-accessibility.md` | MDN HTML Accessibility | semantic elements, labels, buttons |
| `wiki/tier3-working/typescript-react-frontend/mdn-css-javascript-accessibility.md` | MDN CSS and JavaScript Accessibility | focus, color, keyboard |
| `wiki/tier3-working/typescript-react-frontend/aria-apg.md` | ARIA Authoring Practices | informative patterns, native HTML first |
| `wiki/tier3-working/typescript-react-frontend/webdev-performance.md` | web.dev Learn Performance | loading and fonts, no Vitals bands |
| `wiki/tier3-working/typescript-react-frontend/web-vitals.md` | Web Vitals | LCP 2.5s, INP 200ms, CLS 0.1, p75 |
| `wiki/tier3-working/database-patterns/overview.md` | Database Patterns | ORM, repository, migrations, connection pool |
| `wiki/tier3-working/database-patterns/repository-pattern.md` | Repository Pattern | persistence abstraction, domain separation |
| `wiki/tier3-working/database-patterns/migrations.md` | Database Migrations | alembic, golang-migrate, schema versioning |
| `wiki/tier3-working/database-patterns/query-optimization.md` | Query Optimization | N+1, indexing, EXPLAIN, connection pooling |
| `wiki/tier3-working/database-patterns/database-design.md` | Database Design Best Practices | relational, NoSQL, graph, time-series, object storage |
| `wiki/tier3-working/api-design/overview.md` | API Design | REST, gRPC, OpenAPI |
| `wiki/tier3-working/api-design/rest-conventions.md` | REST Conventions | naming, status codes, versioning, pagination, HATEOAS |
| `wiki/tier3-working/api-design/openapi.md` | OpenAPI / Contract-First | OpenAPI 3.1, spec-first, code generation |
| `wiki/tier3-working/api-design/grpc.md` | gRPC | protobuf, service definition, streaming, error model |
| `wiki/tier3-working/observability/overview.md` | Observability | logging, metrics, tracing, three pillars |
| `wiki/tier3-working/observability/structured-logging.md` | Structured Logging | JSON logs, log levels, correlation ID, no PII |
| `wiki/tier3-working/observability/metrics.md` | Metrics | counter, gauge, histogram, Prometheus, labels |
| `wiki/tier3-working/observability/slo-sli-sla.md` | SLO / SLI / SLA | error budget, availability, latency percentiles |
| `wiki/tier3-working/dotnet/overview.md` | .NET Microservices Architecture | .NET, microservices, Docker, containers, eShopOnContainers |
| `wiki/tier3-working/checklists/pre-commit.md` | Pre-Commit Checklist | secrets, linting, type check, audit |
| `wiki/tier3-working/checklists/code-review.md` | Code Review Checklist | correctness, invariants, style, design, security, testing |
| `wiki/tier3-working/checklists/design-review.md` | Design Review Checklist | architecture, SOLID, distributed, security design |
| `wiki/tier3-working/checklists/testing-review.md` | Testing Review Checklist | coverage, property tests, mutation score |
| `wiki/tier3-working/checklists/security-review.md` | Security Review Checklist | OWASP, injection, auth, crypto, dependencies |
| `wiki/tier3-working/owasp-code-review/overview.md` | OWASP Code Review Guide | OWASP Top 10, security review, vulnerability identification |
| `wiki/tier3-working/code-review-guidelines/overview.md` | Comprehensive Code Review Guidelines | Google, Microsoft, SmartBear, Palantir, Thoughtbot |
| `wiki/tier3-working/worked-examples/repository-pattern.md` | Repository Pattern (Python) | SQLite, Protocol, dataclass, SRP, DIP |
| `wiki/tier3-working/worked-examples/dependency-injection.md` | Dependency Injection (Python) | Protocol, constructor injection, mock, testable |
| `wiki/tier3-working/worked-examples/error-handling.md` | Error Handling (Python) | PEP 20, context manager, Result type, logging |

---

## Tier 4 — Archive

| File | Original Topic | Superseded By |
|------|---------------|--------------|
| `wiki/tier4-archive/README.md` | Archive policy | — |

---

## Keyword Index

Alphabetical. Each term → primary wiki page. Use Ctrl+F / grep to find a term quickly.

| Term | Primary Page | Secondary Page |
|------|-------------|---------------|
| Abstract Base Class (ABC) | `tier2-core/solid-principles/ocp.md` | `tier3-working/python/idioms.md` |
| Aggregate | `tier2-core/architecture-patterns/aggregates.md` | `tier2-core/architecture-patterns/overview.md` |
| Aggregate Root | `tier2-core/architecture-patterns/aggregates.md` | `tier2-core/architecture-patterns/domain-model.md` |
| Awesome DDD | `tier3-working/awesome-ddd/overview.md` | `tier3-working/ddd/overview.md` |
| Annotations (__annotations__) | `tier3-working/python/annotations.md` | `tier1-sources/python-peps/pep-484-type-hints.md` |
| argparse | `tier3-working/python/argparse.md` | `tier3-working/python/overview.md` |
| Access control | `tier1-sources/owasp/a01-broken-access-control.md` | `tier1-sources/swebok-v4/ka13-security.md` |
| Agile development | `tier2-core/engineering-playbook/agile-development.md` | `tier1-sources/swebok-v4/ka10-process.md` |
| ADR (Architecture Decision Record) | `tier1-sources/swebok-v4/ka02-architecture.md` | — |
| Agile | `tier1-sources/swebok-v4/ka10-process.md` | `tier2-core/twelve-factor-app/overview.md` |
| Algorithm complexity | `tier1-sources/swebok-v4/ka16-computing-foundations.md` | — |
| alembic | `tier3-working/database-patterns/migrations.md` | — |
| API contract | `tier2-core/code-review-method/overview.md` | `tier2-core/code-review-method/triggers.md` |
| API versioning | `tier3-working/api-design/rest-conventions.md` | — |
| assert (security risk) | `tier2-core/security-practices/python-pyscg.md` | `tier1-sources/swebok-v4/ka13-security.md` |
| asyncio | `tier3-working/python/async-patterns.md` | `tier3-working/python/free-threading.md` |
| Availability (CAP) | `tier2-core/distributed-systems/cap-pacelc.md` | — |
| Backoff (exponential) | `tier2-core/distributed-systems/resilience-patterns.md` | `tier2-core/distributed-systems/fallacies.md` |
| Big Ball of Mud | `tier2-core/architecture-patterns/legacy-migration.md` | `tier2-core/architecture-patterns/overview.md` |
| Bisectability | `tier2-core/code-review-method/overview.md` | `tier2-core/engineering-playbook/source-control.md` |
| Bootstrap (composition root) | `tier2-core/architecture-patterns/dependency-injection-bootstrap.md` | `tier3-working/worked-examples/dependency-injection.md` |
| Bounded Context | `tier2-core/architecture-patterns/aggregates.md` | `tier2-core/architecture-patterns/overview.md` |
| Bounded Context (Fowler) | `tier1-sources/martin-fowler/martin-fowler-bounded-context.md` | `tier1-sources/eric-evans/domainlanguage-ddd-reference.md` |
| Bandwidth fallacy | `tier2-core/distributed-systems/fallacies.md` | — |
| bcrypt | `tier1-sources/owasp/a02-cryptographic-failures.md` | `tier2-core/security-practices/python-pyscg.md` |
| Behavioral patterns | `tier2-core/design-patterns/behavioral.md` | `tier2-core/design-patterns/overview.md` |
| bytes vs str | `tier3-working/python/unicode.md` | `tier3-working/python/overview.md` |
| Backlog management | `tier2-core/engineering-playbook/agile-development.md` | `tier1-sources/swebok-v4/ka09-engineering-management.md` |
| Branch naming | `tier2-core/engineering-playbook/source-control.md` | `tier1-sources/swebok-v4/ka08-config-management.md` |
| Branch strategy | `tier1-sources/swebok-v4/ka08-config-management.md` | `tier2-core/engineering-playbook/source-control.md` |
| BREAKING CHANGE | `tier2-core/conventional-commits/overview.md` | `tier2-core/conventional-commits/specification.md` |
| Bug (review definition) | `tier2-core/code-review-method/overview.md` | `tier1-sources/swebok-v4/ka12-quality.md` |
| Builder pattern | `tier2-core/design-patterns/creational.md` | — |
| Bulkhead pattern | `tier2-core/distributed-systems/resilience-patterns.md` | — |
| Cache directory (XDG_CACHE_HOME) | `tier2-core/xdg-base-directory/overview.md` | — |
| CAP theorem | `tier2-core/distributed-systems/cap-pacelc.md` | `tier1-sources/swebok-v4/ka02-architecture.md` |
| CHANGELOG | `tier2-core/conventional-commits/overview.md` | `tier1-sources/swebok-v4/ka08-config-management.md` |
| CI/CD | `tier1-sources/swebok-v4/ka06-operations.md` | `tier2-core/twelve-factor-app/factors.md` |
| Commit message | `tier2-core/conventional-commits/overview.md` | `tier2-core/conventional-commits/specification.md` |
| Conventional Commits | `tier2-core/conventional-commits/overview.md` | `tier2-core/conventional-commits/specification.md` |
| CIA triad | `tier1-sources/swebok-v4/ka13-security.md` | — |
| Circuit breaker | `tier2-core/distributed-systems/resilience-patterns.md` | — |
| Clean Architecture | `tier2-core/architecture-patterns/ports-and-adapters.md` | `tier2-core/architecture-patterns/overview.md` |
| Code coverage | `tier1-sources/swebok-v4/ka05-testing.md` | `tier2-core/testing-strategies/mutation-testing.md` |
| Command (domain) | `tier2-core/architecture-patterns/commands-vs-events.md` | `tier2-core/architecture-patterns/domain-events-message-bus.md` |
| Command Handler | `tier2-core/architecture-patterns/commands-vs-events.md` | `tier2-core/architecture-patterns/service-layer.md` |
| Composition Root | `tier2-core/architecture-patterns/dependency-injection-bootstrap.md` | `tier2-core/solid-principles/dip.md` |
| Consistency Boundary | `tier2-core/architecture-patterns/aggregates.md` | `tier2-core/distributed-systems/cap-pacelc.md` |
| CQRS | `tier2-core/architecture-patterns/cqrs.md` | `tier2-core/architecture-patterns/commands-vs-events.md` |
| Changelist (CL) | `tier2-core/google-eng-practices/overview.md` | `tier2-core/google-eng-practices/small-cls.md` |
| CL description | `tier2-core/google-eng-practices/cl-descriptions.md` | `tier2-core/conventional-commits/overview.md` |
| Code health | `tier2-core/google-eng-practices/review-standard.md` | `tier1-sources/swebok-v4/ka12-quality.md` |
| Code review | `tier1-sources/swebok-v4/ka12-quality.md` | `tier2-core/code-review-method/overview.md` |
| Code review comments | `tier2-core/google-eng-practices/review-comments.md` | `tier2-core/google-eng-practices/handling-comments.md` |
| Code review method | `tier2-core/code-review-method/overview.md` | `tier2-core/code-review-method/triggers.md` |
| Code review speed | `tier2-core/google-eng-practices/review-speed.md` | `tier2-core/google-eng-practices/emergencies.md` |
| Code review tone | `tier2-core/code-review-good-to-better/overview.md` | `tier1-sources/acm-ieee-ethics/code-of-ethics.md` |
| Code review (organization) | `tier2-core/code-review-good-to-better/overview.md` | `tier1-sources/swebok-v4/ka09-engineering-management.md` |
| Cross-time zone code review | `tier2-core/code-review-good-to-better/overview.md` | `tier2-core/google-eng-practices/review-speed.md` |
| Better code review | `tier2-core/code-review-good-to-better/overview.md` | `tier2-core/google-eng-practices/review-standard.md` |
| Good code review | `tier2-core/code-review-good-to-better/overview.md` | `tier2-core/google-eng-practices/review-standard.md` |
| Cohesion | `tier1-sources/swebok-v4/ka03-design.md` | `tier2-core/solid-principles/srp.md` |
| Coding best practices | `tier3-working/software-design-practices/overview.md` | `tier1-sources/swebok-v4/ka03-design.md` |
| CONTRIBUTING.md | `tier2-core/engineering-playbook/source-control.md` | `tier2-core/engineering-playbook/documentation-practices.md` |
| Command pattern | `tier2-core/design-patterns/behavioral.md` | — |
| Config (12-Factor III) | `tier2-core/twelve-factor-app/factors.md` | `tier1-sources/owasp/a05-security-misconfiguration.md` |
| Config directory (XDG_CONFIG_HOME) | `tier2-core/xdg-base-directory/overview.md` | `tier2-core/twelve-factor-app/factors.md` |
| Connection pooling | `tier3-working/database-patterns/query-optimization.md` | — |
| Consistency (CAP) | `tier2-core/distributed-systems/cap-pacelc.md` | — |
| Context manager | `tier3-working/python/idioms.md` | `tier2-core/security-practices/python-pyscg.md` |
| Contract-first API | `tier3-working/api-design/openapi.md` | — |
| Correctness-first review | `tier2-core/code-review-method/overview.md` | `tier2-core/code-review-method/triggers.md` |
| Correlation ID | `tier3-working/observability/structured-logging.md` | — |
| Cost estimation | `tier1-sources/swebok-v4/ka15-economics.md` | — |
| Coupling | `tier1-sources/swebok-v4/ka03-design.md` | `tier2-core/solid-principles/overview.md` |
| Creational patterns | `tier2-core/design-patterns/creational.md` | `tier2-core/design-patterns/overview.md` |
| Cryptography (library) | `tier1-sources/owasp/a02-cryptographic-failures.md` | `tier2-core/security-practices/python-pyscg.md` |
| CVE | `tier1-sources/owasp/a06-vulnerable-components.md` | — |
| Cyclomatic complexity | `tier1-sources/swebok-v4/ka03-design.md` | `tier1-sources/swebok-v4/ka04-construction.md` |
| dataclass | `tier3-working/python/idioms.md` | `tier3-working/python/type-system.md` |
| Data-structure first | `tier2-core/code-review-method/overview.md` | `tier2-core/code-review-method/triggers.md` |
| Descriptors | `tier3-working/python/descriptors.md` | `tier3-working/python/type-system.md` |
| Database migrations | `tier3-working/database-patterns/migrations.md` | — |
| Decorator pattern | `tier2-core/design-patterns/structural.md` | — |
| Defensive programming | `tier1-sources/swebok-v4/ka04-construction.md` | — |
| Duck typing | `tier3-working/software-design-practices/nsls-ii-principles.md` | `tier2-core/solid-principles/isp.md` |
| Definition of Done (DoD) | `tier2-core/engineering-playbook/agile-development.md` | `tier1-sources/swebok-v4/ka12-quality.md` |
| Definition of Ready (DoR) | `tier2-core/engineering-playbook/agile-development.md` | `tier1-sources/swebok-v4/ka09-engineering-management.md` |
| Dependency injection | `tier2-core/architecture-patterns/dependency-injection-bootstrap.md` | `tier3-working/worked-examples/dependency-injection.md` |
| Domain event | `tier2-core/architecture-patterns/domain-events-message-bus.md` | `tier2-core/architecture-patterns/aggregates.md` |
| Domain-Driven Design | `tier2-core/architecture-patterns/aggregates.md` | `tier2-core/architecture-patterns/overview.md` |
| Domain-Driven Design Reference | `tier1-sources/eric-evans/domainlanguage-ddd-reference.md` | `tier1-sources/martin-fowler/martin-fowler-bounded-context.md` |
| DDD Crew | `tier3-working/ddd/overview.md` | `tier3-working/awesome-ddd/overview.md` |
| Domain Model | `tier2-core/architecture-patterns/domain-model.md` | `tier2-core/architecture-patterns/overview.md` |
| Developer experience | `tier2-core/engineering-playbook/developer-experience.md` | `tier1-sources/swebok-v4/ka06-operations.md` |
| DevEx | `tier2-core/engineering-playbook/developer-experience.md` | — |
| Documentation | `tier2-core/engineering-playbook/documentation-practices.md` | `tier1-sources/swebok-v4/ka12-quality.md` |
| Dependency Inversion Principle | `tier2-core/solid-principles/dip.md` | `tier1-sources/swebok-v4/ka03-design.md` |
| Deserialization (insecure) | `tier1-sources/owasp/a08-software-integrity-failures.md` | `tier2-core/security-practices/python-pyscg.md` |
| DevOps | `tier1-sources/swebok-v4/ka06-operations.md` | `tier1-sources/swebok-v4/ka10-process.md` |
| DIP | `tier2-core/solid-principles/dip.md` | — |
| Distributed systems | `tier2-core/distributed-systems/overview.md` | `tier1-sources/swebok-v4/ka02-architecture.md` |
| Domain service | `tier2-core/architecture-patterns/domain-model.md` | `tier2-core/architecture-patterns/service-layer.md` |
| Dotfiles | `tier2-core/xdg-base-directory/overview.md` | — |
| E2E testing | `tier2-core/testing-strategies/test-pyramid.md` | `tier1-sources/swebok-v4/ka05-testing.md` |
| Effective Go | `tier3-working/golang-production/effective-go.md` | `tier3-working/golang/idioms.md` |
| Engineering Fundamentals Playbook | `tier2-core/engineering-playbook/overview.md` | — |
| Emergency change (code review) | `tier2-core/google-eng-practices/emergencies.md` | `tier2-core/google-eng-practices/review-speed.md` |
| Enum (Python) | `tier3-working/python/enum.md` | `tier3-working/python/overview.md` |
| Error budget | `tier3-working/observability/slo-sli-sla.md` | — |
| Error handling | `tier3-working/worked-examples/error-handling.md` | `tier1-sources/python-peps/pep-020-zen.md` |
| Ethics | `tier1-sources/acm-ieee-ethics/code-of-ethics.md` | `tier1-sources/swebok-v4/ka14-professional-practice.md` |
| Entity (domain) | `tier2-core/architecture-patterns/domain-model.md` | `tier2-core/architecture-patterns/aggregates.md` |
| Event-driven architecture | `tier2-core/architecture-patterns/event-driven-integration.md` | `tier2-core/architecture-patterns/domain-events-message-bus.md` |
| Exponential backoff | `tier2-core/distributed-systems/resilience-patterns.md` | — |
| Facade pattern | `tier2-core/design-patterns/structural.md` | — |
| Fail fast | `tier3-working/software-design-practices/foord-30-practices.md` | `tier3-working/software-design-practices/overview.md` |
| F5 Contract | `tier2-core/engineering-playbook/developer-experience.md` | — |
| Factory pattern | `tier2-core/design-patterns/creational.md` | — |
| Feature flag | `tier2-core/engineering-playbook/source-control.md` | — |
| feat (commit type) | `tier2-core/conventional-commits/overview.md` | `tier2-core/conventional-commits/specification.md` |
| fix (commit type) | `tier2-core/conventional-commits/overview.md` | `tier2-core/conventional-commits/specification.md` |
| Fallacies of distributed computing | `tier2-core/distributed-systems/fallacies.md` | — |
| Fatal assertion (review) | `tier2-core/code-review-method/triggers.md` | `tier3-working/worked-examples/error-handling.md` |
| Formal methods | `tier1-sources/swebok-v4/ka11-models-methods.md` | — |
| Functional core / imperative shell | `tier3-working/python/functional-core.md` | `tier2-core/architecture-patterns/ports-and-adapters.md` |
| Functional Core Imperative Shell | `tier2-core/architecture-patterns/ports-and-adapters.md` | `tier3-working/python/functional-core.md` |
| Free-threading (Python) | `tier3-working/python/free-threading.md` | `tier3-working/python/async-patterns.md` |
| Functional programming | `tier3-working/python/functional-core.md` | `tier3-working/python/idioms.md` |
| Generic (typing) | `tier3-working/python/type-system.md` | `tier1-sources/python-peps/pep-484-type-hints.md` |
| GoF design patterns | `tier2-core/design-patterns/overview.md` | `tier1-sources/swebok-v4/ka03-design.md` |
| Google engineering practices | `tier2-core/google-eng-practices/overview.md` | `tier2-core/google-eng-practices/review-standard.md` |
| Gergely Orosz | `tier2-core/code-review-good-to-better/overview.md` | — |
| golang-migrate | `tier3-working/database-patterns/migrations.md` | — |
| goroutine | `tier3-working/golang/concurrency.md` | `tier3-working/golang-testing/race-detector.md` |
| gRPC | `tier3-working/api-design/grpc.md` | — |
| Hack / workaround | `tier2-core/code-review-method/overview.md` | — |
| Hardcoded secrets | `tier1-sources/swebok-v4/ka13-security.md` | `tier2-core/security-practices/python-pyscg.md` |
| Hexagonal Architecture | `tier2-core/architecture-patterns/ports-and-adapters.md` | `tier2-core/architecture-patterns/overview.md` |
| git revert | `tier2-core/engineering-playbook/source-control.md` | `tier1-sources/swebok-v4/ka08-config-management.md` |
| Histogram (metrics) | `tier3-working/observability/metrics.md` | — |
| Hypothesis (library) | `tier2-core/testing-strategies/property-based-testing.md` | `tier3-working/property-based-testing/libraries.md` |
| Idempotency | `tier2-core/distributed-systems/resilience-patterns.md` | — |
| IDOR | `tier1-sources/owasp/a01-broken-access-control.md` | — |
| Immutability | `tier3-working/python/functional-core.md` | `tier3-working/python/idioms.md` |
| Import ordering | `tier1-sources/python-peps/pep-008-style.md` | — |
| Incident management | `tier1-sources/swebok-v4/ka06-operations.md` | — |
| Indexing (database) | `tier3-working/database-patterns/query-optimization.md` | — |
| Injection (SQL/command) | `tier1-sources/owasp/a03-injection.md` | `tier2-core/security-practices/python-pyscg.md` |
| ipaddress (Python) | `tier3-working/python/ipaddress.md` | `tier1-sources/owasp/a10-ssrf.md` |
| Integration testing | `tier2-core/testing-strategies/test-pyramid.md` | `tier1-sources/swebok-v4/ka05-testing.md` |
| Invariant-false | `tier2-core/code-review-method/overview.md` | `tier2-core/code-review-method/triggers.md` |
| Interface Segregation Principle | `tier2-core/solid-principles/isp.md` | — |
| ISP | `tier2-core/solid-principles/isp.md` | — |
| Jitter (backoff) | `tier2-core/distributed-systems/resilience-patterns.md` | — |
| JSON logging | `tier3-working/observability/structured-logging.md` | — |
| Keyword argument | `tier3-working/python/idioms.md` | — |
| Keyword-only argument | `tier3-working/software-design-practices/nsls-ii-principles.md` | `tier3-working/software-design-practices/overview.md` |
| Knowledge silo | `tier2-core/engineering-playbook/documentation-practices.md` | — |
| Latency (distributed) | `tier2-core/distributed-systems/cap-pacelc.md` | `tier2-core/distributed-systems/fallacies.md` |
| Layered architecture | `tier1-sources/swebok-v4/ka02-architecture.md` | `tier2-core/architecture-patterns/ports-and-adapters.md` |
| Legacy migration | `tier2-core/architecture-patterns/legacy-migration.md` | `tier1-sources/swebok-v4/ka07-maintenance.md` |
| Least privilege | `tier1-sources/owasp/a01-broken-access-control.md` | `tier1-sources/swebok-v4/ka13-security.md` |
| Line length | `tier1-sources/python-peps/pep-008-style.md` | — |
| LGTM | `tier2-core/google-eng-practices/review-speed.md` | `tier2-core/google-eng-practices/overview.md` |
| Linus Torvalds review method | `tier2-core/code-review-method/overview.md` | `tier2-core/code-review-method/triggers.md` |
| Liskov Substitution Principle | `tier2-core/solid-principles/lsp.md` | — |
| log.md (this wiki) | `log.md` | — |
| Logging | `tier3-working/observability/structured-logging.md` | `tier1-sources/owasp/a09-logging-monitoring.md` |
| Logging (Python stdlib) | `tier3-working/python/logging.md` | `tier3-working/python/logging-cookbook.md` |
| LSP | `tier2-core/solid-principles/lsp.md` | — |
| Magic numbers (review) | `tier2-core/code-review-method/triggers.md` | — |
| Make-vs-buy | `tier1-sources/swebok-v4/ka15-economics.md` | — |
| Merge strategy | `tier2-core/engineering-playbook/source-control.md` | `tier1-sources/swebok-v4/ka08-config-management.md` |
| Message Bus | `tier2-core/architecture-patterns/domain-events-message-bus.md` | `tier2-core/architecture-patterns/commands-vs-events.md` |
| Microservices | `tier1-sources/swebok-v4/ka02-architecture.md` | `tier2-core/distributed-systems/overview.md` |
| Migration (database) | `tier3-working/database-patterns/migrations.md` | — |
| Mock (testing) | `tier2-core/testing-strategies/test-pyramid.md` | `tier3-working/python-testing/thea-style-guide.md` |
| Monitoring | `tier1-sources/swebok-v4/ka06-operations.md` | `tier3-working/observability/metrics.md` |
| MRO (Method Resolution Order) | `tier3-working/python/mro.md` | `tier2-core/solid-principles/lsp.md` |
| mTLS | `tier2-core/security-practices/zero-trust.md` | — |
| Mutation testing | `tier2-core/testing-strategies/mutation-testing.md` | `tier1-sources/swebok-v4/ka05-testing.md` |
| mutmut | `tier2-core/testing-strategies/mutation-testing.md` | — |
| mypy | `tier1-sources/python-peps/pep-484-type-hints.md` | `tier3-working/python/type-system.md` |
| N+1 query | `tier3-working/database-patterns/query-optimization.md` | `tier2-core/architecture-patterns/cqrs.md` |
| Onboarding | `tier2-core/engineering-playbook/developer-experience.md` | `tier2-core/engineering-playbook/documentation-practices.md` |
| ncurses / curses | `tier3-working/python/curses.md` | `tier3-working/python/overview.md` |
| Named return values (Go) | `tier3-working/golang/idioms.md` | — |
| Naming conventions | `tier1-sources/python-peps/pep-008-style.md` | `tier3-working/golang/idioms.md` |
| Nit (review comment) | `tier2-core/google-eng-practices/review-comments.md` | `tier2-core/google-eng-practices/review-standard.md` |
| New joiner (code review) | `tier2-core/code-review-good-to-better/overview.md` | `tier2-core/engineering-playbook/developer-experience.md` |
| Recurring nit | `tier2-core/code-review-good-to-better/overview.md` | `tier2-core/google-eng-practices/review-comments.md` |
| NFR (non-functional requirements) | `tier1-sources/swebok-v4/ka01-requirements.md` | — |
| Observer pattern | `tier2-core/design-patterns/behavioral.md` | — |
| Onion Architecture | `tier2-core/architecture-patterns/ports-and-adapters.md` | `tier2-core/architecture-patterns/overview.md` |
| Optimistic concurrency | `tier2-core/architecture-patterns/aggregates.md` | `tier2-core/distributed-systems/cap-pacelc.md` |
| OCP | `tier2-core/solid-principles/ocp.md` | — |
| Open/Closed Principle | `tier2-core/solid-principles/ocp.md` | — |
| OpenAPI | `tier3-working/api-design/openapi.md` | — |
| ORM | `tier3-working/database-patterns/overview.md` | `tier1-sources/owasp/a03-injection.md` |
| OWASP | `tier1-sources/owasp/top10-2021-overview.md` | `tier1-sources/swebok-v4/ka13-security.md` |
| PACELC theorem | `tier2-core/distributed-systems/cap-pacelc.md` | — |
| Pagination | `tier3-working/api-design/rest-conventions.md` | — |
| Parameterized queries | `tier1-sources/owasp/a03-injection.md` | `tier2-core/security-practices/python-pyscg.md` |
| Partition tolerance | `tier2-core/distributed-systems/cap-pacelc.md` | — |
| Password hashing | `tier1-sources/owasp/a02-cryptographic-failures.md` | — |
| PEP 8 | `tier1-sources/python-peps/pep-008-style.md` | `tier1-sources/swebok-v4/ka04-construction.md` |
| PEP 20 | `tier1-sources/python-peps/pep-020-zen.md` | — |
| PEP 443 | `tier1-sources/python-peps/pep-443-singledispatch.md` | — |
| PEP 484 | `tier1-sources/python-peps/pep-484-type-hints.md` | `tier3-working/python/type-system.md` |
| pickle (insecure) | `tier2-core/security-practices/python-pyscg.md` | `tier1-sources/swebok-v4/ka13-security.md` |
| PII (in logs) | `tier2-core/security-practices/python-pyscg.md` | `tier3-working/observability/structured-logging.md` |
| pip-audit | `tier1-sources/owasp/a06-vulnerable-components.md` | `tier3-working/checklists/security-review.md` |
| Process model | `tier1-sources/swebok-v4/ka10-process.md` | — |
| Project management | `tier1-sources/swebok-v4/ka09-engineering-management.md` | — |
| Pull request | `tier2-core/engineering-playbook/source-control.md` | `tier2-core/code-review-method/overview.md` |
| Public contract | `tier2-core/code-review-method/overview.md` | `tier2-core/conventional-commits/overview.md` |
| Pull request template | `tier2-core/engineering-playbook/source-control.md` | — |
| Property-based testing | `tier2-core/testing-strategies/property-based-testing.md` | `tier3-working/property-based-testing/overview.md` |
| Protocol (Python) | `tier2-core/solid-principles/isp.md` | `tier3-working/python/type-system.md` |
| Pythonic | `tier3-working/software-design-practices/realpython-catalog.md` | `tier1-sources/python-peps/pep-020-zen.md` |
| protobuf | `tier3-working/api-design/grpc.md` | — |
| Proxy pattern | `tier2-core/design-patterns/structural.md` | — |
| Pure functions | `tier3-working/python/functional-core.md` | — |
| pyscg | `tier2-core/security-practices/python-pyscg.md` | — |
| pyscg-0010 | `tier2-core/security-practices/python-pyscg.md` | `tier1-sources/owasp/a03-injection.md` |
| pyscg-0019 | `tier2-core/security-practices/python-pyscg.md` | `tier3-working/observability/structured-logging.md` |
| pyscg-0023 | `tier2-core/security-practices/python-pyscg.md` | — |
| pyscg-0037 | `tier2-core/security-practices/python-pyscg.md` | — |
| pyscg-0041 | `tier2-core/security-practices/python-pyscg.md` | — |
| Quality attributes | `tier1-sources/swebok-v4/ka12-quality.md` | `tier1-sources/swebok-v4/ka02-architecture.md` |
| Rate limiting | `tier1-sources/owasp/a07-auth-failures.md` | — |
| Regex (regular expressions) | `tier3-working/python/regex.md` | `tier2-core/security-practices/python-pyscg.md` |
| [REASON] → [ACT] | `tier2-core/code-review-method/overview.md` | `tier3-working/checklists/code-review.md` |
| Recoverable error | `tier2-core/code-review-method/overview.md` | `tier3-working/worked-examples/error-handling.md` |
| ReDoS | `tier3-working/python/regex.md` | `tier1-sources/swebok-v4/ka13-security.md` |
| README.md | `tier2-core/engineering-playbook/documentation-practices.md` | `tier2-core/engineering-playbook/source-control.md` |
| Refactoring | `tier1-sources/swebok-v4/ka07-maintenance.md` | `tier1-sources/swebok-v4/ka04-construction.md` |
| Return type stability | `tier3-working/software-design-practices/nsls-ii-principles.md` | `tier3-working/software-design-practices/overview.md` |
| Rule of three | `tier2-core/design-heuristics/rule-of-three.md` | `tier2-core/design-heuristics/overview.md` |
| Retrospective | `tier2-core/engineering-playbook/agile-development.md` | `tier1-sources/swebok-v4/ka10-process.md` |
| Release management | `tier1-sources/swebok-v4/ka08-config-management.md` | `tier2-core/twelve-factor-app/factors.md` |
| Release automation | `tier2-core/conventional-commits/overview.md` | `tier1-sources/swebok-v4/ka08-config-management.md` |
| Read Model | `tier2-core/architecture-patterns/cqrs.md` | `tier2-core/architecture-patterns/domain-events-message-bus.md` |
| Repository pattern | `tier2-core/architecture-patterns/repository.md` | `tier3-working/database-patterns/repository-pattern.md` |
| Requirements | `tier1-sources/swebok-v4/ka01-requirements.md` | — |
| Resilience | `tier2-core/distributed-systems/resilience-patterns.md` | — |
| REST | `tier3-working/api-design/rest-conventions.md` | `tier3-working/api-design/overview.md` |
| Retry pattern | `tier2-core/distributed-systems/resilience-patterns.md` | `tier2-core/distributed-systems/fallacies.md` |
| Review triggers | `tier2-core/code-review-method/triggers.md` | `tier3-working/checklists/code-review.md` |
| Risk management | `tier1-sources/swebok-v4/ka09-engineering-management.md` | — |
| ROI | `tier1-sources/swebok-v4/ka15-economics.md` | — |
| Runbook | `tier1-sources/swebok-v4/ka06-operations.md` | — |
| Say no early | `tier2-core/code-review-method/overview.md` | `tier1-sources/swebok-v4/ka14-professional-practice.md` |
| SBOM | `tier1-sources/owasp/a06-vulnerable-components.md` | — |
| Scrum | `tier1-sources/swebok-v4/ka10-process.md` | — |
| Small CL | `tier2-core/google-eng-practices/small-cls.md` | `tier2-core/engineering-playbook/source-control.md` |
| Source control practices | `tier2-core/engineering-playbook/source-control.md` | `tier1-sources/swebok-v4/ka08-config-management.md` |
| Sprint | `tier2-core/engineering-playbook/agile-development.md` | `tier1-sources/swebok-v4/ka09-engineering-management.md` |
| Sprint planning | `tier2-core/engineering-playbook/agile-development.md` | — |
| Secret management | `tier2-core/security-practices/python-pyscg.md` | `tier1-sources/owasp/a05-security-misconfiguration.md` |
| Semantic versioning | `tier2-core/conventional-commits/overview.md` | `tier1-sources/swebok-v4/ka08-config-management.md` |
| SemVer | `tier2-core/conventional-commits/overview.md` | `tier2-core/conventional-commits/specification.md` |
| Security misconfiguration | `tier1-sources/owasp/a05-security-misconfiguration.md` | — |
| Service discovery | `tier2-core/distributed-systems/fallacies.md` | — |
| Service Layer | `tier2-core/architecture-patterns/service-layer.md` | `tier2-core/architecture-patterns/overview.md` |
| Session management | `tier1-sources/owasp/a07-auth-failures.md` | — |
| Severity calibration | `tier2-core/code-review-method/triggers.md` | `tier3-working/checklists/code-review.md` |
| singledispatch | `tier1-sources/python-peps/pep-443-singledispatch.md` | — |
| Sockets (Python) | `tier3-working/python/sockets.md` | `tier3-working/python/urllib.md` |
| Sorting (Python) | `tier3-working/python/sorting.md` | `tier3-working/python/idioms.md` |
| Single Responsibility Principle | `tier2-core/solid-principles/srp.md` | `tier1-sources/swebok-v4/ka03-design.md` |
| SLI | `tier3-working/observability/slo-sli-sla.md` | — |
| SLO | `tier3-working/observability/slo-sli-sla.md` | `tier1-sources/swebok-v4/ka06-operations.md` |
| snake_case | `tier1-sources/python-peps/pep-008-style.md` | — |
| SOLID | `tier2-core/solid-principles/overview.md` | `tier1-sources/swebok-v4/ka03-design.md` |
| Special case (review) | `tier2-core/code-review-method/triggers.md` | `tier2-core/code-review-method/overview.md` |
| SQA (Software Quality Assurance) | `tier1-sources/swebok-v4/ka12-quality.md` | — |
| SRP | `tier2-core/solid-principles/srp.md` | — |
| SSRF | `tier1-sources/owasp/a10-ssrf.md` | — |
| Stateless processes | `tier2-core/twelve-factor-app/factors.md` | — |
| Strangler Fig | `tier2-core/architecture-patterns/legacy-migration.md` | `tier1-sources/swebok-v4/ka07-maintenance.md` |
| Status codes (HTTP) | `tier3-working/api-design/rest-conventions.md` | — |
| Strategy pattern | `tier2-core/design-patterns/behavioral.md` | `tier2-core/solid-principles/ocp.md` |
| STRIDE | `tier2-core/security-practices/threat-modeling.md` | `tier1-sources/swebok-v4/ka13-security.md` |
| Structural patterns | `tier2-core/design-patterns/structural.md` | `tier2-core/design-patterns/overview.md` |
| Structured logging | `tier3-working/observability/structured-logging.md` | — |
| Supply chain security | `tier1-sources/owasp/a08-software-integrity-failures.md` | — |
| SWEBOK | `wiki/tier1-sources/swebok-v4/overview.md` | — |
| TDD | `tier1-sources/swebok-v4/ka05-testing.md` | `tier2-core/testing-strategies/overview.md` |
| Technical debt | `tier1-sources/swebok-v4/ka07-maintenance.md` | `tier2-core/engineering-playbook/agile-development.md` |
| Time to First Commit | `tier2-core/engineering-playbook/developer-experience.md` | — |
| Template Method pattern | `tier2-core/design-patterns/behavioral.md` | — |
| Test doubles | `tier2-core/testing-strategies/test-pyramid.md` | `tier3-working/python-testing/thea-style-guide.md` |
| Test pyramid | `tier2-core/testing-strategies/test-pyramid.md` | `tier1-sources/swebok-v4/ka05-testing.md` |
| Arrange-Act-Assert | `tier3-working/python-testing/overview.md` | `tier3-working/python-testing/madhu-unit-tests.md` |
| autospec | `tier3-working/python-testing/thea-style-guide.md` | `tier3-working/python/pytest-patterns.md` |
| doctest | `tier3-working/python-testing/hitchhikers-guide.md` | `tier3-working/python/pytest-patterns.md` |
| fake (test double) | `tier3-working/python-testing/thea-style-guide.md` | `tier2-core/testing-strategies/test-pyramid.md` |
| pytest | `tier3-working/python/pytest-patterns.md` | `tier3-working/python-testing/overview.md` |
| pytest fixture | `tier3-working/python/pytest-patterns.md` | `tier3-working/python-testing/thea-style-guide.md` |
| pytest.raises | `tier3-working/python/pytest-patterns.md` | `tier3-working/python-testing/madhu-unit-tests.md` |
| spy (test double) | `tier3-working/python-testing/thea-style-guide.md` | — |
| stub (test double) | `tier3-working/python-testing/thea-style-guide.md` | — |
| tox | `tier3-working/python-testing/realpython-getting-started.md` | `tier3-working/python-testing/hitchhikers-guide.md` |
| Go testing | `tier3-working/golang-testing/overview.md` | `tier1-sources/swebok-v4/ka05-testing.md` |
| Go unit testing | `tier3-working/golang-testing/overview.md` | `tier2-core/testing-strategies/test-pyramid.md` |
| go-cmp | `tier3-working/golang-testing/go-cmp.md` | `tier3-working/golang-testing/test-comments.md` |
| go test -fuzz | `tier3-working/golang-testing/fuzzing.md` | `tier2-core/testing-strategies/property-based-testing.md` |
| race detector | `tier3-working/golang-testing/race-detector.md` | `tier3-working/golang/toolchain.md` |
| synctest | `tier3-working/golang-testing/synctest.md` | `tier3-working/golang-testing/testing-time.md` |
| table-driven test (Go) | `tier3-working/golang-testing/table-driven-tests.md` | `tier3-working/golang-testing/overview.md` |
| testable example (Go) | `tier3-working/golang-testing/testable-examples.md` | `tier3-working/golang-testing/testing-package.md` |
| Go statement coverage | `tier3-working/golang-testing/cover.md` | `tier1-sources/swebok-v4/ka05-testing.md` |
| Go production | `tier3-working/golang-production/overview.md` | `tier1-sources/swebok-v4/ka04-construction.md` |
| Go style | `tier3-working/golang-production/google-style-guide.md` | `tier3-working/golang-production/google-style.md` |
| gofmt | `tier3-working/golang-production/gofmt.md` | `tier3-working/golang-production/google-style-guide.md` |
| MixedCaps | `tier3-working/golang-production/google-style-guide.md` | `tier3-working/golang-production/code-review-comments.md` |
| context.Context | `tier3-working/golang-production/context-and-structs.md` | `tier3-working/golang-production/context.md` |
| slog | `tier3-working/golang-production/slog.md` | `tier3-working/observability/structured-logging.md` |
| Go module layout | `tier3-working/golang-production/module-layout.md` | `tier3-working/golang/toolchain.md` |
| Go doc comments | `tier3-working/golang-production/doc-comments.md` | `tier3-working/golang-production/effective-go.md` |
| package names (Go) | `tier3-working/golang-production/package-names.md` | `tier3-working/golang-production/google-style-decisions.md` |
| error wrapping (Go) | `tier3-working/golang-production/go1-13-errors.md` | `tier3-working/golang-production/error-value-faq.md` |
| Go proverbs | `tier3-working/golang-production/go-proverbs.md` | `tier3-working/golang-production/overview.md` |
| Uber Go style | `tier3-working/golang-production/uber-style.md` | `tier3-working/golang-production/overview.md` |
| Google Go style | `tier3-working/golang-production/google-style.md` | `tier3-working/golang-production/google-style-guide.md` |
| any (Go) | `tier3-working/golang-production/google-style-decisions.md` | `tier3-working/golang-production/effective-go.md` |
| crypto/rand | `tier3-working/golang-production/google-style-decisions.md` | `tier1-sources/owasp/a02-cryptographic-failures.md` |
| TypeScript testing | `tier3-working/typescript-frontend-testing/overview.md` | `tier1-sources/swebok-v4/ka05-testing.md` |
| frontend testing | `tier3-working/typescript-frontend-testing/overview.md` | `tier2-core/testing-strategies/test-pyramid.md` |
| Testing Library | `tier3-working/typescript-frontend-testing/testing-library-queries.md` | `tier3-working/typescript-frontend-testing/testing-library-principles.md` |
| getByRole | `tier3-working/typescript-frontend-testing/testing-library-queries.md` | `tier3-working/typescript-frontend-testing/playwright.md` |
| testing trophy | `tier3-working/typescript-frontend-testing/testing-trophy.md` | `tier2-core/testing-strategies/test-pyramid.md` |
| Vitest | `tier3-working/typescript-frontend-testing/vitest-testing-in-practice.md` | `tier3-working/typescript-frontend-testing/vitest-testing-types.md` |
| fast-check | `tier3-working/typescript-frontend-testing/vitest-testing-in-practice.md` | `tier3-working/property-based-testing/libraries.md` |
| tsd | `tier3-working/typescript-frontend-testing/tsd.md` | `tier3-working/typescript-frontend-testing/vitest-testing-types.md` |
| Playwright | `tier3-working/typescript-frontend-testing/playwright.md` | `tier2-core/testing-strategies/test-pyramid.md` |
| Cypress | `tier3-working/typescript-frontend-testing/cypress.md` | `tier3-working/typescript-frontend-testing/playwright.md` |
| Mock Service Worker | `tier3-working/typescript-frontend-testing/msw.md` | `tier3-working/typescript-frontend-testing/webdev-component-testing.md` |
| Storybook interaction test | `tier3-working/typescript-frontend-testing/storybook-interaction-tests.md` | `tier3-working/typescript-frontend-testing/testing-library-queries.md` |
| React Testing Library | `tier3-working/react-testing/overview.md` | `tier3-working/typescript-frontend-testing/testing-library-queries.md` |
| user-event | `tier3-working/react-testing/user-event.md` | `tier3-working/react-testing/overview.md` |
| renderHook | `tier3-working/react-testing/custom-hooks.md` | `tier3-working/react-testing/rtl-api.md` |
| jest-dom | `tier3-working/react-testing/jest-dom.md` | `tier3-working/typescript-frontend-testing/rtl-common-mistakes.md` |
| eslint-plugin-testing-library | `tier3-working/react-testing/eslint-plugin-testing-library.md` | `tier3-working/react-testing/overview.md` |
| act (React) | `tier3-working/react-testing/react-act.md` | `tier3-working/react-testing/act-warning.md` |
| react-dom/test-utils | `tier3-working/react-testing/react-dom-test-utils.md` | `tier3-working/react-testing/react-act.md` |
| Enzyme | `tier3-working/react-testing/migrate-from-enzyme.md` | `tier3-working/typescript-frontend-testing/testing-implementation-details.md` |
| Next.js testing | `tier3-working/react-testing/nextjs-testing.md` | `tier3-working/typescript-frontend-testing/playwright.md` |
| TypeScript production | `tier3-working/typescript-react-frontend/overview.md` | `tier1-sources/swebok-v4/ka04-construction.md` |
| React production | `tier3-working/typescript-react-frontend/overview.md` | `tier3-working/typescript-react-frontend/rules-of-react.md` |
| Google TypeScript style | `tier3-working/typescript-react-frontend/google-style.md` | `tier3-working/typescript-react-frontend/tsconfig-strict.md` |
| strict (TypeScript) | `tier3-working/typescript-react-frontend/tsconfig-strict.md` | `tier3-working/typescript-frontend-testing/webdev-static-analysis.md` |
| typescript-eslint | `tier3-working/typescript-react-frontend/typescript-eslint-configs.md` | `tier3-working/typescript-react-frontend/typed-linting.md` |
| narrowing (TypeScript) | `tier3-working/typescript-react-frontend/narrowing.md` | `tier3-working/typescript-react-frontend/tsconfig-strict.md` |
| Rules of React | `tier3-working/typescript-react-frontend/rules-of-react.md` | `tier3-working/typescript-react-frontend/eslint-plugin-react-hooks.md` |
| useEffect | `tier3-working/typescript-react-frontend/you-might-not-need-an-effect.md` | `tier3-working/typescript-react-frontend/rules-of-react.md` |
| React Strict Mode | `tier3-working/typescript-react-frontend/strict-mode.md` | `tier3-working/typescript-react-frontend/keeping-components-pure.md` |
| WCAG 2.2 | `tier3-working/typescript-react-frontend/wcag-22.md` | `tier3-working/typescript-react-frontend/aria-apg.md` |
| ARIA APG | `tier3-working/typescript-react-frontend/aria-apg.md` | `tier3-working/typescript-react-frontend/mdn-html-accessibility.md` |
| Web Vitals | `tier3-working/typescript-react-frontend/web-vitals.md` | `tier3-working/typescript-react-frontend/webdev-performance.md` |
| INP | `tier3-working/typescript-react-frontend/web-vitals.md` | `tier3-working/typescript-react-frontend/modern-web-guidance.md` |
| LCP | `tier3-working/typescript-react-frontend/web-vitals.md` | `tier3-working/typescript-react-frontend/modern-web-guidance.md` |
| CLS | `tier3-working/typescript-react-frontend/web-vitals.md` | `tier3-working/typescript-react-frontend/webdev-performance.md` |
| Modern Web Guidance | `tier3-working/typescript-react-frontend/modern-web-guidance.md` | `tier3-working/typescript-react-frontend/web-vitals.md` |
| Threat modeling | `tier2-core/security-practices/threat-modeling.md` | `tier1-sources/swebok-v4/ka13-security.md` |
| Timeout pattern | `tier2-core/distributed-systems/resilience-patterns.md` | — |
| TLS | `tier1-sources/owasp/a02-cryptographic-failures.md` | `tier2-core/security-practices/zero-trust.md` |
| Type hints | `tier1-sources/python-peps/pep-484-type-hints.md` | `tier3-working/python/type-system.md` |
| TypeVar | `tier3-working/python/type-system.md` | `tier1-sources/python-peps/pep-484-type-hints.md` |
| Ubiquitous Language | `tier1-sources/eric-evans/domainlanguage-ddd-reference.md` | `tier1-sources/martin-fowler/martin-fowler-bounded-context.md` |
| UML | `tier1-sources/swebok-v4/ka11-models-methods.md` | — |
| Unit of Work | `tier2-core/architecture-patterns/unit-of-work.md` | `tier2-core/architecture-patterns/service-layer.md` |
| Use Case | `tier2-core/architecture-patterns/service-layer.md` | `tier2-core/architecture-patterns/commands-vs-events.md` |
| Unicode | `tier3-working/python/unicode.md` | `tier1-sources/owasp/a02-cryptographic-failures.md` |
| Unit testing | `tier2-core/testing-strategies/test-pyramid.md` | `tier3-working/python-testing/overview.md` |
| unittest | `tier3-working/python-testing/realpython-getting-started.md` | `tier3-working/python/pytest-patterns.md` |
| URL validation | `tier1-sources/owasp/a10-ssrf.md` | `tier3-working/python/ipaddress.md` |
| urllib | `tier3-working/python/urllib.md` | `tier1-sources/owasp/a10-ssrf.md` |
| Validation (where to place) | `tier2-core/architecture-patterns/validation.md` | `tier1-sources/owasp/a03-injection.md` |
| Value Object | `tier2-core/architecture-patterns/domain-model.md` | `tier2-core/architecture-patterns/aggregates.md` |
| Version control | `tier1-sources/swebok-v4/ka08-config-management.md` | `tier2-core/engineering-playbook/source-control.md` |
| Virtual environment | `tier3-working/python/overview.md` | — |
| WaitGroup (Go) | `tier3-working/golang/concurrency.md` | `tier3-working/golang-testing/synctest.md` |
| Working agreements | `tier2-core/engineering-playbook/agile-development.md` | — |
| with statement | `tier3-working/python/idioms.md` | `tier2-core/security-practices/python-pyscg.md` |
| XDG Base Directory | `tier2-core/xdg-base-directory/overview.md` | `tier2-core/twelve-factor-app/factors.md` |
| XDG_RUNTIME_DIR | `tier2-core/xdg-base-directory/overview.md` | — |
| XDG_STATE_HOME | `tier2-core/xdg-base-directory/overview.md` | — |
| XXE | `tier1-sources/owasp/a03-injection.md` | — |
| YAGNI | `tier2-core/design-heuristics/yagni.md` | `tier2-core/design-heuristics/overview.md` |
| Deep module | `tier2-core/design-heuristics/deep-modules.md` | `tier2-core/design-heuristics/overview.md` |
| Shallow module | `tier2-core/design-heuristics/deep-modules.md` | `tier2-core/design-heuristics/overview.md` |
| Pass-through method | `tier2-core/design-heuristics/deep-modules.md` | `tier2-core/design-heuristics/overview.md` |
| Information hiding | `tier1-sources/swebok-v4/ka03-design.md` | `tier2-core/design-heuristics/deep-modules.md` |
| Wrong abstraction | `tier2-core/design-heuristics/wrong-abstraction.md` | `tier2-core/design-heuristics/overview.md` |
| Beck design rules | `tier2-core/design-heuristics/beck-design-rules.md` | `tier2-core/design-heuristics/overview.md` |
| Simple design | `tier2-core/design-heuristics/beck-design-rules.md` | `tier2-core/design-heuristics/yagni.md` |
| Presumptive feature | `tier2-core/design-heuristics/yagni.md` | `tier2-core/design-heuristics/overview.md` |
| Classitis | `tier2-core/design-heuristics/deep-modules.md` | `tier2-core/solid-principles/srp.md` |
| Design heuristics | `tier2-core/design-heuristics/overview.md` | `tier1-sources/swebok-v4/ka03-design.md` |
| Three strikes and you refactor | `tier2-core/design-heuristics/rule-of-three.md` | `tier2-core/design-heuristics/wrong-abstraction.md` |
| Shell script | `tier3-working/shell/overview.md` | `tier1-sources/swebok-v4/ka04-construction.md` |
| Bash | `tier3-working/shell/overview.md` | `tier3-working/shell/google-shell-style.md` |
| Bash pitfalls | `tier3-working/shell/bash-pitfalls.md` | `tier3-working/shell/overview.md` |
| Bashism | `tier3-working/shell/posix-shell-language.md` | `tier3-working/shell/overview.md` |
| Bats (bats-core) | `tier3-working/shell/testing.md` | `tier3-working/shell/overview.md` |
| BusyBox ash | `tier3-working/shell/posix-shell-language.md` | `tier3-working/shell/testing.md` |
| dash | `tier3-working/shell/posix-shell-language.md` | `tier3-working/shell/error-handling.md` |
| mktemp | `tier3-working/shell/error-handling.md` | `tier3-working/shell/testing.md` |
| pipefail | `tier3-working/shell/error-handling.md` | `tier3-working/shell/posix-shell-language.md` |
| POSIX sh | `tier3-working/shell/posix-shell-language.md` | `tier3-working/shell/overview.md` |
| Quoting (shell) | `tier3-working/shell/overview.md` | `tier3-working/shell/bash-pitfalls.md` |
| set -e (errexit) | `tier3-working/shell/error-handling.md` | `tier3-working/shell/shellcheck.md` |
| ShellCheck | `tier3-working/shell/shellcheck.md` | `tier3-working/shell/overview.md` |
| ShellSpec | `tier3-working/shell/testing.md` | — |
| shfmt | `tier3-working/shell/testing.md` | `tier3-working/shell/google-shell-style.md` |
| shUnit2 | `tier3-working/shell/testing.md` | — |
| trap (shell) | `tier3-working/shell/error-handling.md` | `tier3-working/shell/testing.md` |
| Word splitting | `tier3-working/shell/bash-pitfalls.md` | `tier3-working/shell/shellcheck.md` |
| GitHub Actions | `tier3-working/github-actions/overview.md` | `tier3-working/github-actions/security.md` |
| act (nektos/act) | `tier3-working/github-actions/tooling.md` | `tier3-working/github-actions/overview.md` |
| actionlint | `tier3-working/github-actions/tooling.md` | `tier3-working/github-actions/overview.md` |
| actions.lock (dependency lockfile) | `tier3-working/github-actions/security.md` | `tier3-working/github-actions/overview.md` |
| CI workflow | `tier3-working/github-actions/overview.md` | `tier3-working/github-actions/tooling.md` |
| Concurrency group (GitHub Actions) | `tier3-working/github-actions/overview.md` | `tier3-working/github-actions/tooling.md` |
| GITHUB_TOKEN permissions | `tier3-working/github-actions/security.md` | `tier3-working/github-actions/overview.md` |
| OIDC (GitHub Actions) | `tier3-working/github-actions/security.md` | `tier3-working/github-actions/overview.md` |
| persist-credentials | `tier3-working/github-actions/security.md` | `tier3-working/github-actions/overview.md` |
| pinact | `tier3-working/github-actions/tooling.md` | `tier3-working/github-actions/security.md` |
| pull_request_target | `tier3-working/github-actions/security.md` | `tier3-working/github-actions/overview.md` |
| Script injection (GitHub Actions) | `tier3-working/github-actions/security.md` | `tier3-working/github-actions/tooling.md` |
| Self-hosted runner | `tier3-working/github-actions/security.md` | `tier3-working/github-actions/overview.md` |
| SHA pinning | `tier3-working/github-actions/security.md` | `tier3-working/github-actions/tooling.md` |
| workflow_run | `tier3-working/github-actions/security.md` | `tier3-working/github-actions/overview.md` |
| zizmor | `tier3-working/github-actions/tooling.md` | `tier3-working/github-actions/security.md` |
| Property-based testing practices | `tier3-working/property-based-testing/overview.md` | `tier2-core/testing-strategies/property-based-testing.md` |
| Agentic property-based testing | `tier3-working/property-based-testing/agents.md` | `tier3-working/property-based-testing/overview.md` |
| CanopyCheck | `tier3-working/property-based-testing/industry.md` | `tier3-working/property-based-testing/stateful.md` |
| Trinity (Dropbox) | `tier3-working/property-based-testing/industry.md` | `tier3-working/property-based-testing/stateful.md` |
| Mysteries of Dropbox | `tier3-working/property-based-testing/papers.md` | `tier3-working/property-based-testing/stateful.md` |
| Domain and distribution | `tier3-working/property-based-testing/generators.md` | `tier2-core/testing-strategies/property-based-testing.md` |
| FsCheck | `tier3-working/property-based-testing/libraries.md` | `tier3-working/property-based-testing/overview.md` |
| jqwik | `tier3-working/property-based-testing/libraries.md` | `tier3-working/property-based-testing/industry.md` |
| Model-based testing | `tier3-working/property-based-testing/stateful.md` | `tier3-working/property-based-testing/properties.md` |
| QuickCheck | `tier3-working/property-based-testing/papers.md` | `tier3-working/property-based-testing/libraries.md` |
| rapid | `tier3-working/property-based-testing/libraries.md` | `tier3-working/golang-testing/fuzzing.md` |
| RuleBasedStateMachine | `tier3-working/property-based-testing/stateful.md` | `tier3-working/property-based-testing/libraries.md` |
| Schemathesis | `tier3-working/property-based-testing/libraries.md` | `tier3-working/api-design/openapi.md` |
| Shrinking | `tier3-working/property-based-testing/shrinking.md` | `tier2-core/testing-strategies/property-based-testing.md` |
| Stateful testing | `tier3-working/property-based-testing/stateful.md` | `tier3-working/property-based-testing/industry.md` |
| Zen of Python | `tier1-sources/python-peps/pep-020-zen.md` | `tier1-sources/swebok-v4/ka04-construction.md` |
| Zero Trust | `tier2-core/security-practices/zero-trust.md` | `tier1-sources/swebok-v4/ka13-security.md` |

---

## Source-to-Wiki Mapping

| Source in `references/` | Wiki Pages Generated |
|-------------------------|---------------------|
| `Software Development Best Practices for Agent.md` | All wiki pages (primary synthesis source) |
| `architecture-patterns-with-python.md` | `wiki/tier2-core/architecture-patterns/` (13 pages) |
| `w3c-skos-primer.md` | `wiki/tier1-sources/w3c/skos-primer.md` |
| *(no raw file in `references/`; the wiki page is the stored abstract)* | `wiki/tier1-sources/martin-fowler/martin-fowler-bounded-context.md` |
| *(no raw file in `references/`; the wiki page is the stored abstract)* | `wiki/tier1-sources/eric-evans/domainlanguage-ddd-reference.md` |
| `ddd-crew-welcome-to-ddd.md` | `wiki/tier3-working/ddd/overview.md` |
| `awesome-ddd.md` | `wiki/tier3-working/awesome-ddd/overview.md` |
| `dotnet-microservices-architecture.md` | `wiki/tier3-working/dotnet/overview.md` |
| `OWASP_Code_Review_Guide_v2.pdf` | `wiki/tier3-working/owasp-code-review/overview.md` |
| `google-eng-practices/` | `wiki/tier2-core/google-eng-practices/` (11 pages). Also cited by `wiki/tier3-working/code-review-guidelines/overview.md` |
| `xdg-basedir-spec-0.8.md` | `wiki/tier2-core/xdg-base-directory/overview.md` |
| `linus-torvalds-skill/SKILL.md` | `wiki/tier2-core/code-review-method/overview.md`, `wiki/tier2-core/code-review-method/triggers.md` |
| `orosz-how-to-make-good-code-reviews-better.md` | `wiki/tier2-core/code-review-good-to-better/overview.md` |
| `python-testing/` | `wiki/tier3-working/python-testing/` (7 pages) and `wiki/tier3-working/python/pytest-patterns.md`. Summaries, not reproductions. Tier 1 and Tier 2 testing pages win on pyramid levels, coverage targets, Hypothesis, and mutation testing |
| `golang-testing/` | `wiki/tier3-working/golang-testing/` (17 pages). Summaries, not reproductions. SWEBOK KA5 and Tier 2 testing pages win on pyramid levels, coverage numbers, properties, and mutation score. Uber's `testify` samples are rejected. Go versions before 1.22 for loop capture, and the Go 1.24 `synctest` experiment, are historical |
| `golang-production/` | `wiki/tier3-working/golang-production/` (22 pages). Summaries, not reproductions. SWEBOK KA4 wins on construction. OWASP wins on secrets and key generation. Later official Go docs win over Effective Go. The Google style guide is canonical. Decisions are normative and not canonical. Best practices are neither. Uber's 99-column limit and underscore-prefixed globals lose. testify stays rejected. Tests stay on the Go testing pages |
| `typescript-frontend-testing/` | `wiki/tier3-working/typescript-frontend-testing/` (18 pages). Summaries, not reproductions. SWEBOK KA5 and Tier 2 testing pages win on pyramid levels, coverage numbers, properties, and mutation score. The testing trophy does not replace the pyramid for service or domain code. Cypress `data-*` defaults do not apply to Testing Library or Playwright. Enzyme and the web.dev `fetch` stub are rejected |
| `react-testing/` | `wiki/tier3-working/react-testing/` (15 pages). Summaries, not reproductions. SWEBOK KA5 and Tier 2 testing pages win on levels, coverage, properties, and mutation score. Query priority, MSW, and Playwright stay on the TypeScript frontend testing pages. user-event v14 and React's `await act` win over 2018 and 2020 samples. `react-dom/test-utils` is deprecated. Enzyme is ported in place. Async Server Components use end-to-end tests |
| `shell/` | `wiki/tier3-working/shell/` (7 pages). Summaries, except `field-notes.md`, which is the owner's text verbatim. SWEBOK KA4 and KA5 and OWASP A03 win. Observed target-shell behavior corrects the notes on `trap`, `pipefail`, and BusyBox flags. BashPitfalls 62 to 65 and most per-code ShellCheck pages were not ingested |
| `github-actions/` | `wiki/tier3-working/github-actions/` (3 pages). Summaries, except `field-notes.md`, which is the owner's text verbatim. SWEBOK KA13 and OWASP A03 and A08 win. GitHub Docs correct the notes on lockfiles, privileged triggers, and where the checkout token is stored. Only three Scorecard checks were ingested |
| `property-based-testing/` | `wiki/tier3-working/property-based-testing/` (10 pages). Summaries, not reproductions. SWEBOK KA5 and the Tier 2 property-based testing page win. The Tier 2 page keeps its When to Use table and records later store, API, and concurrent uses in an appended section |
| `typescript-react-frontend/` | `wiki/tier3-working/typescript-react-frontend/` (24 pages). Summaries, not reproductions. SWEBOK KA4 wins on construction. OWASP wins on untrusted HTML, authorization, and security headers. The WCAG 2.2 Recommendation wins on conformance. React docs win on components, state, and effects. The TypeScript handbook and compiler `strict` win on the type system. Google's TypeScript style applies to code meant to import into Google. Tests stay on the TypeScript frontend testing pages |
| `software-design-practices/` | `wiki/tier3-working/software-design-practices/` (9 pages). Summaries, not reproductions. The Manning book text and Refactoring.Guru examples were not ingested. Real Python tutorial bodies linked from the category index were not ingested. SWEBOK, PEP 8, PEP 20, SOLID, GoF, design-heuristics, architecture-patterns, and the testing pages win on conflict |
| `design-heuristics/` | `wiki/tier2-core/design-heuristics/` (6 pages). Summaries, not reproductions. *A Philosophy of Software Design* was not read; depth is taken from Ousterhout's public course notes. SWEBOK KA3 and KA7 win. SOLID wins on a single reason to change. PEP 8 wins on Python comments |

---

*This file is part of the software-backend-wiki. Updated whenever new pages are created.*
*Last updated: 2026-12-29*
