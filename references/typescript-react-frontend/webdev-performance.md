# web.dev Learn Performance

> Captured: 2026-12-03 from https://web.dev/learn/performance
> Google, web.dev Learn Performance course. The fetched pages do not name a single author. The HTML footer says that, except as otherwise noted, page content is licensed under Creative Commons Attribution 4.0 and code samples under the Apache License 2.0. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/typescript-react-frontend/webdev-performance.md` from this summary.

## What this source is

A beginner course on how pages become pixels and how to keep that path short. It is technique and diagnosis, not a Core Web Vitals definition. Where it names LCP, INP, or CLS, the numeric good bands live on the Web Vitals articles, not in this course. Module order below is the order on the course index.

The course index lists a quiz at https://web.dev/learn/quizzes/performance. That URL was fetched. It is a badge-claim form. It states no performance rule and no threshold.

## Rules

### Index and welcome

https://web.dev/learn/performance and https://web.dev/learn/performance/welcome

Performance here means how fast a page loads and how quickly it responds to input. The course says better experience supports the site's own goals. It does not set a universal budget. The welcome page orders the modules listed below and points at a quiz.

### Why speed matters

https://web.dev/learn/performance/why-speed-matters

People compare a site with the best product they use, not only with direct competitors. The page cites case studies (Economic Times bounce rate, Renault, Rakuten 24, Vodafone's LCP change and sales, redBus and INP). Those percentages are someone else's results. They are not targets for this codebase. The production rule is: treat speed as retention, conversion, and experience, then measure your own field data rather than copying a case-study delta.

### General HTML performance

https://web.dev/learn/performance/general-html-performance

The first request is the HTML document. A high TTFB makes the published good bands for LCP and FCP harder to hit. The module does not restate those band numbers. It points at a separate TTFB guide that was not fetched.

- Same-origin redirects are yours to remove. Cross-origin redirects (ads, shorteners) often are not, but chains you add on top of them still count. Link to the final URL, including a consistent trailing-slash choice.
- Caching HTML is awkward because fingerprinted subresources change. A short lifetime can still help a CDN and revalidation. The page calls five minutes a safe bet for static HTML. Do not cache personalized or authenticated HTML in the browser; you cannot invalidate it. `ETag` or `Last-Modified` can return 304 instead of the whole document. That still costs a round trip. Skipping HTML caching entirely is an allowed choice.
- `Server-Timing` can expose where server time went. The `auth;dur=55.5, db;dur=220` header is an example, not a budget. Slow field TTFB is also a capacity question. Shared hosting is called out as often slower. A link to compare host TTFB is an external dataset, not a required vendor.
- Prefer rendering work on the server over a spinner that fetches everything on the client, when that keeps user-centric metrics better.
- Compress HTML, JavaScript, CSS, and SVG. Prefer Brotli, with gzip as a fallback for old browsers. The page says Brotli is about a 15% to 20% improvement over gzip. Files under 1 KiB often do not compress usefully. Do not enlarge a file just because compression likes large inputs; parse and cache-busting cost remains. Compress static assets ahead of time. Compress dynamic HTML, especially authenticated HTML, at request time.
- A CDN can cut round-trip time and is often the practical place to get compression, HTTP/2, or HTTP/3 right. The module does not require a named CDN.

### Critical rendering path

https://web.dev/learn/performance/understanding-the-critical-path

The critical rendering path is the work before the first pixels: build the DOM, build the CSSOM, run JavaScript that changes either, build the render tree, style and layout, paint, composite, then draw. Do not block that path longer than the first render needs, and do not strip resources the first render actually needs.

The browser streams HTML and can paint before the document finishes. For the first render it typically waits for part of the HTML, render-blocking CSS in `head`, and render-blocking JavaScript in `head`. It typically does not wait for the rest of the HTML, fonts, images, non-blocking scripts outside `head`, or CSS that does not apply to the current viewport. Fonts and images fill in later. If image dimensions are missing, that later fill-in moves layout and shows up as CLS.

CSS is render-blocking by default, including a `style` element. A `media` value that does not match the viewport is the module's way to keep a stylesheet from blocking. Discovery matters: Chrome (and earlier Firefox) blocks rendering of content below the blocking resource, so a blocker in `head` blocks the page. `blocking=render` on `link`, `script`, or `style` is an explicit opt-in, added in Chrome 105, that blocks rendering while still letting the parser continue.

Parser-blocking resources stop HTML parsing, not only painting. A classic synchronous script in `head` is both. The next module is where `async` and `defer` are applied.

### Optimize resource loading

https://web.dev/learn/performance/optimize-resource-loading

Render-blocking and parser-blocking resources in `head` are the practical lever. The preload scanner can see URLs in HTML early. It cannot see CSS `background-image`, scripts injected by script or loaded with dynamic `import()`, HTML that exists only as a string in JavaScript, or CSS `@import`. Those are late discoveries. Avoid `@import`. Inline the CSS the first view needs and load the rest in a way that does not block. Minify and drop unused CSS. The module marks inlining and unused-CSS removal as important, not as a byte budget.

For scripts, prefer `defer` when order and DOM readiness matter, and `async` when the script is independent. A module script is deferred by default. Do not client-render the first view if that hides the document from the preload scanner. Minify JavaScript. Demos on the page are illustrations.

### Resource hints

https://web.dev/learn/performance/resource-hints

Hints are requests to the browser, not guarantees.

- `preconnect` opens a connection, including TLS, to an origin you know you will need. Use `crossorigin` when the later request is CORS-mode, which font files are.
- `dns-prefetch` is the cheaper, narrower hint when a full connection is not worth it.
- `preload` is for a late-discovered resource needed for this page now: a font, a CSS `@import` you could not remove, a CSS background that is an LCP candidate, or another LCP resource that is not in the initial HTML. Do not preload the current viewport's responsive image incorrectly. The module says to omit `src` on a responsive preload so browsers that do not understand it do not fetch a fallback, and to set `fetchpriority="high"` because preload does not itself raise an image's low default priority.
- `prefetch` is speculative and low priority, for a later navigation that may not happen. Do not prefetch personalized documents or, in general, cross-origin documents. Honor `Save-Data` when deciding to prefetch. Unused prefetches waste data.
- `fetchpriority="high"` is most useful on the LCP image. `low` demotes thumbnails and other non-critical images. Images start low and may be raised after layout if they are in the first viewport. Low-priority work can wait until after blocking scripts in the first loading phase. Raising priority pulls a resource into that phase. Do not mark everything high.

### Image performance

https://web.dev/learn/performance/image-performance

Images are often the heaviest and most common bytes. The module points at the separate Learn Images course, which was not read.

- Serve a size that matches the slot. `srcset` candidates need a width or a density descriptor. Width descriptors do nothing useful without `sizes`. Without `sizes`, the browser assumes `100vw` and may download the largest file. `sizes` describes how wide the image will be displayed, not the file's intrinsic width.
- `picture` is the prescriptive alternative: art direction, format, or crop, with an `img` fallback. Source order matters. The markup in the module, including a 500px slot and specific media breakpoints, is an example.
- Prefer modern codecs where they decode on the user's browsers. The module cites tests showing AVIF savings greater than 50% versus older codecs. That figure is a cited test, not a quota. JPEG, WebP, and AVIF are all acceptable answers in the module's own quiz for lossy photographs. GIF is not the right lossy path. Do not generate every format at every width if the set becomes unmaintainable. Negotiating with the `Accept` header is an optional server approach. The rule is a reasonable candidate set, not a mandatory image CDN.
- Lazy-load images that are not in the first viewport. Do not lazy-load the LCP image.
- `decoding` is a hint: `async` may let other content paint sooner, `sync` asks to present the image with surrounding content, `auto` leaves the choice to the browser.

### Video performance

https://web.dev/learn/performance/video-performance

A media file is a container plus streams. Compressing the streams is what saves bytes and can help LCP. The module shows FFmpeg as one tool, including dropping the audio stream when a video replaces a silent GIF, and a constant-rate-factor knob whose useful range depends on the codec. Those commands are examples. Do not copy them as a required pipeline.

Offer more than one container. List the more efficient type first. If MP4 is first, the browser may pick it even when a smaller WebM would play. MP4/H.264 is the legacy fallback the module names. WebM may use AV1 or the more widely supported VP9. AV1 support is not universal.

A `poster` is an LCP candidate. A video without a poster can also be an LCP candidate once its first frame is painted. If video is the largest element and it does not autoplay, provide a poster or make that first frame fast. Do not preload a poster that is not the LCP element if that steals bandwidth from the real LCP resource.

Autoplay downloads immediately, even off-screen. The module cites an HTTP Archive figure that 20% of videos use autoplay. That is an observation, not a quota. Prefer video over animated GIF for motion. Autoplay should be muted, looping, and inline when it is a background or a GIF replacement, and only when the user would expect it. Browsers still apply their own autoplay policies. For user-started video, `preload="none"` is the module's preferred hint; `metadata` fetches duration and little else. `preload` is a hint. `loading=lazy` defers the poster and the preload fetch until the player is near the viewport, which is stronger than `preload` alone.

Third-party embeds pull extra script. The module cites a median YouTube embed blocking the main thread for more than 1.7 seconds. That is an archive statistic, not a budget. A facade (static placeholder, real embed after a click) is the compromise the module points at. It is a technique, not a required vendor.

### Web fonts

https://web.dev/learn/performance/optimize-web-fonts

Fonts affect both first paint and layout shift.

- The browser does not download a font just because a stylesheet mentions it. It downloads the font when the CSSOM shows the font is used for the current layout, unless you preload it.
- Preload only the critical face, with `crossorigin`, because font fetches are CORS requests even on your own origin.
- Inlining `@font-face` can make the face discoverable in the HTML. The module warns not to inline a huge set of faces.
- A third-party font host needs a connection before the first byte. `preconnect` to that host is an example (the page uses Google Fonts origins as the illustration). Self-hosting usually removes that connection and is often faster. Self-hosting is not mandated. If you self-host, the module says to use a CDN, HTTP/2 or HTTP/3, and real cache headers. That CDN mention is advice, not a named vendor.
- Ship WOFF2 for modern browsers. The page says WOFF2 compresses up to 30% better than WOFF. Older formats are only for legacy browsers you still support.
- Subset to the characters you use. A provider query string, or a `text` parameter that subsets a display word, is an example. glyphanger and subfont are example tools, not requirements.
- `font-display: block` is the default. Chromium and Firefox wait up to 3 seconds, then fall back. Safari can block until the font arrives. `swap` shows fallback immediately and then replaces it, which can move layout if metrics differ. The page says that shift is not usually a worse CLS score than `block`, because `block` also lays out with the fallback, but `swap` is more visible. `fallback` blocks only briefly. `optional` uses the web font on this navigation only if it arrives within 100 milliseconds; otherwise the fallback stays for this view and the font caches for the next one. Pick the value for the shift you can accept. Do not treat `swap` as mandatory.

### Code-split JavaScript

https://web.dev/learn/performance/code-split-javascript

Large scripts are parsed and compiled on the main thread. If that overlaps a user's input, INP suffers. The module says users often interact during load, and that TBT correlates with INP. Split the script the first view needs from the script that can wait until an interaction.

The module cites a Lighthouse bootup-time audit that warns when JavaScript execution takes longer than 2 seconds and fails when it takes more than 3.5 seconds. That is that audit's bar, not a Lighthouse performance-score gate and not a Core Web Vital.

Use coverage in DevTools to see what never ran during load. A bundler is recommended when you have one, so chunks stay shared and hashed. The webpack `splitChunks` settings in the module are an example. Do not disable streaming compilation by accident: the module says V8 streams compilation for scripts that are not modules, and that shipping native modules should keep the `.mjs` convention the engine expects. Dynamic `import()` is the split point. Balance chunk count against cache granularity. The module does not require webpack, Vite, or any other bundler by name as the only tool.

### Lazy-load images and iframes

https://web.dev/learn/performance/lazy-load-images-and-iframe-elements

`loading="eager"` is the default and fetches immediately. `loading="lazy"` waits until the resource is within a distance of the viewport. That distance varies by browser and by effective connection. Put `loading` on the `img`, including an `img` inside `picture`, not on `picture` itself.

Do not lazy-load images in the first viewport, and do not lazy-load likely LCP candidates. Lazy iframes save the child document's cost. The module's YouTube example saves more than 500 KiB, and another embed example saves more than 200 KiB. Those are examples. Chrome reserves space for a lazy iframe that is still loading, but you should still set `width` and `height` and CSS so CLS stays down. A facade replaces an iframe until the user asks for it. A JavaScript lazy-load library is optional once native `loading` covers the case. Do not add one by default.

### Prefetch, prerender, and service-worker precache

https://web.dev/learn/performance/prefetching-prerendering-precaching

Deferring work makes the next interaction wait. Prefetch and prerender spend idle bandwidth to hide that wait. They are speculative.

`link rel=prefetch` fetches at low priority. The browser may ignore it. Prefetching a document with `as=document` pulls the page. Avoid cross-origin document prefetches (duplicate requests are an open platform issue the module cites) and avoid prefetching personalized HTML that will not be reused. In Chromium, the Speculation Rules API can prefetch or prerender likely next pages. Prerender does more than prefetch: it loads and runs the next page off-screen. Do not prerender a page the user is unlikely to open, a page that should not run its scripts early, or a flow that would double-charge or double-submit. The module's rules JSON is an example.

A service worker can precache assets so a later load does not need the network. Precaching everything is wasteful. Version the cache. The module warns that a service worker can also make loads slower if it adds a round trip or serves stale HTML. It is an optional tool, not a required architecture. Workbox is not mandated by this module.

### Web workers

https://web.dev/learn/performance/web-worker-overview and https://web.dev/learn/performance/web-worker-demo

The main thread paints and handles input. A worker can take CPU work off that thread. Workers cannot touch the DOM. They talk to the page by messages. Their global is `self`, not `window`. They can use `fetch` and many other APIs. The demo fetches a JPEG, reads metadata off-thread, and posts the result back. It shows a range request for the first 64 KiB as a demo detail, not a required image policy. Use a worker when the work is heavy and the main thread must stay responsive. Do not move DOM updates into the worker. Do not assume the demo's EXIF flow is a production requirement.

## Thresholds the page states

This course states no Core Web Vitals good/poor bands. It refers to "designated good thresholds" for LCP and FCP without printing them.

Numbers the modules do state:

- Static HTML cache lifetime: five minutes is called a safe bet. Not a maximum.
- Brotli versus gzip: about 15% to 20% smaller.
- Compression: resources under 1 KiB often do not shrink.
- `Server-Timing` sample: 55.5 milliseconds and 220 milliseconds. Example only.
- Lighthouse JavaScript bootup audit, as cited: warning above 2 seconds of execution, failure above 3.5 seconds.
- AVIF cited tests: greater than 50% savings. Not a quota.
- `font-display: block`: Chromium and Firefox wait up to 3 seconds; Safari can wait indefinitely.
- `font-display: optional`: use the web font on this navigation only if it arrives within 100 milliseconds.
- WOFF2: up to 30% better compression than WOFF.
- HTTP Archive observations, not budgets: 20% of videos set autoplay; median YouTube embed blocks the main thread more than 1.7 seconds.
- Lazy-embed examples: more than 500 KiB and more than 200 KiB saved.
- Case-study outcome percentages on the "why speed matters" page are other sites' results.
- Worker demo: first 64 KiB of a JPEG via a range request. Demo only.

No Lighthouse performance-score gate (no "must be 90") appears in the course.

## What this source does not say

It does not require React, server components, a named image CDN, webpack, Workbox, FFmpeg, Google Fonts, or a service worker. Markup, CLI flags, and bundler config are examples. It does not say to disable CSP, sanitization, or cookie flags to load third parties faster. It does not replace the Web Vitals definition of what counts as LCP, INP, or CLS. It does not say lab data is enough to ship. The separate Learn Images course, the optimize-TTFB guide, and the critical-rendering-path article linked from modules were not fetched.

## Child URLs read

Course index and module pages, read through the teaching prose. Code listings and embedded demos were not reproduced:

- https://web.dev/learn/performance
- https://web.dev/learn/performance/welcome
- https://web.dev/learn/performance/why-speed-matters
- https://web.dev/learn/performance/general-html-performance
- https://web.dev/learn/performance/understanding-the-critical-path
- https://web.dev/learn/performance/optimize-resource-loading
- https://web.dev/learn/performance/resource-hints
- https://web.dev/learn/performance/image-performance
- https://web.dev/learn/performance/video-performance
- https://web.dev/learn/performance/optimize-web-fonts
- https://web.dev/learn/performance/code-split-javascript
- https://web.dev/learn/performance/lazy-load-images-and-iframe-elements
- https://web.dev/learn/performance/prefetching-prerendering-precaching
- https://web.dev/learn/performance/web-worker-overview
- https://web.dev/learn/performance/web-worker-demo
- https://web.dev/learn/quizzes/performance (badge claim only; no rules)

Markdown exports of the same URLs (`.md.txt`) were what was read, except the quiz, which was fetched as markdown and contained no lesson text.

## Source

Google, "Learn Performance", web.dev. https://web.dev/learn/performance. Captured 2026-12-03. Content CC BY 4.0; code samples Apache 2.0, per the site footer on these pages.
