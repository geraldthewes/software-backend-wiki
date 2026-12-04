# ARIA Authoring Practices Guide (APG)

> Captured: 2026-12-03 from https://www.w3.org/WAI/ARIA/apg/
> W3C Web Accessibility Initiative, ARIA Authoring Practices Guide. Fetched pages state Copyright © 2026 World Wide Web Consortium. Each fetched page links a "permissive license" (`rel="license"`) to https://www.w3.org/copyright/software-license/ with the title "W3C Software License", and also links [Permission to Use WAI Material](https://www.w3.org/WAI/about/using-wai-material/). The license text was not copied. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-react-frontend/aria-apg.md` from this summary.

The WCAG 2.2 Recommendation (https://www.w3.org/TR/WCAG22/) wins on conformance. The APG does not. This summary does not reproduce the Recommendation or APG pattern markup.

## What this source is

The APG home page describes a guide for applying the accessibility semantics in the Accessible Rich Internet Applications (ARIA) specification to common patterns and widgets. It points to three building blocks: design patterns and examples, landmark regions, and accessible names and descriptions, plus a broader practices section.

The introduction (read in full) says the APG is **not a normative standard**. WCAG and ARIA are W3C Recommendations with conformance models. The APG is an informative resource. It has no conformance model. Its task force aims to stay consistent with ARIA and related specifications, but that process is not the W3C Recommendation track. Some guidance, especially which keys move focus inside a widget, is convention from operating systems rather than a line in ARIA. The introduction says those conventions are widely established and should usually be treated as requirements, and that optional guidance is marked optional. It also notes that some keyboard models still lack enough macOS-specific guidance.

The same introduction says the APG is **not a UI design system** and does not ship production-ready code. Examples are for learning. Styles and behaviors are sometimes intentionally inconsistent across examples. They are not a catalog of every valid interface. Deviating is allowed if the result stays consistent with APG practices, meets the ARIA specification, and follows or mimics keyboard conventions of a similar APG pattern or of a native operating-system widget.

Read Me First (read in full) states two principles:

1. A role is a promise. Putting `role="button"` on a generic element promises that the author also supplied the keyboard behavior expected of a button. Unlike native HTML controls, an ARIA role does not make the browser provide keyboard behavior or styling. A role without that behavior is compared to a control that does the wrong action.
2. ARIA can both cloak and enhance. It can add semantics assistive technologies need, and it can override the element's original semantics or its visible text. The dangerous cases called out are a table given `role="log"` (no longer a table) and a list given `role="navigation"` (the list is no longer a list, so the items are no longer in a list). An `aria-label` on a link replaces the link text for assistive technologies.

Read Me First also says to test assistive-technology interoperability before using guide code in production. Examples illustrate ARIA 1.2 as specified. They intentionally do not include workarounds for gaps in browser or assistive-technology support. JavaScript and CSS target recent Chrome, Firefox, and Safari at the time of writing. If an example fails in one combination, that is described as a browser or assistive-technology bug unless the working group missed an error. The guide does not say which examples work on mobile browsers or touch, and it says there is not yet one standardized touch-interaction approach. Some ARIA features are not supported in any mobile browser. More touch guidance is planned.

The home page, the about index, the practices index, and the pattern index were read. Pattern pages were not opened, and their markup is not in this summary.

## Rules an agent applies, paraphrased

### When a custom widget is justified

Prefer a native HTML element. Build a custom widget only when no native element expresses the control. If you do, the APG's conditions, paraphrased from Read Me First, the introduction, the keyboard practice, and the naming practice, are:

- **Role.** The role matches the behavior. Do not override a native role (a link is not a button; a table is not a log; a list is not a landmark).
- **Keyboard.** Every interactive element is operable from the keyboard. Browsers do not add that behavior for ARIA widgets. Tab and Shift+Tab move between components. Arrow keys and similar keys move inside a composite (radio group, tablist, menu, grid, tree). Only one element of a composite belongs in the tab sequence. Do not use `tabindex` to invent a visual order; the keyboard practice says authors are strongly advised not to. Inside a composite, either a roving tabindex (the current item is `0`, the others `-1`) or `aria-activedescendant` on a container that supports it. Roving tabindex has the benefit that the browser scrolls the focused element into view. Disabled HTML inputs leave the tab sequence; inside a composite, `aria-disabled="true"` can keep an item focusable so people can discover it. Shortcuts are extra. The feature must already be reachable without the shortcut.
- **Name.** Every control has an accessible name. Cardinal rules from the naming practice: heed the warnings and test the computed name; prefer visible text; prefer native techniques (`label`, `caption`, and similar) over ARIA; do not rely on `title` or `placeholder` as the name; keep names short and distinct. `aria-label` and `aria-labelledby` on roles that name themselves from their content hide that content from assistive technologies. Translate `aria-label` when the UI is translated.
- **State.** Expose pressed, expanded, selected, checked, disabled, and value states with the semantics of the role, and keep them updated. The practices index also points at range widgets (value and limits) and at grid and table properties (row and column counts and visibility). Those two practice pages were not read past the index blurbs.

No ARIA is better than bad ARIA. Test the widget with the browsers and assistive technologies the audience uses. Do not paste an APG example into production and call it done. Do not adopt a component library because this guide exists. The APG is not that library.

### Pattern index

The pattern index lists 30 patterns. The introduction says the library has more than 30 and ranges from buttons and popup menus to tree grids. Names below are the index titles. Descriptions on the index were not copied. Individual pattern pages, keyboard tables, and examples were not opened.

1. Accordion (Sections With Show/Hide Functionality)
2. Alert
3. Alert and Message Dialogs
4. Breadcrumb
5. Button
6. Carousel (Slide Show or Image Rotator)
7. Checkbox
8. Combobox
9. Dialog (Modal)
10. Disclosure (Show/Hide)
11. Feed
12. Grid (Interactive Tabular Data and Layout Containers)
13. Landmarks
14. Link
15. Listbox
16. Menu and Menubar
17. Menu Button
18. Meter
19. Radio Group
20. Slider
21. Slider (Multi-Thumb)
22. Spinbutton
23. Switch
24. Table
25. Tabs
26. Toolbar
27. Tooltip
28. Tree View
29. Treegrid
30. Window Splitter

### Practices index

Seven practice guides are listed:

- Landmark Regions
- Providing Accessible Names and Descriptions
- Developing a Keyboard Interface
- Grid and Table Properties
- Communicating Value and Limits for Range Widgets
- Structural Roles
- Hiding Semantics with the presentation Role

Landmark page, read for principles and the HTML mapping, not for each example: HTML sectioning elements create landmarks. The mapping on that page is `aside` to complementary; `footer` in the body context to contentinfo; `header` in the body context to banner; `main` to main; `nav` to navigation; `section` to region only when it has an accessible name from `aria-labelledby` or `aria-label`; `search` to search. The same table does not list `form`. The form landmark is a separate section of that page; its HTML technique was not transcribed.

Landmark design steps on that page: identify the perceivable regions; assign a landmark role that matches the content; `banner`, `main`, `complementary`, and `contentinfo` should be top level; do not wrap a modal's content in a landmark; if a role is used more than once, give each instance a unique accessible name, except when the instances are intentionally identical (the page's example is duplicate pagination). Do not put the role name inside the label ("Site" not "Site Navigation", because the role is already announced). A heading can label a region through `aria-labelledby`. Use an ARIA landmark role when the HTML element technique is not the one in use, not in addition to it.

