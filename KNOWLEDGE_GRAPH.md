# Knowledge Graph — Entity Relationships and Navigation Paths

> Use this file when you need to understand how wiki topics relate to each other, or when following a multi-step workflow that crosses multiple domains.

---

## Entity Types

| Type | Description | Examples |
|------|-------------|---------|
| **KA** | SWEBOK V4 Knowledge Area | ka02-architecture, ka05-testing |
| **SEC** | OWASP Security Control | a01-broken-access-control, a03-injection |
| **PEP** | Python Enhancement Proposal | pep-008-style, pep-484-type-hints |
| **PRINCIPLE** | Design/Architecture Principle | SOLID-SRP, 12factor-III, CAP |
| **PATTERN** | Design or Resilience Pattern | repository-pattern, circuit-breaker |
| **CHECKLIST** | Review checklist | code-review, security-review |
| **EXAMPLE** | Worked implementation example | dependency-injection, error-handling |
| **GUIDE** | Language or tool guide | python/idioms, golang/concurrency, dotnet/microservices |
| **REF** | External Reference | redgate-database-design, microsoft-database-basics, aws-dynamodb-nosql-design |

---

## Relationship Types

| Relationship | Meaning |
|-------------|---------|
| **IMPLEMENTS** | A practical guide/example implements a principle or standard |
| **ENFORCES** | A checklist enforces a standard or principle |
| **EXTENDS** | Tier 2 content extends/elaborates a Tier 1 KA |
| **REFERENCES** | A page normatively cites another as its authority |
| **REQUIRES** | Understanding B requires first understanding A |
| **MITIGATES** | A control or practice mitigates a security risk |
| **CONFLICTS_WITH** | Known tension — both cannot be fully satisfied simultaneously |
| **COMPLEMENTS** | Two things work together; applying both is better than one |

---

## Adjacency Table

