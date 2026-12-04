# typescript-eslint shared configs

> Captured: 2026-12-03 from https://typescript-eslint.io/users/configs/
> typescript-eslint. The page states no date and no license line. The repository license covers the software and associated documentation and is MIT: https://github.com/typescript-eslint/typescript-eslint/blob/main/LICENSE. Structured summary. Not a reproduction.
> The page was read in full, including flat-config and legacy-config names. The linked rule source files that "contain the exact contents" were not ingested, so this summary does not list rule severities.

Read-only after ingest. Re-synthesize wiki/tier3-working/typescript-react-frontend/typescript-eslint-configs.md from this summary.

## What this source is

The user guide to the shareable ESLint configurations shipped by `@typescript-eslint/eslint-plugin`. They are starting points. The page says you do not have to keep them unchanged. Local `rules` override the same rule from an extended config, which is how a project turns a rule off, turns one on, or changes its options. The page's override snippets are examples of that mechanism. They are not a severity table for the presets.

Except `all`, `strict`, and `strict-type-checked`, the configurations are called stable. Adding or removing rules in a stable config is a breaking change and happens only on a major version. `strict`, `strict-type-checked`, `all`, `disable-type-checked`, and `strict-type-checked-only` are explicitly not stable under semver. Their enabled rules or options may change outside a major bump.

Typed configs also need the parser options described on the typed-linting page. This page points there and does not replace it.

## Rules

### What to enable

