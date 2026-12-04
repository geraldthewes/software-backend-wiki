# typescript-eslint: linting with type information

> Captured: 2026-12-03 from https://typescript-eslint.io/getting-started/typed-linting/
> typescript-eslint. The page states no date and no license line. The repository license covers the software and associated documentation and is MIT: https://github.com/typescript-eslint/typescript-eslint/blob/main/LICENSE. Structured summary. Not a reproduction.
> The page was read in full. Troubleshooting FAQs and the parser reference it links were not ingested.

Read-only after ingest. Re-synthesize wiki/tier3-working/typescript-react-frontend/typed-linting.md from this summary.

## What this source is

The getting-started page for typescript-eslint rules that call TypeScript's type-checking APIs. Those rules see more than a single file, so they are slower than ordinary lint rules and more powerful. The page says how to turn that analysis on, which shared configs gain a type-checked variant, and what the cost is. It strongly recommends using type-aware linting and also says the reader should decide.

## Rules

### How typed linting is enabled

Two changes:

1. Add the type-checked form of any preset already in use. The presets named are `recommended`, `strict`, and `stylistic`.
   - Flat config: append `TypeChecked` to the property (`recommendedTypeChecked`, `strictTypeChecked`, `stylisticTypeChecked`).
   - Legacy config: append `-type-checked` to the shareable name (`plugin:@typescript-eslint/recommended-type-checked`, `plugin:@typescript-eslint/strict-type-checked`, `plugin:@typescript-eslint/stylistic-type-checked`).
2. Tell the parser how to find the TSConfig for each file, under `languageOptions.parserOptions` (flat) or `parserOptions` (legacy).

The page's recommended option is `parserOptions.projectService: true`. That asks TypeScript's type-checking service for each file's types. The legacy sample also sets `parserOptions.tsconfigRootDir` to the config file's directory (`__dirname` in the sample) so the parser knows the project root as an absolute path.

An older alternative is `parserOptions.project`. The page calls `projectService` the recommended option and `project` an older option that can still be used. It links the parser docs for both. Those docs were not ingested, so this summary does not add settings beyond the names.

`recommendedTypeChecked` (legacy: `plugin:@typescript-eslint/recommended-type-checked`) is the shared config of recommended rules that also need type information.

If `strict` and/or `stylistic` were enabled earlier, the prose says to replace them with `strictTypeChecked` and `stylisticTypeChecked` (legacy: `strict-type-checked` and `stylistic-type-checked`) so their type-checked rules are included. The sample beside that sentence extends the non-type-checked presets and the type-checked presets together. This summary does not treat the sample as a second normative recipe. The sentence that states the requirement is the "replace" sentence.

The ESLint config file itself may start failing to parse with an error about type information. The page points at a TSConfig-inclusion FAQ. That FAQ was not read. Do not invent the include fix.

After this setup, the same lint command may report new rules that use type information.

### One rule without a type-checked preset

A single type-checked rule can be enabled without switching the shared config to a type-checked preset. The files it runs on still need `parserOptions` set. The page's example keeps `recommended` and sets `@typescript-eslint/no-floating-promises` to `'error'`. That severity is the example's choice for that one rule. It is not a table of preset severities.

### Cost

Typed linting asks TypeScript to build the project before ESLint can lint. The page says small projects take a negligible amount of time (a few seconds or less) and large projects can take longer. It says most users accept that because the rules are worth it, and that IDE plugins usually avoid the full penalty through caching, so a full lint is often only before a push or in CI. The page strongly recommends type-aware linting and says the cost note is there so the choice is informed. It links a performance troubleshooting page that was not ingested.

## Names the page actually uses

typed linting, type information, `parserOptions`, `languageOptions.parserOptions`, `projectService`, `project`, `tsconfigRootDir`, `recommended`, `recommendedTypeChecked`, `recommended-type-checked`, `strict`, `strictTypeChecked`, `strict-type-checked`, `stylistic`, `stylisticTypeChecked`, `stylistic-type-checked`, `@typescript-eslint/no-floating-promises`.

## What this source does not say

- It does not list every type-aware rule or any severity except the one example that sets `no-floating-promises` to `'error'`.
- It does not say `projectService: true` replaces a correct `tsconfig.json`, and it does not name `include` patterns. The inclusion failure is delegated to an unread FAQ.
- It does not say the lint preset `strict` is the compiler flag `strict`. Typed linting still depends on TypeScript being able to check the project. This page does not define the compiler flag.
- It does not mention Prettier, column width, Testing Library, Vitest, or Playwright.
- It does not say typed linting is free. The "few seconds or less" figure is the page's description of small projects, not a budget for large ones.
- Parser-option details beyond `projectService`, `project`, and `tsconfigRootDir` were not on this page's own prose.

## Conflicts

- The shared-configs page is the catalog of preset names and stability. This page is how those presets gain type information. Use both. Do not invent severities from either page's samples.
- Compiler `strict` is not `tseslint.configs.strict` and not `strictTypeChecked`.
- Google style does not specify these parser options. Nothing on this page overrides the handbook or the `strict` flag page.
- The prose says "replace" `strict` / `stylistic` with the type-checked presets. The adjacent sample extends both. Prefer the prose when deciding what the page requires, and do not copy the sample as the only legal config.

## Source

typescript-eslint, "Linting with Type Information," https://typescript-eslint.io/getting-started/typed-linting/, captured 2026-12-03. License: MIT, https://github.com/typescript-eslint/typescript-eslint/blob/main/LICENSE.
