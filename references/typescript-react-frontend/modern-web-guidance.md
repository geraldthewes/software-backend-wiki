# Modern Web Guidance guides

> Captured: 2026-12-03 from https://developer.chrome.com/docs/modern-web-guidance/guides
> Chrome Developers. Hub published December 1, 2026. The hub says the guides are written for AI coding agents and points at https://github.com/GoogleChrome/modern-web-guidance. That repository's README licenses documentation and guide content under `guides/` as Creative Commons Attribution 4.0, and software code as the Apache License 2.0. Individual fetched guide pages do not repeat a license line. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-react-frontend/modern-web-guidance.md` from this summary.

## What this source is

An index of implementation guides, published as one directory grouped by category. The hub itself is a catalog, not a single policy. Each child guide is a pattern: use a platform feature, keep the control accessible, and treat the sample markup as an example of that feature. Nothing on the hub requires React, server components, a named image CDN, or a component library.

213 guide pages linked from the hub were fetched as complete markdown exports. Normative DO and DON'T sections were read in full for the orientation guides (HTML, CSS, JavaScript, forms, performance, privacy, user experience, color, typography, and the security orientation where it constrains XSS and CSP). For the remaining guides, headings and normative sentences were read from the full export. Code listings were not copied and are not requirements when they only illustrate a DO. Built-in AI, WebMCP, WebAssembly, and PWA pages were fetched; they are outside the HTML, CSS, JavaScript, loading, images, fonts, forms, privacy, UX, and performance scope except where a sentence below says otherwise.

## Rules

Cross-cutting production rules, then one rule per guide. A recipe is not mandatory unless the page is the thing you are building. When two guides state different hit-target sizes, follow the guide for that control and do not average the numbers.

### HTML orientation

https://developer.chrome.com/docs/modern-web-guidance/guides/html/html

Use `<!DOCTYPE html>`, a `lang` on `html` (and on any element in another language), and a viewport meta of `width=device-width, initial-scale=1` without disabling zoom. One `h1` per view, except a dialog may have its own. Do not skip heading levels. Use landmarks, `search` for search UI, `button` for actions, and `a` only for navigation. Buttons inside forms that must not submit need `type="button"`. Do not replace a native element with a `div` plus an ARIA role. Do not put `role="presentation"` or `aria-hidden="true"` on a focusable element or its ancestor. One `banner`, `main`, and `contentinfo` landmark each.

Use `blockquote`, `figure`, `figcaption`, `cite`, and `pre`/`code` for what they mean, not for indentation. A scrollable `pre` needs `tabindex="0"`, `role="region"`, and an accessible name.

For loading: `fetchpriority="high"` only on the real LCP element, including a preload for a CSS background that is the LCP image. `loading="lazy"` only off-screen. Always set image `width` and `height`. `srcset` for resolution variants. `picture` when format, crop, or art direction actually changes. Do not mark every image high priority.

Prefer `dialog` with `showModal()` for modal UI, a visible close control, and `closedby="any"` when light-dismiss should be native. Use the Popover API for non-modal UI. `show()` does not trap focus. Do not call `showModal()` on an element that is also a popover in a conflicting way. The page allows `dialog` with `popover="auto"` as a declarative light-dismiss pattern. `form method="dialog"` can close without a custom handler.

`details`/`summary` is the native disclosure and, with a shared `name`, an exclusive accordion. `summary` is the first child. Do not put links or buttons inside the summary text. Do not remove the disclosure marker without a replacement cue. Do not use the `title` attribute as a tooltip.

Use `inert` for content that must leave both tab order and the accessibility tree. Keep DOM order and visual order aligned. Do not use a positive `tabindex`. When focus is removed, move it somewhere sensible. Move focus into content the user just asked to enter, not into background updates.

`form="id"` may associate a control that sits outside the form element. `datalist` is a lightweight suggestion list with weak styling and screen-reader quirks. Use specific `autocomplete` tokens. Do not set `autocomplete="off"` on credential, address, payment, or contact fields. Match `type`, `inputmode`, and `autocomplete`; they do different jobs.

Video needs `width` and `height`, a poster, and a `track` for captions. A background video is muted, has no `controls` (so it is not focusable), and is hidden from assistive tech. Do not autoplay audio unless there is an accessible pause or a volume control that is not the system volume control. Do not reimplement native `controls` in script when the attribute is enough.

Pass changing data from script to CSS with custom properties on `style`. Do not put static colors and spacing inline. Do not use inline event handlers. Do not encode state by color alone.

### Other HTML guides

- Accessible web components: set role and ARIA through `ElementInternals`, use `delegatesFocus`, and keep ARIA relationships inside one shadow root.
- Custom elements: register autonomous elements with a valid name, do not do heavy work in the constructor, and reflect attributes and properties on the lifecycle the guide describes. Upgrade timing is part of correctness, not an optional polish.
- Form-associated custom elements: `formAssociated` plus `ElementInternals` so the control submits, validates, resets, disables, and restores state. Do not fake submission with a detached input.
- Pre-rendering custom elements: server-render and hydrate in place. Declarative shadow DOM is the guide's tool against a flash of unstyled content. It is not a requirement to use custom elements at all.
- Shadow DOM, templates, and slots: encapsulate structure and styles; project light-DOM children through slots. Do not clone the template per instance incorrectly or lose slotted accessibility.
- Styling web components: theme with inherited custom properties and `::part`. `:host` is the host. Cascade layers and container queries belong inside the component when the component owns the layout. Do not pierce the shadow tree with unsupported selectors as the design system.
- Web components orientation: custom elements, shadow DOM, templates, declarative shadow DOM, and form association are one toolkit. Accessibility requirements from the HTML guide still apply. Building a component this way is optional.

### CSS orientation

https://developer.chrome.com/docs/modern-web-guidance/guides/css/css

Prefer logical properties when the style should follow writing mode. Keep a physical property when the design must not flip in RTL. Size from the container (`cqi`, `cqb`, and related units) instead of copying box values. Consider dark mode, forced colors, viewport, and input type together.

Use `:has()` to style a parent from a child state instead of toggling a class from script. Do not nest `:has()` or put a pseudo-element inside it. Do not duplicate rules only to fake a fallback for a pseudo-class; `:is()` and `:where()` parse forgivingly. Do not put a global reset on `*` if it blocks components and lower cascade layers unless you resort to `!important`. Reset specific elements.

Do not put nontrivial values inline. `background: transparent` or `padding: 0` is fine. A hex color or a tuned padding belongs in a token or a stylesheet. Design tokens and cascade layers are the theming mechanism. Responsive layout, typography, effects, shapes, transitions, and generated content are separate sections of the same guide and defer to the more specific guides below.

### Other CSS guides

