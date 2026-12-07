# 0002 — Content first, canvas second

- **Status:** Accepted (2026-12-08, M0 approval)
- **Date:** 2026-12-08

## Context
The brief requires all of: a screen-reader-friendly content mirror, a Lite mode with the same content, SEO ≥ 90, mobile Lighthouse performance ≥ 80, and code-splitting so "the text shell loads first". A canvas-first app (everything inside WebGL, text as overlays) fails most of these. Each one would need its own workaround.

## Decision
The **document is the product; the 3D canvas is a progressive enhancement.**
- Every chapter, claim, source, hotspot description and tool state exists as semantic, prerendered HTML.
- The canvas is fixed behind the document and reacts to it (scroll position, focused hotspot, active tool). It never owns information that isn't also in the DOM.
- Lite mode is the same document with 2D SVG diagrams (generated from the structure's parameters) instead of the canvas.
- The 3D engine is a lazy chunk that loads after first paint.

## Consequences
- One content layer covers accessibility, SEO, Lite mode, social-preview scrapers and fast first paint.
- Each chapter needs good written alternatives for what the 3D view shows. That's a content cost, but also better teaching.
- Some award-site effects that hijack the whole viewport (scroll-jacking, canvas-only navigation) are off the table. We get the cinematic feel from camera choreography instead.

## Alternatives considered
- **Canvas-first with an a11y overlay:** duplicated content that drifts, poor SEO, slow LCP.
- **Separate Lite site:** two codebases of content, guaranteed to drift.
