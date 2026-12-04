# MDN — CSS and JavaScript accessibility best practices

> Captured: 2026-12-03 from https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/CSS_and_JavaScript
> Mozilla contributors, MDN Learn Web Development. The published page footer says portions of the content are ©1998–2026 by individual mozilla.org contributors and that the content is available under a Creative Commons license, linking to https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Attrib_copyright_license. That page states Creative Commons Attribution-ShareAlike (CC-BY-SA) v2.5 or any later version, with attribution to the document and to "Mozilla Contributors", unless otherwise indicated. No single author is named on the article. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-react-frontend/mdn-css-javascript-accessibility.md` from this summary.

The article body was read from the MDN content source for this slug and checked against the published HTML page (same title, Creative Commons footer). Code listings were not copied.

## What this source is

The next chapter after the HTML accessibility chapter. CSS and JavaScript do not replace semantic HTML. Used carelessly they remove the cues HTML provided: focus, expected shapes, readable contrast, and device-independent events. Stated outcomes: text size and layout, contrast, `:focus` and `:hover`, restrained animation with a way to turn it off, hiding content without hiding it from assistive technologies, not building the whole UI in JavaScript, and events that are not mouse-only.

The WCAG 2.2 Recommendation (https://www.w3.org/TR/WCAG22/) wins on conformance. This is a tutorial.

## Rules an agent applies, paraphrased

### CSS must not restyle the meaning away

Any element can be painted to look like any other. That does not make it that element. Headings have to look like headings as well as being heading elements, or sighted readers lose the outline that screen-reader users get from the markup. Lists should look like lists. Body text needs a readable size, line height, and letter spacing, and a foreground that contrasts with the background. The page points at an external contrast checker and at WCAG's contrast criteria. It does not quote a ratio of its own in this section. It does say not to use color as the only signal: a required field that is only red should also carry a marker such as an asterisk.

Emphasis (`em`, `strong`) should stay recognizably bold or italic. Abbreviations should keep the familiar dotted underline. Links should stay underlined or otherwise change on hover, visited, focus, and active, and should keep the pointer cursor and the focus outline. The page says both the cursor and the outline are accessibility cues for keyboard users. Form controls may be aligned and sized, but their focus and hover feedback must not be deleted. Table headers should stand out; zebra striping is offered as a way to follow rows. Those are presentation tips, not success criteria.

### Hiding content

`visibility: hidden` and `display: none` hide content from screen readers. Use them only when the content should be hidden from everyone. Absolute positioning, as in the page's tab example, can change what is on screen without removing the content from the accessibility tree, provided source order still makes sense. The page points at a WebAIM article on visually hidden content and does not itself specify a clip pattern. That article was not read.

### User styles

People override author CSS: larger text, high contrast, their own stylesheet or an extension. Layouts have to tolerate bigger text (scroll rather than clip or overflow off screen). Do not write CSS that only works at the author's font size.

### JavaScript

The page repeats the HTML chapter: right element, text alternatives, labels. It says there is no rule that every experience, including a complex WebGL game on a `canvas`, must be fully usable by every person, and that a canvas has no built-in text alternative. It still says those experiences should have keyboard controls and a contrast that color-deficient users can use. Do not use that paragraph to skip criteria that apply to ordinary application UI. The Recommendation wins for web content in its scope.

Do not generate the document's HTML and CSS from JavaScript when HTML and CSS can express them. Prefer a built-in control over a custom widget. Unobtrusive JavaScript, as this page uses the term, adds behavior on top of something that still works without the script when that is possible. The examples are client-side form checks (the server must still validate, because the client check can be turned off) and extra video controls plus a direct link, because the page says native video controls are not keyboard accessible in most browsers.

The form-validation sketch validates on submit, not on every keystroke, so the page does not chatter at a screen reader. Errors are links to the empty fields. The error container is early in the source and shown by positioning rather than `display` or `visibility`, and it uses `role="alert"`. The page says native `required` and length attributes were skipped in the demo because of old browser support. That historical note is not a reason to avoid the attributes now. The demo's server does not implement the server check; the prose still says a real form needs one.

### Events

`mouseover`, `mouseout`, and `dblclick` do not run for keyboard users. Pair them with `focus` and `blur` when the same information must be available from the keyboard. `click` on a native link, button, or form control also runs for Enter and for a tap. `click` does not do that for a non-focusable element that was only given `tabindex`. That case needs an explicit key handler, which is another reason not to build the control out of a `div`.

The page says it will add further JavaScript concerns later. Nothing beyond the mouse-event section was present.

## What this source does not say

- It does not require a component library.
- It does not specify `@media (prefers-reduced-motion)`, live-region politeness values, or a contrast ratio in its own CSS section. Reduced motion and numeric contrast in this wiki come from other captured sources, not from this chapter.
- It does not say `role="alert"` is always correct. It appears once, on the demo's error box.
- It does not waive WCAG for games. The canvas paragraph is the page's judgment about one kind of content, and it still asks for keyboard access and contrast.
- Linked demos and the WebAIM articles were not read.

## Child URLs actually read

- https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/CSS_and_JavaScript (published HTML)
- The matching MDN content source markdown for that slug
- https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Attrib_copyright_license (license statement only; also fetched for the HTML chapter)

Not read: the HTML chapter's demos, the form, table, tab, validation, and mouse-event live examples, or the following WAI-ARIA chapter.

## Source citation

Mozilla contributors, "CSS and JavaScript accessibility best practices", MDN, https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/CSS_and_JavaScript, captured 2026-12-03. License: CC-BY-SA 2.5 or later, as stated on the MDN attribution page linked from the article footer.
