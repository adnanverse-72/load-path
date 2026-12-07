# Project brief (verbatim)

> Saved at M0 on 2026-12-08. This is the original brief, unedited. The plan that answers it lives in [PLAN.md](PLAN.md); decisions live in [adr/](adr/).

---

```
# MISSION
You are my senior engineering partner. Build "StructureLab" (working title; suggest 3 better names in your plan): a cinematic, interactive 3D website that teaches how famous infrastructure is built and what it's made of, and what that means in real estate terms (space, cost, carbon). The bar is "award-site wow, textbook-grade accuracy". It is also my portfolio flagship for GitHub and LinkedIn, so engineering quality, CI/CD and documentation matter as much as visuals. I'm a CSE student: briefly explain non-obvious decisions as you go.

# NON-NEGOTIABLES
1. Zero budget. Free/open-source tools only. No paid APIs, no paid assets, no accounts that cost money.
2. Content integrity. Never invent facts or numbers. Research on the web, paraphrase (don't copy text), and store every claim in src/content/*.json with: value, unit, source URL, and verified:true|false. Unverified claims show a small "unverified" badge in the UI and are listed in TODO_VERIFY.md for me. Any cost, carbon or area number is a RANGE with stated assumptions, labeled "estimate". Real estate content is educational, never investment or financial advice.
3. Assets. 3D geometry is procedural (code). Textures/HDRIs/audio only from CC0 sources (Poly Haven, ambientCG, CC0-filtered Freesound). Log every asset in ASSETS.md (source URL, license) and show a Credits page in the UI. Self-host fonts.
4. Label the model "stylized educational representation", not a replica.

# PILOT STRUCTURE (v1)
Burj Khalifa. Research its real structural system and form (Y-shaped plan, buttressed central core, spiraling setbacks, spire, foundation type, main materials) and build a recognizable stylized version. Architecture must be data-driven: a structure = content JSON + a model-builder module + a chapter script. Adding a bridge or dam later must need zero changes to core code.

# THE EXPERIENCE

A. Cinematic world
- Opening shot: descend from orbit through clouds to the site, driven by scroll.
- Procedural terrain/city context, atmospheric fog and sky, day/night toggle, thousands of instanced windows that light up at night, optional rain/fog weather.
- Adaptive quality: auto-lower pixel ratio/effects when FPS drops. Provide a "Lite mode" (2D illustrated fallback with the same content) for weak devices or no WebGL.

B. Story and time-lapse
- Scroll chapters: site -> foundation -> core -> frame -> floors -> facade -> spire, with the camera choreographed per chapter.
- Construction time-lapse bottom to top: procedural tower cranes that climb, concrete-pour and dust particles, a floor counter, and a timeline scrubber mapped to real, sourced project dates. Play/pause/scrub.

C. Anatomy tools
- Exploded view: layers separate smoothly with leader lines and labels.
- Slice plane: a draggable cutting plane (clipping planes) that reveals the interior and structure.
- X-ray toggle and isolate-layer mode.

D. Material Lab
- Tap any part -> Material Lab panel: real PBR texture on a rotating preview, what it does, why it was chosen, key properties (strength, density, durability, cost class, embodied carbon, each with source), and a radar chart.
- Compare mode: any two materials side by side (e.g. reinforced concrete vs structural steel vs glass vs aluminium cladding).
- Stretch: "zoom into the material" micro-view of reinforced concrete (aggregate, cement paste, rebar) as a procedural animation.

E. Forces
- Load path visualizer: animated flow showing gravity loads traveling down through floors and core into the foundation.
- Stress test: wind slider (with flow particles around the tower) and earthquake shaker (damped sway). Highlight what resists the load (core, buttresses, foundation, dampers). Label it a simplified visualization, not engineering analysis.

F. Real Estate Lens
- A toggle that recolors the tower by use zone (residential, hotel, office, observation, mechanical) using sourced data.
- Panels for gross vs net area, efficiency ratio, material quantities, cost range and carbon range per material, with assumptions shown.
- Short "what this means for value" explainers, educational only.

G. Material Sandbox
- "Build your own tower": choose number of floors, footprint and frame material. See weight, cost range, carbon range and a plausibility hint (simple documented heuristics such as slenderness), with the formulas explained on screen.
- A few challenge scenarios (e.g. "cut carbon by 20% without losing height") with scoring.

H. Delight
- Photo mode: hides UI, lets me frame a shot, exports a PNG with subtle watermark and caption. Built for sharing.
- Command palette (Ctrl/Cmd+K) to jump to chapters, materials and tools. Keyboard shortcuts.
- Ambient audio and subtle UI sounds, muted by default, user toggle, CC0 only.
- Installable PWA with offline support.
- i18n-ready (English first).
- Open Graph/Twitter cards with a generated preview image so shared links look great on LinkedIn.

I. Phase 2 (after everything else): "Ask the Structure"
- Retrieval-first, zero-cost, hallucination-resistant: lazy-load a small in-browser embedding model (e.g. transformers.js), retrieve from the content JSON, and answer with extractive snippets plus source citations. If nothing relevant is found, say so. No paid APIs.

# DESIGN DIRECTION
"Blueprint meets luxury architecture magazine." Dark graphite/navy, fine blueprint grid lines, one warm copper/amber accent, technical monospace annotations, large editorial display type, restrained film grain. Distinctive free type pairing (e.g. a display serif + a tight grotesk + a mono) self-hosted. Motion is smooth and purposeful, honors prefers-reduced-motion. No generic template or dashboard look. Design tokens in one place. Craft the loading screen, empty states and transitions.

# TECH AND ARCHITECTURE
Vite + React + TypeScript (strict). three.js with ＠react-three/fiber and ＠react-three/drei, postprocessing used sparingly, Zustand for state, Tailwind CSS, GSAP or drei ScrollControls for scroll choreography, Zod for content schemas. Vitest for unit tests (schema validation, build-sequence logic, cost/carbon math), Playwright for e2e smoke tests with software WebGL. ESLint + Prettier. Clear separation: engine (scene/camera/animation), structure modules, content, UI. Record every significant decision as a short ADR in docs/adr/.

# PERFORMANCE AND ACCESSIBILITY
- Instancing for floors/windows, LOD, frustum culling, pixel ratio capped at 2, code-split the 3D scene so the text shell loads first, compressed textures (WebP/KTX2 where tooling allows), asset budget enforced by a script.
- Debug HUD (?debug) showing FPS, draw calls, memory.
- Targets for the content shell: Lighthouse a11y >= 95, best-practices >= 95, SEO >= 90, performance >= 80 on mobile. Report real numbers; don't fake them.
- Keyboard-accessible everything, text alternatives for hotspots and chapters, screen-reader-friendly content mirror, sufficient contrast, no motion-only information.

# DEVOPS (portfolio-critical)
- GitHub Actions on every PR: lint, typecheck, unit tests, build, Playwright smoke, Lighthouse CI with budgets, bundle-size check, asset-budget check, content validation (every claim has a source).
- Auto-deploy to GitHub Pages from main (correct Vite base path). Deployment status badge in the README.
- Scheduled weekly workflow that checks all source URLs for link rot and opens an issue if any break.
- Dependabot and CodeQL (free for public repos).
- .devcontainer for a reproducible setup, optional Dockerfile for local preview.
- Conventional commits, small commits, issue/PR templates, MIT license, CONTRIBUTING.md.
- README: problem, live demo link, demo GIF, architecture diagram, feature list, how to run, how to add a new structure, tech decisions, credits.

# MILESTONES
M0 Plan only: architecture, folder structure, content schema, risk list, up to 5 questions for me. Wait for my approval. Save this brief as docs/BRIEF.md.
M1 Scaffold + full CI/CD + live deployed hello-world 3D scene.
M2 World: procedural tower, terrain/skyline, lighting, day/night, windows, descent intro.
M3 Story chapters + construction time-lapse. (Good time for my first LinkedIn post.)
M4 Anatomy tools: exploded view, slice plane, X-ray, labels.
M5 Material Lab + compare + content pipeline with sources and verification flags.
M6 Forces: load path, wind, earthquake.
M7 Real Estate Lens + cost/carbon + Material Sandbox.
M8 Delight: photo mode, command palette, audio, PWA, Lite mode, OG cards, polish.
M9 Stretch: Ask the Structure; a second structure (suspension bridge) to prove the data-driven architecture; optional WebXR AR placement on supported phones.

# HOW TO WORK
- Start with M0 and write no code until I approve. If something is ambiguous, pick a sensible default, note it in docs/adr/, and continue; ask me only when the choice is genuinely mine.
- After each milestone: run lint, typecheck, tests and build, tell me exactly what to look at, update the README, and commit.
- A milestone is done only if it builds, tests pass, there are no console errors, CI is green, and it works in a mobile viewport. If a feature can't hit 60fps on a mid-range phone, degrade it gracefully rather than shipping jank.
- Keep TODO_VERIFY.md current. Never present unverified facts as settled.
```
