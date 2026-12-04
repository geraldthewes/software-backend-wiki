# WCAG 2.2 Quick Reference (Tier 3)

> **Tier 3** | Source: W3C WAI, How to Meet WCAG (Quick Reference) | Authority: working

## Summary

The quick reference is a filterable map of WCAG success criteria, Understanding links, and techniques. It is not the conformance definition. The WCAG 2.2 Recommendation (https://www.w3.org/TR/WCAG22/) wins on conformance. This page does not reproduce the Recommendation.

Use the quick reference to find a criterion's number, short name, and level, and to see that the view can be filtered by level A, AA, and AAA. Do not copy a technique out of it and treat the technique as the only passing implementation. The sufficient-technique panels say other techniques may also be sufficient. Do not invent a conformance level for a product. If the product has not adopted AA, do not write "always meet AA".

The captured markup lists 87 criterion headings (32 A, 24 AA, 31 AAA). 4.1.1 Parsing is Level A in that list and is marked for WCAG 2.0 and 2.1 only, not 2.2. Notes on that article say HTML and XML should be treated as already satisfying it, and that it no longer has a practical effect. Do not file 2.2 bugs against 4.1.1. The full number, name, and level table is in the reference summary. This page groups the same criteria into work an agent actually does.

## Key Concepts

### How the tool is organized

Four principles: Perceivable, Operable, Understandable, Robust. Thirteen guidelines sit under them (1.1 through 1.4, 2.1 through 2.5, 3.1 through 3.3, 4.1). Each success criterion has a level and an Understanding link. Techniques, when opened, are sufficient, advisory, or failures. Filters cover WCAG version (2.2, 2.1, 2.0, or only the criteria added in one version), audience and topic tags, levels A, AA, and AAA, technique type, and technology (HTML, CSS, ARIA, client-side script, server-side script, SMIL, PDF).

Seventeen criteria are marked added in 2.1. Nine are marked added in 2.2: 2.4.11 Focus Not Obscured (Minimum) AA, 2.4.12 Focus Not Obscured (Enhanced) AAA, 2.4.13 Focus Appearance AAA, 2.5.7 Dragging Movements AA, 2.5.8 Target Size (Minimum) AA, 3.2.6 Consistent Help A, 3.3.7 Redundant Entry A, 3.3.8 Accessible Authentication (Minimum) AA, 3.3.9 Accessible Authentication (Enhanced) AAA.

### Agent actions

Apply a row only when the product's target level includes that criterion. A higher chosen level includes the lower levels. AAA criteria are not the default.

**Text alternatives.** Name non-text content that carries information (1.1.1). Captions, audio description, and transcripts follow the media type and whether it is live (1.2.1–1.2.5 at A or AA; 1.2.6–1.2.9 at AAA). Prefer real text over text baked into an image (1.4.5 AA, 1.4.9 AAA).

**Keyboard.** Everything operable is reachable and operable by keyboard (2.1.1). Focus is not trapped except inside a component the person can leave (2.1.2). Character-key shortcuts can be turned off or remapped (2.1.4). A path with no keyboard exception is AAA (2.1.3).

**Focus.** Order follows the meaning of the page (2.4.3). The indicator is visible (2.4.7) and not covered (2.4.11 AA; the stricter 2.4.12 and the appearance criterion 2.4.13 are AAA). Content that appears on hover or focus can be dismissed, hovered, and persisted (1.4.13). A skip mechanism exists for repeated blocks (2.4.1). The page has a title (2.4.2).

**Contrast and color.** Color is not the only signal (1.4.1). Text contrast and non-text contrast are separate criteria (1.4.3 AA, 1.4.6 AAA, 1.4.11 AA). Do not take a ratio from a tutorial when the product's target level differs. Look up the criterion.

**Forms and errors.** Labels or instructions (3.3.2), errors identified in text (3.3.1), suggestions where the level includes them (3.3.3), and extra checks for legal or financial actions (3.3.4). Do not make people re-enter data the system already has (3.3.7). Authentication must not rely on a cognitive test alone at the level the product chose (3.3.8 AA, 3.3.9 AAA). Identify the purpose of common inputs when the level includes 1.3.5.

**Name, role, and value.** Controls expose name, role, and value (4.1.2). The accessible name contains the visible label (2.5.3). Status messages can be announced without moving focus (4.1.3). Link purpose is clear in context (2.4.4); clear from the link text alone is AAA (2.4.9). Headings and labels describe their topic (2.4.6).

**Motion and time.** Provide pause, stop, or hide for non-essential motion (2.2.2). Do not flash past the threshold (2.3.1; the stricter 2.3.2 and interaction animation 2.3.3 are AAA). Motion actuation has a non-motion alternative (2.5.4). Timing can be extended (2.2.1).

**Target size and dragging.** The minimum target size and an alternative to dragging are AA criteria added in 2.2 (2.5.8, 2.5.7). The enhanced target size is AAA (2.5.5).

**Language.** Set the page language (3.1.1). Mark a passage in another language when the level includes 3.1.2. Unusual words, abbreviations, reading level, and pronunciation are AAA (3.1.3–3.1.6).

**Structure and predictability.** Information and relationships are in the markup, not only in the layout (1.3.1). Reading order matches the meaning (1.3.2). Instructions do not rely on shape or position alone (1.3.3). Focus and input do not change context by surprise (3.2.1, 3.2.2). Navigation and identification stay consistent (3.2.3, 3.2.4). Help, when offered, stays in the same relative place (3.2.6).

## Agent Guidance

### Do

- Look up the number, the short name, and the level in the quick reference or in the reference summary before claiming a failure.
- Filter the quick reference to the product's level. Record which level was in scope.
- Prefer the native HTML element that already provides the name, role, and keyboard behavior. Open the APG only when the native element cannot express the widget.
- When a test looks for a control, query by role and accessible name. See `wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md`. Do not restate that page's query order here.
- Treat 4.1.2 Name, Role, Value and 4.1.3 Status Messages as the robust-principle criteria that still apply under 2.2. Leave 4.1.1 to 2.0 and 2.1 content.

### Do Not

- Do not paste techniques into a component and call the component conformant.
- Do not write "always meet AA" unless the product has adopted AA.
- Do not cite 4.1.1 against a WCAG 2.2 HTML page.
- Do not require a component library to satisfy a criterion.
- Do not override a native role with ARIA so the technique looks more like a quick-reference example.

## Checklist

- [ ] The product's target level is named, or it is explicit that no level has been chosen
- [ ] Each cited failure uses the quick reference's number, short name, and level
- [ ] 2.2 additions are not labeled as 2.1, and 4.1.1 is not labeled as 2.2
- [ ] Native HTML was considered before a custom widget
- [ ] Tests that look up controls use the accessible name, not a test id, unless the queries page allows the exception
- [ ] No technique text was copied into the change

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/swebok-v4/ka12-quality.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-react-frontend/webdev-accessibility.md
- wiki/tier3-working/typescript-react-frontend/aria-apg.md
- wiki/tier3-working/typescript-react-frontend/mdn-html-accessibility.md
- wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md
- wiki/tier3-working/checklists/pre-commit.md

## Source

Structured summary in `references/typescript-react-frontend/wcag-22.md`, captured 2026-12-03 from https://www.w3.org/WAI/WCAG22/quickref/. W3C WAI, status line updated 22 September 2025. Copyright © 2025 W3C; the page points at Permission to Use WAI Material. The Recommendation is https://www.w3.org/TR/WCAG22/. Summary only.
