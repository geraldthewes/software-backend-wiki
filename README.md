# Software Engineering Wiki for Coding Agents

A comprehensive, agent-navigable knowledge base grounded in professional software engineering standards. Built using the [Karpathy LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f): raw sources stay immutable, synthesized knowledge lives in a tiered directory structure, and a schema layer enables fast, structured navigation.

## Getting Started (for agents)

Read `AGENTS.md` first — it defines the authority tier system, task routing table, and navigation protocol. Then use `index.md` to find the pages relevant to your task, or `KNOWLEDGE_GRAPH.md` for named multi-step navigation paths.

## Structure

```
AGENTS.md              # Mandatory first read — protocol and task routing
index.md               # 200+ keyword searchable catalog
KNOWLEDGE_GRAPH.md     # Entity relationships and navigation paths
log.md                 # Append-only ingest history
references/            # Raw source documents (read-only)
wiki/
  tier1-sources/       # Immutable authority: SWEBOK v4, OWASP, PEPs, ethics
  tier2-core/          # Established practices: SOLID, 12-factor, patterns, design heuristics
  tier3-working/       # Language guides, checklists, worked examples
  tier4-archive/       # Superseded content
```

## Coverage

| Area | Pages |
|------|-------|
| SWEBOK V4 (all 18 knowledge areas) | 19 |
| OWASP Top 10:2021 | 11 |
| Python PEPs (8, 20, 484, 443) | 5 |
| ACM/IEEE-CS Code of Ethics | 1 |
| SOLID principles | 6 |
| 12-Factor App | 2 |
| Distributed systems (CAP/PACELC, fallacies, resilience patterns) | 4 |
| Testing strategies (pyramid, property-based, mutation) | 4 |
| Property-based testing practices (properties, generators, libraries, industry) | 10 |
| Python testing practices (pytest and six practitioner guides) | 8 |
| GoF design patterns | 4 |
| Design heuristics (deep modules, yagni, simple design, rule of three) | 6 |
| Security practices (Pyscg, STRIDE, Zero Trust) | 4 |
| Python best practices | 5 |
| Go best practices | 4 |
| Go production practices (Effective Go, Google style, Uber, slog) | 22 |
| Go testing practices (go test, Google style, Uber tables) | 17 |
| TypeScript and frontend testing (Testing Library, Vitest, Playwright) | 18 |
| React testing (React Testing Library, user-event, act) | 15 |
| TypeScript and React production (style, React, WCAG, Web Vitals) | 24 |
| Shell programming (POSIX sh, Bash, ShellCheck, Bats) | 7 |
| GitHub Actions (security, actionlint, zizmor) | 3 |
| Database patterns | 4 |
| API design (REST, OpenAPI, gRPC) | 4 |
| Observability (logging, metrics, SLO/SLI) | 4 |
| Review checklists | 5 |
| Google engineering practices (code review) | 11 |
| Good-to-better code reviews (Orosz) | 1 |
| Worked examples (executable Python code) | 3 |
| **Total** | **291** |

The total counts every markdown file under `wiki/`. The rows name the areas this table calls out, and earlier areas are only partly listed, so the row counts add up to less than the total.

## Extending the Wiki

1. Place the new source document in `references/`
2. Create wiki page(s) in the appropriate `wiki/tierN-*/` directory following the standard template in `AGENTS.md`
3. Add entries to `index.md` (catalog table + keyword index rows)
4. Add relationships to `KNOWLEDGE_GRAPH.md`
5. Append an entry to `log.md`

## License

The wiki content in this repository is released under the [MIT License](LICENSE).

### Third-Party Copyright Notice

This wiki synthesizes and summarizes content from authoritative third-party sources. The copyright of the original material remains with the respective owners and authors:

- **SWEBOK V4** — © IEEE Computer Society. All rights reserved. [computer.org](https://www.computer.org/education/bodies-of-knowledge/software-engineering)
- **OWASP Top 10** — © OWASP Foundation. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). [owasp.org](https://owasp.org/Top10/)
- **Python PEPs** (PEP 8, 20, 484, 443) — © Python Software Foundation. Licensed under the [PSF License](https://docs.python.org/3/license.html). [python.org](https://www.python.org/dev/peps/)
- **ACM/IEEE-CS Software Engineering Code of Ethics** — © ACM / IEEE Computer Society. [acm.org](https://www.acm.org/code-of-ethics)
- **12-Factor App** — © Heroku. Licensed under [MIT](https://github.com/heroku/12factor/blob/master/LICENSE). [12factor.net](https://12factor.net/)
- **GoF Design Patterns** — © Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides. Published by Addison-Wesley.
- **SOLID Principles** — © Robert C. Martin.
- **The 8 Fallacies of Distributed Computing** — © Peter Deutsch / Sun Microsystems.
- **CAP Theorem** — © Eric Brewer.
- **PACELC Theorem** — © Daniel Abadi.
- **Zero Trust Architecture (NIST SP 800-207)** — © National Institute of Standards and Technology (public domain).
- **Hypothesis (property-based testing)** — © David R. MacIver and contributors. Licensed under [MPL 2.0](https://github.com/HypothesisWorks/hypothesis/blob/master/LICENSE.txt).
- **XDG Base Directory Specification** — © Freedesktop.org (Waldo Bastian, Allison Karlitskaya, Lennart Poettering, Johannes Löthberg). [specifications.freedesktop.org](https://specifications.freedesktop.org/basedir/latest/)
- **linus-torvalds-skill** — Distilled Linus Torvalds LKML review method. Released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) by [Mte90/linus-torvalds-skill](https://github.com/Mte90/linus-torvalds-skill). This wiki adopts the technical method, not the source persona's abusive tone.
- **Google Engineering Practices** — © Google. Licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). [google.github.io/eng-practices](https://google.github.io/eng-practices/). Upstream repository archived read-only on 2025-11-21.
- **"How to Make Good Code Reviews Better"** — © Gergely Orosz / Stack Overflow. Originally published on [The Pragmatic Engineer](https://blog.pragmaticengineer.com/); republished on the [Stack Overflow Blog](https://stackoverflow.blog/2019/09/30/how-to-make-good-code-reviews-better/), 30 September 2019. This wiki stores a structured summary, not the article text.
- **Real Python, "code testing"** — © Real Python. Leodanis Pozo Ramos, updated 2026-08-14. [realpython.com/ref/best-practices/code-testing](https://realpython.com/ref/best-practices/code-testing/). Structured summary only.
- **Real Python, "Getting Started With Testing in Python"** — © Real Python. Anthony Shaw, updated 2018-10-22. [realpython.com/python-testing](https://realpython.com/python-testing/). Structured summary only. 2018 tool advice (nose2, Travis CI, Python 2.7) is not current guidance.
- **"Best Practices for Writing Unit Tests in Python"** — © Madhu Deepak. Medium, 2025-01-20. [madhudeepak.medium.com](https://madhudeepak.medium.com/best-practices-for-writing-unit-tests-in-python-cd1da23d3b79). Structured summary only.
- **"Testing Your Code", The Hitchhiker's Guide to Python** — © 2011–2026 Kenneth Reitz & Real Python. Licensed [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/). [docs.python-guide.org/writing/tests](https://docs.python-guide.org/writing/tests/). This wiki stores a structured summary, not the guide text.
- **"My Python testing style guide"** — © Stargirl Flowers, 2017-07-15. [blog.thea.codes](https://blog.thea.codes/my-python-testing-style-guide/). Structured summary only. The author describes the post as personal practice, not dogma.
- **"Python Testing Best Practices"** — © Async Squad Labs, 2025-10-29. [asyncsquadlabs.com](https://asyncsquadlabs.com/blog/python-testing-best-practices/). Structured summary only.
- **Real Python best-practices category index** — © Real Python. Captured 2026-11-09 from [realpython.com/tutorials/best-practices](https://realpython.com/tutorials/best-practices/). Structured summary of the index only. Linked tutorial bodies were not ingested.
- **"A Guide of Best Practices for Python"** — Rui Maranhão, GitHub gist, no license stated. [gist.github.com](https://gist.github.com/ruimaranhao/4e18cbe3dad6f68040c32ed6709090a3). Structured summary only.
- **"Guiding Design Principles", Scientific Python Cookiecutter** — © 2019 Brookhaven National Laboratory. Repository licensed [BSD 3-Clause](https://github.com/NSLS-II/scientific-python-cookiecutter). [nsls-ii.github.io](https://nsls-ii.github.io/scientific-python-cookiecutter/guiding-design-principles.html). Structured summary only.
- **"Code Style", The Hitchhiker's Guide to Python** — © 2011–2026 Kenneth Reitz & Real Python. Licensed [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/). [docs.python-guide.org/writing/style](https://docs.python-guide.org/writing/style/). Structured summary only.
- ***Software Design for Python Programmers***, Ronald Mak, Manning, January 2026, ISBN 9781633439498. © Manning Publications Co. [Product page](https://www.manning.com/books/software-design-for-python-programmers) only. The book text was not ingested.
- **Refactoring.Guru, "Design Patterns in Python"** — © Refactoring.Guru. [refactoring.guru/design-patterns/python](https://refactoring.guru/design-patterns/python). Catalog summary only. Code examples were not ingested.
- **"30 best practices for software development and testing"** — Michael Foord, Opensource.com. Licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). [opensource.com](https://opensource.com/article/17/5/30-best-practices-software-development-and-testing). Structured summary only.
- **Wikipedia, "Coding best practices"** — Licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). [en.wikipedia.org](https://en.wikipedia.org/wiki/Coding_best_practices). Structured summary only. The article is a weakly cited survey and does not override SWEBOK.
- ***A Philosophy of Software Design***, John Ousterhout. Second-edition notice, July 2021, [web.stanford.edu/~ouster/cgi-bin/book.php](https://web.stanford.edu/~ouster/cgi-bin/book.php). The book was not read. The second-edition extract was not fetched. Depth is summarized from his CS 190 notes, Winter 2018, [lecture.php?topic=modularDesign](https://web.stanford.edu/~ouster/cgi-bin/cs190-winter18/lecture.php?topic=modularDesign), and the Winter 2024 discussion agenda, [cs190-winter24/lectures/aposd](https://web.stanford.edu/~ouster/cs190-winter24/lectures/aposd/). Those pages state no license. Structured summaries only.
- **"The Wrong Abstraction"** — © Sandi Metz, 2016-01-20. [sandimetz.com](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction). Structured summary only. The RailsConf 2014 talk was not ingested.
- **"Yagni"** and **"Beck Design Rules"** — © Martin Fowler, 26 May 2015 and 2 March 2015. [martinfowler.com/bliki/Yagni.html](https://martinfowler.com/bliki/Yagni.html), [martinfowler.com/bliki/BeckDesignRules.html](https://martinfowler.com/bliki/BeckDesignRules.html). Structured summaries only. *Extreme Programming Explained* was not read.
- **Wikipedia, "Rule of three (computer programming)"** — Licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Last edited 20 November 2026. [en.wikipedia.org](https://en.wikipedia.org/wiki/Rule_of_three_(computer_programming)). Structured summary only. *Refactoring* (Fowler, 1999) was not read. The article does not override SWEBOK KA7.
- **Go documentation, wiki, blog, and package docs** used for testing (Test Comments, TableDrivenTests, subtests, `testing`, the FAQ answers on assertions, fuzzing, the race detector, Testing Time, `testing/synctest`, the add-a-test tutorial, testable examples, and The cover story) — © The Go Authors. Licensed [BSD-3-Clause](https://go.dev/LICENSE). Structured summaries only. Package docs were rendered for go1.27.4.
- **Google Go Style Decisions and Best Practices**, testing sections only — © Google. Licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). [google.github.io/styleguide/go](https://google.github.io/styleguide/go/). Decisions are normative inside Google's style set and subordinate to the core style guide. Best practices are neither normative nor canonical. Structured summaries only. The testing sections were ingested with the Go testing pages. The rest of each document, plus the style index and the style guide, is summarized with the Go production practices below.
- **Uber Go Style Guide, "Test Tables"** — © Uber Technologies, Inc. Licensed [Apache-2.0](https://github.com/uber-go/guide/blob/master/LICENSE). [github.com/uber-go/guide](https://github.com/uber-go/guide/blob/master/src/test-table.md). Structured summary only. The page's `testify` assertions are rejected. The rest of the guide is summarized with the Go production practices below.
- **Go documentation, wiki, and blog** used for production Go (Effective Go, Code Review Comments, module layout, package names, doc comments, gofmt, the error posts and the Error Values FAQ, context, contexts and structs, pipelines, and slog) — © The Go Authors. Licensed [BSD-3-Clause](https://go.dev/LICENSE). Structured summaries only. Effective Go states that it was written for 2009 and is not actively updated.
- **Google Go Style** (index, guide, decisions, and best practices, excluding the testing sections already ingested) — © Google. Licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). [google.github.io/styleguide/go](https://google.github.io/styleguide/go/). The style guide is normative and canonical. Decisions are normative and not canonical. Best practices are neither. Structured summaries only.
- **Uber Go Style Guide** (full guide, excluding the test-table page already ingested) — © Uber Technologies, Inc. Licensed [Apache-2.0](https://github.com/uber-go/guide/blob/master/LICENSE). [github.com/uber-go/guide](https://github.com/uber-go/guide/blob/master/style.md). Structured summary only. The soft 99-character limit and the underscore prefix on unexported globals are not wiki rules. `testify` samples stay rejected.
- **Go Proverbs** — Rob Pike, from the Gopherfest SV 2015 talk. [go-proverbs.github.io](https://go-proverbs.github.io/). The page states no license for the proverb text. The Gopher mascot credit is not a license for the text. The one-line list is recorded. The talk was not reproduced.
- **Practical Go** — Dave Cheney, QCon China. [dave.cheney.net](https://dave.cheney.net/practical-go/presentations/qcon-china.html). The fetched page states no license. Structured summary only. It does not override official Go documents or Google's normative style.
- **github.com/google/go-cmp/cmp** — package documentation at [pkg.go.dev](https://pkg.go.dev/github.com/google/go-cmp/cmp). pkg.go.dev marks the module redistributable. Not part of the standard library. Structured summary only. Example programs were not copied.
- **Testing Library**, guiding principles and query guide — project license MIT. [testing-library.com](https://testing-library.com/docs/guiding-principles/). Structured summaries only. Per-query API pages were not ingested.
- **Kent C. Dodds**, "Write tests. Not too many. Mostly integration.", "Static vs Unit vs Integration vs E2E Testing for Frontend Apps", "Common mistakes with React Testing Library", and "Testing Implementation Details" — © Kent C. Dodds. All rights reserved. [kentcdodds.com](https://kentcdodds.com/blog/write-tests). Structured summaries only. The posts' component listings were not copied. The "70%" coverage figure is the author's made-up number and is not a wiki gate.
- **web.dev Learn Testing** (types of tests, what to test, component testing, static analysis) — © Google. [web.dev/learn/testing](https://web.dev/learn/testing). The fetched pages did not include a license line. Structured summaries only. Later course modules were not ingested. The component page's `fetch` stub is not the rule.
- **Vitest** guides "Testing in Practice" and "Testing Types" — © Vitest contributors. MIT. [vitest.dev](https://vitest.dev/guide/learn/testing-in-practice). The rendered pages returned no article body. Summaries were taken from the docs source markdown on `main`. Worked listings were not copied.
- **tsd** — [github.com/tsdjs/tsd](https://github.com/tsdjs/tsd). README summary only. See the repository LICENSE.
- **Playwright**, "Best Practices" — © Microsoft. Licensed [Apache-2.0](https://github.com/microsoft/playwright/blob/main/LICENSE). [playwright.dev/docs/best-practices](https://playwright.dev/docs/best-practices). Structured summary only.
- **Cypress**, "Best practices" — [docs.cypress.io](https://docs.cypress.io/app/core-concepts/best-practices). Structured summary only. The fetch was truncated after `baseUrl`. Cypress Cloud is not required. The page's `data-*` default does not apply to Testing Library or Playwright.
- **Mock Service Worker**, best-practice guides — MIT. [mswjs.io/guides/best-practices](https://mswjs.io/guides/best-practices/). The hub returned no article body. The summary uses the child guides under that section and the related docs page "Avoid request assertions". Full pages were not copied.
- **Storybook**, "Interaction tests" — MIT. [storybook.js.org](https://storybook.js.org/docs/writing-tests/interaction-testing). Structured summary only. The sample's `getByTestId` loses to the page's own query priority.
- **React Testing Library** (introduction, FAQ, API, setup, migrate from Enzyme), **user-event** v14, and **jest-dom** — MIT. [testing-library.com](https://testing-library.com/docs/react-testing-library/intro/). Structured summaries only. user-event's keyboard, pointer, convenience, and clipboard pages were not ingested. jest-dom matcher bodies after `toHaveAccessibleDescription` were not read. The setup page's `data-cy` example is not the selector.
- **eslint-plugin-testing-library** — MIT. [github.com/testing-library/eslint-plugin-testing-library](https://github.com/testing-library/eslint-plugin-testing-library). README summary only. Per-rule docs were not ingested.
- **React `act` and `react-dom/test-utils` deprecation** — docs content [CC BY 4.0](https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md). [react.dev/reference/react/act](https://react.dev/reference/react/act). Structured summaries only.
- **Kent C. Dodds**, "Test Isolation with React", "Fix the not wrapped in act(...) warning", and "How to test custom React hooks" — © Kent C. Dodds. All rights reserved. [kentcdodds.com](https://kentcdodds.com/blog/test-isolation-with-react). Structured summaries only. Component listings were not copied. The 2018 and 2020 `user-event` and sync `act` samples are historical.
- **Next.js**, "Testing" — [nextjs.org/docs/app/guides/testing](https://nextjs.org/docs/app/guides/testing). Structured summary only. The Cypress, Jest, Playwright, and Vitest setup guides linked from the page were not ingested.

- **Google TypeScript/JavaScript Style Guide** — © Google. Style guides licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Code samples Apache 2.0. [google.github.io/styleguide/tsguide.html](https://google.github.io/styleguide/tsguide.html). Structured summary only. The published column-limit and formatter anchors are empty. The guide says the advice may not apply outside Google.
- **TypeScript handbook and TSConfig** (`strict`, declaration-file do's and don'ts, narrowing) — TypeScript website. The pages state no license of their own. The website repository is [CC BY 4.0](https://github.com/microsoft/TypeScript-Website/blob/v2/LICENSE). Structured summaries only.
- **typescript-eslint** shared configs and typed linting — repository license MIT. [typescript-eslint.io](https://typescript-eslint.io/users/configs/). Structured summaries only. Rule-source files were not read.
- **React documentation** (Rules of React, Thinking in React, Keeping Components Pure, You Might Not Need an Effect, Choosing the State Structure, Sharing State, Strict Mode, Using TypeScript) — docs content [CC BY 4.0](https://github.com/reactjs/react.dev/blob/main/LICENSE-DOCS.md). [react.dev](https://react.dev/reference/rules). Structured summaries only.
- **eslint-plugin-react-hooks** — README states MIT. React repository root license MIT, © Meta Platforms, Inc. and affiliates. [github.com/facebook/react](https://github.com/facebook/react/blob/main/LICENSE). Structured summary only. The README does not assign rule ids to presets.
- **Modern Web Guidance** — Chrome Developers hub, published 2026-12-01. Guide text [CC BY 4.0](https://github.com/GoogleChrome/modern-web-guidance) and sample code Apache 2.0. Structured summary of the hub and 213 guides. Samples are not required dependencies. The hub states no Core Web Vitals bands.
- **web.dev Learn Accessibility** and **web.dev Learn Performance** — © Google. Content [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code samples Apache 2.0. Structured summaries only. Quizzes and videos were not ingested. The accessibility course's criterion count is not the quick reference's count.
- **How to Meet WCAG 2.2 (Quick Reference)** — © 2025 W3C. [w3.org/WAI/WCAG22/quickref](https://www.w3.org/WAI/WCAG22/quickref/). The page points at Permission to Use WAI Material and is not marked Creative Commons. Structured summary of organization plus criterion number, short name, and level. Techniques were not copied. The Recommendation is [WCAG 2.2](https://www.w3.org/TR/WCAG22/) and wins on conformance.
- **MDN accessibility guides** (HTML, and CSS and JavaScript) — © Mozilla Contributors. [CC BY-SA 2.5 or later](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Attrib_copyright_license). Structured summaries only.
- **ARIA Authoring Practices Guide** — © 2026 W3C. [w3.org/WAI/ARIA/apg](https://www.w3.org/WAI/ARIA/apg/). The APG says it is not a normative standard. Pattern names were listed. Pattern pages were not opened.
- **Web Vitals** — Philip Walton, published 2020-05-04, updated 2024-10-31. Content CC BY 4.0. Code samples Apache 2.0. [web.dev/articles/vitals](https://web.dev/articles/vitals). Structured summary only, including the LCP, INP, and CLS definition pages. The beacon snippet is an example.
- **POSIX.1-2024, Shell Command Language** — IEEE Std 1003.1-2024, © IEEE and The Open Group. All rights reserved. [pubs.opengroup.org](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html). Structured summary only.
- **Greg's Wiki**, "BashPitfalls" and "BashFAQ/105" — [mywiki.wooledge.org](https://mywiki.wooledge.org/BashPitfalls). The pages state no license. Structured summaries only. Pitfalls 62 to 65 were not read.
- **Google Shell Style Guide** — © Google. Licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). [google.github.io/styleguide/shellguide.html](https://google.github.io/styleguide/shellguide.html). Structured summary only.
- **ShellCheck wiki** — ShellCheck project, GPL-3.0. [shellcheck.net/wiki](https://www.shellcheck.net/wiki/). Structured summary only. Eight pages and the index were read.
- **bats-core** and **ShellSpec** — MIT. **shUnit2** — Apache-2.0. **shfmt** — BSD-3-Clause. Documentation summaries only.
- **GitHub Docs** and **GitHub Security Lab**, GitHub Actions security pages — © GitHub. [docs.github.com](https://docs.github.com/en/actions/reference/security/secure-use), [securitylab.github.com](https://securitylab.github.com/resources/github-actions-untrusted-input/). Structured summaries only.
- **OpenSSF Scorecard**, checks documentation — Apache-2.0. [github.com/ossf/scorecard](https://github.com/ossf/scorecard/blob/main/docs/checks.md). Structured summary of three checks.
- **zizmor**, **actionlint**, **pinact**, and **act** — MIT. Documentation summaries only.
- **QuickCheck papers and talks** — Claessen and Hughes, ICFP 2000; Arts, Hughes, Johansson, and Wiger, Erlang Workshop 2006; Hughes, LNCS 9600, 2016, and LNCS 12053, 2020; Hughes, Pierce, Arts, and Norell, Dropbox talk slides and the ICST 2016 paper. Structured summaries only. The telecoms PDF used is the Quviq-hosted copy. The catalog Dropbox URL is the slide deck.
- **Targeted Property-Based Testing** — Löscher and Sagonas, ISSTA 2017. Structured summary only.
- **Test-Case Reduction via Test-Case Generation** — MacIver and Donaldson, ECOOP 2020. Structured summary only.
- **Reflecting on Random Generation** — Goldstein, Frohlich, Wang, and Pierce, ICFP 2023. Structured summary only.
- **Property-Based Testing in Practice** — Goldstein, Cutler, Dickstein, Pierce, and Head, ICSE 2024. Structured summary only.
- **Programmable Property-Based Testing** and **Fail Faster** — Keles et al., arXiv:2602.18545; Richey, Cutler, Goldstein, and Pierce, arXiv:2503.19797. Structured summaries only.
- **Scott Wlaschin**, property-based testing series, 2014. [fsharpforfunandprofit.com](https://fsharpforfunandprofit.com/series/property-based-testing/). Structured summaries only.
- **Fred Hebert**, *Property-Based Testing with PropEr, Erlang, and Elixir*, draft. [propertesting.com](https://propertesting.com/). Structured summary only. The draft is older than the published book and is Erlang-only.
- **Hillel Wayne**, "Finding Property Tests" (2019) and the PyCon 2018 talk page. Structured summaries only.
- **David R. MacIver**, Hypothesis articles on what property-based testing is, domain and distribution, and shrinking. Structured summaries only.
- **Hypothesis documentation** — © David R. MacIver and contributors. Licensed under [MPL 2.0](https://github.com/HypothesisWorks/hypothesis/blob/master/LICENSE.txt). Structured summaries only.
- **rapid** — pkg.go.dev v1.3.0 and the project README. Structured summary only.
- **fast-check** — MIT. Structured summary only. Observed 5.0.1 on 2026-12-29.
- **FsCheck**, **jqwik**, and **QuickCheck** documentation. Structured summaries only. Observed FsCheck 3.6.1, jqwik user guide 1.10.2, and QuickCheck 2.19.0.0. jqwik is Eclipse Public License 2.0. The user guide's Anti-AI Usage Clause is recorded as library documentation.
- **Schemathesis** documentation and Hatfield-Dodds and Dygalo, arXiv:2112.10328. MIT. Structured summaries only. Observed 4.36.5 on 2026-12-29.
- **Industry reports** — Isaac Goldberg, Dropbox, 2020, including CanopyCheck and Trinity; Deepthi Akkoorath, Camunda, 2022; Pusher, 2016; sled testing strategies. Structured summaries only.
- **Agent and LLM property-testing papers** — Maaz et al., arXiv:2510.09907; Jing et al., arXiv:2605.15229; Naziri et al., arXiv:2610.34487. Structured summaries only. Agent-written properties remain drafts.

The summaries and wiki pages in this repository are transformative works for educational purposes. No claim of ownership is made over the original standards, specifications, or publications referenced herein.