- Animate to intrinsic sizes: animate accordions, menus, and cards to their natural size with `calc-size()` / `interpolate-size` instead of a fixed pixel height. Sample durations are examples.
- At-rule support conditionals: gate a declaration on `@supports` for the at-rule, so unsupported browsers skip it rather than getting a broken partial rule.
- Calculate with intrinsic sizes: derive a size from the content's intrinsic size and then clamp it to the layout constraint. Do not hard-code the content's height.
- Child-state styling: change the parent when a child is checked, invalid, or similar, using `:has()`. The theme-toggle example is an example.
- Content-based styling: change layout when a particular child exists, such as a card with an image versus without. Do not require the image variant.
- CSS layouts: flexbox, grid, subgrid, container queries, anchor positioning, and intrinsic sizing are the layout tools. `repeat(auto-fit, minmax(200px, 1fr))` is an example track, not a required card width. Choose explicit tracks when the count is fixed.
- Design-token reactivity: higher-level tokens (density, theme) should flow to descendants, which react in their own way. Do not restyle every component from one script.
- Dynamic sibling styling: `sibling-index()` and `sibling-count()` can fan a group out. Do not inject indexes from script when the CSS functions exist.
- Fluid scaling: scale type, space, and media from the container, not only from viewport breakpoints. Do not let the container shrink when the user zooms; text still has to reach 200% of the default size.
- Individual transform properties: animate `translate`, `rotate`, or `scale` alone so one change does not reset the others.
- Overflow clipping: `overflow: clip` with `overflow-clip-margin` chooses the clip edge. The guide says the `overflow` value must be `clip` for that margin to apply.
- Reduce repetition with CSS functions: put a repeated computation, such as a parameterized gradient, in a CSS `@function` instead of copying declarations.
- Responsive design: container queries for component layout, dynamic viewport units, `aspect-ratio`, and fluid type. The `clamp()` rule matches typography: font-relative min and max, maximum no more than 2.5 times the minimum, so 500% browser zoom can still reach the WCAG 200% text-resize bar. Do not use `vw` alone for font size.
- Selector and at-rule combinations: combine selectors and conditional at-rules without repeating the declaration block.
- Size-aware styling: branch on the component's own width or height, not the viewport. A card that reflows when it is narrow is the example.
- Style a parent with `:has()`: when a field is `:user-invalid`, style the label or fieldset. Do not style from `:invalid` before the user has interacted.
- Usage-aware variations: container style queries adapt a component to the context's tokens. Do not set `container-type` just for a style query; style queries do not need a containment type.

### JavaScript orientation

https://developer.chrome.com/docs/modern-web-guidance/guides/js/js

Prefer platform primitives over the old workarounds the guide names. `structuredClone` instead of `JSON.parse(JSON.stringify(...))` or a deep-clone helper. Non-mutating array copies and `findLast` instead of copy-then-sort patterns that surprise callers. `Object.groupBy` / `Map.groupBy` instead of a `reduce` bucket. `Promise.withResolvers` when settlement happens outside the executor. `AbortSignal.timeout` and `AbortSignal.any` instead of a hand-rolled timer controller. `Error` `cause` when you wrap a failure. `URLSearchParams` for query strings. `TextEncoder` / `TextDecoder` for UTF-8 bytes. `replaceChildren` instead of clearing with `innerHTML = ''`. Construct events with `Event` and `CustomEvent`. Do not assign HTML strings as a way to clear or rebuild a subtree.

Dates and security are out of this page and in the guides below and in the security set.

### Other JavaScript guides

- Event differentials: use `Temporal.ZonedDateTime` for zoned events and `Temporal.Duration` plus `Intl.DurationFormat` for elapsed time and localized wording. Do not do calendar math with `Date`.
- Location-agnostic data: `PlainDate`, `PlainTime`, and `PlainDateTime` for birthdays, expirations, and wall time that must not drift across zones.
- Global events: bind the event to an IANA time zone so a daylight-saving gap or repeat hour does not move the meeting.
- High-precision timestamps: `Temporal.Instant` for sort and compare of sub-millisecond or nanosecond instants. `Date` truncates and collides.
- Global calendars: do not assume 12 months. Use the calendar's `monthsInYear` when looping.

### Forms orientation

https://developer.chrome.com/docs/modern-web-guidance/guides/forms/forms

Wrap controls in `form`. Wrap search in `search`. Name every control. `POST` for mutations and secrets, `GET` for idempotent search. Set `action`. Do not nest forms. Do not auto-submit when a select, radio, or checkbox changes. Do not reorder controls visually against tab order. Do not disable textarea resize unless the layout still works. Submit buttons use actionable verbs. A non-submitting button is `type="button"`.

Choice of control: one binary toggle is a checkbox. Two to five exclusive options are radios. Six or more, or a tight space, is a `select`. A long or dynamic list can be an input plus `datalist`. Multi-select is checkboxes. That matrix is the guide's rule of thumb, not a visual design system.

Associate `label` with `for`/`id`. Labels precede text fields and follow checkboxes and radios. Keep format hints in the label or persistent helper text, not only in `placeholder`. Required state is both visual and the `required` attribute. `aria-invalid` and `aria-describedby` point at the error. `aria-live` for dynamic errors. Do not replace a visible label with a mismatched `aria-label`. Do not use color as the only state.

`autocomplete`, `inputmode`, and `enterkeyhint` each do one job. Turn autocorrect, autocapitalize, and spellcheck off for identifiers, not for prose. One field for a card, phone, or OTP. Do not use `type="number"` for cards, postal codes, or OTPs. Do not split one code across several inputs that steal focus. Do not block paste or turn autocomplete off on passwords and codes. SMS OTP is one numeric text field with `autocomplete="one-time-code"` and the WebOTP API, as in the dedicated guide.

Validate with native constraints and `:user-invalid`, not raw `:invalid`, so an empty required field is not red on load. `setCustomValidity` for custom copy. On failed submit, move focus to the first invalid field or an error summary. Clear errors on `input`. Check on `blur` if the field was edited. Do not announce errors on every keystroke. Do not disable the submit button to hide invalid input. Do disable it after a valid submit to prevent a double post.

Tap targets at least 48px. The sample stylesheet also sets 52px under `pointer: coarse`. Treat 48px as the written minimum. The 52px value is that sample, not a second named standard. Form controls use `font: inherit` and `font-size: max(1rem, 1em)` so they stay at least 1rem (16px) and iOS does not zoom the page. Use `rem` and a unitless line-height. Single-column forms scan better. Logical properties for RTL.

`accent-color` for a quick native tint. `appearance: none` only when you still keep the control's semantics. Border contrast must stay visible. The `#767676` on white is an example of an adequate border, not a required hex. Never remove `:focus-visible` without a high-contrast replacement. Hide a control visually with the clipping recipe, not `display: none`.

Check `KeyboardEvent.isComposing` before Enter submits, so an IME is not cut off. AJAX may `preventDefault`, but the form must still work if script fails. Announce results with `role="status"` or `aria-live`.