| From | Relationship | To | Notes |
|------|-----------|----|-------|
| ka02-architecture | REQUIRES | cap-pacelc | Architecture decisions need CAP/PACELC analysis for data stores |
| ka02-architecture | REQUIRES | fallacies | Service design requires knowing the 8 distributed fallacies |
| ka02-architecture | EXTENDS | twelve-factor-app/factors | 12-factor is a practical application of architecture principles |
| ka03-design | REFERENCES | solid-principles/overview | SOLID is the primary design principle framework |
| ka03-design | REQUIRES | ka02-architecture | Detailed design follows architectural decisions |
| ka04-construction | IMPLEMENTS | pep-008-style | Python construction must follow PEP 8 |
| ka04-construction | IMPLEMENTS | pep-484-type-hints | Python construction must use type hints |
| ka05-testing | IMPLEMENTS | test-pyramid | Test pyramid is the primary test strategy |
| ka05-testing | IMPLEMENTS | property-based-testing | Property testing is mandated for data-transformation code |
| ka05-testing | IMPLEMENTS | mutation-testing | Mutation testing verifies suite strength |
| ka05-testing | REQUIRES | ka04-construction | Tests are part of construction; design for testability first |
| ka12-quality | ENFORCES | code-review | Quality assurance is operationalized by code review |
| ka13-security | IMPLEMENTS | owasp/top10 | SWEBOK security KA maps directly to OWASP controls |
| ka13-security | IMPLEMENTS | python-pyscg | Pyscg rules are the Python implementation of ka13 controls |
| ka13-security | IMPLEMENTS | threat-modeling | STRIDE threat modeling is mandated in ka13 |
| ka13-security | IMPLEMENTS | zero-trust | Zero Trust is the architecture model for ka13 |
| ka14-professional-practice | REFERENCES | code-of-ethics | Professional practice grounds in ACM/IEEE ethics |
| owasp/a01 | MITIGATES | least-privilege-principle | Server-side access control enforces least privilege |
| owasp/a02 | MITIGATES | cryptography-library | Using vetted crypto library prevents cryptographic failures |
| owasp/a03 | MITIGATES | pyscg-0010 | Parameterized queries prevent SQL injection (pyscg-0010) |
| owasp/a06 | MITIGATES | pip-audit | pip-audit identifies vulnerable dependencies (A06) |
| owasp/a09 | MITIGATES | structured-logging | Proper structured logging prevents A09 |
| solid-principles/srp | IMPLEMENTS | repository-pattern | Repository pattern demonstrates SRP in data access |
| solid-principles/dip | IMPLEMENTS | dependency-injection | DI example demonstrates dependency inversion |
| solid-principles/dip | IMPLEMENTS | repository-pattern | Repository abstracts persistence (DIP) |
| solid-principles/ocp | COMPLEMENTS | design-patterns/behavioral | Strategy/Observer patterns enable OCP |
| property-based-testing | COMPLEMENTS | mutation-testing | Both together give the strongest test suite |
| test-pyramid | REQUIRES | unit-testing-concept | Unit testing knowledge precedes pyramid strategy |
| resilience-patterns | IMPLEMENTS | fallacies | Resilience patterns are the remediation for each fallacy |
| resilience-patterns | REQUIRES | cap-pacelc | Resilience strategy depends on CP vs AP choice |
| twelve-factor-app/factors | IMPLEMENTS | ka06-operations | 12-factor is the operational implementation guide |
| threat-modeling | REQUIRES | ka02-architecture | Threat modeling requires architectural diagram as input |
| zero-trust | EXTENDS | ka13-security | Zero Trust is the network/identity model within KA13 |
| python/functional-core | IMPLEMENTS | solid-principles/srp | Functional core isolates pure functions (SRP) |
| python/functional-core | IMPLEMENTS | solid-principles/dip | Functional core separates I/O (DIP) |
| golang/concurrency | REQUIRES | ka04-construction | Concurrency is a construction-level concern |
| database-patterns/repository | IMPLEMENTS | solid-principles/dip | Repository abstracts data access (DIP) |
| database-patterns/repository | IMPLEMENTS | solid-principles/srp | Each layer has single responsibility |
| database-patterns/database-design | REFERENCES | redgate-database-design | Redgate's Top 11 Best Practices for Database Design |
| database-patterns/database-design | REFERENCES | microsoft-database-basics | Microsoft Database Design Basics |
| database-patterns/database-design | REFERENCES | aws-dynamodb-nosql-design | AWS DynamoDB NoSQL Design Best Practices |
| database-patterns/database-design | REFERENCES | mongodb-data-modeling | MongoDB Official Data Modeling |
| database-patterns/database-design | REFERENCES | neo4j-graph-modeling | Neo4j Graph Data Modeling Tips & Best Practices |
| database-patterns/database-design | REFERENCES | influxdb-timeseries-model | InfluxData Time Series Database Explained + Data Model |
| database-patterns/database-design | REFERENCES | timescaledb-hypertables | TimescaleDB Best Practices for Time-Series Data Modeling & Hypertables |
| database-patterns/database-design | REFERENCES | aws-s3-performance | AWS S3 Optimizing Performance (Object Key Design & Partitioning) |
| database-patterns/database-design | IMPLEMENTS | solid-principles/srp | Database design layer has single responsibility |
| database-patterns/database-design | IMPLEMENTS | solid-principles/dip | Database design abstracts persistence concerns (DIP) |
| dotnet/microservices | REFERENCES | ka02-architecture | .NET microservices guide builds on software architecture principles |
| dotnet/microservices | REFERENCES | ka03-design | .NET microservices guide applies software design principles |
| dotnet/microservices | EXTENDS | distributed-systems/overview | .NET microservices guide extends distributed systems concepts |
| dotnet/microservices | REFERENCES | api-design/overview | .NET microservices guide includes API design considerations |
| dotnet/microservices | REFERENCES | observability/overview | .NET microservices guide includes observability practices |
| dotnet/microservices | COMPLEMENTS | twelve-factor-app/factors | .NET microservices guide aligns with 12-factor app principles |
| api-design/rest-conventions | REFERENCES | owasp/a01 | REST APIs must enforce server-side access control |
| api-design/grpc | COMPLEMENTS | api-design/openapi | Choose REST+OpenAPI or gRPC based on use case |
| observability/structured-logging | MITIGATES | owasp/a09 | Structured logging addresses A09 |
| pep-020-zen | IMPLEMENTS | ka04-construction | Zen principles are the Python construction philosophy |
| code-review checklist | ENFORCES | ka12-quality | Code review is the quality gate |
| code-review checklist | ENFORCES | pep-008-style | Style checked at review |
| code-review checklist | ENFORCES | pep-484-type-hints | Type hints checked at review |
| design-review checklist | ENFORCES | ka02-architecture | Architecture reviewed before implementation |
| design-review checklist | ENFORCES | solid-principles/overview | SOLID compliance is a design review item |
| security-review checklist | ENFORCES | ka13-security | Security review operationalizes the security KA |
| security-review checklist | ENFORCES | owasp/top10 | OWASP Top 10 is the security review framework |
| testing-review checklist | ENFORCES | ka05-testing | Testing review verifies test quality |
| testing-review checklist | ENFORCES | mutation-testing | Mutation score is a testing review item |
| cap-pacelc | CONFLICTS_WITH | availability-vs-consistency | CP systems sacrifice availability; AP sacrifice consistency |
| twelve-factor/III-config | COMPLEMENTS | pyscg-0041 | Both mandate externalizing configuration and secrets |
| conventional-commits/overview | EXTENDS | ka08-config-management | Conventional Commits formalizes commit message discipline within SCM |
| conventional-commits/overview | IMPLEMENTS | ka08-config-management | Provides the machine-readable commit format for automated release tooling |
| conventional-commits/overview | COMPLEMENTS | twelve-factor-app/factors | Both enforce process discipline: commits communicate scope; 12-factor governs deployment |
| conventional-commits/specification | REFERENCES | conventional-commits/overview | Detailed 16-rule normative spec; overview is the entry point |
| code-review checklist | ENFORCES | conventional-commits/overview | Commit message format checked at review time |
| engineering-playbook/source-control | EXTENDS | ka08-config-management | Playbook operationalizes SCM policy as Git-specific branch and PR practices |
| engineering-playbook/source-control | COMPLEMENTS | conventional-commits/overview | Both govern commit discipline; CC defines format, playbook defines workflow |
| engineering-playbook/source-control | IMPLEMENTS | ka08-config-management | Branch naming, merge strategy, and PR workflow implement KA8 change management |
| engineering-playbook/agile-development | EXTENDS | ka09-engineering-management | Playbook operationalizes estimation, planning, risk as sprint ceremonies and DoR/DoD |
| engineering-playbook/agile-development | EXTENDS | ka10-process | Sprint model, retrospectives, and working agreements are the KA10 process model in practice |
| engineering-playbook/agile-development | IMPLEMENTS | ka12-quality | DoD is the team-level quality gate; retrospectives drive process improvement |
| engineering-playbook/developer-experience | EXTENDS | ka06-operations | F5 Contract and essential tasks operationalize KA6's operational readiness requirements |
| engineering-playbook/developer-experience | IMPLEMENTS | solid-principles/dip | Dependency injection for local mocks is the DevEx application of DIP |
| engineering-playbook/developer-experience | REQUIRES | engineering-playbook/documentation-practices | Onboarding docs are a DevEx dependency |
| engineering-playbook/documentation-practices | IMPLEMENTS | ka12-quality | Documentation anti-patterns and DoD standards implement KA12 quality assurance |
| engineering-playbook/documentation-practices | COMPLEMENTS | api-design/openapi | Documentation practices mandate OpenAPI for all HTTP APIs |
| engineering-playbook/overview | REFERENCES | engineering-playbook/source-control | Primary sub-page for source control practices |
| engineering-playbook/overview | REFERENCES | engineering-playbook/agile-development | Primary sub-page for agile practices |
| engineering-playbook/overview | REFERENCES | engineering-playbook/developer-experience | Primary sub-page for DevEx |
| engineering-playbook/overview | REFERENCES | engineering-playbook/documentation-practices | Primary sub-page for documentation |
| architecture-patterns/overview | EXTENDS | ka02-architecture | Architecture Patterns derives from SWEBOK KA2 (architectural styles) |
| architecture-patterns/overview | EXTENDS | ka03-design | Architecture Patterns derives from SWEBOK KA3 (design principles) |
| architecture-patterns/ports-and-adapters | IMPLEMENTS | solid-principles/dip | Ports-and-adapters is the architectural application of DIP |
| architecture-patterns/repository | IMPLEMENTS | architecture-patterns/ports-and-adapters | Repository pattern is the outbound port for persistence |
| architecture-patterns/repository | IMPLEMENTS | solid-principles/dip | Repository abstracts persistence behind a Protocol (DIP) |
| architecture-patterns/service-layer | COMPLEMENTS | architecture-patterns/domain-model | Service layer orchestrates domain without containing business logic |
| architecture-patterns/unit-of-work | COMPLEMENTS | architecture-patterns/repository | UoW provides transactional scope for repository operations |
| architecture-patterns/aggregates | ENFORCES | architecture-patterns/domain-model | Aggregate root enforces domain invariants as a consistency boundary |
| architecture-patterns/domain-events-message-bus | ENABLES | architecture-patterns/event-driven-integration | In-process bus extends naturally to external brokers |
| architecture-patterns/domain-events-message-bus | REQUIRES | architecture-patterns/aggregates | Aggregates emit events; bus cannot function without event sources |
| architecture-patterns/commands-vs-events | COMPLEMENTS | architecture-patterns/domain-events-message-bus | Commands and events share the same bus with different routing rules |
| architecture-patterns/cqrs | COMPLEMENTS | architecture-patterns/domain-events-message-bus | Event-fed read models are the CQRS approach for high-throughput reads |
| architecture-patterns/dependency-injection-bootstrap | IMPLEMENTS | solid-principles/dip | Bootstrap is the composition root — the single place that wires DIP |
| architecture-patterns/legacy-migration | MITIGATES | ka07-maintenance | Strangler Fig and incremental adoption address large-scale maintenance |
| architecture-patterns/validation | REFERENCES | ka01-requirements | Validation placement is a requirements boundary concern |
| architecture-patterns/overview | REFERENCES | architecture-patterns/ports-and-adapters | Ports-and-adapters is the cross-cutting architectural frame |
| architecture-patterns/overview | REFERENCES | architecture-patterns/domain-model | Domain model is the starting point for all other patterns |
| design-review checklist | ENFORCES | architecture-patterns/ports-and-adapters | Design review checks that dependency arrows point inward |
| xdg-base-directory | COMPLEMENTS | twelve-factor-app/factors | XDG governs where user-machine files live; 12-factor governs deploy config — both externalize environment specifics |
| xdg-base-directory | EXTENDS | ka06-operations | File placement (config/data/cache/state/runtime) is an operational concern for deployed tools |
| xdg-base-directory | MITIGATES | owasp/a05 | 0700 directory creation and predictable file locations prevent misconfigured, world-readable user files |
| code-review-method/overview | EXTENDS | ka12-quality | Technical review method operationalizes KA12 reviews: invariants, precedence, severity |
| code-review-method/overview | REFERENCES | ka14-professional-practice | "Say no early" is professional judgment; comment tone is constrained by KA14 |
| code-review-method/overview | CONFLICTS_WITH | code-of-ethics | Source persona's abusive LKML voice is rejected; ACM/IEEE Principle 7 (colleagues) wins |
| code-review-method/overview | COMPLEMENTS | code-review-guidelines | Method = what to look for and how to grade; guidelines = how to conduct the review |
| code-review-method/overview | COMPLEMENTS | owasp-code-review | Invariant security triggers complement OWASP Top 10 checkpoints; neither replaces the other |
| code-review-method/overview | COMPLEMENTS | conventional-commits/overview | Conventional Commits is message format; the method requires the *why* |
| code-review-method/triggers | REFERENCES | code-review-method/overview | Trigger catalog is the operational companion to the method |
| code-review-method/triggers | MITIGATES | owasp/a03 | Unbounded format/copy and trust-boundary validation catch injection-class defects |
| code-review checklist | ENFORCES | code-review-method/overview | Checklist's invariant section is the method's first scan |
| code-review-method/overview | REQUIRES | ka12-quality | Method is a quality-gate practice, not a substitute for SWEBOK quality attributes |
| google-eng-practices/overview | EXTENDS | ka12-quality | Google's review process operationalizes KA12: code health over time, not perfection |
| google-eng-practices/overview | COMPLEMENTS | code-review-method/overview | Google says when to approve and how to conduct the review; the method says what is invariant-false and how to grade it |
| google-eng-practices/overview | COMPLEMENTS | code-review-guidelines | Tier 2 is the Google source; the Tier 3 page mixes Google with Microsoft, SmartBear, Palantir, and Thoughtbot |
| google-eng-practices/overview | REFERENCES | code-of-ethics | Comment courtesy is required by ACM/IEEE Principle 7 and restated by the comment pages |
| google-eng-practices/review-standard | REFERENCES | google-eng-practices/overview | Senior principle: approve once the change definitely improves code health |
| google-eng-practices/what-to-look-for | REFERENCES | google-eng-practices/review-standard | The lookup list is applied under the approval bar |
| google-eng-practices/small-cls | EXTENDS | ka08-config-management | One self-contained change is the SCM unit of review |
| google-eng-practices/cl-descriptions | COMPLEMENTS | conventional-commits/overview | Conventional Commits formats the subject; Google's rules fill what and why in the body |
| google-eng-practices/emergencies | CONFLICTS_WITH | google-eng-practices/review-standard | Emergencies are the only case where a health decrease may land; a follow-up review is required |
| code-review checklist | ENFORCES | google-eng-practices/review-standard | Checklist's Google section is the approval-bar scan |
| code-review-good-to-better/overview | EXTENDS | ka12-quality | Good-to-better ladder is how review conduct implements quality assurance |
| code-review-good-to-better/overview | EXTENDS | ka14-professional-practice | Tone, new-joiner teaching, and hostile-review handling are professional practice |
| code-review-good-to-better/overview | REFERENCES | ka09-engineering-management | Review time as a job expectation, and investment in review tooling, are management concerns |
| code-review-good-to-better/overview | COMPLEMENTS | google-eng-practices/overview | Orosz supplies context, tone, nits-as-tooling, timezone-as-design, and org support; Google keeps the approval bar |
| code-review-good-to-better/overview | COMPLEMENTS | code-review-method/overview | The method grades technical findings; this page grades how the review is conducted |
| code-review-good-to-better/overview | CONFLICTS_WITH | google-eng-practices/handling-pushback | Follow-up changes vs clean-it-up-now; Google wins for health defects; follow-up only for non-blocking notes |
| code-review-good-to-better/overview | COMPLEMENTS | code-of-ethics | Empathetic, unopinionated comments implement Principle 7 |
| code-review-good-to-better/overview | COMPLEMENTS | developer-experience | New-joiner reviews are part of onboarding and keep the same quality bar |
| code-review checklist | ENFORCES | code-review-good-to-better/overview | Checklist's conduct section is the good-to-better scan |
| python-testing/overview | EXTENDS | ka05-testing | Python testing habits implement KA5; KA5 wins on coverage targets and test levels |
| python-testing/overview | REQUIRES | test-pyramid | Pyramid levels and proportions override Flowers' collapsed "unit" term and Async Squad's restatement |
| python-testing/overview | COMPLEMENTS | property-based-testing | Example-test style here; properties stay on the Tier 2 page |
| python-testing/overview | COMPLEMENTS | mutation-testing | Suite style here; mutation score stays on the Tier 2 page |
| python/pytest-patterns | IMPLEMENTS | python-testing/overview | pytest mechanics for the reconciled practices |
| python-testing/thea-style-guide | COMPLEMENTS | test-pyramid | Outcome assertions, autospec, fakes, and factories apply inside a pyramid level |
| python-testing/hitchhikers-guide | COMPLEMENTS | python-testing/overview | Independence, speed, bug-first tests, doctest role |
| python-testing/async-squad | CONFLICTS_WITH | ka05-testing | Its 80% coverage gate loses to KA5 unit-level statement >90% and branch >80% |
| testing-review checklist | ENFORCES | python-testing/overview | Python style section of the checklist is the overview's scan |
| testing-review checklist | ENFORCES | python-testing/thea-style-guide | Autospec, outcome assertions, and factory-vs-fixture are checklist items |
| golang-testing/overview | EXTENDS | ka05-testing | Go testing habits implement KA5; KA5 wins on coverage targets, test levels, and mutation score |
| golang-testing/overview | REQUIRES | test-pyramid | Pyramid levels stay. A synctest bubble and an in-memory fake do not turn an integration test into a unit test |
| golang-testing/overview | COMPLEMENTS | property-based-testing | Native fuzzing searches for a failing input by coverage. A stated property, including one written with rapid, stays on the Tier 2 page |
| golang-testing/overview | COMPLEMENTS | mutation-testing | go test -cover reports statements. Mutation score stays on the Tier 2 page |
| golang-testing/testing-package | IMPLEMENTS | golang-testing/overview | Package testing mechanics for the reconciled practices |
| golang-testing/uber-test-tables | CONFLICTS_WITH | golang-testing/overview | testify samples lose to testing and cmp. The give/want table shape is kept |
| golang-testing/cover | CONFLICTS_WITH | ka05-testing | The post's 42.9% example and its definitional "80% of statements" lose to KA5 unit-level statement coverage above 90% and branch coverage above 80% |
| golang/toolchain | COMPLEMENTS | golang-testing/overview | The toolchain page owns the go test flags. Failure style, fuzzing, synctest, and cmp live on the testing pages |
| testing-review checklist | ENFORCES | golang-testing/overview | The Go style section of the checklist is the overview's scan |
| typescript-frontend-testing/overview | EXTENDS | ka05-testing | Frontend and TypeScript test habits implement KA5. KA5 wins on coverage targets and test levels |
| typescript-frontend-testing/overview | REQUIRES | test-pyramid | Pyramid levels and proportions stay for service and domain code. The trophy only places effort inside browser UI |
| typescript-frontend-testing/overview | COMPLEMENTS | property-based-testing | fast-check is the TypeScript property library. Hypothesis and rapid stay on the Tier 2 page |
| typescript-frontend-testing/overview | COMPLEMENTS | mutation-testing | A rendered heading check is not a mutation score. The score stays on the Tier 2 page |
| typescript-frontend-testing/testing-library-queries | IMPLEMENTS | typescript-frontend-testing/overview | Query priority for component tests |
| typescript-frontend-testing/testing-trophy | CONFLICTS_WITH | test-pyramid | "Mostly integration" and the trophy shape lose for backend and domain suites. They remain the UI effort guide |
| typescript-frontend-testing/cypress | CONFLICTS_WITH | typescript-frontend-testing/overview | data-cy as the default selector loses to role and accessible name. Cypress remains valid where the repo already uses it |
| typescript-frontend-testing/write-tests | CONFLICTS_WITH | ka05-testing | The made-up 70% coverage figure loses to KA5 unit-level statement coverage above 90% and branch coverage above 80% |
| testing-review checklist | ENFORCES | typescript-frontend-testing/overview | The TypeScript and frontend section of the checklist is the overview's scan |
| react-testing/overview | EXTENDS | ka05-testing | React component-test habits implement KA5. KA5 wins on coverage targets and test levels |
| react-testing/overview | REQUIRES | typescript-frontend-testing/overview | Query priority, MSW, Playwright, and the pyramid stay on the frontend testing pages |
| react-testing/overview | COMPLEMENTS | typescript-react-frontend/overview | Production React rules stay on the production pages. render and user-event stay here |
| react-testing/user-event | IMPLEMENTS | react-testing/overview | setup before render, await the interaction, advanceTimers with fake timers |
| react-testing/react-act | CONFLICTS_WITH | react-testing/overview | The page's createRoot and querySelector sample loses to render. await act remains for updates RTL does not wrap |
| react-testing/rtl-faq | CONFLICTS_WITH | react-testing/overview | fireEvent and container.firstChild samples lose to user-event and screen. selectOptions replaces the select sample |
| react-testing/act-warning | CONFLICTS_WITH | react-testing/react-act | Sync act and the react-dom/test-utils import lose to await act from react, re-exported by React Testing Library |
| react-testing/rtl-setup | CONFLICTS_WITH | typescript-frontend-testing/overview | The data-cy custom query example loses to role and accessible name |
| react-testing/test-isolation | COMPLEMENTS | typescript-frontend-testing/overview | One use case may hold several assertions. Each test still renders its own tree |
| react-testing/nextjs-testing | COMPLEMENTS | typescript-frontend-testing/playwright | Async Server Components use an end-to-end test. Client components stay on React Testing Library |
| testing-review checklist | ENFORCES | react-testing/overview | The React component section of the checklist is the overview's scan |
| shell/overview | EXTENDS | ka04-construction | Shell habits implement KA4. KA4 wins on construction |
| shell/overview | REQUIRES | owasp/a03-injection | Untrusted data never reaches eval, sh -c, a format string, or shell arithmetic |
| shell/error-handling | IMPLEMENTS | shell/overview | set -e as a backstop, EXIT-only cleanup, separate signal exits, atomic writes |
| shell/error-handling | REQUIRES | shell/posix-shell-language | The specification defines when set -e is ignored and what EXIT guarantees |
| shell/posix-shell-language | CONFLICTS_WITH | shell/error-handling | pipefail is in POSIX.1-2024. dash 0.5.12 rejects it, so the target shell wins |
| shell/bash-pitfalls | COMPLEMENTS | shell/shellcheck | The table covers forms for a reviewer. The linter finds many of them |
| shell/google-shell-style | CONFLICTS_WITH | shell/posix-shell-language | Google requires Bash features. They do not apply to an sh script |
| shell/shellcheck | COMPLEMENTS | shell/error-handling | ShellCheck 0.12.0 does not report a signal trap that fails to exit |
| shell/testing | EXTENDS | ka05-testing | Black-box script tests under each target shell. KA5 wins on levels and coverage |
| shell/testing | REQUIRES | test-pyramid | Pyramid levels stay |
| pre-commit checklist | ENFORCES | shell/overview | The shell section of the checklist is the overview's scan |
| code-review checklist | ENFORCES | shell/overview | The shell section of the checklist is the overview's review scan |
| testing-review checklist | ENFORCES | shell/testing | The shell section of the checklist is the testing page's scan |
| github-actions/overview | EXTENDS | ka13-security | A workflow is code that runs with credentials. KA13 wins on security |
| github-actions/overview | REQUIRES | shell/overview | A run step is a shell script. The shell pages govern it |
| github-actions/security | IMPLEMENTS | owasp/a08-software-integrity-failures | Lockfile or full SHA for every action, and a SHA for every reusable workflow |
| github-actions/security | REQUIRES | owasp/a03-injection | Expressions are pasted into the script. Untrusted values go through env |
| github-actions/security | REQUIRES | owasp/a01-broken-access-control | No default token permissions. Named scopes per job |
| github-actions/tooling | IMPLEMENTS | github-actions/security | zizmor finds most of the security page's faults. actionlint finds few |
| github-actions/tooling | REQUIRES | shell/testing | Workflow logic lives in scripts, tested without GitHub |
| pre-commit checklist | ENFORCES | github-actions/overview | The GitHub Actions section of the checklist |
| code-review checklist | ENFORCES | github-actions/overview | The GitHub Actions section of the checklist |
| security-review checklist | ENFORCES | github-actions/security | The CI workflow section of the checklist |
| property-based-testing/overview | EXTENDS | property-based-testing | Working practice for properties, generators, shrinking, and libraries. KA5 and the Tier 2 page win |
| property-based-testing/overview | REQUIRES | ka05-testing | Test levels and the Hypothesis mandate stay on KA5 |
| property-based-testing/papers | COMPLEMENTS | property-based-testing/overview | Research record. A research runner is not the default tool |
| property-based-testing/tutorials | COMPLEMENTS | property-based-testing/overview | On-ramp. The Tier 2 page remains the Python default |
| property-based-testing/properties | IMPLEMENTS | property-based-testing/overview | Hughes's five approaches and Wlaschin's seven patterns |
| property-based-testing/generators | IMPLEMENTS | property-based-testing/overview | Domain, dependent data, and generator checks |
| property-based-testing/shrinking | IMPLEMENTS | property-based-testing/overview | Integrated shrinking and replay |
| property-based-testing/stateful | IMPLEMENTS | property-based-testing/overview | Models, cleanup, and deterministic schedules |
| property-based-testing/libraries | IMPLEMENTS | property-based-testing/overview | Hypothesis, rapid, fast-check, and the other libraries |
| property-based-testing/industry | COMPLEMENTS | property-based-testing/stateful | Dropbox, Zeebe, Pusher, sled, and API schema tests |
| property-based-testing/agents | COMPLEMENTS | property-based-testing/overview | Agent output is a draft. Review still reads the property |
| property-based-testing/stateful | CONFLICTS_WITH | property-based-testing | The Tier 2 When to Use table says database integration is No. The appended Tier 2 section records the later use case. Pure-function tests still follow the table |
| golang-testing/fuzzing | COMPLEMENTS | property-based-testing/libraries | Fuzzing searches by coverage. A stated Go property uses rapid |
| typescript-frontend-testing/overview | COMPLEMENTS | property-based-testing/libraries | TypeScript properties use fast-check |
| api-design/openapi | COMPLEMENTS | property-based-testing/libraries | A schema-backed API can add Schemathesis |
| testing-review checklist | ENFORCES | property-based-testing/overview | The property-based section of the checklist |
| typescript-react-frontend/overview | EXTENDS | ka04-construction | Production TypeScript and React habits implement KA4. KA4 wins on construction |
| typescript-react-frontend/overview | REQUIRES | typescript-react-frontend/rules-of-react | React docs define render, hooks, and effects. A style guide does not |
| typescript-react-frontend/overview | REQUIRES | typescript-react-frontend/tsconfig-strict | New TypeScript leaves compiler strict on. The nine family flags are that page's list |
| typescript-react-frontend/wcag-22 | COMPLEMENTS | typescript-react-frontend/overview | The quick reference supplies number, name, and level. The WCAG 2.2 Recommendation wins on conformance |
| typescript-react-frontend/aria-apg | CONFLICTS_WITH | typescript-react-frontend/overview | A custom ARIA widget loses to a native element that already has the role and the keyboard behavior |
| typescript-react-frontend/google-style | CONFLICTS_WITH | typescript-react-frontend/overview | Google musts apply to code meant to import into Google. They lose to the handbook on type-system facts, and they are not a column gate |
| typescript-react-frontend/you-might-not-need-an-effect | IMPLEMENTS | typescript-react-frontend/rules-of-react | Derive in render. An effect syncs with an outside system. The hooks plugin does not redefine that split |
| typescript-react-frontend/web-vitals | COMPLEMENTS | ka12-quality | Field LCP, INP, and CLS bands. A faster paint does not outrank KA12 or OWASP |
| typescript-react-frontend/modern-web-guidance | COMPLEMENTS | typescript-react-frontend/web-vitals | The 50/250 millisecond split is a main-thread heuristic. It is not the INP good band |
| typescript-frontend-testing/overview | COMPLEMENTS | typescript-react-frontend/overview | Tests stay on the testing pages. Query priority is not restated here |
| typescript-frontend-testing/webdev-static-analysis | COMPLEMENTS | typescript-react-frontend/tsconfig-strict | Both say new TypeScript ships compiler strict. The option page lists the family |
| pre-commit checklist | ENFORCES | typescript-react-frontend/overview | The TypeScript and React section of the checklist is the overview's scan |
| golang-production/overview | EXTENDS | ka04-construction | Production Go habits implement KA4. KA4 wins on construction principles |
| golang-production/overview | REQUIRES | golang-production/google-style-guide | The style guide is the canonical normative document in this set |
| golang-production/google-style-decisions | IMPLEMENTS | golang-production/overview | Normative, not canonical, and subordinate to the style guide |
| golang-production/google-style-best-practices | COMPLEMENTS | golang-production/overview | Encouraged patterns, including %w placement. Not normative and not canonical |
| golang-production/uber-style | CONFLICTS_WITH | golang-production/overview | The soft 99-column limit and underscore-prefixed globals lose. testify stays rejected |
| golang-production/effective-go | CONFLICTS_WITH | golang-production/overview | The 2009 text is not actively updated. Later official docs and the style guide win on generics, modules, errors, context, and slog |
| golang-production/practical-go | COMPLEMENTS | golang-production/overview | Cheney's advice applies where official docs and Google's normative style are silent |
| golang-production/slog | COMPLEMENTS | observability/structured-logging | slog is the Go 1.21 mechanism. The observability page and OWASP A09 win on required fields and on secrets |
| golang/idioms | COMPLEMENTS | golang-production/overview | The older synthesis remains. The sourced pages win on conflict |
| pre-commit checklist | ENFORCES | golang-production/overview | The Go production section of the checklist is the overview's scan |
| software-design-practices/overview | EXTENDS | ka03-design | Module-design habits implement KA3; KA3, SOLID, and the GoF pages win on conflict |
| software-design-practices/overview | EXTENDS | ka04-construction | Signature, error, and style habits implement KA4; PEP 8 and PEP 20 win on conflict |
| software-design-practices/overview | REQUIRES | solid-principles/overview | Cohesion, coupling, and dependency direction stay on the SOLID pages |
| software-design-practices/overview | COMPLEMENTS | design-patterns/overview | Patterns are chosen from the Tier 2 pages; the Refactoring.Guru catalog adds no rules |
| software-design-practices/overview | COMPLEMENTS | python/functional-core | The I/O split is the same rule as functional core / imperative shell |
| software-design-practices/overview | CONFLICTS_WITH | architecture-patterns/aggregates | "Stop writing classes" applies to scientific data with no invariant; an aggregate that protects an invariant stays a type |
| software-design-practices/nsls-ii-principles | COMPLEMENTS | software-design-practices/overview | Wide vs deep, strict core, keyword-only arguments, stable returns |
| software-design-practices/foord-30-practices | CONFLICTS_WITH | ka05-testing | Foord's 100% coverage starting point loses to KA5 unit-level statement and branch targets |
| software-design-practices/hitchhikers-style | COMPLEMENTS | pep-008-style | Explicit signatures and idiom notes; PEP 8 wins on layout, and ruff wins over the guide's formatters |
| software-design-practices/ist-python-guide | CONFLICTS_WITH | pep-008-style | Indent, line length, symbol imports, `__` privacy, and reverse notation lose to PEP 8 |
| software-design-practices/wikipedia-coding-practices | REFERENCES | ka12-quality | The survey's quality lists defer to KA12; name the attribute the change optimizes |
| software-design-practices/refactoring-guru-python | REFERENCES | design-patterns/overview | Catalog names map onto the Tier 2 pages; examples were not ingested |
| design-review checklist | ENFORCES | software-design-practices/overview | The module-design section is the overview's scan |
| design-heuristics/overview | EXTENDS | ka03-design | Depth, deletion of surplus, and the refusal to abstract early apply KA3. KA3 wins on the definitions |
| design-heuristics/overview | EXTENDS | ka07-maintenance | The rule of three and Metz's rewind say when. KA7 says how a refactoring is performed |
| design-heuristics/overview | REQUIRES | solid-principles/overview | A deep module still has one reason to change. SRP wins over a large class that only looks deep |
| design-heuristics/overview | COMPLEMENTS | design-patterns/overview | A pattern is an abstraction and still needs a current problem. A pass-through pattern is shallow |
| design-heuristics/deep-modules | IMPLEMENTS | design-heuristics/overview | Interface cost against hidden functionality. Book text was not ingested |
| design-heuristics/yagni | IMPLEMENTS | design-heuristics/overview | No capability for a caller that does not exist. Malleability work is not a violation |
| design-heuristics/beck-design-rules | IMPLEMENTS | design-heuristics/overview | Tests, intention, no duplication, fewest elements, in that priority |
| design-heuristics/rule-of-three | IMPLEMENTS | design-heuristics/overview | Two copies do not require extraction. The third copy does |
| design-heuristics/wrong-abstraction | IMPLEMENTS | design-heuristics/overview | Inline a shared function that has grown per-caller conditionals |
| design-heuristics/rule-of-three | COMPLEMENTS | design-heuristics/wrong-abstraction | The count delays extraction. Metz undoes an extraction that later forks |
| design-heuristics/yagni | COMPLEMENTS | design-heuristics/deep-modules | Somewhat generic means today's callers share a simple interface. It does not mean unused features |
| design-heuristics/deep-modules | CONFLICTS_WITH | software-design-practices/nsls-ii-principles | "Wide over deep" and "deep module" use deep for different things. A pass-through stack fails both |
| software-design-practices/foord-30-practices | REFERENCES | design-heuristics/yagni | Foord's YAGNI and rule of three defer to the Tier 2 statements |
| design-review checklist | ENFORCES | design-heuristics/overview | The module-depth section is the overview's scan |
| martin-fowler/bounded-context | REFERENCES | eric-evans/ddd-reference | Fowler's article applies Evans. File: `wiki/tier1-sources/martin-fowler/martin-fowler-bounded-context.md` |
| eric-evans/ddd-reference | REFERENCES | ka03-design | Evans' definitions are the Tier 1 vocabulary. File: `wiki/tier1-sources/eric-evans/domainlanguage-ddd-reference.md` |
| architecture-patterns/overview | REFERENCES | eric-evans/ddd-reference | The pattern catalog uses Evans' terms. Evans wins on the definitions |
| architecture-patterns/domain-model | REFERENCES | eric-evans/ddd-reference | Entity and value object |
| architecture-patterns/aggregates | REFERENCES | martin-fowler/bounded-context | An aggregate's consistency stays inside one bounded context |
| ddd/overview | COMPLEMENTS | eric-evans/ddd-reference | Crew starter list. Evans remains the reference. File: `wiki/tier3-working/ddd/overview.md` |
| awesome-ddd/overview | REFERENCES | ddd/overview | Curated list, not an authority over Tier 1 or the architecture-pattern pages |
| data-mesh/overview | REFERENCES | martin-fowler/bounded-context | Domain ownership follows bounded contexts |
| data-mesh/overview | REFERENCES | eric-evans/ddd-reference | Data mesh applies DDD terms |

