# ADR-038: Ingest Suite-Pinned Proof Indexes

| Field | Value |
|-------|-------|
| **Decision ID** | ADR-038 |
| **Initiative** | unsorry-guild data fidelity |
| **Proposed By** | Development Team |
| **Date** | 2026-11-30 |
| **Status** | Accepted |

---

## WH(Y) Decision Statement

**In the context of** the guild's git snapshot (ADR-024), which reads unsorry's verified-proof index
records to drive per-proof views — goal → solver attribution on boards, podiums and goal pages, the
Showcase, the admin recent-proof feed, and each contributor's **Favourite models** (with their Pokémon,
ADR-027) — and which keeps only `library/index/*.aisp` (plus archived `packages/*/library/index`),

**facing** the fact that since unsorry ADR-099 (per-suite Mathlib pin) and ADR-116 (suite-aware
decomposition), every benchmark obligation and its sub-lemmas are proved at their suite's pin and
index at `targets/<suite>/_verify/library/index/*.aisp` — a path the snapshot and the GitHub-API
fallback scan both ignore — so those proofs are invisible to the guild: on 2026-11-30, 23 of 38 active
proofs (combibench, miniF2F, putnam) were dropped, `brualdi-ch10-31` had no solver, and contributors
whose only proofs are benchmark proofs (e.g. `xiejiamincyq`, `putnam-1966-a6-s1`) showed **no Favourite
models section at all**, even though unsorry's leaderboard credits them,

**we decided for** treating every `targets/<suite>/_verify/library/index/*.aisp` record as an **active
verified proof**, alongside `library/index/*.aisp`, defined once in a pure `isActiveProofPath()` that
both the tarball snapshot and the GitHub-API scan use,

**and neglected** (a) a separate `suiteProofs` collection consumed only by Favourite models —
more surface, and goal attribution / Showcase / recent proofs would stay blind to the same proofs;
(b) reading suite proofs from unsorry's `registered-targets.json` — it carries per-goal status but no
per-proof provenance (solver, provider, model); and (c) leaving the path list duplicated in
`snapshot.ts` and `attribution.ts` — the duplicated assumption is how both missed the move,

**to achieve** per-proof views that see every kernel-verified proof unsorry indexes, wherever its pin
puts it — the same correction unsorry made in its own Gate B, unblock sweep, and targets board,

**accepting that** benchmark proofs now flow into attribution-driven views (goal pages, Showcase
candidates, recent proofs, Favourite models). Headline totals and the global score are unaffected:
they come from unsorry's canonical `leaderboard-ui.json` (see `standings.ts`), which keeps benchmark
proofs out of the organic score per unsorry ADR-099.

---

## Options Considered

### Option 1: Shared active-proof path predicate (Selected)
One regex — `^(?:targets/[^/]+/_verify/)?library/index/[^/]+\.aisp$` — behind `isActiveProofPath()`,
used by both readers. **Pros:** smallest change, single definition, every per-proof consumer benefits.
**Cons:** benchmark proofs become Showcase-eligible (they are kernel-verified, so this is correct).

### Option 2: Separate suite-proof collection (Rejected)
**Rejected:** fixes only the view that consumes it; the other views stay wrong.

### Option 3: Derive from `registered-targets.json` (Rejected)
**Rejected:** no provenance — cannot attribute a model or solver.

---

## Dependencies
| Relationship | ADR ID | Title | Notes |
|--------------|--------|-------|-------|
| Relates To | ADR-015 | Unsorry Data Source | Still read-only |
| Relates To | ADR-024 | Recompute From Git | Widens which index records the snapshot keeps |
| Relates To | ADR-027 | Model Pages And Pokémon | Favourite models now see benchmark proofs |
| Relates To (upstream) | unsorry ADR-099 | Per-Suite Mathlib Pin | Source of the `targets/<suite>/_verify` index location |
| Relates To (upstream) | unsorry ADR-116 | Suite-Aware Decomposition | Sub-lemmas of suite goals index at the suite pin too |

## References
| Reference ID | Title | Type | Location |
|--------------|-------|------|----------|
| REF-1 | Suite-pinned proof ingestion spec | Specification | specs/SPEC-038-A-Ingest-Suite-Pinned-Proof-Indexes.md |

## Status History
| Status | Approver | Date |
|--------|----------|------|
| Accepted | Development Team | 2026-11-30 |
