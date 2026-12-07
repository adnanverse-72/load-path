# M0 Plan — StructureLab (working title)

**Status:** Approved 2026-12-08. Answers to the M0 questions are recorded in [§14](#14-questions-for-you-5). **Date:** 2026-12-08.
**Scope of M0:** architecture, folder structure, content schema, risks, questions. No application code has been written.

> **Integrity note on this document.** This plan deliberately contains **no facts or numbers about Burj Khalifa**. Where the brief names features (Y-shaped plan, buttressed core, spiraling setbacks, spire), I treat them as research hypotheses to confirm against sources in M2, not as settled facts. Numbers you do see here (budgets, FPS thresholds, bundle sizes) are **my engineering targets**, not claims about the world.

---

## Contents

1. [TL;DR: the six decisions that shape everything](#1-tldr-the-six-decisions-that-shape-everything)
2. [Three better names](#2-three-better-names)
3. [Architecture](#3-architecture)
4. [Folder structure](#4-folder-structure)
5. [Content schema](#5-content-schema)
6. [Design system](#6-design-system)
7. [Tooling and dependencies](#7-tooling-and-dependencies)
8. [Testing strategy](#8-testing-strategy)
9. [CI/CD](#9-cicd)
10. [Budgets](#10-budgets)
11. [Milestones with exit criteria](#11-milestones-with-exit-criteria)
12. [Risk register](#12-risk-register)
13. [Defaults I picked (ADRs)](#13-defaults-i-picked-adrs)
14. [Questions for you (5)](#14-questions-for-you-5)
15. [What I need from you before M1](#15-what-i-need-from-you-before-m1)

---

## 1. TL;DR: the six decisions that shape everything

| # | Decision | Why it matters (short version) | ADR |
|---|---|---|---|
| 1 | **Content first, canvas second.** Every chapter, claim, source and hotspot exists as real, prerendered HTML. The 3D canvas is a progressive enhancement layered on top. | One DOM layer serves four needs at once: screen readers, SEO/LinkedIn scrapers, **Lite mode**, and a fast first paint (the largest contentful paint is a headline, not a WebGL frame). | [0002](adr/0002-content-first-canvas-second.md) |
| 2 | **Structures are plugins, discovered at build time.** Add `src/structures/<id>/` + `src/content/structures/<id>/` and it appears. Core code never mentions Burj Khalifa. | Satisfies "a bridge needs zero core changes", and a contract test enforces it in CI. Vite also code-splits each structure into its own chunk for free. | [0003](adr/0003-structure-plugins.md) |
| 3 | **Every number is a Claim** that points to a source registry and carries `verified`. `TODO_VERIFY.md` and `ASSETS.md` are **generated** from JSON; CI fails if they're stale. Prose may not contain bare numbers. | Makes "never invent facts" a property the build checks, not a promise. The docs you read can't drift from the data. | [0004](adr/0004-claims-and-source-registry.md) |
| 4 | **Native browser scroll + a small in-house `ScrollDirector`**, not drei `ScrollControls` and not GSAP. | `ScrollControls` scrolls a virtual div inside the canvas, which breaks keyboard scrolling, find-in-page and screen readers. GSAP is free but not OSI-licensed and we don't need it. The camera math becomes pure, unit-testable TypeScript. | [0005](adr/0005-native-scroll-director.md) |
| 5 | **Uniform-driven procedural geometry.** Each layer (core, wings, slabs, facade, spire) is one merged mesh with per-vertex `unit` (floor) and `part` attributes. Time-lapse, explode, use-zone colouring and slicing become shader uniforms. | On phones the cost is usually draw calls (CPU), not triangles (GPU). About 10 draw calls for the tower instead of thousands keeps mid-range phones smooth. | [0006](adr/0006-uniform-driven-geometry.md) |
| 6 | **Estimates are intervals.** Cost, carbon and derived area figures are computed from sourced inputs with interval arithmetic. **We never store a computed number**, only inputs plus a named formula. | No false precision, and every figure on screen can show its provenance chain. | [0008](adr/0008-estimates-as-intervals.md) |

---

## 2. Three better names

| Name | Pitch | Repo slug |
|---|---|---|
| **Load Path** *(my pick)* | The engineer's phrase for how every force finds its way to the ground. That is literally the story of each structure, it's short, and engineers will recognise it immediately. Works for towers, bridges and dams alike. | `load-path` |
| **Section Cut** | The architect's term for slicing a building open to see inside, which is what the slice tool, the X-ray and the Material Lab all do. Editorial and precise. | `section-cut` |
| **Gravity & Glass** | Reads like a magazine masthead, which suits the "luxury architecture magazine" direction. Best for LinkedIn; slightly tower-specific. | `gravity-and-glass` |

I haven't checked trademarks, domains or GitHub/npm availability. Please do a quick search before you pick.

---

## 3. Architecture

### 3.1 Layers and dependency rules

```mermaid
flowchart TB
  subgraph data["Data (JSON only)"]
    CONTENT["src/content/**/*.json<br/>claims · sources · materials · structures · assets"]
  end
  SCHEMA["src/schema — Zod schemas + inferred types"]
  CORE["src/core — pure TS domain logic<br/>(claims, intervals, timeline, scroll math, quality governor, SDOF physics, sandbox)"]
  ENGINE["src/engine — three.js / R3F runtime<br/>(stage, camera rig, systems, environment, effects)"]
  STRUCTS["src/structures/&lt;id&gt; — model builder + chapter & construction scripts"]
  REG["src/structures/registry.ts<br/>(import.meta.glob discovery)"]
  STATE["src/state — Zustand store (slices)"]
  UI["src/ui + src/features — React DOM"]
  APP["src/app — shell, routes, prerender entry"]

  CONTENT --> SCHEMA --> CORE
  CORE --> ENGINE
  CORE --> UI
  STRUCTS -. auto-discovered .-> REG --> ENGINE
  STATE <--> UI
  STATE <--> ENGINE
  APP --> UI
  APP -- "lazy import after first paint" --> ENGINE
```

**Rules, enforced by ESLint `no-restricted-imports` per folder:**

- `core/` imports only `schema/`. No React, no three.js, no DOM. *Why:* everything that can be wrong in a way a test can catch (maths, timelines, validation) lives where Vitest runs fast in Node.
- `engine/` may import `core/`, `schema/` and `state/`, but **never** `features/`.
- `structures/<id>/` may import the contract, `engine/kit` (geometry helpers) and `core/`. It may **not** import other structures or features.
- `features/` reach the engine only through hooks and the lazy boundary, so the text shell never pulls in three.js.

### 3.2 Load sequence (what the user experiences)

1. **Static HTML arrives** (prerendered per route at build time). Headline, chapter text and sources are already readable. This is the LCP and the SEO surface.
2. **React hydrates** the shell (about 100 KB gz target; see [Budgets](#10-budgets)).
3. **Capability probe:** WebGL2 available? `prefers-reduced-motion`? `Save-Data`? Small screen × high DPR? The probe picks **Full** or **Lite** and a starting quality tier.
4. **Loading screen, done honestly:** the hero shows the tower's **blueprint elevation drawing itself** (an SVG generated from the same structure parameters as the 3D model), while the 3D chunk downloads on idle. Progress comes from real asset loading, not a fake timer.
5. **The 3D chunk and the structure module load** (code-split). The canvas fades in at the same framing as the blueprint, so the drawing "becomes" the model.
6. **Textures stream progressively,** with flat shading first and PBR maps as they arrive.

### 3.3 The structure plugin contract (sketch, finalised in M1/M2)

```ts
// src/structures/contract.ts — sketch
export interface StructureModule {
  id: string;                         // must match src/content/structures/<id>/
  kind: 'tower' | 'bridge' | 'dam' | (string & {});
  loadContent(): Promise<unknown>;    // raw JSON → validated by StructureContentSchema
  deriveParams(c: StructureContent): BuildParams;  // sourced numbers + named stylization constants
  build(p: BuildParams, kit: EngineKit): StructureModel;   // procedural three.js geometry
  illustrate(p: BuildParams): Diagram2D;   // SVG elevation/plan/section → Lite mode, loader, OG image
  chapters: ChapterScript[];          // ordered story; camera keyframes relative to model bounds
  construction: ConstructionScript;   // timeline progress → per-unit reveal, cranes, particle events
  forces?: ForcesScript;              // load-path graph, resisting elements, sway mode shape
}

export interface StructureModel {
  layers: LayerModel[];               // id, order, mesh, explode vector, materialIds
  buildUnits: {                       // generic: floors (tower), deck segments (bridge), lifts (dam)
    label: Localized;                 // "Floor" / "Segment" / "Lift" — drives the counter
    count: number;
    positions: Float32Array;          // elevation (or station) of each unit
  };
  parts: PartIndex;                   // per-vertex part id → content part
  anchors: Record<string, Vec3>;      // hotspots, label anchors, crane mounts, load-path nodes
  bounds: Box3;                       // camera keyframes are expressed relative to this
  instances?: { windows?: InstancedMesh };
}
```

**How generic engine systems stay generic:** `TimelapseSystem` only knows `construction` and `buildUnits`. `ExplodeSystem` only knows `layers`. `SliceSystem` only knows `bounds`. `ZoneSystem` maps unit ranges to colours. `StoryDirector` plays any ordered `chapters[]`. A suspension bridge implements the same contract with `kind: 'bridge'`, chapters like *site → foundations → towers → cables → deck*, and deck segments as its build units.

**Geometry parameters vs. facts.** `deriveParams` returns two clearly separated groups:
- `fromClaims`: numbers taken from verified/unverified claims (for example the floor count), so the model reflects the content;
- `stylization`: named constants (for example `WING_CORNER_RADIUS`) that make the model *look* right. These are **never displayed as data**. Each has a doc-comment saying it's an artistic approximation.

That's how a procedural model can be "recognisable" without smuggling invented numbers into the UI.

**Chapter content vs. chapter script.** Words and facts (translatable, validated) live in `chapters.json`; camera and choreography (code) live in `chapters.ts`. They're linked by `id`, and a contract test asserts they match 1:1.

### 3.4 State (Zustand)

| Slice | Holds | Notes |
|---|---|---|
| `story` | structureId, chapterId, chapterProgress | progress is *transient* (see below) |
| `timelapse` | t ∈ [0,1], playing, speed | scrubber ↔ sourced dates via `core/timeline` |
| `tools` | mode (`none·explode·slice·xray·isolate`), explodeAmount, slicePlane, isolatedLayer | mutually exclusive modes |
| `selection` | partId, materialId, compare `[a, b]` | drives the Material Lab |
| `env` | timeOfDay, weather (`clear·fog·rain`) | |
| `lens` | realEstate on/off | |
| `forces` | wind ∈ [0,1], quake intensity, loadPath on/off | |
| `quality` | tier, dpr, fps p90, lite, debug | written by the governor |
| `prefs` | audio, reducedMotion override, units (metric/imperial), locale | persisted to localStorage (try/catch) |
| `ui` | palette open, photo mode, open panel | |

**Non-obvious: transient reads in the frame loop.** The render loop runs 60 times a second. If it subscribed to React state, every frame would trigger React reconciliation. Instead, `useFrame` reads `useStore.getState()` directly and mutates three.js objects. React re-renders only when a *UI-visible* value changes. This is the standard R3F performance pattern ([ADR 0010](adr/0010-single-context-and-transient-state.md)).

**Shareable deep links.** Chapter, tool and selected material sync to the URL (`?chapter=foundation&tool=slice&material=reinforced-concrete`), so a LinkedIn link can open on a specific view.

### 3.5 Rendering approach

| Feature | Technique | Why | Low-tier degradation |
|---|---|---|---|
| Tower | Merged `BufferGeometry` per layer with per-vertex `aUnit` and `aPart` attributes; shared shader chunks injected via `onBeforeCompile` | ~10 draw calls; every animation is a uniform | simpler material, no normal maps |
| Windows | One `InstancedMesh` (thousands of quads, one draw call) with a per-instance seed; the shader decides lit/unlit from seed × night factor | the "thousands of windows" requirement at a cost of one draw call | fewer instances, or windows baked into the facade shader |
| Time-lapse | `uBuildUnit` uniform discards fragments above the current unit; cranes are a few instanced parts that jump between anchors | no geometry rebuilds while scrubbing | particles off |
| Explode | per-layer offset uniform driven by a critically damped spring | smooth, interruptible | same |
| Slice | `material.clippingPlanes` plus a **backface cap trick**: back faces render in flat copper, so cuts read as solid | real stencil caps cost extra passes per layer | backface trick only (high tier adds stencil caps) |
| X-ray / isolate | swap to a fresnel, additive, `depthWrite:false` material; isolate dims other layers | avoids transparency-sorting artefacts | same |
| Use zones | 1D `DataTexture` lookup indexed by `aUnit` → zone colour, **plus a hatch pattern** so colour isn't the only cue | recolours with zero geometry changes | same |
| Picking | `three-mesh-bvh` accelerated raycast → `aPart` → content part | brute-force raycast on a merged mesh is O(triangles); a BVH makes it ~O(log n) | same |
| City and terrain | seeded procedural instanced blocks, noise-displaced ground, height fog | stylised context, explicitly **not** a replica of the real district | fewer blocks |
| Sky / day-night | analytic sky shader (no downloads) + one self-hosted CC0 HDRI for reflections; sun direction from `timeOfDay` | | lower-res PMREM |
| Intro clouds | sprite clouds with a **procedurally generated** noise texture | drei's default cloud texture and Environment presets fetch from an external CDN; we self-host or generate everything | fewer sprites |
| Weather | instanced rain streaks, fog density | | off |
| Particles (pour, dust, wind) | GPU points animated in the vertex shader | | reduced counts or off |
| Post-processing | pmndrs `postprocessing`: selective bloom for night windows, SMAA, tone mapping. **Film grain in CSS**, not WebGL | phones are fill-rate bound; a full-screen grain pass would cost every pixel every frame | post off entirely |
| Material previews | drei `<View>` (scissor viewports) **inside the single canvas** | browsers cap WebGL contexts and each one duplicates GPU memory | static rendered thumbnail |
| Labels and hotspots | DOM elements (drei `Html`), real `<button>`s | focusable and readable by screen readers | same |

### 3.6 Scroll choreography

- Each chapter is a semantic `<section>` with its full text. The canvas is `position: fixed` behind it.
- `ScrollDirector` (pure TS in `core/scroll`) turns section geometry plus scroll position into `{chapterId, progress}`. It's fed by passive scroll events throttled to one per animation frame.
- The camera position is a Catmull-Rom spline through the chapter's keyframes, and the look-at target is interpolated. Keyframes are written in units **relative to the model's bounds**, so the same director works for a tower (tall) or a bridge (long).
- **Frame-rate-independent damping.** Each frame we apply `x += (target − x)·(1 − e^(−λ·dt))`. *Why the exponential:* a fixed `lerp(x, target, 0.1)` converges twice as fast at 120 Hz as at 60 Hz. The exponent makes the feel identical on every display.
- Optional `scroll-snap-type: y proximity` (native CSS) gently settles on chapters.
- **Reduced motion:** camera flights become short crossfade cuts, the time-lapse never autoplays, and particles are minimal.
- The opening "descent from orbit" is chapter 0: keyframes from high altitude (curved horizon and atmosphere gradient) down through the cloud sprites to the site.

### 3.7 Adaptive quality

| Tier | DPR | Post | Shadows | Windows | Particles | Clouds |
|---|---|---|---|---|---|---|
| **High** | min(device, 2) | bloom + SMAA | soft | full | 100% | full |
| **Medium** | ≤ 1.5 | SMAA only | hard, low-res | full | 50% | reduced |
| **Low** | 1 | none | none | reduced / baked | 15% | minimal |
| **Lite** | no canvas | — | — | — | — | 2D illustrations |

**Governor** (pure TS, unit-tested): it measures frame times, takes the p90 over rolling 2-second windows, **drops** a tier after 2 consecutive bad windows (p90 > 20 ms, i.e. below ~50 fps) and **raises** a tier only after 6 consecutive good ones (p90 < 12 ms). *Why the asymmetry (hysteresis):* without it the quality flickers up and down every few seconds. If the Low tier is still janky, a toast offers Lite mode. We don't switch silently while you're reading.

**Lite mode** = the same prerendered document plus the SVG diagrams from `illustrate()`. It's triggered by no WebGL2, `?lite`, a user toggle, or the governor's offer.

**Debug HUD** (`?debug`, lazy-loaded): FPS/p90, draw calls, triangles, geometries/textures (`renderer.info`), JS heap where the browser exposes it, current tier.

### 3.8 Accessibility strategy

- Skip link, landmarks, one `h1`, and chapters as `<section aria-labelledby>`.
- The canvas has `role="img"`, and its accessible description updates per chapter ("Camera looks down at the foundation raft; piles are highlighted…"). These **text alternatives live in `chapters.json`**.
- Every 3D hotspot has a DOM twin (a real button). Every tool is operable from the keyboard and listed in the command palette.
- A polite `aria-live` region announces state changes ("Exploded view on", "Floor 54 of N").
- No information is carried by motion or colour alone: use zones have patterns plus a legend list, and load-path magnitude has numeric labels.
- **Token contrast is unit-tested:** a test computes WCAG contrast for every text/background token pair.
- `@axe-core/playwright` runs in e2e. Lighthouse CI asserts a11y ≥ 95.
- CSS logical properties from day one, so a future RTL locale (for example Arabic) needs no layout rewrite.

### 3.9 Routing and hosting

| Route | Purpose |
|---|---|
| `/` | the default structure experience (Burj Khalifa in v1) |
| `/structures/:id` | any registered structure |
| `/sandbox` | Material Sandbox |
| `/materials` and `/materials/:id` | Material Lab as standalone, linkable pages |
| `/sources` | bibliography generated from the source registry |
| `/credits` | generated from the asset manifest + font licences |
| `/about` | method, verification policy, disclaimers ("stylized educational representation", "not engineering analysis", "not investment or financial advice", "not affiliated with or endorsed by the building's owners or designers") |

**Non-obvious: GitHub Pages has no URL rewrites.** A normal single-page app returns 404 on a deep link like `/sandbox`. We **prerender each route to its own `index.html`** at build time (React's static `prerender` API run in a small Node script). Every route returns 200, carries its own `<title>`/OG tags, and shows real content without JS. Unknown routes get a designed `404.html`. The base path comes from `BASE_PATH` (set to `/<repo>/` in CI). See [ADR 0007](adr/0007-prerender-and-github-pages.md).

---

## 4. Folder structure

```
<repo>/
├─ .devcontainer/devcontainer.json      # Node LTS + Playwright deps; works in Codespaces
├─ .github/
│  ├─ workflows/
│  │  ├─ ci.yml                         # every PR + push: quality, unit, content, build, e2e, lighthouse
│  │  ├─ deploy.yml                     # main → GitHub Pages
│  │  ├─ link-check.yml                 # weekly cron → opens/updates an issue
│  │  └─ codeql.yml
│  ├─ ISSUE_TEMPLATE/{bug.yml, feature.yml, content-correction.yml}
│  ├─ PULL_REQUEST_TEMPLATE.md
│  └─ dependabot.yml
├─ docs/
│  ├─ BRIEF.md  PLAN.md  ARCHITECTURE.md
│  ├─ ADDING_A_STRUCTURE.md             # step-by-step, validated by the bridge in M9
│  ├─ CONTENT_GUIDE.md                  # how to research, paraphrase, cite, verify
│  └─ adr/NNNN-title.md
├─ public/
│  ├─ textures/  hdri/                  # processed outputs only (WebP/KTX2), each in assets.json
│  └─ icons/                            # PWA icons (generated)
├─ scripts/                             # Node/TS, run via tsx
│  ├─ validate-content.ts               # Zod + cross-reference + "no bare numbers in prose"
│  ├─ gen-docs.ts                       # → TODO_VERIFY.md, ASSETS.md (CI checks they're in sync)
│  ├─ gen-link-list.ts                  # source registry → urls.txt for lychee
│  ├─ process-assets.ts                 # sharp → WebP; toktx → KTX2 when available
│  ├─ asset-budget.ts                   # per-category byte budgets, fails CI when exceeded
│  ├─ license-check.ts                  # dependency licence allowlist
│  ├─ prerender.ts                      # static HTML per route
│  └─ gen-og.ts                         # OG image from the structure's SVG elevation (satori + resvg)
├─ src/
│  ├─ app/                              # shell, router, layout, error boundaries, prerender entry
│  ├─ content/                          # JSON ONLY
│  │  ├─ sources.json                   # the source registry
│  │  ├─ assets.json                    # the asset manifest (source of ASSETS.md + /credits)
│  │  ├─ heuristics.json                # sandbox factors + challenge definitions (all claims)
│  │  ├─ materials/<material-id>.json
│  │  ├─ structures/burj-khalifa/
│  │  │  ├─ structure.json  claims.json  parts.json  chapters.json
│  │  │  └─ timeline.json   zones.json   forces.json  real-estate.json
│  │  └─ i18n/en.json                   # UI strings (content prose is Localized in place)
│  ├─ schema/                           # Zod schemas → inferred TS types
│  ├─ core/                             # pure TS, no React/three/DOM
│  │  ├─ claims/  interval/  units/  timeline/  scroll/
│  │  ├─ quality/  physics/  sandbox/  search/      # search = M9 retrieval
│  ├─ engine/                           # three.js + R3F
│  │  ├─ Stage.tsx  kit/  camera/  director/
│  │  ├─ systems/{timelapse,explode,slice,xray,zones,picking,forces}/
│  │  ├─ environment/{sky,terrain,city,weather,daynight}/
│  │  ├─ effects/  particles/  quality/  debug/
│  ├─ structures/
│  │  ├─ contract.ts  registry.ts  registry.test.ts   # contract test runs on EVERY structure
│  │  └─ burj-khalifa/{index.ts, params.ts, build/, chapters.ts, construction.ts, forces.ts, illustrate.ts}
│  ├─ features/{story,timelapse,anatomy,material-lab,forces,real-estate,sandbox,photo,palette,audio,lite,ask}/
│  ├─ ui/                               # design-system primitives: Panel, ClaimValue, SourceRef,
│  │                                    # UnverifiedBadge, EstimateRange, RadarChart (SVG), DimensionLine…
│  ├─ styles/{tokens.css, globals.css}  # tokens.css = the ONE place design tokens live
│  ├─ state/                            # Zustand slices
│  ├─ i18n/                             # typed t(), Intl formatting
│  └─ main.tsx
├─ tests/e2e/                           # Playwright
├─ ASSETS.md  TODO_VERIFY.md            # GENERATED — do not edit by hand
├─ README.md  CONTRIBUTING.md  LICENSE (MIT)  CHANGELOG.md
├─ Dockerfile                           # optional local preview (multi-stage → static server)
└─ package.json  pnpm-lock.yaml  vite.config.ts  tsconfig*.json  eslint.config.js
   .prettierrc  vitest.config.ts  playwright.config.ts  lighthouserc.json  .size-limit.json
```

**Note on `src/content/`:** the brief says claims live in `src/content/*.json`. I use subfolders (`structures/<id>/`, `materials/`), still JSON, still under `src/content/`. That way adding a structure means adding a folder, not editing a shared file.

---

## 5. Content schema

### 5.1 Source registry (`src/content/sources.json`)

The brief asks for a source URL on every claim. I **normalise** that: claims point to a source `id`, and the URL lives once in the registry. *Why:* the same paper backs dozens of claims. One record means one place to fix a moved URL, one list for the link-rot checker, and a clean bibliography page. The validator guarantees every claim resolves to at least one `https` URL, so the brief's requirement is still met.

```ts
const Source = z.object({
  id: z.string().regex(/^[a-z0-9-]+$/),
  title: z.string(),
  publisher: z.string(),                  // org, journal, or site
  authors: z.array(z.string()).optional(),
  year: z.number().int().optional(),
  url: z.string().url().startsWith('https://'),
  archiveUrl: z.string().url().optional(), // web.archive.org snapshot, our link-rot fallback
  type: z.enum(['primary', 'peer-reviewed', 'official', 'standard', 'industry', 'press', 'reference']),
  accessed: IsoDate,
  access: z.enum(['open', 'registration', 'paywalled']).default('open'),
});
```

### 5.2 Claims

```ts
const Value = z.discriminatedUnion('type', [
  z.object({ type: z.literal('number'), n: z.number() }),
  z.object({ type: z.literal('range'),  min: z.number(), max: z.number() }),   // refine: min ≤ max
  z.object({ type: z.literal('date'),   iso: z.string(), precision: z.enum(['day', 'month', 'year']) }),
  z.object({ type: z.literal('text'),   text: Localized }),
]);

const Claim = z.object({
  id: z.string(),                         // namespaced: "burj-khalifa.foundation.pile-count",
                                          //             "material.structural-steel.density"
  label: Localized,
  kind: z.enum(['fact', 'reported', 'estimate']),
  value: Value,
  unit: Unit.optional(),                  // CLOSED list: m, m2, m3, t, kg, MPa, GPa, kg/m3,
                                          // kgCO2e/kg, kgCO2e/m2, USD/m2, USD/t, %, count, years…
  sources: z.array(z.object({ ref: SourceId, locator: z.string().optional() })).min(1),
                                          // locator = page / table / section, so you can check fast
  verified: z.boolean(),
  verifiedBy: z.enum(['human', 'agent']).optional(),   // policy depends on your answer to Q2
  verifiedOn: IsoDate.optional(),
  assumptions: z.array(Localized).optional(),
  basis: z.object({                       // required for cost & carbon
    currency: z.string(), priceYear: z.number().int(),
    region: z.string(), scope: z.string(), // e.g. carbon scope "A1–A3 (cradle-to-gate)"
  }).partial().optional(),
  note: z.string().optional(),            // editor-only, never rendered
}).superRefine(rules);
```

`kind` has three values. **`fact`** is a value stated by a source (for example a height). **`reported`** is a figure a source *reports* but nobody can audit (for example a widely reported total project cost); the UI labels it "reported". **`estimate`** is always a range with assumptions. Whether a published area or cost total may be shown as `reported`, or must also become a range, is **[Question 2b](#14-questions-for-you-5)**.

### 5.3 Validation rules (`pnpm validate:content`, runs in CI)

1. Every file parses against its Zod schema. All ids are unique.
2. `number` / `range` values **must** have a unit, and the unit must suit the property (density must be `kg/m3`, and so on).
3. `estimate` ⇒ `range` **and** at least one assumption.
4. Units in the cost, carbon or area families ⇒ `estimate` (or `reported`, depending on Q2b), never a bare `fact`.
5. Cost claims need `basis.currency` and `basis.priceYear`. Carbon claims need `basis.scope`.
6. Every `sources[].ref` resolves. Unreferenced sources produce a warning.
7. Every claim id referenced from parts, chapters, materials, zones, timelines and heuristics resolves. So does every `{{claim:…}}` token in prose.
8. **No bare numbers in prose.** Any digit in a prose field fails the build unless it comes through a `{{claim:id}}` token (a small allowlist covers things like "Chapter 3"). This is the single most important integrity guard: a fact can't hide in a sentence.
9. Chapter ids in `chapters.json` match the structure's `chapters.ts` 1:1. Parts reference layers that exist.
10. `TODO_VERIFY.md` and `ASSETS.md` are regenerated, and CI fails if the committed copies differ.

### 5.4 Materials (`src/content/materials/<id>.json`)

```ts
const Material = z.object({
  id: z.string(),                          // "reinforced-concrete", "structural-steel", "glass", "aluminium"
  name: Localized,
  category: z.enum(['structural', 'envelope', 'foundation', 'finish']),
  role: Localized,                         // what it does (general). "Why chosen" is per-structure → parts.json
  properties: z.array(z.object({
    key: z.enum(['compressiveStrength', 'tensileStrength', 'density', 'elasticModulus',
                 'durability', 'costClass', 'embodiedCarbon', 'fireResistance']),
    claim: ClaimId,
  })),
  radar: z.array(z.object({
    axis: RadarAxis, claim: ClaimId,
    scale: z.enum(['linear', 'log']),      // log for strength/stiffness: values span orders of magnitude
    better: z.enum(['higher', 'lower']),   // e.g. lower carbon = better
  })),
  texture: AssetId.optional(),             // CC0 PBR set from assets.json
  preview: z.enum(['pbr', 'glass', 'metal', 'micro-concrete']),
});
```

The radar normalises each axis across **all materials in the library** (min-max, log where noted). The method is shown under the chart, and a data table sits next to it for screen readers.

### 5.5 Structure content (`src/content/structures/<id>/`)

| File | Contains |
|---|---|
| `structure.json` | id, name, kind, location (text), key people/firms as claims, `representationNote` ("stylized educational representation"), disclaimers |
| `claims.json` | every claim specific to this structure |
| `parts.json` | parts → layer, label, paraphrased description, `materialIds`, **why chosen** (claims), hotspot anchor key |
| `chapters.json` | per chapter: title, body (with `{{claim:…}}` tokens), **alt text for the 3D view**, claim ids |
| `timeline.json` | milestones: date claim + optional progress claim (for example "topped out" = all units). Between anchors the UI shows "interpolated" |
| `zones.json` | use zones mapped to unit ranges (claims) |
| `forces.json` | resisting elements + explanations, **and explicit absences**. If sources show the building has no damper, we say that instead of drawing one |
| `real-estate.json` | area claims, efficiency inputs, quantities, explainers (each marked educational) |

### 5.6 Asset manifest (`src/content/assets.json`)

`{ id, file, kind (texture|hdri|font|audio), title, author, sourceUrl, license ('CC0-1.0'|'OFL-1.1'), licenseUrl, downloadedOn, sha256Original, processing ("1k WebP q80"), bytes }`. This one file generates `ASSETS.md` and the `/credits` page and feeds the asset budget.

### 5.7 Estimates: interval arithmetic (`core/interval`)

For positive quantities: `[a,b] × [c,d] = [a·c, b·d]` and `[a,b] + [c,d] = [a+c, b+d]`. Example: carbon = quantity range × emission-factor range. Assumptions from every input are **unioned** and shown beside the result.

*Why intervals and not "best guess ± %":* interval bounds are honest about compounding uncertainty. They're **bounding ranges, not statistical confidence intervals**, and the UI says so. They do widen quickly. That's a feature here: it teaches why early-stage cost and carbon estimates are fuzzy.

Computed values are **never stored**. The UI shows `formula id + input claims → result`, and a "show working" toggle renders the formula in native MathML (no maths library needed).

### 5.8 Example (shape only; values deliberately left blank until M2 research)

```jsonc
// sources.json
{ "id": "example-peer-reviewed-paper", "title": "…", "publisher": "…", "year": 0,
  "url": "https://…", "archiveUrl": "https://web.archive.org/…",
  "type": "peer-reviewed", "accessed": "2026-12-…", "access": "open" }

// structures/burj-khalifa/claims.json
{ "id": "burj-khalifa.foundation.type",
  "label": { "en": "Foundation type" },
  "kind": "fact",
  "value": { "type": "text", "text": { "en": "<paraphrased from source>" } },
  "sources": [{ "ref": "example-peer-reviewed-paper", "locator": "§2, p. 3" }],
  "verified": false }

// materials claims
{ "id": "material.reinforced-concrete.embodied-carbon",
  "label": { "en": "Embodied carbon" },
  "kind": "estimate",
  "value": { "type": "range", "min": "<from source>", "max": "<from source>" },
  "unit": "kgCO2e/kg",
  "assumptions": [{ "en": "Cradle-to-gate (A1–A3) only" }, { "en": "<mix / strength class assumption>" }],
  "basis": { "scope": "A1–A3", "region": "<from source>" },
  "sources": [{ "ref": "…", "locator": "Table …" }],
  "verified": false }
```

### 5.9 Verification workflow

1. Research: find the **primary** source (designers' and engineers' own papers, official owner publications, peer-reviewed work). Wikipedia is used only to *discover* primary sources and is never cited as the backing for a number.
2. Add the source to the registry (with an archive.org snapshot), then add the claim with `verified: false` and a `locator`.
3. Paraphrase. No sentence is copied from the source.
4. Verification (policy per [Q2](#14-questions-for-you-5)) sets `verified: true` + `verifiedBy` + `verifiedOn`.
5. `TODO_VERIFY.md` regenerates: a table grouped by structure, sorted so that claims that **appear on screen** come first, each with a clickable source link and locator.
6. UI: unverified values carry a small mono `UNVERIFIED` badge. Hover or focus shows the source and locator.

### 5.10 Research plan for Burj Khalifa (M2–M7)

These are **questions to answer**, not answers. Every row becomes one or more claims.

| Area | Claims to research | Candidate source types (to confirm) |
|---|---|---|
| Form | plan geometry (the brief's "Y-shaped" hypothesis), core shape, wing arrangement, setback count/sequence/direction, spire | the design/engineering firm's own project pages and papers; CTBUH data and congress papers |
| Structure | lateral system (the brief's "buttressed core" hypothesis), outrigger/belt elements at mechanical levels, wind-engineering approach, **whether any damping devices exist** | papers by the project's structural engineers; wind-tunnel consultant publications |
| Foundation | foundation type, pile count/diameter/length, raft thickness, ground conditions | peer-reviewed geotechnical case-history papers |
| Materials | concrete grades by height, pumping, rebar quantity, steel in the spire, curtain-wall system and materials | engineering papers; official fact sheets |
| Heights and floors | architectural/tip/occupied heights, floor counts, mechanical floors | CTBUH Skyscraper Center; owner fact sheet |
| Timeline | excavation start, piling, superstructure start, topping out, spire completion, opening, with month/day precision where available | owner press releases; reputable press of record; engineering papers |
| Use zones | which floor ranges are hotel / residential / office / observation / mechanical | owner publications; CTBUH |
| Real estate | gross floor area; any net/efficiency data (likely **not** published, so we fall back to sourced ranges for supertall buildings in general) | CTBUH; peer-reviewed studies of space efficiency in supertall buildings |
| Generic materials | density, strength, stiffness, durability, cost class, embodied carbon (with scope) | standards-derived open references; open LCA datasets; peer-reviewed reviews |
| Sandbox heuristics | slenderness guidance, structural weight per m² by system, floor-to-floor norms | CTBUH research; textbooks and open course notes |

---

## 6. Design system

**Direction:** "Blueprint meets luxury architecture magazine." The signature motif is the **architectural dimension line**: the scroll-progress indicator is a vertical dimension string with ticks at each chapter, section dividers are dimension lines, and annotations read like drawing callouts (`§02 — FOUNDATION · EL. ±0.00`).

**Type (proposed, all SIL OFL, self-hosted through Fontsource npm packages so there are no Google CDN calls):**

| Role | Primary | Alternate | Notes |
|---|---|---|---|
| Display | **Bodoni Moda** (variable, optical size) | Instrument Serif | high-contrast Didone = magazine luxury. Used **≥ 32 px only**: Didone hairlines shimmer at small sizes on dark backgrounds, so the optical-size axis is pinned high |
| Text / UI | **Schibsted Grotesk** (variable) | Inter Tight | tight newsroom grotesk, very legible |
| Mono | **JetBrains Mono** | IBM Plex Mono | annotations, data, tabular figures |

Font-metric fallback overrides (`size-adjust`, `ascent-override`) prevent layout shift while fonts load. Licences are logged in `assets.json` and shown on `/credits`.

**Colour tokens (starting proposal; contrast is unit-tested in M1 and adjusted where it fails):**

| Token | Value | Use |
|---|---|---|
| `--ink-950` | `#0A0D12` | base graphite |
| `--ink-900` | `#10151C` | raised surfaces |
| `--navy-900` | `#0D1A2B` | blueprint field |
| `--grid-minor` / `--grid-major` | `rgb(140 180 255 / .06)` / `/ .14` | blueprint grid |
| `--paper` | `#ECE6DA` | primary text (warm off-white) |
| `--paper-muted` | `#9AA3B2` | secondary text |
| `--copper` | `#C9844E` | **the one accent**: focus rings, active states, slice caps |
| `--amber` | `#E7A95F` | accent highlight (night windows, hover) |

**One place for tokens:** `src/styles/tokens.css`, using Tailwind v4's `@theme`. three.js reads the same CSS variables at runtime through a tiny `readToken()` helper, so the 3D scene and the UI can't drift apart.

**Motion tokens:** durations of 160 / 320 / 640 ms for UI and 1.2–2.4 s for camera flights, plus named easings. Every animation goes through a `useMotion()` hook that respects `prefers-reduced-motion` and the user override.

**Texture:** the blueprint grid is pure CSS gradients. Film grain is a small static SVG-noise tile with a stepped (not continuous) shift, disabled under reduced motion.

**Crafted states:** the self-drawing blueprint loader; an empty state for "no sourced data" ("Not published — here's what we'd need to know"), which is better than a blank panel or a guessed number; a designed 404; an offline page for the PWA.

---

## 7. Tooling and dependencies

All free. Licences are as I understand them today, and the CI `license-check` script re-verifies them against an allowlist (MIT, Apache-2.0, BSD, ISC, MPL-2.0, Zlib, 0BSD, OFL-1.1, CC0-1.0).

| Purpose | Choice | Licence |
|---|---|---|
| Build | Vite (latest stable), TypeScript `strict` + `noUncheckedIndexedAccess` | MIT / Apache-2.0 |
| UI | React 19, React Router (library mode) | MIT |
| 3D | three.js, @react-three/fiber, @react-three/drei, three-mesh-bvh, maath | MIT |
| Post-processing | postprocessing + @react-three/postprocessing | Zlib / MIT |
| State | Zustand | MIT |
| Styles | Tailwind CSS v4 | MIT |
| Schemas | Zod | MIT |
| Command palette | cmdk | MIT |
| PWA | vite-plugin-pwa (Workbox) | MIT |
| OG images | satori + @resvg/resvg-js | MPL-2.0 |
| Image processing | sharp (WebP); KTX-Software `toktx` (KTX2, optional in CI) | Apache-2.0 |
| Fonts | Fontsource packages | MIT packaging, OFL fonts |
| Unit tests | Vitest | MIT |
| E2E | Playwright + @axe-core/playwright | Apache-2.0 / MPL-2.0 |
| Perf | @lhci/cli, size-limit | Apache-2.0 / MIT |
| Link rot | lychee (GitHub Action) | MIT / Apache-2.0 |
| Lint/format | ESLint (flat config), typescript-eslint, Prettier | MIT |
| M9 retrieval | transformers.js (+ a small quantised sentence-embedding model) | Apache-2.0 |
| M9 AR (optional) | @react-three/xr | MIT |
| Package manager | pnpm (strict dependency resolution: no "phantom" imports of packages you didn't declare) | MIT |

**Deliberately not used:** GSAP (see ADR 0005), drei `ScrollControls`, drei `Environment` presets and the default cloud texture (both fetch from a third-party CDN), any analytics (privacy, and nothing to configure), and heavy chart or maths libraries (we hand-roll an SVG radar chart and use native MathML).

**Audio:** procedural Web Audio by default (wind = filtered noise, city hum = low oscillators, UI = short envelopes). *Why:* zero licensing risk, almost no bytes, and Freesound requires a (free) account to download, which I can't create for you. CC0 files can be added later if you want them; they'd go through `assets.json` like everything else. The audio context is created only after a user gesture and is muted by default.

---

## 8. Testing strategy

| Layer | What | Examples |
|---|---|---|
| **Unit (Vitest, Node)** | everything in `core/` and `schema/` | interval maths (associativity, positivity, assumption union); timeline mapping (monotonic, hits sourced anchors exactly, marks interpolation); build sequence (units reveal bottom-up, cranes climb only upward, floor counter never exceeds count); ScrollDirector (progress ∈ [0,1], chapter boundaries); quality governor (hysteresis, no oscillation on noisy input); damped oscillator (energy decays, stable across `dt` values); sandbox formulas; token contrast ≥ AA |
| **Content** | every JSON file + cross-references | the §5.3 rules; snapshot of generated `TODO_VERIFY.md` |
| **Contract** | `registry.test.ts` runs against **every** registered structure | content validates, chapters match scripts 1:1, `build()` returns layers/units/bounds, `illustrate()` returns SVG, anchors referenced by parts exist. *This is what proves "zero core changes" when the bridge arrives.* |
| **Component** | UI primitives (Vitest + Testing Library, jsdom) | `ClaimValue` shows the badge when unverified; `EstimateRange` always renders "estimate" + assumptions |
| **E2E (Playwright, Chromium + software WebGL)** | smoke on desktop and mobile viewports | page loads with **zero console errors**; canvas renders non-blank pixels; chapters reachable by keyboard; Lite mode works with WebGL disabled; command palette opens; axe finds no serious violations |

E2E checks **behaviour, not pixels**. Software WebGL is slow and screenshot diffs are flaky, so we assert things like "the canvas has more than N distinct colours" rather than comparing images.

---

## 9. CI/CD

**`ci.yml`** (pull requests and pushes; `concurrency` cancels superseded runs; pnpm store cached):

```
quality ─┐ lint · typecheck · prettier --check · license-check
unit    ─┤ vitest --coverage
content ─┤ validate-content · gen-docs --check (TODO_VERIFY.md / ASSETS.md in sync)
build   ─┴─► vite build + prerender + size-limit + asset-budget ─► upload dist artifact
               ├─► e2e (Playwright, mobile + desktop projects, against `vite preview` of dist)
               └─► lighthouse (LHCI on prerendered routes, mobile preset, assertions = brief targets)
```

- **Lighthouse results are reported as-is:** a scores table in the job summary plus the full HTML reports as artifacts. If a score misses its target, the job fails and I tell you the real number.
- **PR titles** are checked against Conventional Commits (so squash-merges keep the history clean).

**`deploy.yml`:** on push to `main` → build with `BASE_PATH=/<repo>/` → `actions/upload-pages-artifact` → `actions/deploy-pages`. A README badge shows the deploy workflow's status.

**`link-check.yml`:** weekly cron plus a manual trigger. `gen-link-list.ts` → lychee → if anything is broken, it creates **or updates** a single labelled issue (no issue spam), with the claim ids affected. Many publishers block bots with 403/429. Those are reported as "needs manual check", not "broken".

**`codeql.yml`:** JavaScript/TypeScript + Actions analysis. **`dependabot.yml`:** weekly; grouped updates (the R3F ecosystem together, dev tooling together, GitHub Actions separately) so you get a few PRs, not 30.

**Local DX:** `.devcontainer` (Node LTS image + Playwright browsers), an optional `Dockerfile` (multi-stage: build → tiny static server, `BASE_PATH=/` for local preview), pre-commit hooks for lint-staged + commit-message lint.

**Release (nice-to-have):** release-please generates `CHANGELOG.md` and tags from conventional commits. It's a good portfolio signal and costs nothing.

---

## 10. Budgets

My proposed targets. CI enforces them, and I'll adjust them in an ADR if reality disagrees, never silently.

| Budget | Target | Enforced by |
|---|---|---|
| Shell JS (initial, gzip) | ≤ 110 KB | size-limit |
| Shell CSS (gzip) | ≤ 25 KB | size-limit |
| 3D chunk (three + R3F + drei subset + post, gzip) | ≤ 420 KB | size-limit |
| Per-structure chunk (gzip) | ≤ 60 KB | size-limit |
| Fonts (woff2, Latin subset, total) | ≤ 220 KB | asset-budget |
| Textures + HDRI, High tier | ≤ 6 MB | asset-budget |
| Textures, Low tier | ≤ 2 MB | asset-budget |
| Lighthouse mobile (shell) | perf ≥ 80 · a11y ≥ 95 · best-practices ≥ 95 · SEO ≥ 90 | LHCI assertions |
| Draw calls, tower chapter, High tier | ≤ 60 | debug HUD + e2e read of `renderer.info` |
| Frame time target | 16.7 ms p90 on High, governor drops above 20 ms | governor |

---

## 11. Milestones with exit criteria

**Definition of done (every milestone):** lint, typecheck, unit tests and build pass locally **and** in CI; zero console errors in e2e; works in a mobile viewport; README updated; `TODO_VERIFY.md` current; ADRs added for new decisions; committed with conventional commits; deployed. You get a short "what to look at" list with URLs.

| M | Deliverables | What you'll look at | Exit criteria beyond DoD |
|---|---|---|---|
| **M1** Scaffold + CI/CD | Vite/React/TS strict, Tailwind tokens, fonts, routes + prerender, Zustand skeleton, structure registry + contract test with a stub structure, all workflows, Dependabot, CodeQL, devcontainer, Dockerfile, templates, MIT, CONTRIBUTING, README v1, **hello-world 3D scene** (blueprint ground grid + a simple extruded tower placeholder) lazy-loaded behind the text shell | live Pages URL; a PR with every check green; the Lighthouse summary | Lighthouse targets met on the shell (real numbers reported) |
| **M2** World | first research pass (form, heights, floors) → claims; procedural tower v1 (`deriveParams` + `build`), terrain, stylised city, sky, day/night, instanced windows, descent intro, quality governor, debug HUD, Lite-mode diagrams v1 | descend from the clouds; toggle night; `?debug` | ≤ 60 draw calls; governor verified with CPU throttling |
| **M3** Story + time-lapse | chapters 0–7 with camera choreography and text alternatives; timeline research → sourced milestones; time-lapse (unit reveal, climbing cranes, pour/dust particles, floor counter, scrubber with date ticks) | scroll the whole story; scrub the timeline | reduced-motion path works; every date on the scrubber is a claim. **Good moment for LinkedIn post #1** |
| **M4** Anatomy | exploded view with leader lines + labels, slice plane (drag + keyboard), X-ray, isolate | each tool by mouse, touch and keyboard | label collision avoidance; caps look solid |
| **M5** Material Lab | CC0 PBR textures (I'll list each file, source and size for your OK before downloading), materials content + claims, Lab panel, `<View>` preview, radar, compare mode, full verification pipeline + badges + `/sources` | tap a part → Lab; compare two; see UNVERIFIED badges | every property has a source; radar method shown |
| **M6** Forces | load-path flow, wind slider + flow particles + sway, quake shaker (damped oscillator), resisting elements highlighted, "simplified visualization" labels | play with wind/quake | no element shown as resisting unless sourced |
| **M7** Real Estate + Sandbox | use-zone lens, area/efficiency/quantities/cost/carbon panels with assumptions, explainers, sandbox with formulas on screen, challenge scenarios with scoring | toggle the lens; build a tower; try a challenge | every figure is a range with assumptions; disclaimers present |
| **M8** Delight | photo mode (PNG + watermark + caption + Web Share), command palette, shortcuts overlay, procedural audio, PWA offline, Lite mode polish, OG/Twitter cards, i18n audit, polish pass | share a link to LinkedIn's Post Inspector; install the PWA; go offline | Lighthouse still meets targets with everything on |
| **M9** Stretch | Ask the Structure (embeddings precomputed at build time in Node; only the question is embedded in the browser; hybrid with keyword scoring; extractive answers + citations; "not found" below a threshold); second structure: a suspension bridge **added without touching core** (the diff proves it); optional WebXR AR | ask a question with no answer in the data → it says so | the bridge PR's diff touches only `structures/`, `content/` and docs |

---

## 12. Risk register

| # | Risk | L | I | Mitigation |
|---|---|---|---|---|
| 1 | **Key data isn't public** (net area, per-material cost and carbon for this specific building, exact setback heights) | High | High | Show sourced *generic* ranges with stated assumptions; a designed "not published" state; never back-fill with guesses. Geometry uses named stylization constants that are never displayed as data |
| 2 | **Sources are paywalled, PDF-only, bot-blocked, or rot** | High | Med | Prefer open-access; store `locator` + archive.org snapshot; `access` field; weekly lychee with 403/429 treated as "manual check" |
| 3 | **Mobile performance** (windows, particles, post, clipping) | Med | High | Uniform-driven geometry, instancing, BVH picking, tiered governor with hysteresis, CSS grain, single WebGL context, Lite mode. I can only **emulate** phones (viewport + CPU throttling); real-GPU numbers need your device (Q4) |
| 4 | **Lighthouse perf ≥ 80 on mobile** while shipping three.js | Med | High | Prerendered text is the LCP; the 3D chunk loads on idle after first paint; fonts preloaded with metric fallbacks; size-limit gates. If 80 is unreachable without compromising the experience, I'll report the real number and options, not fudge the audit |
| 5 | **Software WebGL in CI is slow or flaky,** and Chrome keeps tightening the SwiftShader fallback (may need `--enable-unsafe-swiftshader`) | Med | Med | Assert behaviour, not pixels; force the Low tier in tests (`?quality=low`); generous timeouts; flag confirmed in M1 |
| 6 | **Trademark / likeness** of a famous privately owned building | Low | Med | Descriptive use of the name only; no logos, official photos or marketing imagery; "stylized educational representation" plus a "not affiliated / not endorsed" line on `/about`. *(Not legal advice. You can drop the name for "Supertall Case Study A" if you're ever asked to.)* |
| 7 | **Scope** is very large for one person plus me | High | High | Every milestone ships deployed and complete; stretch items are clearly marked; a cut list is ready (WebXR, micro-view, weather rain) if time runs short |
| 8 | **Embodied-carbon data access**: some well-known free databases require a registration form | Med | Med | Prefer openly downloadable datasets and peer-reviewed reviews; if one needs registration, I'll tell you and you decide whether to register. I never create accounts |
| 9 | **Asset licensing creep** (a non-CC0 file slips in) | Low | High | Only CC0 sources; `assets.json` with sha256 + licence; asset-budget script fails on files missing from the manifest; procedural audio and clouds avoid most assets entirely |
| 10 | **Third-party CDN fetches hidden in libraries** (drei presets, detect-gpu benchmarks, transformers.js model hub) | Med | Med | A Playwright check fails on any request to a non-same-origin host; everything is self-hosted or generated |
| 11 | **Accessibility of a 3D-first experience** | Med | High | Content-first architecture; DOM twins for hotspots; axe + Lighthouse in CI; keyboard paths in e2e |
| 12 | **GitHub Pages limits** (no custom headers, so no cross-origin isolation for multithreaded WASM; site ≤ 1 GB; soft bandwidth cap) | Low | Low | Single-threaded WASM is fine for one query embedding; asset budgets keep the site small; prerendering solves deep links |
| 13 | **Ecosystem churn** (R3F/drei/three majors) | Med | Med | Lockfile, grouped Dependabot, the contract test and e2e as a safety net |
| 14 | **Over-precision in visuals** (sway amplitudes and wind flow look "real") | Med | Med | Persistent "simplified visualization, exaggerated for clarity" labels; amplitudes are shown as *relative*, never as metres unless a sourced claim backs them |
| 15 | **M9 model size** (a quantised sentence-embedding model is tens of MB) | Med | Low | Opt-in only, lazy-loaded, cached by the service worker, never part of the initial load |

---

## 13. Defaults I picked (ADRs)

All are recorded as **Proposed** and become **Accepted** when you approve this plan. Veto any of them freely.

| ADR | Decision |
|---|---|
| [0001](adr/0001-record-architecture-decisions.md) | Use ADRs (short Nygard format) |
| [0002](adr/0002-content-first-canvas-second.md) | Content-first document; canvas as progressive enhancement |
| [0003](adr/0003-structure-plugins.md) | Structure plugins discovered at build time + contract test |
| [0004](adr/0004-claims-and-source-registry.md) | Claims + source registry + generated verification docs + no bare numbers in prose |
| [0005](adr/0005-native-scroll-director.md) | Native scroll + in-house ScrollDirector (no GSAP, no ScrollControls) |
| [0006](adr/0006-uniform-driven-geometry.md) | Uniform-driven merged geometry with per-vertex unit/part attributes |
| [0007](adr/0007-prerender-and-github-pages.md) | Build-time prerender per route; GitHub Pages hosting |
| [0008](adr/0008-estimates-as-intervals.md) | Estimates as intervals; computed values never stored |
| [0009](adr/0009-minimize-licensed-assets.md) | Procedural audio/clouds/noise; Fontsource fonts; same-origin-only network policy |
| [0010](adr/0010-single-context-and-transient-state.md) | One WebGL context (drei View); Zustand transient reads in the frame loop |
| [0011](adr/0011-toolchain.md) | pnpm, Node Active LTS, Vitest, Playwright with software WebGL, licence allowlist |

Smaller defaults, not worth an ADR each: **USD** as the cost currency with an explicit price year, **metric** units with an imperial toggle, **English** first via a typed `t()` (no i18n library until a second locale exists), **no analytics**.

---

## 14. Questions for you (5)

> **Answers (2026-12-08):**
> 1. Name: **Load Path** (repo slug `load-path`).
> 2. (a) Agent checks **allowed**, shown with a distinct SOURCE-CHECKED badge. (b) Published single totals may appear as sourced **"reported"** figures. See [ADR 0004](adr/0004-claims-and-source-registry.md).
> 3. **One PR per milestone; the owner reviews and merges.**
> 4. Real devices: still open, needed by M2.
> 5. Currency: default (USD with a stated price year) until told otherwise.

1. **Name.** Load Path, Section Cut, Gravity & Glass, or keep StructureLab? This sets the repo slug, the Pages URL and the base path.
2. **Verification policy** (this is your integrity call):
   a. May I set `verified: true` (recorded as `verifiedBy: "agent"`) when I've **read the value in the cited primary source myself**? Or should everything stay `false` until **you** check it (`verifiedBy: "human"`)? My suggestion: allow `agent`, but show a subtly different badge ("source-checked") from human-verified, so the UI stays honest about who checked.
   b. When a source **reports a single total** (for example an official gross floor area or a widely reported project cost), may it appear as a sourced **"reported figure"**, or must it also be turned into a range? The brief says every cost/area number is a range. I read that as covering anything *we* compute, and suggest `reported` for published totals. Your call.
3. **GitHub workflow.** What's your GitHub username? Will you create the empty **public** repo yourself, or log in with `gh` so I can create it? And do you want **a PR per milestone** that you merge (my recommendation: it shows CI and reviews in your history, which recruiters can see) or direct pushes to `main`?
4. **Real devices.** Which phone(s) and laptop/GPU do you own? I can only emulate mobile, so you'd be the real-device check for the "60 fps on a mid-range phone" criterion.
5. **Cost currency and audience.** Default is USD with a stated price year. Do you also want a second currency shown (for example your local one) for the audience you're targeting on LinkedIn?

---

## 15. What I need from you before M1

- Approval of this plan (or edits), and answers to the questions above.
- `git` configured with your name/email (commits will be authored by you, with a co-author trailer).
- A GitHub repo (public, so CodeQL and Pages are free), and **Settings → Pages → Source: GitHub Actions** switched on. That toggle is one I can't do from a workflow without a personal token.
- Either `gh auth login` done locally, or you push the first commit yourself.

Once approved, M1 starts with `git init`, this `docs/` folder as the first commit, and the scaffold on top.