---

## Named Navigation Paths

These are the recommended reading sequences for common agent tasks. Follow in order.

### "Design a New Service"
```
1. wiki/tier1-sources/swebok-v4/ka02-architecture.md       # Understand architectural styles and ADRs
2. wiki/tier2-core/distributed-systems/cap-pacelc.md       # Data store selection framework
3. wiki/tier2-core/distributed-systems/fallacies.md        # Distributed system assumptions to avoid
4. wiki/tier1-sources/swebok-v4/ka03-design.md             # Detailed design principles
5. wiki/tier2-core/solid-principles/overview.md            # SOLID application
6. wiki/tier2-core/design-heuristics/overview.md           # Depth and when to abstract; KA3 and KA7 win
7. wiki/tier2-core/twelve-factor-app/factors.md            # Cloud-native operational requirements
8. wiki/tier3-working/software-design-practices/overview.md  # Module shape; Tier 1 and Tier 2 win conflicts
9. wiki/tier3-working/checklists/design-review.md          # Apply before finalizing design
```

### "Design a Python Module"
```
1. wiki/tier1-sources/swebok-v4/ka03-design.md             # Coupling, cohesion, abstraction
2. wiki/tier2-core/solid-principles/overview.md            # SOLID
3. wiki/tier2-core/design-heuristics/overview.md           # Depth, yagni, when to extract
4. wiki/tier2-core/design-patterns/overview.md             # Use a pattern only when a simpler form fails
5. wiki/tier3-working/software-design-practices/overview.md  # Reconciled practitioner rules
6. wiki/tier3-working/python/functional-core.md            # I/O separated from decisions
7. wiki/tier3-working/checklists/design-review.md          # Apply before finalizing design
```

