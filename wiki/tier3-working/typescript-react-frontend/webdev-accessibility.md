# web.dev Learn Accessibility (Tier 3)

> **Tier 3** | Source: web.dev, Learn Accessibility | Authority: working

## Summary

Google's Learn Accessibility course is an introduction for people who build websites: why it matters, how WCAG is structured, HTML and ARIA, media, forms, design handoff, and a three-part test (automated, manual, assistive technology). It says it is not a complete reference. The WCAG 2.2 Recommendation (https://www.w3.org/TR/WCAG22/) wins on conformance. This page does not reproduce the Recommendation.

The course does not require Level AA. The measurement module says the standard and the level come from the product's context, and that the latest WCAG is the default suggestion when nothing else applies. The testing demo still uses WCAG 2.1 A and AA and says it has not been updated for 2.2. Do not promote that demo, or the course's contrast ratios, to a wiki-wide "always meet AA" rule. The course's count of 78 success criteria (30 A, 20 AA, 28 AAA) does not match the quick reference captured the same day. Use the quick reference for numbers, names, and levels.

A component library is not required. The patterns module lists libraries as things to evaluate and test, including with a screen reader, and says not to paste them.

Twenty-one modules were read, plus the course index. The quiz was not. Videos were not watched.

## Key Concepts

### What an agent takes from the course

**Native HTML before ARIA.** The five rules the ARIA module teaches: do not add ARIA when the element already has the semantics; do not add ARIA that contradicts the element; a custom control needs keyboard support and must not use a positive tabindex; do not hide a focusable element with `aria-hidden` or `presentation`; give every control an accessible name from its text, a label, or an image alternative. Landmarks come from `header`, `nav`, `main`, `footer`, and `aside`. Repeat a role only with a distinct accessible name. The course footnote that says `section` needs a "name attribute" means an accessible name, not the HTML `name` attribute.

**Focus and pages.** Tab order follows the DOM. Ignore the module note that says Tab moves "up the DOM". Never remove a focus outline without a visible replacement, and do not cover the indicator. The course's "Focus Appearance (Minimum)" label and its 3:1 sentence do not match the quick reference: 2.4.13 Focus Appearance is AAA, and 2.4.11 Focus Not Obscured (Minimum) is AA. A skip link is the first focusable control. Set `lang` on `html` and on passages in another language. Set `document.title` on every route, specific words first. After a client-side navigation, move focus on purpose.

**Images, color, type, motion, media.** Decorative images are empty `alt`, presentation, or a CSS background, not a missing `alt`. Informative and functional alternatives describe the purpose or the action. Complex images need a short name and a long description that is preferably visible. Do not use color alone. The course teaches 4.5:1 and 3:1 as the minimum contrast it has in mind; confirm the criterion and the product's level before gating a change on those ratios. Relative font sizes, no justified text, no text in images. Honor `prefers-reduced-motion` and `prefers-color-scheme`, and give people a way to stop non-essential motion. Flashing content is a seizure risk; the course points at a flash-analysis tool. Captions include non-speech audio and are not the same thing as subtitles. Which media alternative is required depends on the media type and the level. Do not use the glossary's aside that open captions are "sometimes called subtitles".

**Forms and script.** Native fields, visible labels, `autocomplete` where the purpose is known, groups in a `fieldset`, errors in text that name the field and how to fix it. Do not submit on focus. Do not build the page by assigning HTML strings. A live region has to exist before the text changes. `click` on a `button` is keyboard accessible; `click` on a `div` is not. Dialogs trap focus until dismiss and then restore it. That is the one trap that should exist.

**Tests.** Automated tools miss quality of alternatives, focus order, and meaning. Manual keyboard, zoom, and copy checks come next. A screen reader check looks for structure, names, and order. It does not make the tester a stand-in for disabled users. The course lists common reader and browser pairs (JAWS or NVDA with Chrome or Firefox, VoiceOver with Safari, TalkBack with Chrome). Query UI tests by role and accessible name; the order of queries is on `wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md`.

## Agent Guidance

### Do

- Render native elements in components. Add ARIA only for a widget HTML cannot express, and then implement keyboard, name, role, and state.
- Update the document title and a sensible focus target on client-side route changes.
- Write alternatives, labels, and errors as visible text.
- Include keyboard, zoom, and at least one screen-reader pass for UI that ships. State which WCAG version and level the pass used.
- Ask the overview page when this course disagrees with the quick reference or the APG.

### Do Not

- Do not adopt the course's 78-criterion tally.
- Do not relabel 2.4.13 or invent "Focus Appearance (Minimum)".
- Do not require AA because the Lighthouse demo used A and AA.
- Do not require Reach UI, Chakra, Material, or any other kit named in the patterns module.
- Do not hide focus rings, trap focus outside a dialog, or inject markup with HTML strings.
- Do not treat a disability simulator or a persona as a user test.

## Checklist

- [ ] Native element used, or the custom widget's keyboard, name, role, and state are implemented
- [ ] `lang` and a specific `document.title` are set
- [ ] Images have a purposeful or empty alternative
- [ ] Focus is visible and tab order follows the DOM
- [ ] Forms have visible labels and text errors
- [ ] Non-essential motion can be stopped and reduced-motion is honored
- [ ] Color is not the only signal
- [ ] The cited criterion number and level match the quick reference
- [ ] Tests use role and accessible name
- [ ] No course code sample was copied

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/owasp/a03-injection.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-react-frontend/wcag-22.md
- wiki/tier3-working/typescript-react-frontend/aria-apg.md
- wiki/tier3-working/typescript-react-frontend/mdn-html-accessibility.md
- wiki/tier3-working/typescript-react-frontend/mdn-css-javascript-accessibility.md
- wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md
- wiki/tier3-working/checklists/pre-commit.md

## Source

Structured summary in `references/typescript-react-frontend/webdev-accessibility.md`, captured 2026-12-03 from https://web.dev/learn/accessibility. Google, web.dev. Carie Fisher, with Alexandra Klepper, Rachel Andrew, and the module credits on the welcome page. Content under CC BY 4.0 and code samples under Apache 2.0, as stated on the course footer. Summary only. The WCAG 2.2 Recommendation (https://www.w3.org/TR/WCAG22/) wins on conformance.
