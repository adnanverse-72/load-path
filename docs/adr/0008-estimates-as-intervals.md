# 0008 — Estimates as intervals; computed values are never stored

- **Status:** Accepted (2026-12-08, M0 approval)
- **Date:** 2026-12-08

## Context
"Any cost, carbon or area number is a RANGE with stated assumptions, labeled 'estimate'." Many figures (carbon of the concrete, cost of the facade, sandbox tower weight) are *computed* from inputs such as quantities, emission factors and unit costs. If computed results were typed into JSON, they could silently disagree with their inputs, and nobody could audit them.

## Decision
- `src/core/interval` implements interval arithmetic for non-negative quantities: `[a,b]+[c,d]=[a+c,b+d]`, `[a,b]×[c,d]=[ac,bd]`, scalar ops, and unit-aware wrappers.
- Every derived figure is defined as **formula id + input claim ids**. Formulas are plain TypeScript functions in a registry, never `eval`. The UI's "show working" toggle renders the formula (native MathML), the inputs (each with source and verification badge) and the union of all assumptions.
- **Computed results are never written to content JSON.** Only inputs are claims.
- The UI labels these ranges as *bounding estimates, not statistical confidence intervals*.

## Consequences
- Every number is reproducible from sources, and changing one input updates every dependent figure.
- Ranges widen as uncertainty compounds. That's accurate, and it's a teaching moment.
- Unit tests cover the algebra (commutativity, monotonicity, non-negativity) and each formula.

## Alternatives considered
- **Point estimate ± %:** looks tidier, implies precision we don't have.
- **Monte Carlo:** more realistic distributions, but it needs distribution assumptions we can't source. Possible future enhancement.
