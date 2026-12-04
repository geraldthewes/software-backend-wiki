# typescript-eslint typed linting (Tier 3)

> **Tier 3** | Source: typescript-eslint, Linting with Type Information | Authority: working

## Summary

This page is Tier 3 working guidance for typescript-eslint rules that use TypeScript's type checker. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction if they conflict. Those rules look at the whole project, so they are slower than syntactic rules and they see more bugs. The page strongly recommends turning them on and also says the cost is the reader's decision. They do not replace the compiler, and they do not replace a test of behavior.

This page names how to point ESLint at a TSConfig. The catalog of presets and which of them are semver-stable is the shared-configs page. Neither page lists preset severities.

## Key Concepts

Typed linting needs two changes.

1. Use the type-checked preset. For the presets `recommended`, `strict`, and `stylistic`, flat config adds the suffix `TypeChecked` (`recommendedTypeChecked`, `strictTypeChecked`, `stylisticTypeChecked`). Legacy config adds `-type-checked` (`plugin:@typescript-eslint/recommended-type-checked`, `plugin:@typescript-eslint/strict-type-checked`, `plugin:@typescript-eslint/stylistic-type-checked`). The prose says to replace a non-type-checked `strict` or `stylistic` preset with the type-checked one so the type-checked rules are included. A sample next to that sentence extends both. Follow the replace sentence. Do not treat the sample as a second required recipe.
2. Set parser options so each file's TSConfig can be found. The recommended option is `parserOptions.projectService: true` (flat config: under `languageOptions.parserOptions`). Legacy config in the sample also sets `parserOptions.tsconfigRootDir` to the absolute directory of the config file. `parserOptions.project` is the older alternative. Further parser settings live on a page this ingest did not read. Do not invent them.

`recommendedTypeChecked` is the recommended rules that need type information.

A single typed rule can be turned on without a type-checked preset. The files it lints still need the parser options. The page's example keeps `recommended` and sets `@typescript-eslint/no-floating-promises` to `'error'`. That is one example, not a severity table.

The ESLint config file may itself fail to parse with an error about type information. The fix is a TSConfig-inclusion FAQ that was not ingested. Do not guess an `include` pattern from this page.

Cost, in the page's words: TypeScript builds the project before ESLint lints. Small projects take a negligible amount of time, a few seconds or less. Large projects can take longer. IDE plugins usually cache, so a full lint is often reserved for a push or CI. The "few seconds" figure is not a budget for a large program.

`projectService` does not define compiler `strict`. A typed rule still depends on TypeScript being able to check the file. Turning on typed linting does not turn on the compiler flag, and the reverse is also true.

## Agent Guidance

### Do

- Enable typed linting with `projectService: true` unless the project already uses the older `project` option on purpose.
- Select the `TypeChecked` or `-type-checked` preset that matches the correctness and stylistic presets already chosen.
- On legacy config, set `tsconfigRootDir` to the config file's directory.
- Pay the type-aware cost in CI or before push. Do not drop the rules only because a cold lint is slower than a syntactic lint.
- Keep a one-off typed rule's parser options set even when the shared config is not a type-checked preset.

### Do Not

- Do not invent rule severities. The only severity this page states is the example `'error'` on `no-floating-promises`.
- Do not treat `strictTypeChecked` as compiler `strict`.
- Do not copy the sample that extends both the plain and the type-checked presets as the required shape. The page says replace.
- Do not invent the FAQ's TSConfig include fix, a column limit, or a formatter. This page names none.
- Do not restate Testing Library, Vitest, or Playwright rules.

## Checklist

- [ ] Typed presets in use are the `TypeChecked` or `-type-checked` names
- [ ] `parserOptions.projectService` is true, or the older `project` option is set deliberately
- [ ] Legacy config sets `tsconfigRootDir` when the sample's layout applies
- [ ] A lone typed rule still has parser options on the files it covers
- [ ] Compiler `strict` and the lint preset are configured as separate decisions
- [ ] CI or the pre-push lint runs the type-aware pass

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-frontend-testing/webdev-static-analysis.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/typescript-react-frontend/typescript-eslint-configs.md
- wiki/tier3-working/typescript-react-frontend/tsconfig-strict.md
- wiki/tier3-working/typescript-react-frontend/narrowing.md

## Source

typescript-eslint, "Linting with Type Information," https://typescript-eslint.io/getting-started/typed-linting/, captured 2026-12-03. License: MIT, https://github.com/typescript-eslint/typescript-eslint/blob/main/LICENSE.

Structured summary: references/typescript-react-frontend/typed-linting.md.
