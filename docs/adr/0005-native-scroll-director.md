# 0005 — Native scroll + an in-house ScrollDirector

- **Status:** Accepted (2026-12-08, M0 approval)
- **Date:** 2026-12-08

## Context
The brief offers "GSAP or drei ScrollControls" for scroll choreography. It also requires keyboard access, a screen-reader-friendly content mirror, reduced-motion support, and free/open-source tools only.

## Decision
Use the **browser's own document scroll**. A small pure-TypeScript `ScrollDirector` (`src/core/scroll`) maps section geometry and scroll position to `{chapterId, progress}`. The camera follows chapter keyframes (Catmull-Rom position, interpolated target) with frame-rate-independent exponential damping in `useFrame`. Optional native CSS `scroll-snap-type: y proximity`.

## Why not the two suggested options
- **drei `ScrollControls`** scrolls a virtual element inside the canvas. Keyboard scrolling, find-in-page, scroll restoration, anchor links and screen readers all work worse or not at all, and it conflicts with ADR 0002 (content first).
- **GSAP ScrollTrigger** is excellent and has been free (plugins included) since 2025, but it ships under its own no-charge licence rather than an OSI open-source licence. With the canvas `position: fixed` we don't need pinning, which is ScrollTrigger's biggest advantage. Damping and snapping are a few lines of code or plain CSS.

## Consequences
- Camera maths is unit-testable in Node (no DOM or three.js).
- About 150–250 lines of our own code to own and maintain.
- If complex DOM-side timeline animations appear later (staggered text reveals and similar), we can reconsider. CSS + the Web Animations API cover the current plan.
