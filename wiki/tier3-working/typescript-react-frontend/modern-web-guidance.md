# Modern Web Guidance (Tier 3)

> **Tier 3** | Source: Chrome Developers, Modern Web Guidance guides (hub published December 1, 2026) | Authority: working

## Summary

This is a Tier 3 working page. `wiki/tier1-sources/swebok-v4/ka04-construction.md` wins on construction. `wiki/tier1-sources/swebok-v4/ka12-quality.md` wins on quality attributes. A performance article does not waive OWASP (`wiki/tier1-sources/owasp/a03-injection.md`, `wiki/tier1-sources/owasp/a05-security-misconfiguration.md`). Do not disable escaping, Trusted Types, or Content Security Policy to improve a paint or interaction metric.

Modern Web Guidance is a catalog of platform patterns for HTML, CSS, JavaScript, forms, loading, images, fonts, privacy, and UX. A guide's sample markup is an example of the feature it names. Building a carousel, a custom select, a service worker, or an on-device model is required only when that is the feature you were asked to build. React, server components, and a named image CDN are not requirements. Core Web Vitals numbers are not on this hub. Use `wiki/tier3-working/typescript-react-frontend/web-vitals.md` for LCP, INP, and CLS. The catalog of all 213 guides and the per-guide rule is in `references/typescript-react-frontend/modern-web-guidance.md`.

## Key Concepts

HTML: doctype, language, a zoomable viewport, landmarks, one heading outline, `button` versus `a`, native `dialog`, popover, and `details`. Images and video have dimensions. The LCP image is in the first HTML, eager, and `fetchpriority="high"`. Nothing else gets that priority without a reason. Lazy-load what is actually off-screen. No inline event handlers. No positive `tabindex`. Do not hide a focusable element from assistive tech.

CSS: logical properties when the style should follow writing mode, container queries for components, `:has()` instead of a script class toggle, tokens instead of one-off hex values in `style`. Do not reset `*`. Do not use `vw` alone as a font size. Fluid type stays within a max that is no more than 2.5 times the min, so zoom can still reach 200% text size.

JavaScript: `structuredClone`, `URLSearchParams`, `replaceChildren`, `AbortSignal`, and `Temporal` instead of `JSON` cloning, string-built queries, `innerHTML` clearing, and `Date` calendar math.

Forms: native controls, real labels, autocomplete tokens, `POST` for mutations, validate after interaction (`:user-invalid`, not `:invalid` on first paint). One field for a card, phone, or OTP. Do not block paste. CSRF on mutating posts. Sanitize HTML. Keep CSP. The forms guide's DOMPurify mention is an example fallback. Prefer the platform sanitizer and Trusted Types from the security guides.

Performance heuristic on this hub, which is not the 200 millisecond INP good band: split a task over 50 milliseconds; yield between 50 and 250 milliseconds; move work over 250 milliseconds off the main thread. `content-visibility: auto` is for large off-screen sections, with a size estimate so the scrollbar does not jump. Do not put `Cache-Control: no-store` on ordinary pages. It disables the back/forward cache.

Privacy: collect less, by default, and do not make the user manage a wall of choices. No secrets in `localStorage`. Partition third-party cookies. Facade a heavy embed. `Permissions-Policy` off unless needed. Referrer policy `strict-origin-when-cross-origin`.

UX bars the pages state, which do not all match:

| Topic | Stated bar |
| --- | --- |
| General target | at least 24 by 24 CSS pixels |
| Coarse pointer | at least 44 by 44 CSS pixels |
| Form controls | at least 48px (sample CSS also uses 52px for coarse pointers) |
| Checkbox label | at least 44px by 44px |
| Normal text contrast | 4.5:1 |
| Large text, icons, UI chrome, focus | 3:1 |
| Large text size | at least 24px, or at least 18.66px if bold |
| Cookie or legal strip | well under 15% of the viewport, not a modal |
| Sticky bar | under 12% of the viewport height |
| Text resize | 200% without loss; reflow at 320 CSS pixels |

Color is never the only state. Forced colors and `prefers-reduced-motion` win over a decorative effect. Root `font-size` stays untouched so OS text scale works. WOFF2 preload uses `crossorigin`. Do not set `fetchpriority="high"` on fonts.

Security that performance work must leave in place: Trusted Types enforced from CSP, no pass-through policy, `__Host-` or `__Secure-` cookies, `HttpOnly`, `SameSite=Lax` unless the embed truly needs `None` plus `Partitioned`, `frame-ancestors`, `nosniff`, and HSTS as the security guide writes it.

## Agent Guidance

### Do

- Start from the native element (`button`, `dialog`, `details`, `form`, `progress`) and add CSS. Open the matching guide only for the widget you are building.
- Put the LCP resource in the document, size it, and keep third-party script off the first screen.
- Keep focus visible at 3:1, labels visible, and hit targets at the bar for that control.
- Yield or move main-thread work using the 50 / 250 millisecond heuristic, then check field INP against the Web Vitals good band of 200 milliseconds. Those are different numbers.
- Sanitize untrusted HTML and keep CSP. A facade beats loading a third-party player on first paint.

### Do Not

- Do not treat a guide's sample (Workbox, Vite, webpack, a 600px `contain-intrinsic-size`, a 150ms transition, AVIF `srcset` widths, DOMPurify, a YouTube host) as a required dependency.
- Do not build a custom checkbox, select, or dialog when the native control can be styled.
- Do not remove outlines, zoom, or the root font size to match a mock.
- Do not open a modal on load, stack sticky bars, or lazy-load the LCP image.
- Do not weaken CSP, Trusted Types, or cookie flags because a metric moved.
- Do not invent a Lighthouse score gate. This hub does not state one.
- Do not copy Core Web Vitals thresholds from memory onto this source. It does not state 2.5 seconds, 200 milliseconds, or 0.1.

## Checklist

- [ ] The change uses a platform feature from the relevant guide, and the sample markup was not copied in as a new dependency
- [ ] LCP image is in HTML, sized, eager, and not one of many `fetchpriority="high"` resources
- [ ] Forms use labels, autocomplete, post-interaction validation, and a tap target of at least 48px
- [ ] Contrast is 4.5:1 for text and 3:1 for UI and focus, including forced colors
- [ ] Text can scale to 200% and the root font size was not overridden
- [ ] Reduced motion and `prefers-color-scheme` are honored
- [ ] Untrusted HTML is sanitized and CSP stays on
- [ ] Third-party embeds and analytics are deferred, low priority, and not loaded on sensitive pages without a reason
- [ ] No React, CDN, or Lighthouse score requirement was added that the hub does not state

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier1-sources/swebok-v4/ka12-quality.md
- wiki/tier1-sources/owasp/a03-injection.md
- wiki/tier1-sources/owasp/a05-security-misconfiguration.md
- wiki/tier3-working/typescript-react-frontend/overview.md
- wiki/tier3-working/typescript-react-frontend/web-vitals.md
- wiki/tier3-working/typescript-react-frontend/webdev-performance.md
- wiki/tier3-working/checklists/pre-commit.md

## Source

Structured summary in `references/typescript-react-frontend/modern-web-guidance.md`, captured 2026-12-03 from https://developer.chrome.com/docs/modern-web-guidance/guides and the 213 guides linked there. Chrome Developers. Hub published December 1, 2026. Guide text CC BY 4.0 and sample code Apache 2.0, per the GitHub README the hub links. Summary only.