### "Write Production Python"
```
1. wiki/tier1-sources/swebok-v4/ka04-construction.md       # Construction principles
2. wiki/tier1-sources/python-peps/pep-008-style.md         # Style requirements
3. wiki/tier1-sources/python-peps/pep-484-type-hints.md    # Type annotation requirements
4. wiki/tier1-sources/python-peps/pep-020-zen.md           # Python philosophy
5. wiki/tier2-core/design-heuristics/overview.md           # Depth and when to abstract; KA3 and KA7 win
6. wiki/tier3-working/software-design-practices/overview.md  # Signatures, errors, class vs function; PEPs win
7. wiki/tier3-working/python/idioms.md                     # Pythonic patterns
8. wiki/tier3-working/python/functional-core.md            # Separate pure logic from I/O
9. wiki/tier3-working/checklists/pre-commit.md             # Apply before every commit
```

### "Write Production Go"
```
1. wiki/tier1-sources/swebok-v4/ka04-construction.md       # Construction principles
2. wiki/tier3-working/golang-production/overview.md        # Sourced style. KA4, official docs, and the Google style guide win
3. wiki/tier3-working/golang/overview.md                   # Go-specific context
4. wiki/tier3-working/golang/idioms.md                     # Older synthesis. The production pages win on conflict
5. wiki/tier3-working/golang/concurrency.md                # goroutines, channels, sync
6. wiki/tier3-working/golang/toolchain.md                  # Build, test, lint workflow
7. wiki/tier3-working/golang-testing/overview.md           # When the change includes tests; KA5 and Tier 2 win
8. wiki/tier3-working/checklists/pre-commit.md             # Apply before every commit
```

