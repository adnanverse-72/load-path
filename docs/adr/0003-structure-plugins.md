# 0003 — Structure plugins discovered at build time

- **Status:** Accepted (2026-12-08, M0 approval)
- **Date:** 2026-12-08

## Context
"Adding a bridge or dam later must need zero changes to core code." If core code has a list of structures, a `switch (structureId)`, or tower-specific concepts like "floors" baked into the engine, that requirement fails.

## Decision
- A structure is two folders: `src/content/structures/<id>/` (JSON) and `src/structures/<id>/` (a module that default-exports a `StructureModule`: `deriveParams`, `build`, `illustrate`, `chapters`, `construction`, optional `forces`).
- `src/structures/registry.ts` discovers modules with Vite's `import.meta.glob('./*/index.ts')`. Nobody edits a list. Each structure becomes its own lazily loaded chunk automatically.
- The engine speaks only generic concepts: **layers**, **build units** (floors for a tower, deck segments for a bridge, lifts for a dam, with a content-supplied label), **parts**, **anchors**, **bounds**. Camera keyframes are expressed relative to the model's bounds.
- `registry.test.ts` is a **contract test** that runs against every discovered structure (content validates, chapters match scripts, build output has the required shape, anchors resolve).

## Consequences
- The M9 bridge PR is the proof: its diff should touch only `src/structures/`, `src/content/` and docs. If it has to touch core, we fix the contract in a separate PR first and record why.
- The contract is designed from a single example (the tower), which risks overfitting. Mitigation: the bridge is sketched on paper against the contract during M2 to catch tower-only assumptions early.

## Alternatives considered
- **Hand-maintained registry array:** one-line core change per structure. Small, but it breaks the stated rule.
- **Fully declarative JSON geometry:** too limiting for procedural form; code is the right tool for geometry.
