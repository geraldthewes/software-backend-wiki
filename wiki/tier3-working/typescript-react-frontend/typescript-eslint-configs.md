# typescript-eslint shared configs (Tier 3)

> **Tier 3** | Source: typescript-eslint, Shared Configs | Authority: working

## Summary

This page is Tier 3 working guidance for the shareable configs in `@typescript-eslint/eslint-plugin`. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction if they conflict. These configs are starting points for lint rules. They are not the TypeScript compiler and they are not the `strict` flag. A project that typechecks under compiler `strict` still chooses a lint preset separately.

The page does not publish a severity table. Exact rule lists live in source files this ingest did not read. Do not invent severities. Samples that set a rule to `'error'` or `'off'` only show how a local `rules` block overrides an extended config.

## Key Concepts

Except `all`, `strict`, and `strict-type-checked`, configs are stable. Rule additions and removals in a stable config are breaking changes and ship on major versions. `strict`, `strict-type-checked`, `all`, `disable-type-checked`, and `strict-type-checked-only` may change outside a major bump.

Most projects extend one correctness config and one stylistic config. Stylistic configs add rules. They do not replace the correctness config.

| Intent | Flat property on `tseslint.configs` | Legacy `extends` string |
| --- | --- | --- |
| Correctness, no types | `recommended` | `plugin:@typescript-eslint/recommended` |
| Correctness, typed | `recommendedTypeChecked` | `plugin:@typescript-eslint/recommended-type-checked` |
| Stricter correctness | `strict` | `plugin:@typescript-eslint/strict` |
| Stricter correctness, typed | `strictTypeChecked` | `plugin:@typescript-eslint/strict-type-checked` |
| Style, no types | `stylistic` | `plugin:@typescript-eslint/stylistic` |
| Style, typed | `stylisticTypeChecked` | `plugin:@typescript-eslint/stylistic-type-checked` |
| Every rule | `all` | `plugin:@typescript-eslint/all` |
| Parser and plugin only | `base` | `plugin:@typescript-eslint/base` |
| Turn type-aware rules off | `disableTypeChecked` | `plugin:@typescript-eslint/disable-type-checked` |
| After `eslint:recommended` | `eslintRecommended` | `plugin:@typescript-eslint/eslint-recommended` |
| Typed slice only | `recommendedTypeCheckedOnly`, `strictTypeCheckedOnly`, `stylisticTypeCheckedOnly` | the matching `plugin:@typescript-eslint/...-type-checked-only` strings |

Without typed linting, start with `recommended` plus `stylistic`. With typed linting, start with `recommended-type-checked` plus `stylistic-type-checked`, and set parser options as on the typed-linting page. If a majority of the developers are comfortable with TypeScript and typescript-eslint, consider swapping the recommended config for the matching `strict` config. The page's stronger tip is to use `strict` or `strict-type-checked` only when a nontrivial share of developers are highly proficient. Those rules are more opinionated and do not fit every project. Some recommended rules also use stricter options there. The page does not list them.

Do not extend `all`. Many of its rules conflict or exist to be configured. Do not extend `base` directly. Recommended configs already include it. `eslint-recommended` follows `eslint:recommended`, turns off core rules the compiler already covers, and is included by the recommended configs.

`disable-type-checked` is for an override that skips type-aware lint on a subset of files. It does not disable type-aware rules from other plugins.

`recommended` plus `recommended-type-checked-only` equals `recommended-type-checked`. The same split exists for the strict and stylistic pairs.

None of the presets enable formatting rules. The page strongly recommends Prettier or an equivalent for whitespace and other trivia, and not ESLint rules whose only job is formatting. That is this page's recommendation. It is not a Google style rule, and it is not a claim that Prettier is the only formatter.

`recommended` is described as rules that almost always report a bad practice or a likely bug, plus disables of core rules that fight typescript-eslint or misbehave on TypeScript. Stylistic rules do not change program logic.

## Agent Guidance

### Do

- Pick the preset pair that matches whether typed linting is on. Record the flat or legacy name actually used.
- Treat `strict` and `strict-type-checked` as opinionated and not semver-stable. Adopt them when the team can carry the churn.
- Override a single rule in `rules` when the preset does not fit. The local setting wins.
- Use `disable-type-checked` on files that are outside the type-aware program, and disable other plugins' typed rules yourself.
- Keep formatting out of these presets. If the project formats, use a formatter. This page names Prettier or an equivalent. It does not set a column width.

### Do Not

- Do not enable `all`.
- Do not treat `tseslint.configs.strict` as the compiler flag `strict`.
- Do not invent severities or claim a sample `'error'` is the preset's setting.
- Do not require Prettier on code that is following Google style only. Google's guide does not name it. Do not ban a formatter this page did not discuss beyond "not ESLint formatting rules."
- Do not restate Testing Library, Vitest, or Playwright rules from this page. It has none.
- Do not copy sample `files` globs as a required pattern.

## Checklist

- [ ] The config extends a named preset from the table, not an unnamed mix of rules
- [ ] Typed presets are used only together with the parser options on the typed-linting page
- [ ] `all` is not extended
- [ ] A `strict` or `strict-type-checked` preset is a deliberate choice, not an alias for compiler `strict`
- [ ] Formatting is not coming from these presets
- [ ] Local rule overrides are explicit and do not pretend to be the upstream severity table

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-frontend-testing/webdev-static-analysis.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/typescript-react-frontend/typed-linting.md
- wiki/tier3-working/typescript-react-frontend/tsconfig-strict.md
- wiki/tier3-working/typescript-react-frontend/google-style.md

## Source

typescript-eslint, "Shared Configs," https://typescript-eslint.io/users/configs/, captured 2026-12-03. License: MIT, https://github.com/typescript-eslint/typescript-eslint/blob/main/LICENSE.

Structured summary: references/typescript-react-frontend/typescript-eslint-configs.md.