### "Test a Module"
```
1. wiki/tier1-sources/swebok-v4/ka05-testing.md                       # Testing theory and strategy
2. wiki/tier2-core/testing-strategies/test-pyramid.md                 # Proportion and type
3. wiki/tier2-core/testing-strategies/property-based-testing.md       # For data-transformation logic
4. wiki/tier3-working/property-based-testing/overview.md              # Property, generator, shrinking, library. KA5 and Tier 2 win
5. wiki/tier2-core/testing-strategies/mutation-testing.md             # Verify suite quality
6. wiki/tier3-working/python-testing/overview.md                      # Python habits; Tier 1 and Tier 2 win conflicts
7. wiki/tier3-working/python/pytest-patterns.md                       # pytest mechanics
8. wiki/tier3-working/checklists/testing-review.md                    # Apply before PR
```

### "Test a Go Module"
```
1. wiki/tier1-sources/swebok-v4/ka05-testing.md                       # Testing theory and strategy
2. wiki/tier2-core/testing-strategies/test-pyramid.md                 # Proportion and type
3. wiki/tier2-core/testing-strategies/property-based-testing.md       # Stated properties; rapid stays here
4. wiki/tier3-working/property-based-testing/overview.md              # Property, generator, shrinking. Go properties use rapid
5. wiki/tier2-core/testing-strategies/mutation-testing.md             # Verify suite quality
6. wiki/tier3-working/golang-testing/overview.md                      # Go habits; Tier 1 and Tier 2 win conflicts
7. wiki/tier3-working/golang/toolchain.md                             # go test flags, including -race and -cover
8. wiki/tier3-working/checklists/testing-review.md                    # Apply before PR
```