Identity: `new-password` versus `current-password`. Allow paste. A `type="button"` toggle with `aria-pressed` may reveal a password, and the guide's sample warns that the password will be on screen. Pay buttons state the amount. Card fields use `cc-number`, `cc-exp`, and `cc-csc`. HTTPS everywhere. CSRF tokens on mutating requests. Sanitize before inserting HTML. The guide names DOMPurify as an example sanitizer. The security guides prefer the platform sanitizer and Trusted Types. Do not satisfy CSP by deleting CSP. The forms guide says not to use inline handlers, which is how you keep a strict CSP. CAPTCHA or honeypot, if used, must not trap assistive tech. A honeypot uses `tabindex="-1"` and `aria-hidden="true"`. Do not use `GET` for a state change.

Names: one field, not a rigid given-name/family-name split, for a global audience. Do not restrict names to Latin letters. Addresses: `autocomplete="street-address"`. A `textarea` when the country set is mixed. Split lines only with the matching `address-line*` tokens. Postal code optional. A "same as shipping" checkbox when you collect both, with `shipping` or `billing` autocomplete scoped in a fieldset.

Test with keyboard, several browsers, and real users. Lighthouse is not a usability sign-off. Do not put personal data in analytics labels.

Multi-step forms show progress (`aria-current="step"` or `progress`), keep entered data on back, move focus to the new step's heading or first field, set `enterkeyhint`, and keep the keyboard from covering the field. Inactive steps are `hidden`, `display: none`, or `inert`.

### Other forms guides

- Animated select: animate a customizable select's picker with `@starting-style` when the open state leaves `display: none`. Optional motion. Honor reduced motion in the motion guide.
- Address, sign-in, sign-up, and payment autofill: use the autocomplete tokens from the forms orientation for that flow. These guides are the concrete token lists, not a new architecture.
- Autofill highlight: style `:autofill` if the default highlight fights the brand. Do not remove the indication that a value was filled and not edited.
- Brand-consistent forms: `accent-color` on native checkboxes, radios, range inputs, and progress. Contrast of the control against the page at least 3:1. Do not rebuild them as `div`s.
- Branded select and rich-media picker and custom picker layouts: `appearance: base-select` when options need brand chrome or rich content. Selected and focused options at least 3:1 against adjacent colors. Do not drop the native select behavior.
- Fields that fit their content: `field-sizing` so the control grows with the value, with a min and max. If a global rule sets `width: 100%`, reset that control to `auto`.
- IME-safe Enter: ignore Enter while `isComposing` is true.
- Required-field feedback and validate-after-interaction and select-menu interaction: show `:user-invalid` only after the user has left the control or submitted. Do not flag a pristine select that is still on its placeholder.
- Range slider: keep the native input. Track and focus indicator at least 3:1. Do not remove the focus style.
- SMS OTP: one field, `inputmode`, WebOTP, and an abort signal so a navigation does not leave the listener running. Permission policy may be required for the SMS API. That is a platform constraint, not a request to widen permissions elsewhere.
- Switch: the native switch attribute when it exists, otherwise a styled checkbox with the switch role only as the guide's fallback. Focus contrast at least 3:1 (WCAG 1.4.11 as cited).

### Performance orientation

https://developer.chrome.com/docs/modern-web-guidance/guides/performance/performance

Critical path: inline the CSS the first screen needs, `defer` or `async` the rest of the scripts, put `media` on stylesheets that should not block this viewport, and preconnect or dns-prefetch origins you will actually use. Do not use CSS `@import`. Do not put a large non-critical script in `head`. Do not ship unreachable CSS or JavaScript. Module scripts defer by default. The preload-onload pattern for non-critical CSS is an example. The mental model in the guide: preconnect for domains, preload for this viewport, prefetch for a later page.

LCP image in the HTML, or a preload if the only reference is CSS or script. `fetchpriority="high"` on that image and its preload. `fetchpriority="low"` and `loading="lazy"` for images that are not in the first viewport. Never lazy-load the LCP image. Do not mark many resources high. Do not client-render the hero.

INP: any JavaScript task over 50 milliseconds should be split so the browser can take input. The guide's slicing heuristic: under 50 milliseconds, run it synchronously; from 50 milliseconds to 250 milliseconds, slice and yield with `scheduler.yield()` (fall back to a zero-delay timeout only where yield is missing); over 250 milliseconds, move it to a worker. The `i % 50` yield in the sample loop is an example cadence, not the 50 millisecond rule. Update the UI immediately and do heavy work after. Debounce scroll, resize, and rapid input. Do not interleave DOM reads and writes. Do not poll with a heavy `setInterval`. `setTimeout(0)` goes to the back of the queue. These 50 and 250 millisecond figures are a main-thread heuristic in this guide. They are not the Core Web Vitals "good" INP of 200 milliseconds.

Third parties: `defer` them and keep them out of the way of the main content unless the page is useless without them. Self-hosting a critical library is a DO in this guide so you control caching. It is not a ban on every third-party URL.

`content-visibility: auto` on large off-screen sections, with `contain-intrinsic-size` taken from the content (`rem`, `lh`, `cap`, `ch`), using `auto` plus a fallback estimate. The sample's 600px placeholder is an example estimate. Do not use `content-visibility: auto` on small pages or on above-the-fold content. `contain: layout style paint` for an isolated widget. Do not set `will-change` globally. `content-visibility` does not remove content from assistive tech. Set `aria-hidden` yourself if off-screen content must be silent.

Images: the guide says to offer AVIF or JPEG XL, then WebP, then JPEG or PNG, through `picture`. That is this guide's format order, not a specific CDN. Set dimensions. Lazy-load below the fold. `srcset` without `sizes` makes the browser assume `100vw`. The sample widths are examples.

Service workers: cache-first for hashed static assets, stale-while-revalidate for tolerant API data, network-first for HTML. Cap cache size and age. The Workbox registration in the guide is an example. Do not cache opaque responses blindly. Do not cache POST. Do not ship `Cache-Control: no-store` on non-sensitive pages; it blocks the back/forward cache. Prefer `no-cache` or `max-age=0` when you need freshness without forbidding storage.

Fonts: preload the critical WOFF2 with `crossorigin` even for same-origin fonts. Subset. Do not preload every face. Do not set `fetchpriority="high"` on fonts; they are already high priority.

Video: dimensions, poster, `preload="none"` when the user starts playback, modern source first, `loading="lazy"` off-screen. Preload the poster at high priority only when that poster is the LCP element. Do not autoplay large files. The sample `track` element is the accessibility requirement, not optional decoration.

Code-split with dynamic `import()`. Splitting vendor and app in Vite or webpack is an example of bundler configuration, not a required bundler.

### Other performance guides

