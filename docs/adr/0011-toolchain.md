# 0011 — Toolchain

- **Status:** Accepted (2026-12-08, M0 approval)
- **Date:** 2026-12-08

## Decision
- **Node:** the current Active LTS, pinned in `.nvmrc` and `engines`. Exact versions are set at M1 and recorded here.
- **pnpm** as package manager. *Why:* its strict `node_modules` layout makes importing a package you didn't declare (a "phantom dependency") fail, it installs fast in CI with a shared store, and Dependabot supports it. Exact pnpm version pinned via `packageManager`.
- **TypeScript strict** plus `noUncheckedIndexedAccess` (array/record lookups return `T | undefined`, which catches a whole class of bugs in content lookups) and `exactOptionalPropertyTypes`.
- **ESLint flat config** with typescript-eslint (type-aware), react-hooks, jsx-a11y, and `no-restricted-imports` rules that enforce the layer boundaries in `docs/PLAN.md` §3.1. **Prettier** handles formatting only.
- **Vitest** for unit, content and component tests (jsdom only where needed). **Playwright** for e2e with Chromium's software WebGL. Chromium flags such as `--use-angle=swiftshader` / `--enable-unsafe-swiftshader` are confirmed during M1 for the CI image.
- **License allowlist** (`scripts/license-check.ts`): MIT, Apache-2.0, BSD-2/3, ISC, MPL-2.0, Zlib, 0BSD, OFL-1.1, CC0-1.0. Anything else fails CI until an ADR approves it.
- **Conventional Commits** enforced on PR titles. Pre-commit hooks run lint-staged.

## Consequences
- Contributors need pnpm (the devcontainer and Dockerfile provide it).
- Strict compiler flags add some friction early and remove a lot of runtime surprises later.