### "Write Production TypeScript or React"
```
1. wiki/tier1-sources/swebok-v4/ka04-construction.md       # Construction principles
2. wiki/tier3-working/typescript-react-frontend/overview.md  # Sourced UI habits. KA4, React, the handbook, and WCAG 2.2 win
3. wiki/tier3-working/typescript-frontend-testing/overview.md  # When the change includes tests. KA5 and Tier 2 win
4. wiki/tier3-working/react-testing/overview.md            # React render, user-event, act. The frontend pages win on queries and runners
5. wiki/tier3-working/checklists/pre-commit.md             # Apply before every commit
```

### "Test a TypeScript or Frontend Module"
```
1. wiki/tier1-sources/swebok-v4/ka05-testing.md                       # Testing theory and strategy
2. wiki/tier2-core/testing-strategies/test-pyramid.md                 # Proportions. The trophy does not replace these
3. wiki/tier2-core/testing-strategies/property-based-testing.md       # Properties. fast-check is the TypeScript tool
4. wiki/tier3-working/property-based-testing/overview.md              # Property, generator, shrinking. TypeScript properties use fast-check
5. wiki/tier2-core/testing-strategies/mutation-testing.md             # Verify suite quality
6. wiki/tier3-working/typescript-frontend-testing/overview.md         # UI habits. Tier 1 and Tier 2 win conflicts
7. wiki/tier3-working/react-testing/overview.md                       # React component tests. Current RTL and React docs win on the API
8. wiki/tier3-working/checklists/testing-review.md                    # Apply before PR
```