- Batch analytics: `fetchLater` with `activateAfter` so many beacons become one. Do not fire a request per event during load.
- Break up long tasks: `scheduler.postTask` and a `TaskController` when you need priority and cancellation. `scheduler.yield()` alone does not replace priority scheduling.
- Foreground time: page-visibility entries so backgrounded time is not counted as attention. Do not treat a hidden tab as active use.
- Conditional async dependencies: top-level await to load a polyfill only when the feature is missing, without a hand-built orchestrator.
- On-device ML and data-parallel GPU work: WebGPU or WASM SIMD are options for heavy local compute. They are not a requirement to ship a model in the page. Keep them off the main thread.
- Defer rendering heavy content: `content-visibility: auto` on large blocks that are actually below the fold.
- Defer work until scroll ends: listen for `scrollend` instead of debouncing `scroll` when you fetch or write layout after the gesture.
- Decorative images: `image-set()` can offer AVIF or WebP and a 1x/2x density. The browser chooses. Do not ship only the 2x asset.
- Deprioritize background fetches: Fetch `priority: 'low'` for analytics and other work the current view does not need.
- Initial visibility: visibility performance entries tell you whether the document started hidden even if your script ran after the user focused the tab. Do not trust a late `document.visibilityState` read alone.
- Efficient background processing: pause canvas, WebGL, and high-frequency sockets when the component is off-screen, and resume when it returns.
- Faster SPA return visits: keeping a small, predictable set of views in the DOM (the guide's example is a 3-to-5 tab UI) can make the return transition cheaper than destroy-and-rebuild. Do not retain a large history of views. The tab count is the guide's scope limit, not a product requirement to have tabs.
- Flicker-free client experiments: `blocking=render` on a small experiment script so the user never sees the control paint and then swap. A large script here delays first render. Do not block render on a heavy experimentation framework.
- Full-session analytics: `fetchLater` for data that does not need a response and can wait until the page is left, including Core Web Vitals beacons.
- Identify heavy scripts and INP causes: Long Animation Frames, not the self-profiling API, as the cheaper trace. Split INP into input delay, processing, and presentation before you optimize a guess.
- Next page: speculation rules to prefetch or prerender a likely next document. Do not speculate on personalized or destructive URLs.
- Interaction and soft-navigation paint: measure contentful paint after a client navigation with the interaction id. The guide says not to join on `navigationId`, or you will miss paints that happened before the URL changed.
- Complex layouts: avoid layout reads during interaction in large grids. Containment and `content-visibility` are the tools named. A spreadsheet is the example, not a required UI.
- Large scenes: WebGPU or WebGL2 multi-draw for thousands of objects. Not a default for ordinary HTML.
- Lazy video and audio: defer the media, the poster, and preloaded metadata until the player is near the viewport.
- Image priority: high on the LCP candidate, low on the rest that still have to download.
- Preload priority: a preload does not by itself get the priority you want. Set `fetchpriority` relative to other preloads so a non-critical preload does not delay the LCP resource.
- Script priority: raise critical async scripts and lower late or non-essential ones. Do not raise all of them.
- Out-of-order HTML streaming: a later chunk, or a small script API, can fill a placeholder that streamed early. Do not wait to send the whole document before sending the shell.
- Resolution-optimized pseudo-elements: `image-set()` on `::before` and `::after` when a decorative image does not deserve an extra element.
- Schedule by priority: `scheduler.postTask` so input runs before background work, and so queued work can be aborted.

### Privacy

https://developer.chrome.com/docs/modern-web-guidance/guides/privacy/privacy

Privacy is a default, not a dialog the user must win. Do not push the work onto the user with a pile of choices. Collect the coarsest data that completes the current task, delete it when the purpose ends, and do not reuse it for a new purpose without a new consent. Guest checkout is the guide's example of not forcing an account. Noise or differential privacy is for aggregate stats, not an excuse to collect raw data. Explain the request next to the field. Ask for camera or location only with a reason, in context. `Clear-Site-Data` on logout. Opting out is as easy as signing up. No dark patterns.

Do not put tokens or other sensitive values in `localStorage`. Session cookies are `Secure`, `HttpOnly`, and `SameSite=Lax` unless you have a documented reason otherwise. Rate-limit endpoints that leak user data in bulk. Embedded third-party state uses the `Partitioned` attribute (CHIPS). Do not rely on unpartitioned `SameSite=None`.

You own your third parties. Audit what they request. A facade (static poster, iframe after a click) for a heavy player is this guide's pattern. `youtube-nocookie.com` is the guide's example of a less tracking embed, not a required host. Prefer a normal link over a social SDK. FedCM is the guide's direction for signed-in identity so the identity provider does not see the relying party before consent. Do not load third-party scripts on checkout or health pages unless they are required for that step.

`Permissions-Policy` disables camera, microphone, and geolocation except where the page needs them. `Referrer-Policy: strict-origin-when-cross-origin` is the guide's stated default.

### User experience

- Form factor: every control at least 24 by 24 CSS pixels (the guide cites WCAG 2.5.8). On a coarse pointer, at least 44 by 44 CSS pixels (WCAG 2.5.5 as cited). Inline links in a sentence are exempt. Size the label, not only the tiny checkbox glyph. Extend hit area with a pseudo-element and do not let those areas overlap or leave the screen. Component layout uses container queries. Media queries are for input type and user preferences, which a container cannot know. Keep content out of the safe-area insets so it does not sit under system UI. `text-wrap: balance` and `pretty` are for headings and body, not for every element.
- Natural interactions: every control shows hover, press, and keyboard focus as different states. Use `:focus-visible`. Do not remove `outline` without a replacement of at least 3:1 against the page (WCAG 1.4.11 as cited). `CanvasText` is the guide's suggested ring color because it follows `color-scheme` and forced colors. `currentColor` fails when the control's text matches the page. The sample's 150ms transitions and `scale: 0.97` are examples. Popovers should appear to open from the control that summoned them. Keyboard must reach every action a pointer can reach. Motion should respect the motion guide.
- Content first: do not open a newsletter modal or interstitial on load. A legally required notice, such as a cookie bar, is a non-modal strip covering well under 15% of the viewport, with a text dismiss control. A blocking dialog is for a consequential action (delete, pay, edit personal data). Do not insert content above the reading position or open a popover the user did not ask for. Reserve image and embed space. Each sticky bar stays under 12% of the viewport height. Do not stack several sticky bars. Hide the top bar while scrolling down and show it on scroll up. The scroll-state container query is the guide's no-script technique. The sample `z-index: 1` is an example.

### Visual design that sets a bar

- Color: do not use color alone for state (WCAG 1.4.1 as cited). Normal text at least 4.5:1. Large text (at least 24px, or at least 18.66px bold) and icons at least 3:1. UI boundaries and states at least 3:1 (WCAG 1.4.3 and 1.4.11 as cited). `prefers-contrast: more` only strengthens a design that already meets those minimums. It does not fix a failing default. Support light and dark with `prefers-color-scheme` and `color-scheme`. In forced colors, do not rely on shadows, gradients, or `border-image` to draw a boundary. `forced-color-adjust: none` only where the color is the information, and then the text and its background must still meet the minimums. Do not generate a tint by changing only the lightness channel in `oklch` or `lab` until browsers gamut-map. `color-mix()` in `oklab` with white or black stays in gamut but desaturates. Do not mix with neutrals in `oklch`. If you also nudge lightness, the guide says avoid going above 30% for that adjustment. Prefer a designed token over a generated tint.
- Typography: unitless `line-height` (the sample 1.5 is an example of the unitless form). `rem` or `em` for font size, not `px`. No fixed height on controls that contain text. The guide cites WCAG 1.4.12: no loss of content at line height 1.5, paragraph spacing 2em, letter spacing 0.12em, and word spacing 0.16em. Paragraphs at most about 80 characters. The sample `60ch` is because `ch` is the width of "0", which is wider than average. Do not justify text unless you also hyphenate, and hyphenation needs `lang`. No cursive for body text. No all-caps as the only emphasis. `text-wrap: balance` for short headings, `pretty` for long text, and neither on `*`. Fluid type with `clamp()`, maximum no more than 2.5 times the minimum, so zoom can still reach 200% (WCAG 1.4.4 as cited). Reflow at a 320 CSS pixel viewport without a horizontal scrollbar (WCAG 1.4.10 as cited). Do not set `white-space: nowrap` on running text.
- Dark mode: follow the user's `prefers-color-scheme` and set `color-scheme` so scrollbars and form controls match. Do not offer only a custom toggle that ignores the system unless the toggle is an explicit override, which is a separate guide.
- Contrast on a dynamic background: pick a text color that targets at least 4.5:1 against that solid color.
- Visually stable font fallbacks and mixed fonts: adjust fallback metrics so a swap or a mix does not reflow the line. This is a CLS control, not a demand for a particular foundry.
- Browser UI theming: theme selection, scrollbars, controls, and pickers in CSS before you rebuild them. Thumb versus track at least 3:1. Non-text adjacent colors at least 3:1.
- Scrollbar customization and high-contrast scrollbars: the same 3:1 thumb-to-track bar. High-contrast preference gets a more visible thumb. Do not leave the default thumb under 3:1 against the track.
- Text layout, precise alignment, equal-width lines, custom decorations: `text-wrap: balance` and font-metric alignment are for short headings and posters. They are optional typography, not a layout requirement for body copy.
- Complex shapes, cutouts, teasers, textures, visual effects: decorative. They must not be the only way to see a boundary, a focus ring, or text. Effects still owe 4.5:1 for normal text and 3:1 for icons, as the visual-effects guide restates.
- Canvas, WebGL shaders, HTML in a 3D scene, export from canvas: these are techniques for a visual that HTML/CSS cannot do. The guides warn that a CSS pixel size must be normalized into WebGL's coordinate space or the object draws hundreds of times too large. The 200px example is an illustration of that bug, not a required size. Canvas pixels are invisible to assistive tech, translation, and reader mode unless you expose the same content in HTML. Do not put the only copy of the UI in a canvas.

### Accessibility guides that constrain the above

- Accessibility orientation: semantic HTML, focus, forms, media, and testing. A custom focus indicator at least 3:1 against adjacent colors (WCAG 2.4.7 as cited).
- Accessible error announcement: keep `aria-invalid` in step with `:user-invalid`, so a screen reader does not hear an error before the field has been touched.
- Generated content: do not put real labels or state only in `content`. The alt-text argument on generated content is for decorative or supplementary text. Meaningful text stays in the DOM.
- OS text scale: do not set a root `font-size` on `html` or `:root`. The user's text scale has to come through. Text must resize to at least 200% without loss.

### UI atoms, components, and behaviors

These are recipes. Build one only when the product needs that widget. Shared rules: native element first, keyboard and screen-reader names, visible focus at least 3:1, reduced motion, and no hit target smaller than the UX guide (24px, or 44px on coarse pointers) unless that recipe states its own number. Stated exceptions: the forms orientation's 48px minimum for form controls; the sortable-table guide's minimum 24px on the sort button; the checkbox guide's label hit area of at least 44px by 44px while the drawn box may be smaller.

Atoms:

- Scroll progress: show position in the page or section. Do not steal the scrollbar's only affordance.
- Carousel slide effects: motion on enter, center, and exit is optional and must honor reduced motion.
- Component color scheme: a code block or media control may force light or dark without flipping the page. Set `color-scheme` on that subtree.
- Position-aware tooltips: the arrow flips with the fallback position. The tooltip itself must be hover, focus, and long-press reachable, not hover-only.
- Pull to reveal: a pull that uncovers a search field must not be the only way to reach search.
- Responsive tables: real header cells, and a small-screen layout that still associates headers. Do not flatten a data table into meaningless divs.
- Scroll-position widgets: a back-to-top control may appear after scroll. It remains a button with a name.
- Scroll shadows: show a fade only when that edge can still scroll.
- Shrinking header: the sample that animates from 200px to 50px over 150px of scroll is an example distance, not a required header size.
- Single-line overflow: truncate with an ellipsis only when the full string is still available to assistive tech and, when needed, a tooltip or title the keyboard can reach.
- Sticky headers that know they are stuck: a shadow or color change on the stuck state is styling. Contrast rules still apply.
- Icons: prefer a technique you can theme from CSS, that stays sharp, and that is exposed or hidden on purpose. Icon contrast at least 3:1 in both schemes. Decorative icons are hidden from assistive tech.
- Viewport-aware dropdowns: flip at the viewport edge instead of painting off-screen. Keep keyboard order.

Components:

- Accordion: native `details` unless you truly need a different behavior. Exclusive mode is the `name` attribute. Animation is optional.
- Card: adapt to the container's size, not the viewport alone.
- Carousel: scroll-snap, not a scripted transform that traps keyboard users. The guide cites a 24px target circle that must not overlap neighbors, and 3:1 for the non-text controls.
- Menu and context menu and application menu bar: keyboard model of the platform (arrows, escape, typeahead). A menu is not a list of links styled to look like one if the keys differ. At 375px the guide says a submenu must not cover its own trigger.
- Scrollspy: the current section is reflected in the nav, including for assistive tech, not only by color.
- Progress bar and progress ring: native `progress` where the state is determinate or indeterminate. Center content in a ring must not be the only state text.
- Toolbar: a grouped set of controls, one tab stop with arrows inside, focus contrast meeting 3:1.
- Hovercard: supplemental preview on hover, focus, or long-press. It must not be required to operate the link. Interactive content inside it has to be reachable.
- Breadcrumbs: a real navigation trail. Text contrast 4.5:1. Focus ring at least 3:1.
- Copy button: copies from the named element and reports success in text, not only by a color flash.
- Tours: tethered overlays that stay put while the user acts. Text still works at 200% zoom.
- Toasts: not the only channel for an error that must be acted on. Stack, do not cover the page, and remain visible at 200% text size.
- Dark-mode toggle: an explicit override of the system scheme for this site, stored without becoming a tracking identifier. The system preference remains the default before the user chooses.
- Dialog: native `dialog`, focus trap when modal, restore focus, platform dismiss (Escape, and the platform back gesture where the behavior guide says so).
- Spinner: `progress` or an equivalent exposed busy state, reduced motion, and a compositor-friendly animation. Do not convey busy only with motion.
- Navigation drawer: dismiss by the platform gestures the guide names (swipe, tap outside, Escape). Focus moves in and back.
- Site navigation: current page indicated by more than color. Adapts by container or viewport without dropping the current item's name.
- Stack drill-down: history stays in sync with the stack. Back means back.
- Checkbox styling: native input. Checked and indeterminate marks at least 3:1. Focus at least 3:1. The label's hit target at least 44px by 44px.
- Tabs: a tab pattern, not a fake one made of links, and a way to reach tabs that do not fit, without losing the selected tab.

Behaviors:

- Scroll entry and exit effects, parallax, scrollytelling, snap highlights, snap feedback, and snap state: decorative motion tied to scroll. Reduced motion wins. Do not hide required content until a scroll effect runs.
- Anchor-positioned tab underline: move the indicator between tabs. The selected tab is still exposed in accessibility state, not only by the underline.
- Entry and exit, top-layer animation, directional navigation, group transitions, scoped component transitions, stagger: animate `display` and top-layer changes without removing the element from the accessibility tree early. Respect reduced motion. The sibling-index stagger feature-detection example uses `0.1s` as a sample delay, not a required duration.
- Drag, drag-and-drop reorder, swipe to remove, swipe to reveal: pointer gestures have a keyboard equivalent. Reorder preserves DOM state and accessible order. Swipe does not fire a destructive action if the gesture was only meant to reveal buttons.
- Cross-document transitions: do not start the transition until the CSS, the critical script, and the first view's HTML are ready. Otherwise the transition shows a broken frame.
- Same-document transitions: morph persistent elements in an SPA. Optional. Do not use it as an excuse to rebuild the page in a way that loses focus.
- Custom button actions and declarative dialog or popover control: a button wired with invoker or command attributes instead of a click listener, when the platform can express it. Do not invent a non-button trigger.
- Dynamic sort and sortable tables: sorting is progressive enhancement on a real table. Announce the new order. Sort control at least 24px, with `:focus-visible`.
- Highlight ranges: search hits, spelling, or carets. Contrast at least 4.5:1 for text under 18 point or 14 point bold, as that guide states. The guide allows the highlight contrast to fall below 3:1 only when another visual indicator carries the meaning.
- Interactive reveal: a pointer spotlight is extra. The information is still available without it, and the page still works at 200% zoom.
- Interest previews: hover, focus, or long-press may preview a button's effect. The preview is not the activation.
- Light-dismiss and platform dismiss and scroll lock: a modal can close on backdrop click and on Escape or the platform back gesture. The page underneath does not scroll. Do not trap scroll by accident on a non-modal popover.
- Motion: compositor-friendly properties, and `prefers-reduced-motion`.
- Move a node without losing state: reparent with the platform's move operation so iframes, focus, and animations survive. A top-layer dialog stays open across that move if the persistent-top-layer guide applies.
- Physics easing: a spring is optional polish. It does not override reduced motion.
- Scroll target on load: the initial scroll position is in the content (a fragment or the platform's scroll target), not a jump after load that shifts layout.
- Tooltips on interest: hover, focus, and long-press. Not click-only, and not hover-only.
- Search hidden content: accordions, tabs, and "read more" must still open for find-in-page, be indexable, honor fragment links, and stay accessible. Do not use `display: none` in a way that breaks those, if the guide's content-visibility or details pattern can keep the text discoverable.
- Spatial navigation: arrow keys follow the layout, including a grid, and do not fight the platform's own arrow behavior inside inputs and menus.
- Two-dimensional panning: a map or canvas may pan on both axes in one gesture. Do not force a single-axis lock unless the content is a normal scroller.
- Programmatic scroll completion: run the follow-up effect after the smooth scroll ends, not on a guessed timeout.

### Security guides that this performance and forms work must not undo

Fetched and read at the normative level. They are not a passkey tutorial in this summary.

- Security orientation: CSP with Trusted Types (`require-trusted-types-for 'script'`), no pass-through policy, `frame-ancestors` paired with `X-Frame-Options` when you do not embed, `__Host-` or `__Secure-` cookies, `HttpOnly`, `SameSite=Lax` by default, `SameSite=None; Secure; Partitioned` only for a real third-party embed. `postMessage` checks `event.origin` and sets a target origin. `wss://` for public sockets. No tokens in the socket URL. Report-only before enforce. Do not log secrets in CSP reports. COOP, CORP, and fetch-metadata isolation are the guide's deployment sequence. HSTS the guide writes as `max-age=31536000; includeSubDomains; preload`. `X-Content-Type-Options: nosniff`. Referrer policy `strict-origin-when-cross-origin`. Permissions-Policy off by default. This is the page that forbids weakening CSP to chase a metric.
- Trusted Types and sanitize-untrusted-HTML: assign through a named policy or through `setHTML()` / `Document.parseHTML()`, which sanitize without a policy. A pass-through policy is a DO NOT. If the Sanitizer API is missing, load a library such as DOMPurify only in that fallback branch. Sanitize on the server too when the same HTML is rendered elsewhere. Do not turn sanitizing off because it costs a frame.
- Passkeys, WebCrypto, local-network access, connection allowlists, and email verification are separate product features. Do not add them because a performance guide mentioned third parties. Do not put secrets in URLs.

### Hub guides outside the deep topic list

Fetched. Not production requirements for an ordinary HTML page:

- WebAssembly: compiling C or C++ with Emscripten is a technique for existing native code. Not a default frontend step.
- PWA install and origin migration: install uses the browser's consent UI. Origin migration preserves OS shortcuts. Optional.
- Built-in AI (language detector, translator, summarizer, prompt): on-device APIs. Do not send text to them that the privacy guide says you should not collect. The translator guide says not to use the deprecated `window.ai.translator` namespace.
- WebMCP: exposing forms or functions as tools for an agent is opt-in. Do not expose a mutating action without the same CSRF, auth, and confirmation you would require of a human.

## Thresholds the page states

Contrast and zoom, repeated across guides:

- Normal text: 4.5:1. Large text: 3:1, where large means at least 24px or at least 18.66px bold. Icons, UI boundaries, focus rings, scrollbar thumbs, and non-text states: 3:1. Highlighted text under 18 point or 14 point bold: 4.5:1, with the highlight guide's exception below 3:1 only when another indicator exists.
- Text resize: at least 200% without loss. Reflow at 320 CSS pixels wide. Fluid-type maximum no more than 2.5 times the minimum, because browser zoom up to 500% must still be able to reach that 200%.
- Text spacing the typography guide cites: line height 1.5, spacing after paragraphs 2em, letter spacing 0.12em, word spacing 0.16em.
- Line length: about 80 characters. Sample cap `60ch` is an example of how to approximate that.
- OS text scale: do not set a root font size. The accessibility guide also says test 200% zoom.

Hit targets, which disagree by guide. Do not collapse them:

- User-experience form factor: at least 24 by 24 CSS pixels, and at least 44 by 44 CSS pixels for a coarse pointer.
- Forms orientation: at least 48px. Sample CSS also uses 52px under `pointer: coarse` and a control font size of at least 1rem (16px).
- Checkbox component: label target at least 44px by 44px.
- Sortable table: sort button at least 24px.
- Carousel: a 24px circle centered on the control must not overlap the next target.

UX chrome:

- A legally required notice: well under 15% of the viewport, non-modal.
- Each sticky bar: under 12% of the viewport height.
- Menu guide: at 375px a submenu must not cover its trigger.

Performance orientation heuristic, not a Core Web Vital:

- Under 50 milliseconds: run synchronously.
- 50 milliseconds through 250 milliseconds: slice and `scheduler.yield()`.
- Over 250 milliseconds: worker.
- The sample that yields every 50 loop iterations is an example.
- SPA view retention example: 3 to 5 views.
- Tint generation: avoid a lightness adjustment above 30% when mixing.
- HSTS sample in the security guide: `max-age=31536000`.

This hub states no Lighthouse score gate and no Core Web Vitals 2.5 second, 200 millisecond, or 0.1 cutoff. Those live on the Web Vitals articles.

## What this source does not say

It does not require React, Next.js, server components, Tailwind, a design system, or an image CDN. `picture`, AVIF, WebP, JPEG XL, Workbox, Vite, webpack, DOMPurify, and YouTube's no-cookie host are named techniques or examples. It does not say to disable CSP, Trusted Types, or escaping to improve INP or LCP. It does not set a Core Web Vitals budget. It does not say every page needs a carousel, a custom select, a service worker, a passkey, or an on-device model. Decorative guides are optional. Where sample code shows a duration, a pixel width, or a z-index, that number is an example unless this summary lists it under thresholds.

Not fully line-read: code fences inside the 213 exports. Optimization essays linked from inside guides (MDN, WCAG primary sources, web.dev metric articles) were not re-fetched except where this ingest's other two sources already covered them.

## Child URLs read

Hub, read in full:

- https://developer.chrome.com/docs/modern-web-guidance/guides

Every guide linked from that hub was fetched as `URL.md.txt`. Count: 213. Categories and counts: visual-design 22, ui-atoms 13, ui-components 23, ui-behaviors 40, user-experience 3, forms 19, html 8, css 18, js 6, performance 29, accessibility 4, security 17, privacy 1, pwa 2, built-in-ai 4, webmcp 3, wasm 1.

Fully read as normative prose (samples not reproduced): the HTML, CSS, JavaScript, forms, and performance orientation pages; the privacy page; the three user-experience pages; color and typography; and the security orientation's policy sections plus Trusted Types and HTML sanitizing.

The other 213-minus-those pages were fetched whole. Their rule in this file comes from the guide's own headings and DO/DON'T lines, not from the title on the hub alone.

### URL list

- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/adapt-scrollbar-to-contrast-preferences
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/apply-webgl-shaders
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/color
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/complex-shapes
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/custom-text-decorations
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/customize-scrollbar-color-and-thickness
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/dark-mode
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/interactive-content-in-3d-scenes
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/contrast-color
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/equal-width-text-lines
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/export-html-media-from-canvas
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/expose-canvas-content-to-browser-features
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/improve-text-layout-and-legibility
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/precise-text-alignment
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/shaped-cutouts
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/teaser
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/browser-ui-theming
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/typography
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/visual-effects
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/visually-stable-font-fallbacks
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/visually-stable-mixed-fonts
- https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/visually-texture-content
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-atoms/scroll-progress-indicator
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-atoms/carousel-slide-effects
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-atoms/component-specific-light-dark-theme
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-atoms/position-aware-tooltips
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-atoms/pull-to-reveal
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-atoms/responsive-table
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-atoms/scroll-position-aware-elements
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-atoms/scrollability-affordance-hints
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-atoms/shrinking-header-on-scroll
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-atoms/single-line-overflow
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-atoms/state-aware-sticky-headers
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-atoms/icons
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-atoms/viewport-aware-dropdowns
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/accordion
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/card
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/carousel
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/menu
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/scrollspy
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/progress
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/toolbar
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/app-menus
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/hovercard
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/breadcrumbs
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/context-menu
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/copy-button
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/persistent-app-tours
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/persistent-toast-notifications
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/dark-mode-toggle
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/dialog
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/spinner
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/navigation-drawer
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/progress-ring
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/navbar
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/stack-drill-down
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/checkbox
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/tabs
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/scroll-entry-exit-effects
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/anchor-positioning-tab-underline
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/animate-element-entry-exit
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/animate-to-from-top-layer
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/drag
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/parallax-scroll-effects
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/carousel-snap-highlights
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/consistent-cross-document-transitions
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/dynamic-sibling-animations
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/cross-document-transitions
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/custom-button-actions
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/declarative-dialog-popover-control
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/directional-navigation-transitions
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/dynamic-sort
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/highlight-text-ranges
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/interactive-content-reveal
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/interest-triggered-action-previews
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/light-dismiss-a-dialog
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/motion
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/move-dom-element-without-losing-state
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/persistent-top-layer-ui
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/physics-based-easing
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/platform-controls-dismiss-dialog
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/prevent-page-scroll-under-modal-dialog
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/drag-and-drop
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/same-document-transitions
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/scoped-component-transitions
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/scroll-snap-realtime-feedback
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/scroll-snap-state-sync
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/scrollytelling
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/search-hidden-content
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/scroll-target-on-load
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/interest-triggered-tooltips
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/group-element-transitions
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/sortable-table
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/spatial-navigation
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/swipe-to-remove
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/swipe-to-reveal
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/scroll-completion-effects
- https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/2d-panning
- https://developer.chrome.com/docs/modern-web-guidance/guides/user-experience/form-factor-adaptation
- https://developer.chrome.com/docs/modern-web-guidance/guides/user-experience/natural-interactions
- https://developer.chrome.com/docs/modern-web-guidance/guides/user-experience/content-first-noise-reduction
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/animated-select-picker
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/brand-consistent-forms
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/slider
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/branded-select-styling
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/autofill-payment-form
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/autofill-sign-in-form
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/autofill-sign-up-form
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/switch
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/autofill-address-form
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/custom-select-picker-layouts
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/autofill-highlight-inputs
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/form-fields-automatically-fit-contents
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/forms
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/ime-safe-enter-submit
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/required-field-feedback
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/rich-media-picker
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/select-menu-interaction
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/sms-otp-form
- https://developer.chrome.com/docs/modern-web-guidance/guides/forms/validate-input-after-interaction
- https://developer.chrome.com/docs/modern-web-guidance/guides/html/accessible-web-components
- https://developer.chrome.com/docs/modern-web-guidance/guides/html/custom-elements
- https://developer.chrome.com/docs/modern-web-guidance/guides/html/form-associated-custom-elements
- https://developer.chrome.com/docs/modern-web-guidance/guides/html/html
- https://developer.chrome.com/docs/modern-web-guidance/guides/html/prerendering-custom-elements
- https://developer.chrome.com/docs/modern-web-guidance/guides/html/shadow-dom
- https://developer.chrome.com/docs/modern-web-guidance/guides/html/styling-web-components
- https://developer.chrome.com/docs/modern-web-guidance/guides/html/web-components
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/animate-to-intrinsic-sizes
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/calculate-with-intrinsic-sizes
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/child-state-based-styling
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/atrule-support-conditionals
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/content-based-styling
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/css-layout
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/css
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/design-token-reactivity
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/fluid-scaling
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/individual-transform-properties
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/overflow-clipping-control
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/reduce-style-repetition
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/responsive-design
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/selector-atrule-combinations
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/usage-aware-component-variations
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/size-aware-styling
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/style-parent-with-has
- https://developer.chrome.com/docs/modern-web-guidance/guides/css/dynamic-sibling-styling
- https://developer.chrome.com/docs/modern-web-guidance/guides/js/calculate-event-differentials
- https://developer.chrome.com/docs/modern-web-guidance/guides/js/capture-location-agnostic-data
- https://developer.chrome.com/docs/modern-web-guidance/guides/js/coordinate-global-events
- https://developer.chrome.com/docs/modern-web-guidance/guides/js/js
- https://developer.chrome.com/docs/modern-web-guidance/guides/js/sort-high-precision-timestamps
- https://developer.chrome.com/docs/modern-web-guidance/guides/js/support-global-calendar-systems
- https://developer.chrome.com/docs/modern-web-guidance/guides/wasm/cpp-on-the-web
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/break-up-long-tasks
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/calculate-total-foreground-time
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/conditional-async-dependencies
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/batch-analytics-events
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/defer-rendering-heavy-content
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/defer-work-until-scroll-ends
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/deliver-optimized-decorative-images
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/deprioritize-background-fetches
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/detect-initial-visibility-state
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/efficient-background-processing
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/faster-spa-view-transitions
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/flicker-free-client-side-ab-testing
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/identify-inp-causes
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/identify-heavy-scripts
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/improve-next-page-load-performance
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/lazy-load-video-and-audio
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/interaction-paint-timing
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/optimize-image-priority
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/optimize-preload-priority
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/optimize-script-priority
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/interactions-in-complex-layouts
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/out-of-order-html-streaming
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/performance
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/full-session-analytics
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/large-scene-rendering
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/resolution-optimized-pseudo-elements
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/custom-ml-model-inference
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/data-parallel-computation
- https://developer.chrome.com/docs/modern-web-guidance/guides/performance/schedule-tasks-by-priority
- https://developer.chrome.com/docs/modern-web-guidance/guides/accessibility/accessibility
- https://developer.chrome.com/docs/modern-web-guidance/guides/accessibility/accessible-error-announcement
- https://developer.chrome.com/docs/modern-web-guidance/guides/accessibility/accessible-generated-content
- https://developer.chrome.com/docs/modern-web-guidance/guides/accessibility/respect-os-text-scale
- https://developer.chrome.com/docs/modern-web-guidance/guides/security/validate-origins
- https://developer.chrome.com/docs/modern-web-guidance/guides/security/client-side-encryption
- https://developer.chrome.com/docs/modern-web-guidance/guides/security/local-network-access
- https://developer.chrome.com/docs/modern-web-guidance/guides/security/passkey-authentication
- https://developer.chrome.com/docs/modern-web-guidance/guides/security/passkey-conditional-create
- https://developer.chrome.com/docs/modern-web-guidance/guides/security/passkey-management
- https://developer.chrome.com/docs/modern-web-guidance/guides/security/passkey-reauthentication
- https://developer.chrome.com/docs/modern-web-guidance/guides/security/passkey-registration
- https://developer.chrome.com/docs/modern-web-guidance/guides/security/passkeys
- https://developer.chrome.com/docs/modern-web-guidance/guides/security/trusted-types
- https://developer.chrome.com/docs/modern-web-guidance/guides/security/quick-sign-ins
- https://developer.chrome.com/docs/modern-web-guidance/guides/security/restrict-outbound-connections
- https://developer.chrome.com/docs/modern-web-guidance/guides/security/sanitize-untrusted-html
- https://developer.chrome.com/docs/modern-web-guidance/guides/security/secure-external-subresources
- https://developer.chrome.com/docs/modern-web-guidance/guides/security/digital-signatures
- https://developer.chrome.com/docs/modern-web-guidance/guides/security/verify-email-ownership
- https://developer.chrome.com/docs/modern-web-guidance/guides/security/security
- https://developer.chrome.com/docs/modern-web-guidance/guides/privacy/privacy
- https://developer.chrome.com/docs/modern-web-guidance/guides/pwa/install-web-app
- https://developer.chrome.com/docs/modern-web-guidance/guides/pwa/migrate-web-app-origin
- https://developer.chrome.com/docs/modern-web-guidance/guides/built-in-ai/language-detection
- https://developer.chrome.com/docs/modern-web-guidance/guides/built-in-ai/language-model
- https://developer.chrome.com/docs/modern-web-guidance/guides/built-in-ai/summarizer
- https://developer.chrome.com/docs/modern-web-guidance/guides/built-in-ai/translator
- https://developer.chrome.com/docs/modern-web-guidance/guides/webmcp/agentic-forms
- https://developer.chrome.com/docs/modern-web-guidance/guides/webmcp/agentic-javascript-tools
- https://developer.chrome.com/docs/modern-web-guidance/guides/webmcp/webmcp

## Source

Chrome Developers, "Modern Web Guidance guides", published December 1, 2026. https://developer.chrome.com/docs/modern-web-guidance/guides. Guide text CC BY 4.0 and sample code Apache 2.0, as stated by the README of https://github.com/GoogleChrome/modern-web-guidance, which the hub links. Captured 2026-12-03.
