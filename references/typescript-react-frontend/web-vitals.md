# Web Vitals

> Captured: 2026-12-03 from https://web.dev/articles/vitals
> Philip Walton, Google. Published May 4, 2020. Last updated October 31, 2024 (page footer: 2024-10-31 UTC). Except as otherwise noted, the page content is licensed under Creative Commons Attribution 4.0, and code samples under the Apache License 2.0. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-react-frontend/web-vitals.md` from this summary.

## What this source is

Web Vitals is Google's attempt to shrink the performance-metric catalog to a small set that every site owner can track. Core Web Vitals are the subset that applies to all pages, is measured in the field, and is surfaced in Google tools. The current set covers loading, interactivity, and visual stability. The set can change. The article is the overview; element membership, interaction types, and the layout-shift formula are defined on the linked metric pages, which were read for this summary and are marked as child sources below.

## Rules

Core Web Vitals today are Largest Contentful Paint (LCP), Interaction to Next Paint (INP), and Cumulative Layout Shift (CLS). All three are stable. First Input Delay was retired when INP became a stable Core Web Vital in 2024. A stable metric can still be replaced later.

Judge a page at the 75th percentile of page loads, split by mobile and desktop. A compliance tool should treat the page as passing only when that percentile meets the recommended target for all three metrics. The measurement section also says to check that pages meet the thresholds for at least 75% of page visits. Field data is the source of truth. Lab data is for development and for catching regressions before release. Device, network, other processes, and how the person actually uses the page all move the scores, and each metric can change because of interaction. Lab measurement does not replace field measurement.

Own real-user monitoring is strongly recommended. The Chrome User Experience Report is anonymized and powers Chrome DevTools, PageSpeed Insights, and Search Console, but it is not per-pageview telemetry. JavaScript measurement through public APIs can disagree with CrUX. The easiest matching implementation the article names is the `web-vitals` library (`onLCP`, `onINP`, `onCLS`). That call pattern, and sending the payload with `sendBeacon` or `fetch` to an `/analytics` endpoint, is an example, not a required backend. The underlying metric guides are an allowed alternative.

In the lab, Chrome DevTools can measure LCP, INP, and CLS. Lighthouse can measure LCP and CLS. Lighthouse does not measure INP because a lab load has no user input. Total Blocking Time is the lab proxy the article names. Improving TBT may improve field INP. TBT is not a Core Web Vital: it is not field-measurable and it is not itself a user-centric outcome.

Time to First Byte and First Contentful Paint are supporting loading metrics used to diagnose LCP (slow server response and render-blocking resources). They are not Core Web Vitals. Supporting metrics may change more often than the core set.

Lifecycle, as the article defines it:

- Experimental: the metric may still change a lot. Community feedback matters most here. INP started here to cover runtime responsiveness more broadly than FID.
- Pending: the metric has a defined path to stable. Hold this phase for a minimum of six months. INP moved from experimental to pending in 2023 with the intent to retire FID.
- Stable: eligible to be a Core Web Vital. Bug fixes and definition changes are allowed. Stable Core Web Vitals will not change more than once per year, with notice in the metric doc and its changelog. Core Web Vitals are included in assessments.

Definitions and thresholds of the core set should be treated as stable, with prior notice and a yearly cadence. Other Web Vitals may move faster. Changes are logged in the public Chromium speed-metrics changelog linked from the article.

### LCP, as the vitals article states it

LCP measures loading. A good experience has LCP within 2.5 seconds of when the page first starts loading.

### LCP, as the linked definition page states it

LCP is the render time of the largest image, text block, or video visible in the viewport, relative to when the user first navigated to the page. The clock includes unload of the previous page, connection setup, redirects, and other TTFB delay. That is why field and lab numbers diverge.

Elements considered:

- `img`, using the first frame for animated content such as a GIF or animated PNG
- `image` inside `svg`
- `video`, using the poster load time or the first-frame presentation time, whichever is earlier
- an element whose background image is a CSS `url()`, not a gradient
- block-level elements that contain text nodes or other inline text children

A full `svg` element is not an LCP candidate. An `img` whose source is an SVG file is. Chromium also drops candidates users are unlikely to see as content: opacity 0, elements that cover the full viewport and read as background, and low-entropy placeholder images. Those heuristics can differ from First Contentful Paint, which may count placeholders and full-viewport images that LCP ignores.

Size is the portion visible in the viewport. Clipped or overflow-hidden parts do not count. A resized image reports the smaller of the visible size and the intrinsic size. Text uses the smallest rectangle that holds the text nodes. Margins, padding, and borders do not count. Each text node belongs only to its nearest block-level ancestor.

The browser emits a new `largest-contentful-paint` entry when the largest rendered, visible candidate changes. Images that have not loaded, and text still in the font block period, are not rendered yet. If the current largest element leaves the viewport or the DOM, it stays the LCP element until something larger is rendered. Report only the latest entry. New entries stop when the user taps, scrolls, or presses a key. Google tools do not report LCP for a page that loaded in a background tab. Later changes to an element's size or position do not create a new candidate; only the initial in-viewport size and position count. An image that starts off-screen and then moves on-screen may never be reported. An element that starts in view and is later pushed out still reports its initial in-viewport size.

Cross-origin images without `Timing-Allow-Origin` used to expose load time rather than render time, which could make an API-reported LCP look earlier than FCP. From Chrome 133 a coarsened render time is available even without that header. The page still recommends `Timing-Allow-Origin` where possible.

A good LCP is 2.5 seconds or less, at the 75th percentile, split by mobile and desktop. The image on that page says poor values are greater than 4.0 seconds, with the band between needing improvement. The vitals overview article does not state the 4.0 second poor cutoff in text.

### INP, as the vitals article states it

INP measures interactivity. A good experience is an INP of 200 milliseconds or less.

### INP, as the linked definition page states it

INP observes the latency of click, tap, and keyboard interactions across the whole visit and reports one value that all, or nearly all, interactions were under. It does not measure hover, zoom, or scrolling, except where those gestures also include a click, tap, or key press. It does not wait for later network fetches or other async UI updates. It measures until the next paint is no longer blocked.

An interaction is the group of event handlers for one logical gesture. A tap can include pointer down, pointer up, and click. A keystroke can include keydown, keypress, and keyup. Latency is the longest event duration in that group, from the start of the interaction until the browser can paint the next frame. If there is no frame to paint, the interaction ends when the browser would have been able to paint. The duration splits into input delay (time until the first callback runs), processing duration (the callbacks in that frame), and presentation delay (time after the callbacks until the frame is on screen). Native controls and CSS-driven controls count, not only JavaScript handlers. Interactions inside iframes count for the top-level page. The Event Timing API does not see inside iframes, so CrUX and a page's own RUM can disagree unless child frames report their entries up.

For most pages the worst interaction is the INP. On pages with many interactions, one highest interaction is ignored for every 50 interactions, so a single hiccup does not define a busy page. Most visits have 50 or fewer interactions, so the worst interaction is what is usually reported. The page's INP is finalized when the user leaves. The 75th percentile of page views is what you compare to the threshold.

A good INP is below or at 200 milliseconds. Above 200 milliseconds and at or below 500 milliseconds needs improvement. Above 500 milliseconds is poor. Same 75th-percentile, mobile-and-desktop split. The vitals overview states only the good band.

FID measured only the input delay of the first interaction. INP covers every interaction and the full path to the next paint. The INP page notes that Chrome usage data shows 90% of time on a page is after load, which is why a load-only responsiveness metric is not enough.

Event Timing entries shorter than 104 milliseconds are not reported by a PerformanceObserver by default. `durationThreshold` can be lowered, but not below 16 milliseconds. Also observe `first-input` so a page with only short interactions still reports an INP. The page says a perfect percentile needs every sample, which can be expensive, and that keeping the worst 10 interactions is a common approximation for a high percentile such as the 98th. That 98th percentile is how the metric is calculated across interactions on one page, not a replacement for the 75th percentile across page views.

Lighthouse cannot produce INP. TBT is a reasonable lab proxy and not a substitute.

### CLS, as the vitals article states it

CLS measures visual stability. A good experience is a CLS of 0.1 or less.

### CLS, as the linked definition page states it

CLS is the largest burst of unexpected layout-shift scores over the whole page life, not the sum of every shift. A layout shift is a visible element changing its start position from one frame to the next. Adding a node, or resizing an element, does not count unless some other visible element moves. A burst (session window) is one or more shifts with less than 1 second between them and at most 5 seconds of total window duration. The largest burst is the window whose shift scores add up to the most. An older definition summed every shift for the whole page life. Some tools can still show that older number.

The score of one shift is impact fraction times distance fraction. Impact fraction is the viewport area covered by the union of the unstable element's visible region before and after, divided by the viewport. Distance fraction is the greatest distance any unstable element moved, horizontally or vertically, divided by the viewport's larger dimension. Worked examples on the page (0.75 times 0.25, 0.5 times 0.14, 0.60 times 0.3) illustrate the formula. They are not targets.

Shifts within 500 milliseconds of user input set `hadRecentInput` and can be excluded. User-initiated movement is not inherently bad. If a click starts a slow request, reserve space immediately and show a loading state instead of inserting the result above existing content later. Transforms and similar animation techniques that do not change layout position are the page's suggested way to move things without scoring a shift.

A good CLS is 0.1 or less at the 75th percentile, mobile and desktop. The image caption says poor values are greater than 0.25. The vitals overview does not state 0.25. Lab tools usually only see shifts during load, so their CLS can be lower than field CLS. On restore from the back/forward cache, CLS should reset to zero because that is a new visit. Shifts inside iframes count for the metric even when the Layout Instability API does not surface them to the parent. Report CLS when the page is backgrounded, not only on unload, and let the analytics backend compute the final value.

## Thresholds the page states

From https://web.dev/articles/vitals (body text):

- Good LCP: within 2.5 seconds of when the page first starts loading.
- Good INP: 200 milliseconds or less.
- Good CLS: 0.1 or less.
- Evaluation point: 75th percentile of page loads, segmented across mobile and desktop. Passing requires all three. The measurement section also says at least 75% of page visits.
- Pending lifecycle phase: minimum of six months.
- Stable Core Web Vitals: will not change more than once per year.

From https://web.dev/articles/lcp (child):

- Good LCP: 2.5 seconds or less, same 75th-percentile split.
- Poor LCP: greater than 4.0 seconds (stated in the threshold image's text on that page, not in the vitals overview body).

From https://web.dev/articles/inp (child):

- Good: at or below 200 milliseconds.
- Needs improvement: above 200 milliseconds and at or below 500 milliseconds.
- Poor: above 500 milliseconds.
- Outlier rule: ignore one highest interaction for every 50 interactions.
- Event Timing default: entries below 104 milliseconds are not reported; `durationThreshold` cannot go below 16 milliseconds.
- Keeping the worst 10 interactions is described as a common approximation, not a required sample size.
- 90% of a user's time on a page is after load (Chrome usage data cited on that page).

From https://web.dev/articles/cls (child):

- Good: 0.1 or less, same 75th-percentile split.
- Poor: greater than 0.25 (image caption on that page).
- Session window: gaps under 1 second, window at most 5 seconds.
- `hadRecentInput` window: 500 milliseconds.
- Score formula: impact fraction times distance fraction. The decimal products in the examples are illustrations.

The vitals article states no Lighthouse performance-score gate.

## What this source does not say

It does not require a framework, React Server Components, an image CDN, or a particular analytics vendor. The `web-vitals` snippet is one way to measure, not the only legal implementation. It does not say a Lighthouse score of any particular number is required. It does not say lab TBT may replace field INP in a launch decision. It does not define the poor bands for LCP, INP, or CLS in the overview article itself. It does not say to disable escaping, CSP, or other protections to improve a score. It does not give optimization procedures; it links to separate optimize-LCP, optimize-INP, and optimize-CLS guides, which were not fetched. The research article "Defining the Core Web Vitals metrics thresholds" was not fetched. CrUX-versus-RUM difference pages were not fetched.

## Child URLs read

Fully read for definitions and thresholds (code samples not reproduced):

- https://web.dev/articles/vitals
- https://web.dev/articles/lcp
- https://web.dev/articles/inp
- https://web.dev/articles/cls

Linked from the article and not read: optimize-lcp, optimize-inp, optimize-cls, top-cwv, ttfb, fcp, tbt, fid, vitals-tools, vitals-measurement-getting-started, vitals-field-measurement-best-practices, defining-core-web-vitals-thresholds, crux-and-rum-differences, user-centric-performance-metrics, and the Chromium metrics changelog.

## Source

Philip Walton, "Web Vitals", web.dev, published May 4, 2020, last updated October 31, 2024. https://web.dev/articles/vitals. Content CC BY 4.0; code samples Apache 2.0. Metric membership and formulas from the linked LCP, INP, and CLS articles on web.dev, captured the same day.
