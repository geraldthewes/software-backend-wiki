# eslint-plugin-react-hooks

> Captured: 2026-12-03 from https://raw.githubusercontent.com/facebook/react/main/packages/eslint-plugin-react-hooks/README.md
> React repository (`facebook/react`), package `eslint-plugin-react-hooks`. No publication date in the README. The README's last line states the license as MIT. The package path `packages/eslint-plugin-react-hooks/LICENSE` returned 404. The repository root LICENSE is the MIT License, copyright Meta Platforms, Inc. and affiliates: https://github.com/facebook/react/blob/main/LICENSE. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-react-frontend/eslint-plugin-react-hooks.md` from this summary.

The GitHub blob URL was not used. The raw README URL above returned the full file. The README is short: install, two config styles, a custom rule list, one option, and a pointer to the Rules of Hooks page. It does not define what each rule checks.

## What this source is

The official ESLint plugin for React. The opening sentence says it enforces the Rules of React and other best practices. The "Rules of React" link on that line goes to `https://react.dev/reference/eslint-plugin-react-hooks`, which was not fetched. The valid-and-invalid section tells you to read the Rules of Hooks page instead of embedding examples. This README is the enforcer's setup guide. It is not the definition of the rules.

## Rules, grouped and paraphrased

### Install

ESLint is assumed to be installed already. The package is a dev dependency (`eslint-plugin-react-hooks`), via npm or yarn.

### Recommended configs

Flat config (ESLint 9 style, `eslint.config.js` or `.ts`): the recommended preset is `reactHooks.configs.flat.recommended`, passed through `defineConfig` imported from `eslint/config` in the README's snippet. A second preset, `reactHooks.configs.flat['recommended-latest']`, is described as bleeding-edge experimental compiler rules.

Legacy config (ESLint below 9, `.eslintrc`): extend `plugin:react-hooks/recommended` to enable all recommended rules.

The README strongly prefers the recommended presets over a hand-picked list, so new recommended rules arrive with later versions of the plugin. It does not itemize which rule ids are inside `recommended` versus `recommended-latest`. Do not guess that split from the custom list below.

### Rules named in the custom-config example

The custom section is an example of enabling rules one by one, for flat config and for legacy config. It is not documented as the contents of the recommended preset. Severities below are the ones in that example.

Core hooks rules:

- `react-hooks/rules-of-hooks` at error
- `react-hooks/exhaustive-deps` at warn

Rules the README groups under the comment "React Compiler rules":

- `react-hooks/config` at error
- `react-hooks/error-boundaries` at error
- `react-hooks/gating` at error
- `react-hooks/globals` at error
- `react-hooks/immutability` at error
- `react-hooks/preserve-manual-memoization` at error
- `react-hooks/purity` at error
- `react-hooks/refs` at error
- `react-hooks/set-state-in-effect` at error
- `react-hooks/set-state-in-render` at error
- `react-hooks/static-components` at error
- `react-hooks/unsupported-syntax` at warn
- `react-hooks/use-memo` at error
- `react-hooks/incompatible-library` at warn

The README does not say the React Compiler replaces ESLint, and it does not say these compiler rules are experimental except by attaching "experimental" to the `recommended-latest` preset. It does not explain any of those rule ids.

### exhaustive-deps option

`additionalHooks` takes a regex of custom Hook names whose dependency lists should be checked. The README says to use it very sparingly, if at all. It recommends that most custom Hooks not take a dependencies argument, and that they expose a higher-level API aimed at a use case instead.

### Where the rule is defined

The README does not restate the Rules of Hooks. It points at https://react.dev/reference/rules/rules-of-hooks for valid and invalid examples.

## Names the page uses

`eslint-plugin-react-hooks`, `recommended`, `recommended-latest`, `plugin:react-hooks/recommended`, `rules-of-hooks`, `exhaustive-deps`, `additionalHooks`, React Compiler rules (as a group label in the example).

## What this source does not say

It does not define the Rules of Hooks or the purity rules. It does not list which ids ship inside each preset. It does not mention Strict Mode. It does not say to turn rules off to get a build to pass. It does not discuss React Testing Library, stores, or styling. It does not mention `dangerouslySetInnerHTML` or authorization.

## Conflicts noticed

The Rules of React pages are the definition; this plugin reports violations. A compiler rule such as `set-state-in-render` or `set-state-in-effect` is not explained here. The effects lesson allows a narrow setState-during-render pattern and forbids setting state from an Effect to derive data. If a compiler lint disagrees with a written react.dev page, the overview should follow the react.dev page for what React does, and treat the lint as an enforcer whose exact check is not specified in this README. Do not invent a meaning for an unexplained rule id that overrides those pages.

## Source citation

- README (the URL that returned the body): https://raw.githubusercontent.com/facebook/react/main/packages/eslint-plugin-react-hooks/README.md, captured 2026-12-03.
- The blob URL named in the ingest task was not fetched: https://github.com/react/react/blob/main/packages/eslint-plugin-react-hooks/README.md
- License line in the README: MIT. Repository root text: https://github.com/facebook/react/blob/main/LICENSE