The about index points at an introduction, ARIA basics, contributing, acknowledgements, change history, related specifications, assistive-technology support tables, and a coverage and quality report. Only the introduction was read. ARIA basics was not read.

## What this source does not say

- It does not say that using an APG pattern satisfies WCAG. WCAG conformance is the Recommendation's. The APG says it promotes techniques that can conform; it does not certify an implementation.
- It does not say ARIA is required for ordinary buttons, links, headings, or landmarks that HTML already expresses.
- It does not provide mobile or touch interaction models.
- It does not require any component library. It says it is not a design system.
- It does not document workarounds for assistive-technology bugs.
- The per-pattern keyboard tables, the naming-by-role table (the introduction says it covers more than 80 element types), and the name-calculation examples were not copied and should not be reconstructed from this summary.

## Child URLs actually read

- https://www.w3.org/WAI/ARIA/apg/
- https://www.w3.org/WAI/ARIA/apg/patterns/
- https://www.w3.org/WAI/ARIA/apg/practices/
- https://www.w3.org/WAI/ARIA/apg/about/
- https://www.w3.org/WAI/ARIA/apg/practices/read-me-first/
- https://www.w3.org/WAI/ARIA/apg/about/introduction/
- https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/ — headings and the navigation, focus-management, disabled-control, and shortcut-scope sections. Key-assignment tables and conflict lists were not transcribed.
- https://www.w3.org/WAI/ARIA/apg/practices/names-and-descriptions/ — cardinal rules and the names of the naming and describing techniques. The role-by-role table and calculation examples were not transcribed.
- https://www.w3.org/WAI/ARIA/apg/practices/landmark-regions/ — HTML mapping, design steps, and the start of the role sections. Per-role examples were not transcribed.

Fetched and not a content page: https://www.w3.org/WAI/ARIA/apg/about/read-me-first/ returned 404. The Read Me First page that exists is under `practices/`.

Not read: each pattern URL, grid and table properties, range widgets, structural roles, hiding semantics with `presentation`, ARIA basics, the example index, and assistive-technology support tables.

## Source citation

W3C Web Accessibility Initiative, ARIA Authoring Practices Guide, https://www.w3.org/WAI/ARIA/apg/, pages listed above, captured 2026-12-03. Copyright © 2026 W3C. License link on the fetched pages: W3C Software License, https://www.w3.org/copyright/software-license/, plus Permission to Use WAI Material.
