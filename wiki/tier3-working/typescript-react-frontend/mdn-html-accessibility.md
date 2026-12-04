# MDN HTML Accessibility (Tier 3)

> **Tier 3** | Source: MDN, HTML: A good basis for accessibility | Authority: working

## Summary

MDN's chapter argues that the right HTML element is the accessibility implementation. Buttons, links, labels, headings, lists, tables, and image alternatives come with behavior and names. Recreating them on a `div` throws that away. The WCAG 2.2 Recommendation (https://www.w3.org/TR/WCAG22/) wins on conformance. This chapter does not reproduce it and does not set a conformance level. A contrast ratio stated for links is the tutorial's figure, not a rule that every product meets AA.

In React or another component tree the same rule holds: the DOM that is rendered should contain the native element. A component library is not required.

## Key Concepts

### Elements that already work

A `button` is in the tab order and runs on Enter or Space. A link with a real `href` navigates. A `select` opens with the keyboard. A `label` whose `for` matches the input `id` names the field and enlarges the hit target. Headings, paragraphs, and lists become a screen-reader outline. `header`, `nav`, `main`, `article`, `aside`, and `footer` mark regions. Source order is the order read aloud; CSS can move pixels after that, not instead of it.

Positive `tabindex` reorders the tab sequence and is treated as almost always a bug. `tabindex="0"` is for the rare control that cannot be a native element. `tabindex="-1"` is for programmatic focus, not for the tab ring.

### Names people encounter out of context

Link and button text must make sense in a list of controls. "Click here" does not. An image `alt` says what that image contributes here, and it is empty when the image is decoration. Missing `alt` is not empty `alt`; the file name or URL is often announced. Do not put the only copy of a sentence in a picture. Extra description can sit in a `figcaption` or in text referenced from the image. Tables use `th` and, when a header is ambiguous, `scope`. Prefer `caption` over a summary that only some tools see.

Actions are `button`. Navigation is `a` with a URL. `href="#"` plus an click handler is the anti-pattern. If a link opens a new window or a file, say so in the link text. A skip link at the start of the body jumps past repeated navigation.

Color cannot be the only thing that shows a link. The chapter states 4.5:1 against the background and 3:1 against surrounding text and between link states. Check the product's target level against 1.4.3 and 1.4.1 before treating those ratios as the gate. Space out adjacent hit targets; this chapter does not define the WCAG target-size criterion.

Write in plain language. Expand an acronym once and mark it with `abbr`. Keep the reading order meaningful.

## Agent Guidance

### Do

- Render `<button>`, `<a href>`, `<label>`, headings, lists, and landmarks as those elements in the component output.
- Give every informative image an `alt` that matches its job. Use `alt=""` for decoration.
- Keep heading levels in document order. Change the size in CSS.
- Put a skip link as the first focusable control on pages that repeat navigation.
- Find elements in tests by role and accessible name. See `wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md`.

### Do Not

- Do not rebuild a button as a `div`, even with `role="button"` and `tabindex="0"`, when a `button` will do.
- Do not use a positive tabindex.
- Do not remove the focus outline in CSS. That failure mode is the companion CSS chapter.
- Do not require a component library to get native semantics.
- Do not promote this chapter's link-contrast ratios to "always AA".

## Checklist

- [ ] Interactive controls are native elements unless a written exception says why
- [ ] Every `img` has an `alt` that is either useful or empty
- [ ] Inputs have a visible, associated label
- [ ] Headings do not skip levels to pick a font size
- [ ] Links describe their destination and do not say only "click here"
- [ ] Source order matches the intended reading order
- [ ] A skip link exists where navigation repeats
- [ ] Tests query by role and accessible name

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/swebok-v4/ka12-quality.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-react-frontend/mdn-css-javascript-accessibility.md
- wiki/tier3-working/typescript-react-frontend/wcag-22.md
- wiki/tier3-working/typescript-react-frontend/aria-apg.md
- wiki/tier3-working/typescript-frontend-testing/testing-library-queries.md
- wiki/tier3-working/checklists/pre-commit.md

## Source

Structured summary in `references/typescript-react-frontend/mdn-html-accessibility.md`, captured 2026-12-03 from https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML. Mozilla contributors, ©1998–2026. CC-BY-SA 2.5 or later, as stated on MDN's attribution page. Summary only. The WCAG 2.2 Recommendation (https://www.w3.org/TR/WCAG22/) wins on conformance.
