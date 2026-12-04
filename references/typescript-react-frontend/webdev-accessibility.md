# web.dev Learn Accessibility

> Captured: 2026-12-03 from https://web.dev/learn/accessibility
> Google, web.dev. The welcome module names Carie Fisher as the author, with input and review from Alexandra Klepper and Rachel Andrew. Mark Steadman is credited on the JavaScript module. Aaron Forinton is thanked for publication support. The course index response `Last-Modified` was 1 December 2026. The welcome page footer states that page content is licensed under the Creative Commons Attribution 4.0 License and that code samples are licensed under the Apache 2.0 License, and it points at the Google Developers site policies. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-react-frontend/webdev-accessibility.md` from this summary.

Module text was read from each module's `text/markdown` alternate (`*.md.txt`). Embedded videos were not watched. CodePen embeds and code samples were not copied.

The WCAG 2.2 Recommendation (https://www.w3.org/TR/WCAG22/) wins on conformance. This course is not that Recommendation. Where the course states a count of success criteria, a contrast ratio, or a criterion name that disagrees with the quick reference captured the same day, the quick reference's number, short name, and level win, and the Recommendation wins on the requirement.

## What this source is

An evergreen course and reference for beginner and advanced web developers. The welcome module says it is not a complete reference: each section introduces a topic, links out to MDN, WCAG, and other web.dev material, and ends with a short assessment. It says some practices differ by disability, and that teams should listen to people with disabilities. The course index lists a quiz. The quiz was not taken.

The course does not require a component library. The patterns module treats libraries as candidates to test, not as a default.

## Rules an agent applies, paraphrased

### Course index

Order on https://web.dev/learn/accessibility (and `accessibility.md.txt`): welcome, why it matters, measurement, ARIA and HTML, content structure, the document, keyboard focus, JavaScript, images, color and contrast, animation and motion, typography, video and audio, forms, patterns and design systems, design and UX, automated testing, manual testing, assistive-technology testing, conclusion, glossary (marked optional), then a quiz.

### Welcome

Digital accessibility (a11y) means people with disabilities can use the site in a meaningful and equivalent way. Unfamiliar terms belong in the glossary. The course is a starting point, not the specification.

### Why it matters

Inaccessible interfaces block shopping, charts that use only color, and media without captions. The module asks for accessibility knowledge, accessible design and code, and more than one kind of test, across planning, design, and coding, with disabled people included.

Disability groups the module discusses, with the tools and failures it names: visual (screen readers, magnification, Braille; failures include no screen-reader support, no pinch-zoom, color-only charts, poor contrast); mobility (switches, eye tracking, speech; mouse-only controls); hearing (captions, transcripts, sign; audio without a transcript, video without synchronized captions); cognitive (busy pages, walls of text, justified text, tiny type); seizure and vestibular (autoplay, flashing, parallax, scroll-driven motion; OS settings that reduce animation); speech (voice-only interfaces fail people whose speech the recognizer rejects). Temporary, situational, and age-related limits, and people who are not fluent in the page language, are also named as beneficiaries. Capitalization notes: follow the person's own capitalization of Blind, Deaf, and Autistic.

Business and legal sections argue from market size and from lawsuits and public-sector rules. They are context. They are not a conformance level and not legal advice. The module points at the W3C policies list for laws.

### Measurement

An audit compares the product to a chosen standard. Which standard and level come from the industry, the product, the law, or the team's goal. If nothing else is required, the module says to follow the latest WCAG. One audit is a baseline, not a finish. Repeat it. WCAG is described as the usual conformance standard, aimed at designers and developers and also useful to content and management. ATAG and UAAG may apply to other roles. The module says the current Recommendation is WCAG 2.2 and that WCAG 3, as of May 2024, is an exploratory draft and not the standard to implement.

The module states its own counts: 30 Level A, 20 Level AA, 28 Level AAA, 78 in total, and it says a higher level includes the lower levels. Those counts do not match the WCAG 2.2 quick reference captured the same day (86 criteria marked for 2.2 if 4.1.1 is excluded, or 87 headings in the quick-reference HTML). Do not use 78, 30, 20, or 28 as the criterion count. Do not treat "follow the latest WCAG" as "always meet AA". The target level is the product's. Levels are cumulative when a level is chosen.

POUR, paraphrased from this module: perceivable means essential information is available to more than one sense (text alternatives, captions and transcripts, not color alone); operable means the interface does not demand an interaction the person cannot do (keyboard and touch, media controls, enough time); understandable means the words, the interactions, and the order make sense, including for keyboard and screen-reader users (plain language, predictable navigation, errors that say what to do next); robust means assistive technologies and future user agents can still reach the content (keyboard tests, more than one screen reader, reflow and orientation). The module says POUR is a way to see user needs, not a second checklist that replaces the success criteria.

### ARIA and HTML

ARIA is attributes, not a language. Roles, properties, and states are exposed through the accessibility tree, which the browser builds from the DOM. ARIA does not change appearance or behavior. The author has to supply keyboard behavior and styles. The module teaches the five rules from WAI's "Using ARIA" (that document was not fetched): do not use ARIA when HTML already has the semantics; do not add ARIA that fights the element; every interactive ARIA control needs keyboard support, with `tabindex="0"` only when a custom control must enter the tab order, and never a positive tabindex; do not put `role="presentation"` or `aria-hidden="true"` on something that must be focused, including a descendant button; every interactive element needs an accessible name from its content, an image alternative, or a label.

The module says the WebAIM Million found more detected errors on home pages that use ARIA, mostly from misuse. It says not to override a native role, not to repeat a role HTML already implies, and to watch side effects (its example is `summary` given `role="button"`). Chrome's accessibility tree is named as a way to inspect the result. The five-rules page and the HTML-ARIA specification were not read beyond what this module paraphrases.

### Content structure

Prefer semantic elements. Landmarks make regions navigable; the module recommends at least one landmark. It maps `header`, `aside`, `footer`, `nav`, `main`, `form`, and `section` to banner, complementary, contentinfo, navigation, main, form, and region. The footnote says `form` and `section` need a name to expose the landmark. The footnote's phrase is "the name attribute". That wording is the course's. An accessible name (`aria-label` or `aria-labelledby`, or a heading referenced as the label) is what the APG landmark page captured the same day actually requires for `section`. Do not add an HTML `name` attribute to a `section` because of this footnote. The module says to prefer the HTML element alone rather than duplicating the ARIA role, and to test if both are present.

Headings `h1` through `h6` in order, without skipping levels for the sake of a font size. Style headings with CSS classes, not by picking a deeper heading because it is smaller. Text that only looks like a heading is not a heading. One `h1` for the page topic is the pattern the examples use.

Lists: `ol`, `ul`, `dl` with `li` or `dt`/`dd`. A screen reader can announce the length and the position. Do not fake a list with paragraphs.

Tables: layout tables (the module still sees them in email) must not use `th` or `caption` and must be hidden with `role="presentation"` or `aria-hidden`. Data tables use `th` and `td`, plus `caption`, `scope`, and column or row groups when the table is complex. The module's link for `rowgroup` points at an ARIA role page; the HTML element is `thead` / `tbody` / `tfoot`. Do not invent a `rowgroup` element from that link.

### The document

`title` in `head` is the first thing many assistive technologies announce. It should be accurate, unique, and short, with the specific page first and the site name after. The module mentions a search-result length of about 55–60 characters as a reason to stay short. That is an SEO observation, not a success criterion. In a single-page app, set `document.title` on each route. Announcing the new title may need extra work; the module points at another article, which was not fetched.

`lang` on `html` is one primary language, a two-letter code when assistive technologies do not support the longer tag. A missing `lang` leaves the tool on the user's language. A passage in another language gets its own `lang`. Do not put a comma-separated list on `html`.

An `iframe` with its own content needs a title. The module also says to allow scrolling and a flexible frame size so low-vision users can reach content inside the frame. The `scrolling` attribute in the example is the course's illustration, not the only mechanism.

### Keyboard focus

Focus is the element receiving keyboard input. People use keyboards because of preference, injury, or assistive hardware, and screen-reader users often use different shortcuts than sighted keyboard users. Default order follows the DOM and should match the reading order, including right-to-left pages. A note on the page says Tab moves focus "up the DOM" and Shift+Tab moves "down". The same page's tabindex section says order follows the DOM. Follow the DOM-order section. Do not implement the "up the DOM" sentence.

Positive `tabindex` sorts before `0`, then the rest of the DOM. Avoid positive values. `tabindex="0"` inserts a custom control into DOM order and still needs keyboard handlers. `tabindex="-1"` removes an inactive control from the tab order until script focuses it.

A skip link is the first focusable control, may be visually hidden until focused, and its text says where it goes ("Skip to main content"). Prefer that text on the link. The module mentions `aria-label` and `aria-labelledby` as other options and does not prefer them over visible text.

Do not set `outline: none` or `outline: 0` on focus unless a replacement indicator is at least as visible. The indicator can be an outline, border, underline, or background, and it must not be color alone. The module says a custom indicator may need a 3:1 contrast against the background "to meet WCAG 2.2's Focus Appearance (Minimum)". The quick reference does not use that name. It lists 2.4.7 Focus Visible (AA), 2.4.11 Focus Not Obscured (Minimum) (AA), 2.4.12 Focus Not Obscured (Enhanced) (AAA), and 2.4.13 Focus Appearance (AAA). Do not promote the course's label or the 3:1 sentence to a conformance rule. Do keep the indicator visible and not covered. The module also cites Focus Not Obscured (Minimum) for indicators hidden under other components, which matches the quick-reference name for 2.4.11.

### JavaScript

`click` on a `button` or link includes keyboard activation. `click` on a `div` does not. The module says a non-semantic trigger also needs Enter and Space. Prefer the button.

Single-page apps must update `document.title` on navigation. The module lists focus targets after a client-side route change: the main container plus a live announcement, the skip link, or the new page's top heading. Pick one and do it on purpose. Do not leave focus on a control that no longer exists.

The module warns against injecting large non-semantic HTML strings, against styling focus from a script instead of `:focus`, against inline styles that block user stylesheets, and against a `setTimeout` as the way to make a message announce. It says a live region or alert region must already be in the DOM, with the text swapped in, because asynchronous insertion is easy for assistive technologies to miss. It names announcer helpers in React, Angular, and Vue as things that already do this. Do not copy those package names into a new app without checking they still exist. Do not build UI by assigning HTML strings. That practice is also an injection risk; see the injection page in See Also of the wiki synthesis.

Modals need a focus trap until they are dismissed, and focus must return somewhere sensible. A trap anywhere else is a defect (No Keyboard Trap is the quick-reference name 2.1.2).

State: `aria-expanded` for disclosure, `aria-pressed` for a toggle button, kept in sync with the visual state. Use only the state the user must hear.

### Images

Decide the image's job before writing the alternative. The module points at the W3C image decision tree, which was not fetched. Hiding images and asking whether the page still makes sense is the module's test for decoration.

Decorative: empty `alt` (not a missing `alt`, which can leak the file name), or `role="presentation"` / `role="none"`, or a CSS background. `aria-hidden="true"` removes the element and its descendants; the module says to use it carefully. The module also warns that some people want every image described and can skip a description, but cannot hear one that was never written. When unsure, describe it.

Informative: `alt` that states the purpose, including for SVG files used as `img`. An inline `svg` is skipped unless it is an image; the module says to add `role="img"` and a `title` child because `alt` is not an SVG attribute. Do not start the alternative with "image of". Keep it short; the module suggests about 150 characters and a longer description elsewhere if needed. Punctuation, no keyword stuffing, file names as a fallback that should still be readable.

Functional (a logo that is a home link, a search icon): the alternative names the action, not the picture. If it is both, the module says you may describe both and does not require both.

Complex (charts, maps): a short alternative plus a long description on the page, a separate link, `aria-describedby`, or `figure` / `figcaption`. The module says visible long text helps people with cognitive disabilities, not only screen-reader users. It also mentions `role="group"` on `figure` for older browsers. Prefer the visible description.

### Color and contrast

The module explains hue, saturation, and lightness, then points at the WCAG contrast-ratio definition. It states ratios it calls the minimum: 4.5:1 for regular text, including images of text, and 3:1 for large text and essential icons. It characterizes large text as at least 18pt / 24px, or 14pt / 18.5px bold. Logos and decorative graphics are exempt in this telling. Those numbers are the course's teaching of Contrast (Minimum) and related criteria. They are not an instruction that every product in this wiki must meet AA, and they are not a license to ignore a stricter target the product already has. The Recommendation wins. The quick reference lists 1.4.3 Contrast (Minimum) as AA and 1.4.6 Contrast (Enhanced) as AAA, and 1.4.11 Non-text Contrast as AA.

Do not use color as the only way to identify a control, a series in a chart, or an error. A grayscale pass is the module's quick check. `@media (prefers-color-scheme)` and `@media (prefers-contrast)` are how the module says to honor OS light, dark, and contrast preferences. They do not replace a contrast check of the colors you actually paint.

### Typography

Prefer common, non-ornate faces, with distinct shapes for I, l, and 1, and for pairs that mirror each other. The module says serif versus sans research is inconclusive. Set sizes in `rem`, `em`, or percent so text can resize. Do not rely on bold, italic, or color alone for emphasis, because screen readers often ignore those styles. Do not put text in images.

Break pages with headings and lists. Avoid justified text. The module says to keep a line under about 80 characters, or about 40 for logographic scripts, and to use real paragraph and word spacing. It links the Understanding page for text spacing and does not quote that criterion.

### Motion

Ask whether the motion is essential. The module paraphrases the flashing rules as no more than three flashes in a second and not below the general and red flash thresholds, and it names the Photosensitive Epilepsy Analysis Tool for content that flashes or strobes. It paraphrases pause, stop, or hide for non-essential motion that starts by itself, lasts more than five seconds, and is presented with other content. Offer a page-level or control-level way to stop motion. Honor `@media (prefers-reduced-motion)`. OS labels differ (reduce motion, remove animations, or a "show animations" switch that is on by default), so the module says not to guess, and it prefers defaulting non-essential animation off until the person asks for it. Even motion under five seconds should be optional. Do not copy the course's "WCAG 2.0 AA" label onto a 2.2 conformance claim. The quick reference lists 2.3.1 Three Flashes or Below Threshold as A, 2.2.2 Pause, Stop, Hide as A, and 2.3.3 Animation from Interactions as AAA.

### Video and audio

Which alternatives are required depends on audio-only, video-only, or video with audio; live or prerecorded; and the WCAG version and level the product targets. The four types the module teaches: captions (dialogue plus meaningful non-speech sounds, same language as the audio; closed can be toggled, open are burned in), transcripts (words, sounds, and important visuals; may be on the page, a linked accessible document, or in the player), audio description (and extended description when the video must pause), and sign interpretation. Captions are not subtitles: subtitles, in this module, are for viewers who hear the audio but not the language. The glossary later says open captions are sometimes called subtitles. Use this module's distinction, not the glossary's aside. Sign is valuable and does not scale to every sign language; the module does not say it is required at every level. The quick reference puts sign language and extended description at AAA (1.2.6, 1.2.7) and prerecorded captions at A (1.2.2). Do not collapse those levels.

### Forms

Use native form elements, not a `div` with `role="form"`. Add `autocomplete` tokens where the field has a known purpose. Do not submit or navigate on focus or on input unless the person was warned. Visible labels, associated with the control, including whether the field is required. Group related fields with `fieldset` and `legend`. Extra hints can use `aria-describedby`. `aria-labelledby` replaces the label text; test that. Errors must identify the field and describe the problem in text, either inline or collected, without stranding keyboard focus, and a live region or focus move has to be chosen deliberately. Suggest a correction when you can. The module prefers a visible error over `aria-required` alone, because `aria-required` is not shown to everyone. Let the person resubmit and confirm success.

The module lists WCAG 2.2 additions that affect forms: Target Size (Minimum), Consistent Help, Accessible Authentication, and Redundant Entry. It does not state their levels. The quick reference does: 2.5.8 AA, 3.2.6 A, 3.3.8 AA, 3.3.7 A, with enhanced authentication at 3.3.9 AAA. Do not add "always AA" on top of this list.

### Patterns, components, and design systems

There is no perfect pattern. Ask whether an accessible pattern already exists, which browsers and assistive technologies are in scope, and what the framework or CMS cannot do. The module names several public pattern sources and a few framework kits (Reach UI, Reakit, Chakra, Angular Material, Vuetensils, GOV.UK, USWDS, Inclusive Components, and others). It says never to paste them and assume they fit, even when they are labeled accessible. Test them. Screen-reader and browser pairs are listed (JAWS with Chrome, Firefox, or Edge; NVDA with Chrome or Firefox; Narrator with Edge; VoiceOver with Safari; Orca with Firefox; TalkBack with Chrome or Firefox; iOS VoiceOver with Safari). Also weigh performance, security, search, translation, and whether authors who are not accessibility specialists can use the pattern safely. This module does not make any of those libraries mandatory.

### Design and user experience

Inclusive design, as this module uses it, designs for a specific person and then extends the design. It is distinguished from one design meant for the largest number of people. Seven principles are named: comparable experience, situation, consistency, control, choice, content priority, and added value.

Personas that include disability must not be stereotypes or a substitute for testing with disabled people. Disability simulators are described as risky; the module quotes advocates who prefer first-hand accounts.

Ten accessibility heuristics from Deque (2019) are summarized: input method, wayfinding, structure, errors, contrast, language, predictability, time, motion, and text alternatives for visual and audio information. The module cites Deque's figure that a large share of bugs can be avoided in design. That figure is the module's citation, not a measurement to repeat as fact.

Annotate designs before handoff: contrast pairs, control states including focus, skip links, image alternatives, media alternatives, heading levels, landmarks, keyboard order, form errors, and the accessible name.

### Automated testing

The testing modules say they use WCAG 2.1 Level A and AA for the demo, and a note says the module has not been updated for 2.2 results even though 2.2 is available. The link target in the markdown is the WCAG 2.2 conformance section. Treat the demo as a 2.1 A/AA exercise that the authors have not refreshed. It is not this wiki's conformance bar, and it is not "always AA".

Automated scans are a first pass: fast, weak, and capable of false positives. They do not catch every failure. Tool choice depends on the standard, the product, who runs it, and where it sits in the lifecycle. The demo uses Lighthouse on an intentionally inaccessible page. Issue types the demo walks through, without the fixes copied here: wrong or missing ARIA roles, `aria-hidden` on content that should be exposed, buttons with no name, images without alternatives, vague link text, contrast, list markup, and tabindex. The module says conformance testing is not the whole of inclusion: test with disabled people, hire them, and use specialist review.

### Manual testing

Manual tests cover what scanners miss. The module's split: scanners can see that an alternative, a heading, a landmark, or ARIA exists, and can measure text contrast on a solid background; a person has to judge whether the alternative is right, whether the structure matches the page, whether focus order and the indicator work, and whether captions exist. Keyboard checks: no mouse, logical order, visible focus, no unexpected trap, a real trap inside a dialog, focus restored on close. Keys named: Tab, Shift+Tab, arrows, Space, Enter, Escape. Visual checks: contrast on images and gradients, fake headings, inconsistent navigation and labels, flashing, spacing, zoom. Content checks: titles, labels, alternatives, color not alone, link text that is not "click here" or "read more", language changes, plain language and expanded acronyms.

### Assistive-technology testing

Use more than one kind of assistive technology. The module focuses on screen readers and repeats the browser pairs from the patterns module, adding ChromeVox on ChromeOS. The point of a developer test is to find broken structure, names, and order, not to claim the tester now knows what it is like to rely on a screen reader. User research is a separate activity. Command tables for NVDA, macOS VoiceOver, TalkBack, and iOS VoiceOver are on the page (read next, rotor or element list, headings, links, forms, tables; swipe and double-tap on mobile). They were not copied. The demo's failures are structural headings, links with no context, decorative images that are announced, list bullets faked in CSS, and unlabeled fields.

### Conclusion

The conclusion points at WAI, WCAG, this quick reference, MDN accessibility, Deque University, the W3C policy list, and several community resources. It does not add rules.

### Glossary

Short definitions used in the course: a11y; accessibility conformance report and the VPAT template (a VPAT does not prove a product is accessible); ACT as audit-style testing; ARIA; assistive technology; captions versus the module's own subtitle warning above; digital accessibility; POUR; screen readers; WAI; WCAG. The glossary sends readers to a non-W3C "WCAG glossary" for more terms. Do not treat that site as the Recommendation. The glossary's remark that open captions are sometimes called subtitles conflicts with the video module. Prefer the video module.

## What this source does not say

- It does not say every product must conform to Level AA. The measurement module says the target comes from the context. The testing demo uses 2.1 A and AA and is explicitly not updated for 2.2.
- It does not say its 78-criterion count is current. The quick reference captured the same day disagrees.
- It does not say the focus-indicator 3:1 note is success criterion 2.4.13, and it uses a name the quick reference does not use.
- It does not require a component library. Named libraries are examples to evaluate.
- It does not replace the WCAG 2.2 Recommendation or the ARIA specification. It links to them.
- The quiz, assessments, videos, and CodePens were not completed. Linked articles (image decision tree, Using ARIA, live-announcer package docs, Deque heuristics, WAI media pages) were not fetched unless this summary says they were.

## Child URLs actually read

Course index: https://web.dev/learn/accessibility and https://web.dev/learn/accessibility.md.txt

Modules, HTML URL and the markdown alternate that was read:

- https://web.dev/learn/accessibility/welcome
- https://web.dev/learn/accessibility/why
- https://web.dev/learn/accessibility/measure
- https://web.dev/learn/accessibility/aria-html
- https://web.dev/learn/accessibility/structure
- https://web.dev/learn/accessibility/more-html
- https://web.dev/learn/accessibility/focus
- https://web.dev/learn/accessibility/javascript
- https://web.dev/learn/accessibility/images
- https://web.dev/learn/accessibility/color-contrast
- https://web.dev/learn/accessibility/motion
- https://web.dev/learn/accessibility/typography
- https://web.dev/learn/accessibility/video-audio
- https://web.dev/learn/accessibility/forms
- https://web.dev/learn/accessibility/patterns
- https://web.dev/learn/accessibility/design-ux
- https://web.dev/learn/accessibility/test-automated
- https://web.dev/learn/accessibility/test-manual
- https://web.dev/learn/accessibility/test-assistive-technology
- https://web.dev/learn/accessibility/conclusion
- https://web.dev/learn/accessibility/glossary

Each `*.md.txt` alternate of those URLs was read. https://web.dev/learn/llms.txt was used to discover the module list. The quiz at https://web.dev/learn/quizzes/accessibility was not read.

## Source citation

Google, web.dev, "Learn Accessibility", https://web.dev/learn/accessibility, Carie Fisher with Alexandra Klepper, Rachel Andrew, and module credits as on the welcome page. Captured 2026-12-03. Content license stated on the course footer: CC BY 4.0. Code samples: Apache 2.0.
