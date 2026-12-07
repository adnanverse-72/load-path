# 0006 — Uniform-driven merged geometry

- **Status:** Accepted (2026-12-08, M0 approval)
- **Date:** 2026-12-08

## Context
A tower has many floors, wings, panels and thousands of windows. Time-lapse, exploded view, use-zone colouring, slicing and X-ray all change how those pieces look over time. Representing each floor or panel as its own `Mesh` gives one draw call per object. On mobile, the CPU-side cost of issuing draw calls is usually the bottleneck long before triangle count is.

## Decision
- Each **layer** (for example core, wings, slabs, facade, spire) is **one merged `BufferGeometry`** with extra per-vertex attributes: `aUnit` (the build-unit index, i.e. the floor) and `aPart` (the content part id).
- Effects are **uniforms + shader chunks** shared by every layer material:
  - time-lapse: `uBuildUnit`, which discards fragments above the current unit;
  - explode: `uExplodeOffset` per layer;
  - zones: a 1D `DataTexture` indexed by `aUnit`, plus a hatch pattern so colour isn't the only cue;
  - slice: `clippingPlanes` + a backface cap colour.
- Windows are a single `InstancedMesh` with a per-instance seed, lit at night by the shader.
- Picking uses `three-mesh-bvh` and reads `aPart` from the hit face.

## Consequences
- Roughly 10 draw calls for the tower, and scrubbing a timeline is just setting a number.
- Shader code is more involved than toggling `mesh.visible`. It's contained in `engine/kit/shaderChunks` and tested visually in e2e (non-blank checks) and by unit tests on the CPU-side maps.
- Per-part hover highlighting uses a uniform `uHighlightPart` instead of swapping materials.

## Alternatives considered
- **One mesh per floor/part:** simplest code, thousands of draw calls.
- **InstancedMesh for floors:** good for identical floors, but setbacks make floors differ, so merged geometry with attributes fits better. Windows (identical quads) do use instancing.