### "Write Property-Based Tests"
```
1. wiki/tier1-sources/swebok-v4/ka05-testing.md                       # Testing theory. KA5 wins
2. wiki/tier2-core/testing-strategies/property-based-testing.md       # Python Hypothesis default and the identification table
3. wiki/tier3-working/property-based-testing/overview.md              # Authority resolution and the working map
4. wiki/tier3-working/property-based-testing/properties.md            # How to choose the property
5. wiki/tier3-working/property-based-testing/generators.md            # Domain and dependent data
6. wiki/tier3-working/property-based-testing/shrinking.md             # Integrated shrinking and replay
7. wiki/tier3-working/property-based-testing/libraries.md             # Hypothesis, rapid, fast-check, Schemathesis
8. wiki/tier3-working/checklists/testing-review.md                    # Apply before PR
```

### "Write or Test a Shell Script"
```
1. wiki/tier1-sources/swebok-v4/ka04-construction.md       # Construction principles
2. wiki/tier1-sources/owasp/a03-injection.md               # Command injection
3. wiki/tier3-working/shell/overview.md                    # Target shell, quoting, source conflicts
4. wiki/tier3-working/shell/error-handling.md              # set -e, trap, atomic writes
5. wiki/tier3-working/shell/testing.md                     # Bats, PATH fakes, worked example. KA5 wins
6. wiki/tier3-working/checklists/pre-commit.md             # Apply before every commit
```

### "Write or Review a GitHub Actions Workflow"
```
1. wiki/tier1-sources/swebok-v4/ka13-security.md                       # Least privilege
2. wiki/tier1-sources/owasp/a08-software-integrity-failures.md         # CI/CD and dependency integrity
3. wiki/tier3-working/github-actions/overview.md           # Defaults that surprise, source conflicts
4. wiki/tier3-working/github-actions/security.md           # Injection, triggers, permissions, locking
5. wiki/tier3-working/github-actions/tooling.md            # actionlint, zizmor, worked example
6. wiki/tier3-working/checklists/pre-commit.md             # Apply before every commit
7. wiki/tier3-working/checklists/security-review.md        # Apply to any trigger, secret, or permission change
```

### "Security Audit"
```
1. wiki/tier1-sources/swebok-v4/ka13-security.md                      # Security framework
2. wiki/tier1-sources/owasp/top10-2021-overview.md                    # 10 risk categories
3. wiki/tier2-core/security-practices/python-pyscg.md                 # Python-specific rules
4. wiki/tier2-core/security-practices/threat-modeling.md              # STRIDE analysis
5. wiki/tier3-working/checklists/security-review.md                   # Apply systematically
```

### "Review a Pull Request"
```
1. wiki/tier1-sources/swebok-v4/ka12-quality.md                       # Quality framework
2. wiki/tier2-core/code-review-method/overview.md                     # Precedence, invariants, [REASON]→[ACT]
3. wiki/tier2-core/code-review-method/triggers.md                     # Level 1/2 triggers and severity tree
4. wiki/tier2-core/google-eng-practices/overview.md                   # Code health standard, terminology, authority resolution
5. wiki/tier2-core/google-eng-practices/review-standard.md            # Approve when health improves; nits do not block
6. wiki/tier2-core/google-eng-practices/what-to-look-for.md           # Design through documentation, every line
7. wiki/tier2-core/google-eng-practices/navigating-a-cl.md            # Broad view, then the main file, then the rest
8. wiki/tier2-core/code-review-good-to-better/overview.md             # Conduct: tone, nits, conversation, new joiners, time zones, org support
9. wiki/tier3-working/checklists/code-review.md                       # Operational checklist (invariants first)
10. wiki/tier3-working/code-review-guidelines/overview.md             # Multi-source process notes; Tier 2 rules win
11. wiki/tier3-working/checklists/security-review.md                  # Security concerns
12. wiki/tier3-working/checklists/testing-review.md                   # Test adequacy
```

### "Prepare a Change for Review"
```
1. wiki/tier2-core/google-eng-practices/overview.md                   # CL / LGTM terminology and authority resolution
2. wiki/tier2-core/google-eng-practices/small-cls.md                  # One self-contained change; how to split
3. wiki/tier2-core/google-eng-practices/cl-descriptions.md            # What and why; subject line with Conventional Commits
4. wiki/tier2-core/conventional-commits/overview.md                   # Subject format
5. wiki/tier2-core/google-eng-practices/handling-comments.md          # How to respond once review starts
6. wiki/tier3-working/checklists/pre-commit.md                        # Apply before sending the change
```

