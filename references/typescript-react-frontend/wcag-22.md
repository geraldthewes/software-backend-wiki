# How to Meet WCAG 2.2 (Quick Reference)

> Captured: 2026-12-03 from https://www.w3.org/WAI/WCAG22/quickref/
> W3C Web Accessibility Initiative. The page status line says updated 22 September 2025. Previous editors and developers are named in the footer (Shadi Abou-Zahra, Eric Eggert, Gregg Vanderheiden, Loretta Guarino Reid, Ben Caldwell, Shawn Lawton Henry, Gez Lemon). Copyright © 2025 W3C. The footer points to [Permission to Use WAI Material](https://www.w3.org/WAI/about/using-wai-material/). That permission page says WAI pages follow W3C document-use rules unless a page is marked Creative Commons, and it names the W3C Document License. This summary does not reproduce the license, the techniques, or the Recommendation.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-react-frontend/wcag-22.md` from this summary.

The WCAG 2.2 Recommendation (https://www.w3.org/TR/WCAG22/) wins on conformance. This summary does not reproduce the Recommendation.

## What this source is

"How to Meet WCAG (Quick Reference)" is a customizable view of Web Content Accessibility Guidelines 2 success criteria, plus links to Understanding pages and to techniques and failures. It covers WCAG 2.2, 2.1, and 2.0. It is a navigation and filtering tool. It is not the Recommendation, and it does not define a conformance model of its own.

The page's About text says the tool shows the WCAG web standard, techniques for implementation guidance, and Understanding supporting information, and it points readers to the WCAG overview, "The WCAG 2 documents", and "Understanding Techniques for WCAG Success Criteria" for background. Those linked documents were not fetched.

## How the quick reference is organized

Four principles, in order:

1. Perceivable
2. Operable
3. Understandable
4. Robust

Guidelines under those principles, by number and short name only:

| Guideline | Name |
|-----------|------|
| 1.1 | Text Alternatives |
| 1.2 | Time-based Media |
| 1.3 | Adaptable |
| 1.4 | Distinguishable |
| 2.1 | Keyboard Accessible |
| 2.2 | Enough Time |
| 2.3 | Seizures and Physical Reactions |
| 2.4 | Navigable |
| 2.5 | Input Modalities |
| 3.1 | Readable |
| 3.2 | Predictable |
| 3.3 | Input Assistance |
| 4.1 | Compatible |

Each success criterion is an article with a number, a short name, a level (A, AA, or AAA), and a link to its Understanding page. Where the markup says so, the level line also says the criterion was added in 2.1 or in 2.2. Technique panels are collapsed by default and are grouped as sufficient techniques, advisory techniques, and failures. A note on the sufficient panels says other techniques may also be sufficient. Technique titles and failure write-ups were not copied.

Filters, from the Filter tab:

- WCAG version: 2.2, 2.1, 2.0, or only the success criteria added in 2.2, or only those added in 2.1. The on-page note says clearing filters does not change the selected version.
- Audience checkboxes, all checked in the fetched markup: Developing, Interaction Design, Content Creation, Visual Design. Topic tags sit under those audiences (examples present on the page include animation, forms, focus, contrast, images, and keyboard-related tags). The tag list was not copied in full.
- Levels: Level A, Level AA, and Level AAA, each with an "only" control. All three are checked in the fetched markup. The quick reference can be filtered by level A, AA, and AAA.
- Techniques: Sufficient Techniques, Advisory Techniques, and Failures.
- Technologies: HTML, CSS, ARIA, client-side scripting, server-side scripting, SMIL, and PDF.

"Share this view" keeps the current filters. Individual criteria have share links. The default status text in the markup reads as WCAG 2.2 with all success criteria and all techniques. The filter script was not executed, so this summary describes the fetched markup, not a filtered rendering.

## Success criteria

Number, short name, and level only, taken from the criterion headings in the fetched page. Eighty-seven headings. Counts in that markup: 32 Level A, 24 Level AA, 31 Level AAA.

The markup marks these as added in 2.1: 1.3.4, 1.3.5, 1.3.6, 1.4.10, 1.4.11, 1.4.12, 1.4.13, 2.1.4, 2.2.6, 2.3.3, 2.5.1, 2.5.2, 2.5.3, 2.5.4, 2.5.5, 2.5.6, 4.1.3 (17).

The markup marks these as added in 2.2: 2.4.11, 2.4.12, 2.4.13, 2.5.7, 2.5.8, 3.2.6, 3.3.7, 3.3.8, 3.3.9 (9).

4.1.1 Parsing is Level A in the heading, and its article is marked for versions 2.0 and 2.1 only, not 2.2. The article includes notes that, for HTML or XML, the criterion should be treated as always satisfied, and that it no longer provides a practical benefit because the HTML standard requires user agents to handle the old parsing cases consistently. The requirement sentence itself is not reproduced here.

### 1. Perceivable

| Number | Short name | Level |
|--------|------------|-------|
| 1.1.1 | Non-text Content | A |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A |
| 1.2.2 | Captions (Prerecorded) | A |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A |
| 1.2.4 | Captions (Live) | AA |
| 1.2.5 | Audio Description (Prerecorded) | AA |
| 1.2.6 | Sign Language (Prerecorded) | AAA |
| 1.2.7 | Extended Audio Description (Prerecorded) | AAA |
| 1.2.8 | Media Alternative (Prerecorded) | AAA |
| 1.2.9 | Audio-only (Live) | AAA |
| 1.3.1 | Info and Relationships | A |
| 1.3.2 | Meaningful Sequence | A |
| 1.3.3 | Sensory Characteristics | A |
| 1.3.4 | Orientation | AA |
| 1.3.5 | Identify Input Purpose | AA |
| 1.3.6 | Identify Purpose | AAA |
| 1.4.1 | Use of Color | A |
| 1.4.2 | Audio Control | A |
| 1.4.3 | Contrast (Minimum) | AA |
| 1.4.4 | Resize Text | AA |
| 1.4.5 | Images of Text | AA |
| 1.4.6 | Contrast (Enhanced) | AAA |
| 1.4.7 | Low or No Background Audio | AAA |
| 1.4.8 | Visual Presentation | AAA |
| 1.4.9 | Images of Text (No Exception) | AAA |
| 1.4.10 | Reflow | AA |
| 1.4.11 | Non-text Contrast | AA |
| 1.4.12 | Text Spacing | AA |
| 1.4.13 | Content on Hover or Focus | AA |

### 2. Operable

| Number | Short name | Level |
|--------|------------|-------|
| 2.1.1 | Keyboard | A |
| 2.1.2 | No Keyboard Trap | A |
| 2.1.3 | Keyboard (No Exception) | AAA |
| 2.1.4 | Character Key Shortcuts | A |
| 2.2.1 | Timing Adjustable | A |
| 2.2.2 | Pause, Stop, Hide | A |
| 2.2.3 | No Timing | AAA |
| 2.2.4 | Interruptions | AAA |
| 2.2.5 | Re-authenticating | AAA |
| 2.2.6 | Timeouts | AAA |
| 2.3.1 | Three Flashes or Below Threshold | A |
| 2.3.2 | Three Flashes | AAA |
| 2.3.3 | Animation from Interactions | AAA |
| 2.4.1 | Bypass Blocks | A |
| 2.4.2 | Page Titled | A |
| 2.4.3 | Focus Order | A |
| 2.4.4 | Link Purpose (In Context) | A |
| 2.4.5 | Multiple Ways | AA |
| 2.4.6 | Headings and Labels | AA |
| 2.4.7 | Focus Visible | AA |
| 2.4.8 | Location | AAA |
| 2.4.9 | Link Purpose (Link Only) | AAA |
| 2.4.10 | Section Headings | AAA |
| 2.4.11 | Focus Not Obscured (Minimum) | AA |
| 2.4.12 | Focus Not Obscured (Enhanced) | AAA |
| 2.4.13 | Focus Appearance | AAA |
| 2.5.1 | Pointer Gestures | A |
| 2.5.2 | Pointer Cancellation | A |
| 2.5.3 | Label in Name | A |
| 2.5.4 | Motion Actuation | A |
| 2.5.5 | Target Size (Enhanced) | AAA |
| 2.5.6 | Concurrent Input Mechanisms | AAA |
| 2.5.7 | Dragging Movements | AA |
| 2.5.8 | Target Size (Minimum) | AA |

### 3. Understandable

| Number | Short name | Level |
|--------|------------|-------|
| 3.1.1 | Language of Page | A |
| 3.1.2 | Language of Parts | AA |
| 3.1.3 | Unusual Words | AAA |
| 3.1.4 | Abbreviations | AAA |
| 3.1.5 | Reading Level | AAA |
| 3.1.6 | Pronunciation | AAA |
| 3.2.1 | On Focus | A |
| 3.2.2 | On Input | A |
| 3.2.3 | Consistent Navigation | AA |
| 3.2.4 | Consistent Identification | AA |
| 3.2.5 | Change on Request | AAA |
| 3.2.6 | Consistent Help | A |
| 3.3.1 | Error Identification | A |
| 3.3.2 | Labels or Instructions | A |
| 3.3.3 | Error Suggestion | AA |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA |
| 3.3.5 | Help | AAA |
| 3.3.6 | Error Prevention (All) | AAA |
| 3.3.7 | Redundant Entry | A |
| 3.3.8 | Accessible Authentication (Minimum) | AA |
| 3.3.9 | Accessible Authentication (Enhanced) | AAA |

### 4. Robust

| Number | Short name | Level |
|--------|------------|-------|
| 4.1.1 | Parsing | A |
| 4.1.2 | Name, Role, Value | A |
| 4.1.3 | Status Messages | AA |

## What this source does not say

- It does not choose a conformance level for a product. A, AA, and AAA are all present and can be filtered. Meeting a higher level still requires the lower levels; that rule is in the Recommendation, not invented here.
- It does not say that a listed technique is the only way to meet a criterion. The sufficient panels say other techniques may also be sufficient.
- It does not require a component library, a framework, or ARIA when a native HTML element already exposes the name, role, and state.
- It does not reproduce operating procedures. Technique and failure pages were not opened.
- 4.1.1 is not marked as a WCAG 2.2 criterion in this markup. Do not file HTML parsing bugs against 2.2 on the strength of this heading alone. Read the Recommendation.

## Child URLs actually read

- https://www.w3.org/WAI/WCAG22/quickref/ — full HTML fetched (about 457 KB) and parsed for principles, guidelines, criterion headings, levels, version markers, filter controls, and the 4.1.1 notes. Technique bodies were not transcribed. The filter script was not run.
- https://www.w3.org/WAI/about/using-wai-material/ — opened only far enough to identify the license statement. The license text was not copied.

Not read: Understanding pages, technique pages, the WCAG 2.2 Recommendation body, and `https://www.w3.org/WAI/WCAG22/Understanding/understanding-techniques`.

## Source citation

W3C Web Accessibility Initiative, "How to Meet WCAG (Quick Reference)", https://www.w3.org/WAI/WCAG22/quickref/, status line "Updated 22 Sep 2025", captured 2026-12-03. Conformance target remains the WCAG 2.2 Recommendation, https://www.w3.org/TR/WCAG22/.
