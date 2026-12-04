# eslint-plugin-react-hooks (Tier 3)

> **Tier 3** | Source: `eslint-plugin-react-hooks` README (facebook/react) | Authority: working

## Summary

`eslint-plugin-react-hooks` is the ESLint enforcer for the Rules of React, plus other checks the README labels as React Compiler rules. The Rules of React pages define the rules. This README tells you how to turn the plugin on and which rule ids exist in its custom-config example. It does not define what each compiler rule checks. The recommended presets are the default. `recommended-latest` is the bleeding-edge experimental compiler preset. The README does not list which ids belong to which preset.

This page is Tier 3. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction if they conflict. `wiki/tier1-sources/owasp/a03-injection.md` wins on untrusted HTML (`dangerouslySetInnerHTML` is not a waiver). Hiding UI is not authorization; `wiki/tier1-sources/owasp/a01-broken-access-control.md` wins. If a compiler lint and a react.dev behavior page disagree, follow the react.dev page for what React does. Do not invent a meaning for an unexplained rule id that overrides the Rules of Hooks or the effects lesson.

## Key Concepts

Install `eslint-plugin-react-hooks` as a dev dependency. ESLint itself is assumed.

| Config | What the README says to enable |
| --- | --- |
| Flat (`eslint.config.js` or `.ts`) | `reactHooks.configs.flat.recommended` |
| Flat, experimental | `reactHooks.configs.flat['recommended-latest']`, called bleeding-edge experimental compiler rules |
| Legacy (ESLint below 9) | `extends: ["plugin:react-hooks/recommended"]` |

Prefer those presets so later recommended rules turn on with the package. A hand-written rules map is for when you need a specific subset. The README urges you not to do that by default.

Ids and severities in the custom-config example, not documented as the body of either preset:

- Core: `react-hooks/rules-of-hooks` at error, `react-hooks/exhaustive-deps` at warn.
- Grouped in the README under "React Compiler rules": `config`, `error-boundaries`, `gating`, `globals`, `immutability`, `preserve-manual-memoization`, `purity`, `refs`, `set-state-in-effect`, `set-state-in-render`, `static-components` at error; `unsupported-syntax` and `incompatible-library` at warn; `use-memo` at error. All of those ids are prefixed `react-hooks/`.

`exhaustive-deps` accepts `additionalHooks`, a regex of custom Hook names whose dependency arrays should be checked. Use it very sparingly, if at all. The README wants most custom Hooks to avoid a dependencies argument and to offer a higher-level API instead.

Valid and invalid Hook calls are not in the README. It points at the Rules of Hooks page. The opening "Rules of React" link targets `https://react.dev/reference/eslint-plugin-react-hooks`, which was not fetched. The React rules pages remain the definition used by this wiki.

The README does not say the React Compiler replaces ESLint. It ships compiler-oriented rules beside the two core Hook rules. It does not explain `set-state-in-render` or `set-state-in-effect`. The effects lesson allows one narrow setState during render and forbids Effects that only derive state. Do not "fix" that lesson by guessing the lint. Do not disable `rules-of-hooks` to silence a conditional call.

The README is short. It has no per-rule specification.

## Agent Guidance

### Do

- Enable the flat `recommended` preset on ESLint 9, or `plugin:react-hooks/recommended` on older ESLint.
- Use `recommended-latest` only when you intend to take experimental compiler rules.
- Fix `rules-of-hooks` violations by moving the call to the top level of a component or custom Hook. The definition of that rule is the Rules of Hooks page.
- Treat `exhaustive-deps` warnings as a prompt to fix the dependency list or to stop lying about dependencies. Do not add a custom Hook to `additionalHooks` unless that Hook really has a dependency list and there is no higher-level API.
- Keep the plugin as a check in the same places Strict Mode is on, which is what the Rules of React page asks for.

### Do Not

- Do not treat this README as a second definition of the Rules of Hooks.
- Do not assume every id in the custom example is already part of `recommended`. The README does not say that.
- Do not turn a rule off to preserve an illegal Hook call.
- Do not require the React Compiler, or claim ESLint is obsolete, from this README.
- Do not interpret an unexplained compiler rule in a way that contradicts the effects page or the purity pages. Ask, or read the rule's own docs, before changing behavior those pages specify.
- Do not treat a clean lint run as a security review.

## Checklist

- [ ] The recommended preset is on (flat or legacy to match the ESLint major)
- [ ] `recommended-latest` is a conscious choice, not an accident
- [ ] `rules-of-hooks` is error, and violations are fixed in the source
- [ ] `exhaustive-deps` is not silenced with a false dependency list
- [ ] `additionalHooks` is absent unless a custom Hook truly takes dependencies
- [ ] No compiler-rule workaround contradicts the Rules of React or the effects lesson

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/owasp/a03-injection.md
- wiki/tier1-sources/owasp/a01-broken-access-control.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-frontend-testing/overview.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/typescript-react-frontend/rules-of-react.md
- wiki/tier3-working/typescript-react-frontend/you-might-not-need-an-effect.md
- wiki/tier3-working/typescript-react-frontend/strict-mode.md

## Source

README of `eslint-plugin-react-hooks`, captured 2026-12-03 from https://raw.githubusercontent.com/facebook/react/main/packages/eslint-plugin-react-hooks/README.md (the raw URL returned the body; the GitHub blob URL was not used). The README states MIT. Repository root license: https://github.com/facebook/react/blob/main/LICENSE. A package-local LICENSE file was not found (404). Structured summary: `references/typescript-react-frontend/eslint-plugin-react-hooks.md`.
