# 0010 — One WebGL context; transient state reads in the frame loop

- **Status:** Accepted (2026-12-08, M0 approval)
- **Date:** 2026-12-08

## Context
The Material Lab needs live 3D previews (a rotating PBR sample; two in compare mode; a micro-view) alongside the main scene. The render loop runs every frame and needs current UI state (wind slider, explode amount, time-lapse position).

## Decision
1. **One `<Canvas>` for the whole app.** Secondary previews use drei `<View>`, which renders extra cameras into scissored rectangles of the same context, positioned over DOM placeholders. *Why:* browsers cap the number of live WebGL contexts (and drop the oldest), and each context duplicates GPU resources such as textures and shaders. Mobile GPUs feel that first.
2. **Transient reads:** frame-loop code reads `useStore.getState()` inside `useFrame` and mutates three.js objects directly. React components subscribe only to values they *display*. *Why:* subscribing the scene graph to fast-changing state would re-run React reconciliation up to 60–120 times per second.
3. Smoothing (springs, damping) happens in the frame loop, not in React state.

## Consequences
- Previews share textures and shader programs with the main scene, so they're cheap.
- `View` needs careful layering (DOM placeholder sizing, `pointer-events`). This is handled in one `PreviewPort` component.
- Frame-loop code is imperative by design. It lives in `engine/systems/*` with a consistent pattern so it stays readable.
