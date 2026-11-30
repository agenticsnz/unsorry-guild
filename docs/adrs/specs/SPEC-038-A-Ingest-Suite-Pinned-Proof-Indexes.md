# SPEC-038-A: Ingest Suite-Pinned Proof Indexes

Implements: [ADR-038](../ADR-038-Ingest-Suite-Pinned-Proof-Indexes.md) · Status: Living · Updated: 2026-11-30

## Behaviour

An **active verified proof** is any index record at either:

- `library/index/<sha>.aisp` (repo library), or
- `targets/<suite>/_verify/library/index/<sha>.aisp` (a benchmark suite's pinned library, unsorry
  ADR-099/ADR-116).

Not active: archived records (`packages/unsorry-archive-<n>/library/index/` — still ingested
separately as `archivedProofs`), nested paths under `index/`, `targets/<suite>/library/...` without
`_verify`, and any non-`.aisp` file.

## Implementation (`src/lib/unsorry/`)

- `snapshot-parse.ts` — `isActiveProofPath(relPath): boolean`, pure, the single definition.
- `snapshot.ts` — the tarball walk keeps an entry as an active proof iff `isActiveProofPath(rel)`.
- `attribution.ts` — `listLibraryIndexPaths()` (the no-token GitHub-API fallback) filters the tree with
  the same predicate, so both readers agree.

No consumer changes: `deriveGoalSolverMap`, `deriveShowcaseSolverMap`, `deriveRecentProofs` and
`deriveContributorModels` read `snapshot.proofs`, which now includes suite proofs. Goal ids are unique
across unsorry, so no de-duplication between the two locations is needed.

## Acceptance criteria

1. `isActiveProofPath` accepts repo and suite-pinned index records and rejects the cases above
   (`snapshot-parse.test.ts`).
2. The API-fallback map builder attributes a suite-pinned record's goal to its solver and ignores
   archive paths (`attribution.test.ts`).
3. Against live unsorry `main` (2026-11-30): active proofs 15 → 38; `xiejiamincyq` Favourite models
   `[] → [claude / sonnet ×1]` (Gardevoir); `brualdi-ch10-31` solver `undefined → mikeskim`.
4. Headline totals / global score unchanged (sourced from `leaderboard-ui.json`).
