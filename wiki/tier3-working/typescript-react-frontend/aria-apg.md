# ARIA Authoring Practices Guide (Tier 3)

> **Tier 3** | Source: W3C WAI, ARIA Authoring Practices Guide | Authority: working

## Summary

The APG shows how to apply ARIA semantics to widgets: keyboard behavior, names, roles, and states. The introduction says it is informative. WCAG and the ARIA specification are the W3C Recommendations. The APG has no conformance model. The WCAG 2.2 Recommendation (https://www.w3.org/TR/WCAG22/) wins on conformance. This page does not reproduce the Recommendation or any pattern's markup.

Read Me First says no ARIA is better than bad ARIA. A role is a promise that the author implemented the keyboard behavior of that role. The browser will not add that behavior. ARIA can add semantics or it can hide the ones HTML already had, including the visible text of a link. Examples are teaching material, not a design system and not production code. They are not tested in this guide for mobile and touch. Test them with the browsers and assistive technologies you ship to before they reach production. The guide does not document assistive-technology workarounds on purpose.

Do not require a component library because a pattern exists here.

## Key Concepts

### When a custom widget is allowed

Use a native HTML element first. Build a custom widget only when no native element can express it. Then all four of these are the author's job:

| Piece | What the APG expects |
|-------|----------------------|
| Role | Matches the behavior. Does not replace a link, list, table, or heading that was already the right element. |
| Keyboard | Tab moves between components. Arrows move inside a composite. One tab stop per composite. No positive tabindex to fake order. |
| Name | Prefer visible text and native naming (`label`, `caption`, the control's own text). `title` and `placeholder` are fallbacks, not the design. |
| State | Pressed, expanded, selected, checked, disabled, and value stay in sync with what the person sees. |

Inside a composite, either move `tabindex="0"` to the current item or set `aria-activedescendant` on a container whose role allows it. Disabled items in a menu often stay focusable via `aria-disabled` so people can find them; a native disabled input leaves the tab order instead. Shortcuts are optional and must not be the only way to reach the function.

`aria-label` on a button, link, tab, or other role that names itself from its content replaces that content for assistive technologies. Do not use it to paper over visible text. Translate it when the interface is translated. Compute the name in the accessibility tree and confirm it.

### Landmarks

HTML sectioning elements already create landmarks: `aside`, a body-level `header` and `footer`, `main`, `nav`, a named `section` (region), and `search`. Give a repeated landmark its own name. Do not put the word "navigation" in the name of a navigation landmark. Do not wrap a dialog in an extra landmark. Add `role="banner"` only when you are not using the header technique, not in addition to it.

### Pattern names

The index lists 30 patterns. Open the pattern when you are building that widget. Do not reconstruct it from memory or from this page. Accordion, Alert, Alert and Message Dialogs, Breadcrumb, Button, Carousel, Checkbox, Combobox, Dialog (Modal), Disclosure, Feed, Grid, Landmarks, Link, Listbox, Menu and Menubar, Menu Button, Meter, Radio Group, Slider, Slider (Multi-Thumb), Spinbutton, Switch, Table, Tabs, Toolbar, Tooltip, Tree View, Treegrid, Window Splitter.

Practices that were indexed but not fully read: grid and table properties, range values and limits, structural roles, and hiding semantics with `presentation`. Do not invent those rules.

## Agent Guidance

### Do

- Reach for `button`, `a`, `input`, `select`, `textarea`, `details`, and the heading and landmark elements before any role.
- If a custom widget is unavoidable, implement keyboard, name, role, and state, then test with a screen reader in the browser pair the audience uses.
- Query tests by role and accessible name. The query order lives on `wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md`.
- Treat an APG example as a description of ARIA 1.2 behavior, then check current browser support. A failure may be the platform, which the guide will not paper over.

### Do Not

- Do not add a role that restates the native element (`ul` does not need `role="list"`; `button` does not need `role="button"`).
- Do not put `role="navigation"` on a `ul` and expect the list to survive.
- Do not ship a `div` with a role and no key handlers.
- Do not treat the APG, or any kit that copies it, as required.
- Do not claim WCAG conformance because a pattern name matches an APG page.

## Checklist

- [ ] A native element was rejected for a reason that is written down, or no custom role was added
- [ ] The role matches the keys the component implements
- [ ] The accessible name is visible text unless there is no visible text
- [ ] State attributes change when the UI changes
- [ ] Tab does not walk every item inside a composite that should use arrows
- [ ] Dialog focus stays inside until dismiss, then returns
- [ ] Tests use role and accessible name
- [ ] No APG sample markup was copied into the change

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/swebok-v4/ka12-quality.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-react-frontend/wcag-22.md
- wiki/tier3-working/typescript-react-frontend/mdn-html-accessibility.md
- wiki/tier3-working/typescript-react-frontend/webdev-accessibility.md
- wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md
- wiki/tier3-working/checklists/pre-commit.md

## Source

Structured summary in `references/typescript-react-frontend/aria-apg.md`, captured 2026-12-03 from https://www.w3.org/WAI/ARIA/apg/ and the introduction, Read Me First, pattern index, and the keyboard, naming, and landmark practices. Copyright © 2026 W3C. The pages link the W3C Software License and Permission to Use WAI Material. Summary only. The APG is not the WCAG 2.2 Recommendation (https://www.w3.org/TR/WCAG22/).