- Most projects should extend one correctness config: `recommended`, `recommended-type-checked`, `strict`, or `strict-type-checked`.
- Most projects should also extend one stylistic config: `stylistic`, or `stylistic-type-checked` when type information is available. `stylistic` does not replace `recommended` or `strict`. The type-checked stylistic config does not replace `recommended-type-checked` or `strict-type-checked`. It adds rules.
- Without typed linting, the page suggests starting with `recommended` and `stylistic`. If a majority of developers are comfortable with TypeScript and typescript-eslint, consider replacing `recommended` with `strict`.
- With typed linting, the page suggests starting with `recommended-type-checked` and `stylistic-type-checked`. If a majority of developers are comfortable, consider replacing `recommended-type-checked` with `strict-type-checked`. Typed linting still needs `languageOptions.parserOptions` as on the typed-linting page.
- A tip on the `strict` and `strict-type-checked` sections: extend those only if a nontrivial percentage of developers are highly proficient in TypeScript. Rules added there can catch bugs and are more opinionated than the recommended rules. They might not fit every project. Some rules that also exist in the recommended configs use stricter settings in the strict configs. The page does not list those settings. It links the config source.
- Do not extend `all`. It enables every typescript-eslint rule. Many conflict or are meant to be configured per project.
- `base` only sets the parser and plugin options required to run typescript-eslint. The page says not to use it directly. It is included automatically by the recommended configurations.
- `eslint-recommended` is meant to follow `eslint:recommended`. It disables core ESLint rules the TypeScript compiler already checks, and enables rules that favor constructs TypeScript allows. It is included automatically by the recommended configurations.
- `disable-type-checked` turns off type-aware linting and the type-aware rules in this project, so a base config can use types and an override can skip them for a subset of files (the page's example is JavaScript files). Type-aware rules from other plugins are not disabled by this config. Disable those yourself or use a config that plugin provides. This config is not semver-stable.
- `recommended-type-checked-only` contains only the type-checked rules of `recommended` plus disables of corresponding core rules. Together with `recommended` it equals `recommended-type-checked`. The same split exists for `strict-type-checked-only` (not semver-stable) and `stylistic-type-checked-only`.

### Names, flat and legacy

Flat config properties on `tseslint.configs`, and the legacy `extends` strings:

| Role | Flat | Legacy `extends` |
| --- | --- | --- |
| recommended | `recommended` | `plugin:@typescript-eslint/recommended` |
| recommended, type-checked | `recommendedTypeChecked` | `plugin:@typescript-eslint/recommended-type-checked` |
| strict | `strict` | `plugin:@typescript-eslint/strict` |
| strict, type-checked | `strictTypeChecked` | `plugin:@typescript-eslint/strict-type-checked` |
| stylistic | `stylistic` | `plugin:@typescript-eslint/stylistic` |
| stylistic, type-checked | `stylisticTypeChecked` | `plugin:@typescript-eslint/stylistic-type-checked` |
| all rules | `all` | `plugin:@typescript-eslint/all` |
| parser and plugin only | `base` | `plugin:@typescript-eslint/base` |
| turn type-aware rules off | `disableTypeChecked` | `plugin:@typescript-eslint/disable-type-checked` |
| after `eslint:recommended` | `eslintRecommended` | `plugin:@typescript-eslint/eslint-recommended` |
| type-checked slice of recommended | `recommendedTypeCheckedOnly` | `plugin:@typescript-eslint/recommended-type-checked-only` |
| type-checked slice of strict | `strictTypeCheckedOnly` | `plugin:@typescript-eslint/strict-type-checked-only` |
| type-checked slice of stylistic | `stylisticTypeCheckedOnly` | `plugin:@typescript-eslint/stylistic-type-checked-only` |

`recommended` is described as rules whose reports are almost always a bad practice or a likely bug, and it disables core ESLint rules known to conflict with typescript-eslint or to misbehave on TypeScript. `recommended-type-checked` is that set plus further recommended rules that need type information. `stylistic` is best-practice rules that do not change program logic and that tend to enforce simpler patterns. The page does not paste the rule lists.

### Formatting

None of these presets enable formatting rules (whitespace and other trivia). The page strongly recommends Prettier or an equivalent to format code, and not ESLint formatting rules. It points at a "What About Formatting?" page that was not ingested.

### Config changes

The page says to file an issue with a detailed argument if a rule should move into or out of a shared config. That is process, not a lint rule.

## Names the page actually uses

`recommended`, `recommended-type-checked`, `recommendedTypeChecked`, `strict`, `strict-type-checked`, `strictTypeChecked`, `stylistic`, `stylistic-type-checked`, `stylisticTypeChecked`, `all`, `base`, `disable-type-checked`, `disableTypeChecked`, `eslint-recommended`, `eslintRecommended`, `recommended-type-checked-only`, `strict-type-checked-only`, `stylistic-type-checked-only`, `languageOptions.parserOptions`, `projectService`, flat config, legacy config. The customization example mentions `@typescript-eslint/no-explicit-any`, `@typescript-eslint/array-type`, and `@typescript-eslint/no-unused-vars` only to show override syntax.

## What this source does not say

- It does not publish severities. Exact contents are in linked source files that were not read. The override example's `'off'` and `'error'` values show how a local config can change a rule. They are not the preset's settings.
- It does not say the ESLint config named `strict` is the TypeScript compiler flag `strict`.
- It does not require Prettier as the only formatter. The words are "Prettier or an equivalent." It does say not to use ESLint rules whose only job is formatting.
- It does not set a column limit.
- It does not restate Testing Library, Vitest, or Playwright rules.
- It does not list which rules need type information. That mechanism is the typed-linting page.
- Sample `files` globs in the snippets are examples, not a required glob.

## Conflicts

- Google's style guide does not name these presets, Prettier, or ESLint. Where Google and this page both talk about layout, Google's naming and layout rules stay on the Google page. This page's formatting advice is "do not lint trivia; use a formatter such as Prettier or an equivalent."
- Compiler `strict` (the TSConfig page) is a different switch from `tseslint.configs.strict`. Enabling one does not enable the other.
- `noImplicitAny` does not ban an explicit `any`. This page's example of turning `@typescript-eslint/no-explicit-any` off is an illustration of overrides, not a statement that `recommended` forbids `any` or that the compiler does. The rule's actual presence and severity were not ingested.
- Do not copy the sample configs as the only legal file layout.

## Source

typescript-eslint, "Shared Configs," https://typescript-eslint.io/users/configs/, captured 2026-12-03. License: MIT, https://github.com/typescript-eslint/typescript-eslint/blob/main/LICENSE.
