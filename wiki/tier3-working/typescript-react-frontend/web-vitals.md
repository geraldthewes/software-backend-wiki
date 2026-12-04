# Web Vitals (Tier 3)

> **Tier 3** | Source: web.dev, "Web Vitals" (Philip Walton; metric pages for LCP, INP, and CLS) | Authority: working

## Summary

This is a Tier 3 working page. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on how software is built. `wiki/tier1-sources/swebok-v4/ka12-quality.md` wins on quality attributes: a faster paint does not outrank correctness, accessibility, or security. A performance article does not waive OWASP (`wiki/tier1-sources/owasp/a03-injection.md`, `wiki/tier1-sources/owasp/a05-security-misconfiguration.md`). Do not turn off escaping, Trusted Types, or Content Security Policy to chase LCP, INP, or CLS.

Web Vitals is Google's short list of field metrics for loading, responsiveness, and visual stability. The current Core Web Vitals are LCP, INP, and CLS, all stable. Pass or fail a page at the 75th percentile of real page loads, separately for mobile and desktop, and only if all three are in the good band. Lab tools, including Lighthouse, do not replace that field check. Lighthouse does not measure INP. This page states no Lighthouse score gate.

## Key Concepts

Good targets stated on the overview:

| Metric | What it measures | Good |
| --- | --- | --- |
| LCP | Loading. Render time of the largest in-viewport image, text block, or video, including TTFB, redirects, and connection setup | Within 2.5 seconds of navigation start |
| INP | Interactivity. Latency from a click, tap, or key press until the next paint, across the visit | 200 milliseconds or less |
| CLS | Visual stability. Largest burst of unexpected layout shifts | 0.1 or less |

The overview does not print the poor cutoffs. The metric pages do. LCP poor is greater than 4.0 seconds. INP needs improvement above 200 milliseconds through 500 milliseconds, and is poor above 500 milliseconds. CLS is poor above 0.25. Use those bands only as those pages state them. Do not invent a fourth cutoff.

LCP candidates are `img` (first frame if animated), `image` inside `svg`, `video` (poster or first frame, whichever is earlier), a CSS `url()` background but not a gradient, and block-level text containers. Not candidates: a full `svg` element, opacity 0, full-viewport backgrounds, and low-entropy placeholders. Size ignores clipped overflow, margins, padding, and borders. Images use the smaller of visible size and intrinsic size. Reporting stops on tap, scroll, or key press. Later size or position changes do not create a new candidate. Do not report LCP for a background-tab load.

INP ignores hover, zoom, and scrolling unless a click, tap, or key press is part of the gesture. It includes input delay, event-handler time, and presentation delay, and it stops at the next paint rather than waiting for network work. Iframe interactions count. One worst interaction is dropped for every 50 interactions. The value is taken when the user leaves the page.

CLS uses the worst session window: shifts less than 1 second apart, window no longer than 5 seconds. One shift's score is impact fraction times distance fraction. Shifts within 500 milliseconds of input can be excluded. Inserting a node is not a shift unless something else moves. Lab CLS often misses post-load shifts.

TBT is a lab stand-in for INP only. TTFB and FCP diagnose LCP. They are not Core Web Vitals. FID is retired.

The `web-vitals` library is the article's easiest way to match Google's tools. Calling `onLCP`, `onINP`, and `onCLS` and posting the body to an analytics route is an example, not a required stack. Public APIs can disagree with CrUX, especially around iframes and background tabs.

## Agent Guidance

### Do

- Compare field LCP, INP, and CLS at the 75th percentile, mobile and desktop separately, and require all three good bands before calling the page passing.
- Keep the LCP resource in the initial HTML, give it dimensions, and do not lazy-load it. Reserve space for images, video, ads, and embeds so later loads do not move existing content.
- Break up main-thread work that delays the next paint after a click, tap, or key press. Treat a long task as an INP risk even when Lighthouse's TBT looks fine.
- Measure in the field yourself when CrUX is too coarse. Reset CLS on a back/forward-cache restore. Include iframe shifts and interactions if you claim parity with CrUX.
- Treat the metric set as stable but not permanent. Recheck the metric pages before hard-coding a threshold into a gate.

### Do Not

- Do not treat a Lighthouse run, a local trace, or TBT as proof that INP or CLS is good.
- Do not add a Lighthouse score minimum this source does not state.
- Do not lazy-load, client-render, or font-block the element that is likely to be LCP.
- Do not disable output encoding, a sanitizer, Trusted Types, or CSP because a third-party script or an experiment would then paint sooner.
- Do not copy the `web-vitals` beacon snippet's URL or payload shape as an API contract.
- Do not quote the worked layout-shift products (such as 0.1875) as budgets.

## Checklist

- [ ] Field data, not only a lab run, is available for LCP, INP, and CLS
- [ ] The gate is the 75th percentile, mobile and desktop, all three metrics
- [ ] Good means LCP within 2.5 seconds, INP at or under 200 milliseconds, CLS at or under 0.1
- [ ] The LCP candidate is discoverable without waiting on a lazy-load or a client render
- [ ] Layout shifts from images, fonts, and embeds are reserved rather than patched by removing security headers
- [ ] INP work is judged on real clicks, taps, and keys, not on hover or scroll
- [ ] No Lighthouse score number was invented as a merge requirement

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/swebok-v4/ka12-quality.md
- wiki/tier1-sources/owasp/a03-injection.md
- wiki/tier1-sources/owasp/a05-security-misconfiguration.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-react-frontend/webdev-performance.md
- wiki/tier3-working/typescript-react-frontend/modern-web-guidance.md
- wiki/tier3-working/checklists/pre-commit.md

## Source

Structured summary in `references/typescript-react-frontend/web-vitals.md`, captured 2026-12-03 from https://web.dev/articles/vitals, with definitions from https://web.dev/articles/lcp, https://web.dev/articles/inp, and https://web.dev/articles/cls. Philip Walton; overview last updated October 31, 2024. Content CC BY 4.0; code samples Apache 2.0. Summary only.
