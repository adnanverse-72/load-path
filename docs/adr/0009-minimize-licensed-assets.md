# 0009 — Minimise licensed assets; same-origin network policy

- **Status:** Accepted (2026-12-08, M0 approval)
- **Date:** 2026-12-08

## Context
Assets must be CC0 (textures/HDRIs/audio) or self-hosted (fonts), and every asset must be logged. Each asset carries licence-tracking cost and byte cost. Some libraries also quietly fetch files from third-party CDNs (drei `Environment` presets and the default `Clouds` texture, for example), which breaks offline/PWA, privacy and "self-host" expectations.

## Decision
- **Generate wherever reasonable:** procedural audio (Web Audio: filtered noise for wind, oscillators for hum, short envelopes for UI ticks), procedural cloud and noise textures (drawn to a canvas at runtime), a procedural sky shader.
- **Download only where realism needs it:** a few CC0 PBR texture sets (concrete, steel, glass/aluminium) and one small CC0 HDRI, from Poly Haven / ambientCG. Before downloading I list each file, its source and its size for approval. Originals' sha256 is recorded, and processed outputs (WebP/KTX2) are committed.
- **Fonts via Fontsource** npm packages (OFL), bundled by Vite, so there are no Google Fonts requests.
- **Same-origin only:** a Playwright test fails if the page requests any non-same-origin host. (M9's embedding model will be self-hosted or explicitly allowlisted in an ADR.)
- `src/content/assets.json` is the single source for `ASSETS.md`, `/credits` and the asset-budget script. Any file in `public/` that isn't in the manifest fails CI.

## Consequences
- Tiny audio footprint, zero audio licensing risk, and no Freesound account needed (Freesound requires login to download).
- Procedural audio sounds more "designed" than "recorded". That fits the blueprint aesthetic; CC0 recordings can be added later through the same manifest.
