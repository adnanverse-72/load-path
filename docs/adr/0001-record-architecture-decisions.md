# 0001 — Record architecture decisions

- **Status:** Accepted (2026-12-08, M0 approval)
- **Date:** 2026-12-08

## Context
This project is a portfolio flagship that also teaches. Reviewers (and future me) need to see *why* things are the way they are, not just *what* they are. Decisions made in chat are lost.

## Decision
Record every significant decision as a short Architecture Decision Record in `docs/adr/NNNN-kebab-title.md`, using Michael Nygard's format: Context → Decision → Consequences (+ Alternatives). Statuses are `Proposed`, `Accepted`, `Superseded by NNNN` and `Deprecated`. ADRs are immutable once accepted. To change one, write a new ADR that supersedes it.

## Consequences
- A small writing cost per decision; a large saving in onboarding and code review.
- The ADR index in `docs/PLAN.md` §13 (later `docs/ARCHITECTURE.md`) links them all.
- Defaults picked without asking (per the brief's "pick a sensible default, note it in docs/adr/") land here so you can veto them.