### "Build a Distributed System"
```
1. wiki/tier1-sources/swebok-v4/ka02-architecture.md                  # Architectural foundation
2. wiki/tier2-core/distributed-systems/cap-pacelc.md                  # Consistency/availability trade-offs
3. wiki/tier2-core/distributed-systems/fallacies.md                   # Don't assume these
4. wiki/tier2-core/distributed-systems/resilience-patterns.md         # Retry, circuit breaker, etc.
5. wiki/tier2-core/twelve-factor-app/factors.md                       # Operational requirements
6. wiki/tier3-working/observability/overview.md                       # Make it observable
7. wiki/tier3-working/checklists/design-review.md                     # Apply before implementation
```

### "Design a REST API"
```
1. wiki/tier3-working/api-design/overview.md                          # API design context
2. wiki/tier3-working/api-design/rest-conventions.md                  # Naming, status codes, versioning
3. wiki/tier3-working/api-design/openapi.md                           # Contract-first specification
4. wiki/tier1-sources/owasp/a01-broken-access-control.md              # Auth/authz requirements
5. wiki/tier1-sources/owasp/a03-injection.md                          # Input validation requirements
6. wiki/tier3-working/checklists/design-review.md                     # Apply before implementation
```

### "Add Observability"
```
1. wiki/tier3-working/observability/overview.md                       # Three pillars: logs, metrics, traces
2. wiki/tier3-working/observability/structured-logging.md             # Structured log format, PII rules
3. wiki/tier3-working/observability/metrics.md                        # Prometheus model, label design
4. wiki/tier3-working/observability/slo-sli-sla.md                    # Define SLOs before alerting
5. wiki/tier1-sources/owasp/a09-logging-monitoring.md                 # Security logging requirements
```

### "Design a Database Layer"
```
1. wiki/tier3-working/database-patterns/database-design.md            # Design best practices
2. wiki/tier3-working/database-patterns/overview.md                   # Pattern overview
3. wiki/tier3-working/database-patterns/repository-pattern.md         # Separation of concerns
4. wiki/tier3-working/database-patterns/migrations.md                 # Schema versioning strategy
5. wiki/tier3-working/database-patterns/query-optimization.md         # Performance concerns
6. wiki/tier1-sources/owasp/a03-injection.md                          # SQL injection prevention
7. wiki/tier3-working/worked-examples/repository-pattern.md           # Concrete Python example
```

### "Write a Commit Message"
```
1. wiki/tier2-core/conventional-commits/overview.md        # Format, type taxonomy, SemVer mapping
2. wiki/tier2-core/conventional-commits/specification.md   # 16 formal rules for ambiguous cases
3. wiki/tier3-working/checklists/pre-commit.md             # Apply before every commit
```

### "Set Up a New Repository"
```
1. wiki/tier2-core/engineering-playbook/source-control.md         # Branch strategy, protection rules, essential files
2. wiki/tier1-sources/swebok-v4/ka08-config-management.md         # SCM policy and release strategy
3. wiki/tier2-core/conventional-commits/overview.md               # Configure commit convention
4. wiki/tier2-core/engineering-playbook/documentation-practices.md # README and CONTRIBUTING.md minimum standard
5. wiki/tier3-working/checklists/pre-commit.md                    # Pre-commit hook setup
```

### "Onboard a New Developer"
```
1. wiki/tier2-core/engineering-playbook/developer-experience.md   # F5 Contract expectations, essential tasks
2. wiki/tier2-core/engineering-playbook/documentation-practices.md # README/CONTRIBUTING standards
3. wiki/tier2-core/engineering-playbook/source-control.md          # Branch naming and PR workflow
4. wiki/tier2-core/engineering-playbook/agile-development.md       # Working agreements and DoD
```

### "Start a Sprint"
```
1. wiki/tier2-core/engineering-playbook/agile-development.md      # DoR, DoD, sprint ceremonies
2. wiki/tier1-sources/swebok-v4/ka09-engineering-management.md    # Estimation and risk management
3. wiki/tier1-sources/swebok-v4/ka10-process.md                   # Process model authority
```

### "Build a Domain-Driven Service"
```
1. wiki/tier1-sources/swebok-v4/ka02-architecture.md                     # Architectural styles and ADRs
2. wiki/tier1-sources/swebok-v4/ka03-design.md                           # Design principles
3. wiki/tier2-core/architecture-patterns/overview.md                     # Pattern catalog and layering philosophy
4. wiki/tier2-core/architecture-patterns/ports-and-adapters.md           # Architectural frame: hexagonal/clean
5. wiki/tier2-core/architecture-patterns/domain-model.md                 # Domain objects: entities, value objects
6. wiki/tier2-core/architecture-patterns/repository.md                   # Persistence abstraction
7. wiki/tier2-core/architecture-patterns/service-layer.md                # Orchestration layer; Flask as adapter
8. wiki/tier2-core/architecture-patterns/unit-of-work.md                 # Transaction boundary
9. wiki/tier2-core/architecture-patterns/aggregates.md                   # Consistency boundaries
10. wiki/tier2-core/architecture-patterns/dependency-injection-bootstrap.md  # Wire everything together
11. wiki/tier3-working/checklists/design-review.md                       # Apply before implementation
```

### "Build an Event-Driven Service"
```
1. wiki/tier2-core/architecture-patterns/overview.md                     # Context for Part 2 patterns
2. wiki/tier2-core/architecture-patterns/domain-events-message-bus.md    # Domain events and in-process bus
3. wiki/tier2-core/architecture-patterns/commands-vs-events.md           # Distinguish commands from events
4. wiki/tier2-core/architecture-patterns/event-driven-integration.md     # External broker integration
5. wiki/tier2-core/architecture-patterns/cqrs.md                         # Read model separation
6. wiki/tier2-core/architecture-patterns/dependency-injection-bootstrap.md  # Composition root wiring
7. wiki/tier2-core/distributed-systems/fallacies.md                      # Distributed system assumptions to avoid
8. wiki/tier3-working/checklists/design-review.md                        # Apply before implementation
```

### "Design a .NET Microservice"
```
1. wiki/tier1-sources/swebok-v4/ka02-architecture.md                     # Architectural styles and ADRs
2. wiki/tier1-sources/swebok-v4/ka03-design.md                           # Design principles
3. wiki/tier3-working/dotnet/overview.md                                 # .NET microservices architecture guide
4. wiki/tier2-core/distributed-systems/cap-pacelc.md                     # Data store selection framework
5. wiki/tier2-core/distributed-systems/fallacies.md                      # Distributed system assumptions to avoid
6. wiki/tier2-core/twelve-factor-app/factors.md                          # Cloud-native operational requirements
7. wiki/tier3-working/api-design/overview.md                             # API design context
8. wiki/tier3-working/observability/overview.md                          # Observability practices
9. wiki/tier3-working/checklists/design-review.md                        # Apply before finalizing design
```

---

*This file is part of the software-backend-wiki. Update when new entities or relationships are added.*
*Last updated: 2026-12-29 (property-based testing practices added to the adjacency table and navigation paths)*
