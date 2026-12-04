# MDN CSS and JavaScript Accessibility (Tier 3)

> **Tier 3** | Source: MDN, CSS and JavaScript accessibility best practices | Authority: working

## Summary

CSS and JavaScript can remove the accessibility that semantic HTML already provided: focus rings, expected shapes, contrast, and events that are not mouse-only. This chapter says to keep those cues and to use script to enhance a control that already works. The WCAG 2.2 Recommendation (https://www.w3.org/TR/WCAG22/) wins on conformance. This page does not reproduce the Recommendation and does not set a level. The chapter does not state its own contrast ratio; it points at a checker and at WCAG. It does not mention `prefers-reduced-motion`. Do not import that media feature from this page.

A component library is not required. Generating the whole document from JavaScript is called out as a problem, not as a pattern to follow.

## Key Concepts

### Presentation that still means the same thing

Headings, lists, emphasis, abbreviations, and links should still look like those things after styling. People who can see use the same outline that a screen reader builds from the elements. Keep a focus and hover change on links and form controls. Keep the pointer cursor on links. Do not delete the focus outline. A replacement indicator has to remain obvious; this chapter does not authorize `outline: none` with nothing in its place.

Do not encode a required field, an error, or a chart series by color alone. Add a marker, text, or pattern. Let text grow. A main column that clips or hides overflow when the user raises the font size is a failure of this chapter's layout advice. User stylesheets and high-contrast settings are in scope; author CSS does not win against them by using fixed pixels and `!important` on the text color.

`display: none` and `visibility: hidden` remove content from the accessibility tree. Use them when the content should be gone for everyone. Do not use them for a panel that screen-reader users still need. The chapter's tab example uses positioning so the inactive panel remains in the tree while source order stays sensible. It does not specify a visually-hidden utility class.

### Script

Prefer the HTML control. If script must add behavior, add it on top of a form, a button, or a video element that still has a non-script path when one is possible. Client-side validation is a convenience. The server still has to validate, because the client check can be skipped. Validate on submit rather than on every keystroke so a screen reader is not interrupted continuously. Put the error text where it can be found, and link each error to its field. The chapter's demo uses `role="alert"` on that box. That is one live-region choice, not a rule that every message is an alert.

`mouseover` and `mouseout` need `focus` and `blur` if keyboard users need the same information. `click` on a native button, link, or form control already covers Enter and a tap. `click` on a `div` that was only given `tabindex` does not. That gap is a reason to stop using the `div`.

The chapter says a complex `canvas` game may not be fully usable with a screen reader and still should be keyboard operable and high enough contrast for color-deficient users. Do not stretch that sentence to ordinary application UI, and do not use it to skip criteria that apply. The Recommendation wins.

## Agent Guidance

### Do

- Style `:focus`, `:hover`, and `:active` so the state is obvious without removing the browser outline unless the replacement is equally visible.
- Keep semantic elements recognizable after CSS.
- Pair pointer-only events with focus events when the content matters.
- Leave a server-side check in place behind client-side form validation.
- Assert UI tests by role and accessible name. See `wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md`.

### Do Not

- Do not set `outline: none` or `outline: 0` on focus without a visible replacement.
- Do not hide live content with `display: none` and expect it to be announced.
- Do not generate the page's structure as HTML strings when components can render elements.
- Do not require a component library.
- Do not treat this chapter as a WCAG level.

## Checklist

- [ ] Focus styles are visible on links, buttons, and fields
- [ ] Color is not the only indicator of state or of a required field
- [ ] Text can grow without the content being clipped
- [ ] `display: none` is reserved for content that should be hidden from everyone
- [ ] Mouse-only handlers have a keyboard path
- [ ] Custom controls are native elements, or the exception is documented
- [ ] Client validation is not the only validation
- [ ] Tests use role and accessible name

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/swebok-v4/ka12-quality.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-react-frontend/mdn-html-accessibility.md
- wiki/tier3-working/typescript-react-frontend/webdev-accessibility.md
- wiki/tier3-working/typescript-react-frontend/wcag-22.md
- wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md
- wiki/tier3-working/checklists/pre-commit.md

## Source

Structured summary in `references/typescript-react-frontend/mdn-css-javascript-accessibility.md`, captured 2026-12-03 from https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/CSS_and_JavaScript. Mozilla contributors, ©1998–2026. CC-BY-SA 2.5 or later, as stated on MDN's attribution page. Summary only. The WCAG 2.2 Recommendation (https://www.w3.org/TR/WCAG22/) wins on conformance.
