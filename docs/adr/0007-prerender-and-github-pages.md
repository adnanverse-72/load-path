# 0007 — Build-time prerender per route; GitHub Pages hosting

- **Status:** Accepted (2026-12-08, M0 approval)
- **Date:** 2026-12-08

## Context
Hosting must be free; GitHub Pages is free for public repos and deploys from Actions. Pages has no URL rewrites and no custom headers, and serves the site under `/<repo>/`. A plain Vite SPA ships an empty `<div id="root">`: deep links 404, crawlers and LinkedIn's scraper see no content or per-page OG tags, and the LCP waits for JavaScript.

## Decision
- `scripts/prerender.ts` runs React's static `prerender` API for each route (`/`, `/structures/:id` per registered structure, `/sandbox`, `/materials/:id`, `/sources`, `/credits`, `/about`) and writes `dist/<route>/index.html` with route-specific `<title>`, description, canonical and OG/Twitter tags. The client then hydrates.
- 3D components are lazy and render their static fallback during prerender, so three.js never runs in Node.
- A designed `404.html` handles unknown paths.
- `BASE_PATH` env var → Vite `base` and router `basename`. CI sets it to `/<repo>/`; Docker/local preview uses `/`.
- The service worker (M8) is scoped to the base path.

## Consequences
- Every route returns HTTP 200 with real content and correct share cards.
- We must keep components hydration-safe (no `window` access during render). ESLint and a prerender smoke test catch violations.
- No server-side features (fine: none are needed).

## Alternatives considered
- **Hash routing:** works on Pages, but hurts SEO and shareable URLs.
- **The 404.html redirect trick:** deep links technically return 404 first, which hurts SEO and Lighthouse.
- **A full SSG framework** (Astro/Next export): capable, but heavier and a different mental model than the requested Vite + React stack.
