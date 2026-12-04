# MDN — HTML: A good basis for accessibility

> Captured: 2026-12-03 from https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML
> Mozilla contributors, MDN Learn Web Development. The published page footer says portions of the content are ©1998–2026 by individual mozilla.org contributors and that the content is available under a Creative Commons license, linking to https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Attrib_copyright_license. That page states the content is available under Creative Commons Attribution-ShareAlike (CC-BY-SA) v2.5 or any later version, with attribution to the document and to "Mozilla Contributors", unless otherwise indicated. No single author is named on the article. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-react-frontend/mdn-html-accessibility.md` from this summary.

The article body was read from the MDN content source that corresponds to this slug (`files/en-us/learn_web_development/core/accessibility/html/index.md` on the mdn/content default branch) and checked against the published HTML page, which carries the same title and the Creative Commons footer. Code listings, screenshots, and the embedded video were not copied. The video was not watched.

## What this source is

A chapter in MDN's Learn Web Development accessibility module. It argues that a large share of accessibility comes from using the HTML element that matches the purpose, because the browser already exposes keyboard behavior, roles, and names. It assumes the reader knows HTML, CSS, and the basic idea of accessibility. The stated outcomes are semantic elements, text alternatives, link text, form labels, table headers, plain language, keyboard access, and source order.

The WCAG 2.2 Recommendation (https://www.w3.org/TR/WCAG22/) wins on conformance. This page is a tutorial. Where it states a contrast ratio, that statement is the tutorial's, not a substitute for the Recommendation.

## Rules an agent applies, paraphrased

### Semantics before widgets

Use the element whose built-in behavior matches the control. A `button` is in the tab order and activates with Enter or Space. A `div` that only looks like a button is not. Rebuilding that behavior means a tabindex, a button role, and key handling, and the page says that reconstruction is still the wrong default. The same point covers links versus fake links, and form controls versus generic containers. Semantic markup is also described as easier to style and script, and as more useful to search engines than keywords buried in non-semantic containers. Partial improvement is still worth doing when a framework or third-party snippet cannot be replaced.

### Structure, language, and source order

Headings, paragraphs, and lists are how a screen reader builds a table of contents and moves by heading. Text sized and broken with `span` and `br` is one undifferentiated block. Use sectioning elements (`header`, `nav`, `main`, `article`, `aside`, `footer`) so the page has regions. Source order should make sense when read straight through; CSS may reposition the visual layout afterward, but it should not be the only order.

Write plain language. Avoid jargon, slang, and characters that read poorly aloud. The page suggests writing ranges with "to" rather than a dash, expanding abbreviations such as month names, and expanding an acronym at least once, then marking it with `abbr`.

### Keyboard

Native links, buttons, and form controls are in the tab order and show a browser focus style. Enter or Return activates a focused link or button. A `select` is operated with the arrow keys. Positive `tabindex` values reorder the tab sequence and are described as almost always harmful. `tabindex="0"` puts an otherwise non-tabbable element into source order. `tabindex="-1"` allows script or a fragment to focus an element without putting it in the tab order. Developer tools can show the tabbing order.

### Names: links, labels, tables, images

Link and button text should make sense in a list of controls, not only inside the sentence. "Click here" fails that test. The link text the page prefers names the destination.

A form control needs a `label` tied to it (the page shows `for` matching the input `id`). Placeholder or adjacent text that is not a label is not enough; a screen reader may announce only a generic text field. A properly associated label also enlarges the hit target because activating the label activates the control.

Data tables need `th` (and `scope` when the header is for a row or a column) so cells have a relationship. `caption` is the preferred summary because sighted readers can see it too. The page says `caption` and the `summary` attribute do similar jobs and that both are unnecessary.

Images need a text alternative that matches what the image conveys in that context, not a file name and not a personal aside the picture does not show. Do not put the only copy of a sentence inside an image. Decorative images use an empty `alt`, or are CSS backgrounds. Omitting `alt` is not the same as an empty `alt`: the page says many screen readers then announce the URL. `role="presentation"` is mentioned as another way to suppress the alternative. Extra context belongs in nearby text, a `title` (which many screen readers speak in addition to `alt`, and which browsers show as a tooltip), or a paragraph referenced with `aria-labelledby` when one description must name several images. `figure` and `figcaption` group a figure with a visible caption; the page says screen-reader association is mixed, so `aria-describedby` or `aria-labelledby` can create the association, and that the elements are still useful for layout.

### Links that are not buttons, and skip links

An `a` with `href="#"` or a `javascript:` URL, wired with `onclick`, is the wrong control for an action. It breaks open-in-new-tab, drag, bookmark, and no-JavaScript behavior, and it exposes the wrong role. Use `button` for actions and `a` with a real URL for navigation.

`target="_blank"` and links to a non-HTML file should say so in the link text (a new window, or the file type). An icon that carries that warning needs its own text alternative.

A skip link is an anchor near the start of `body` that points at the main content so keyboard and switch users can pass repeated navigation.

Color alone must not be the only difference between a link and the surrounding text. The page states contrast figures for link color: text versus background at 4.5:1, and 3:1 between link text and surrounding text and between default, visited, and focus or active states. Those figures are the tutorial's. Do not treat them as this wiki's conformance level. The Recommendation wins.

Interactive targets that sit against each other need space, because a miss is easy with a tremor. The page points at CSS margin as one way to create that space. It does not state a target-size success criterion.

## What this source does not say

- It does not require a component library or a design system.
- It does not say ARIA is the first tool. The button role appears only as the repair for markup the author cannot change.
- It does not set a product conformance level. The contrast ratios above are not an instruction to "always meet AA".
- It does not cover multimedia beyond images. It points at a later multimedia chapter, which was not read.
- It does not cover CSS focus removal, live regions, or reduced motion. Those are the companion CSS and JavaScript chapter.
- The embedded YouTube video and the linked demo pages were not read.

## Child URLs actually read

- https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML (published HTML)
- The matching MDN content source markdown for that slug
- https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Attrib_copyright_license (license statement only)

Linked demos, the YouTube embed, and the "next" WAI-ARIA chapter were not read.

## Source citation

Mozilla contributors, "HTML: A good basis for accessibility", MDN, https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML, captured 2026-12-03. License: CC-BY-SA 2.5 or later, as stated on the MDN attribution page linked from the article footer.
