# Learn Performance (Tier 3)

> **Tier 3** | Source: web.dev, Learn Performance | Authority: working

## Summary

This is a Tier 3 working page. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction. `wiki/tier1-sources/swebok-v4/ka12-quality.md` wins on quality attributes. A performance article does not waive OWASP (`wiki/tier1-sources/owasp/a03-injection.md`, `wiki/tier1-sources/owasp/a05-security-misconfiguration.md`). Do not drop escaping, Trusted Types, or CSP so a third-party script or a hero image can load sooner.

Learn Performance is a course about the path from the HTML request to painted, responsive pixels. It does not define the Core Web Vitals good bands. Use `wiki/tier3-working/typescript-react-frontend/web-vitals.md` for those numbers. Case studies, FFmpeg flags, webpack config, Google Fonts URLs, and byte-savings anecdotes in the modules are examples, not gates. The course states no Lighthouse score minimum.

## Key Concepts

The first request is HTML. Same-origin redirects and a slow server show up inside LCP because LCP includes TTFB. Five minutes is the course's "safe bet" for caching static HTML. Do not cache personalized HTML in the browser. Compress text with Brotli when you can (about 15% to 20% smaller than gzip on the course's figures) and gzip as a fallback. Files under 1 KiB are a poor compression target. A CDN is a common way to get this right. No vendor is required.

The critical rendering path waits on part of the HTML, blocking CSS in `head`, and blocking JavaScript in `head`. It does not wait on fonts, images, or non-blocking scripts. CSS blocks rendering by default. `@import` and client-rendered HTML hide URLs from the preload scanner. `defer` keeps order. `async` is for independent scripts. Module scripts defer by default.

Hints are hints. Preconnect origins you will use, including `crossorigin` for fonts. Preload only a late-discovered critical file, and set `fetchpriority="high"` on an LCP image preload. Prefetch is speculative and low priority. Do not prefetch personalized HTML. `fetchpriority="high"` on every image cancels the signal.

Images and video need real dimensions so the later paint does not shift layout. Do not lazy-load the LCP resource. `srcset` width candidates need `sizes`. `picture` and an `Accept`-header negotiator are techniques, not a required image CDN. Prefer video to animated GIF. Put the more efficient video source first. User-started video should not preload its bytes (`preload="none"`). Autoplay is immediate, even off-screen. Third-party players are heavy; a click-to-load facade is the course's compromise, not a required host.

For modern browsers the course says WOFF2 is enough (up to 30% smaller than WOFF). Subset. Preload only the face the first screen uses. `font-display: optional` keeps the web font on this view only if it arrives within 100 milliseconds. `block` can wait up to 3 seconds in Chromium and Firefox, and indefinitely in Safari. `swap` shows text sooner and can still move layout.

Split JavaScript the first interaction does not need. The course cites a Lighthouse bootup audit that warns above 2 seconds of JavaScript execution and fails above 3.5 seconds. That is that audit, not a site score. A worker may run CPU work off the main thread. It cannot touch the DOM. Service-worker precache, Speculation Rules prerender, and a bundler's chunk settings are optional tools. Each can waste data or serve stale HTML if applied blindly.

## Agent Guidance

### Do

- Remove same-origin redirect chains and keep the LCP image and its dimensions in the first HTML.
- Inline or otherwise unblock only the CSS the first view needs. Load the rest without `@import`.
- Lazy-load below-the-fold images and iframes. Leave the LCP image eager and high priority.
- Self-host or preconnect fonts, ship WOFF2, subset, and choose `font-display` for the shift you can accept.
- Code-split startup JavaScript. Move long CPU work to a worker when the main thread must stay responsive.
- Measure field LCP, INP, and CLS with the thresholds on the Web Vitals page. Use this course for the causes.

### Do Not

- Do not adopt webpack, Workbox, FFmpeg, Google Fonts, or a named CDN because a module used one as a sample.
- Do not prefetch or prerender authenticated or personalized HTML.
- Do not autoplay unmuted video, and do not download user-started video before the user asks.
- Do not treat the Vodafone, BBC, or HTTP Archive figures as your budget.
- Do not weaken CSP or sanitization so an embed or experiment script can run inline.
- Do not invent a Lighthouse performance score gate. The only Lighthouse number this course states is the bootup-time audit (warn over 2 seconds of script execution, fail over 3.5 seconds).

## Checklist

- [ ] HTML is not stuck behind a same-origin redirect, and personalized HTML is not browser-cached
- [ ] Text responses are compressed; static files are compressed ahead of time
- [ ] The first view's CSS and scripts are not parser-blocked by `@import` or a synchronous head script
- [ ] The LCP image is in HTML, sized, eager, and not competing with a pile of `fetchpriority="high"`
- [ ] Off-screen images and iframes are lazy, with dimensions reserved
- [ ] Fonts are WOFF2, subset, and not all preloaded
- [ ] Startup JavaScript is split; long tasks are not left on the main thread by default
- [ ] Third-party video and widgets are not loaded until needed
- [ ] No framework, CDN, or Lighthouse score was added as a requirement the course does not state

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/swebok-v4/ka12-quality.md
- wiki/tier1-sources/owasp/a03-injection.md
- wiki/tier1-sources/owasp/a05-security-misconfiguration.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-react-frontend/web-vitals.md
- wiki/tier3-working/typescript-react-frontend/modern-web-guidance.md
- wiki/tier3-working/checklists/pre-commit.md

## Source

Structured summary in `references/typescript-react-frontend/webdev-performance.md`, captured 2026-12-03 from https://web.dev/learn/performance and the module pages listed there. Google web.dev. Content CC BY 4.0; code samples Apache 2.0. Summary only.
