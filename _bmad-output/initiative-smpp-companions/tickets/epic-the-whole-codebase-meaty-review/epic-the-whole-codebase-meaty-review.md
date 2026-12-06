---
id: 9
type: epic
title: "The whole-codebase meaty review — review prep and the human read"
parent: initiative-smpp-companions
covers: []
sources:
  - "{project-root}/_bmad-output/initiative-smpp-companions/archive-v6/epics.md"
companions: []
after: [epic-make-it-observable-and-installable]
refined: true
risk: low
---

# The whole-codebase meaty review — review prep and the human read

## Description

The owner performs one meaty human read of the whole codebase — code and tests, every epic's output including Epic 8's — prepared by a review-prep package (change inventory, hot-spot map, risk annotations, recommended reading order) so the read is systematic instead of archaeological. Findings land in a triage ledger and bounce to their owning area (the honest-exception pattern: the review never patches what it reviews); fixes are taken in a follow-up round inside this epic.

## Outcome

Performance proofs (Epic 7) are built on reviewed ground, and the trust-model read is hardened (SM-2, partially).

## Requirements

1. **R1** — The review-preparation package shall provide a change inventory, hot-spot map, risk annotations, and a recommended reading order.
2. **R2** — Every finding shall receive a fixed / deferred / declined / needs-research verdict in the findings ledger.
3. **R3** — The review shall cover every epic's code and tests, Epic 8's output included.
4. **R4** — The owner shall walk the host-run recipe and all three sandbox use-case runbooks end-to-end.
5. **R5** — The code pass shall review every part's code for understanding, simplification, library replacement, and low-value drops.
6. **R6** — The code read shall verify the credential-free invariant, fail-closed default, accepted-risk register, parser robustness, and mature-crypto discipline.
7. **R7** — The code+tests pass shall determine the minimal test set, then review each slice's code with its tests.
8. **R8** — Tests outside the minimal test set shall be reviewed in two groups, simple and complex.
9. **R9** — The README, runbooks, and docs shall read as plain human prose, free of internal spec references.
10. **R10** — The Russian docs copy shall be dropped; the docs surface ships English-only.
11. **R11** — The shipped dependencies shall carry zero unmitigated above-gate CVEs, with remaining risks disclosed to operators.

## Constraints

- The review never patches what it reviews; fixes bounce to owning areas and touch owning packages only.
- No new main source; the epic produces a review-prep package plus a findings/triage ledger.
- English-only edits until the docs story deletes the Russian copy outright.
- No performance work here (Epic 7 owns it); CI/publish lanes change only where an OWASP fix requires.

## Done when

- Dependencies pass the OWASP gate (CVSS ≥ 5.0), with accepted risks disclosed on the operator surface.
- The owner walked every in-scope runbook and completed the code, code+tests, and test-group reads systematically.
- Every finding is triaged to an owning area or ledgered with a verdict; the fix round is closed.
- README, runbooks, and docs read as plain human prose with zero internal spec references; the Russian copy is gone.

## Boundaries

- No new main source; fix rounds touch owning packages only.

## References

- Sources: `archive-v6/epics.md` (v6 Epic 9 definition — goal, NFR posture, honest-exception pattern)
- v6 Story 9.1 spec and the 2026-09-30 split goals: git history only (`git show 0a9b064`)

## Notes

- Decision: 2026-12-06 — prd-epic skipped: settled by the parent initiative plus v6 notes; owner directed no new PRD work.
- Decision: 2026-12-06 — v6 split goals (git 0a9b064) adopted as the story slice; the 2026-09-19 expected slicing is superseded, the prep package folded into the code-read story.
- Decision: 2026-12-06 — OWASP compliance round runs first (owner: make the code owasp compliant at start, review then); the walkthrough is resequenced behind it.
- Decision: 2026-12-06 — Russian docs are dropped, not re-synced; the deletion folds into the docs story.
- Decision: 2026-12-06 — no standalone fix-round story; leftovers get one bounded round re-sliced from the ledger before epic close.
- Decision: 2026-12-06 — the docs story runs last: review-pass findings touching the docs surface settle first, so the prose rework and the Russian-copy drop happen once.
- The five v6 Epic 9 deferral entries (code pass, code+tests pass, test-group review, EN docs review, RU sync) lived only in git history after the migration; this slice consumes them — R10 supersedes the RU-sync entry by dropping the copy instead.
- Entered the v7 tree empty (2026-12-06): the v6 Story 9.1 spec was un-opened before migration and lives in git history (git show 0a9b064). Re-planned with Sofia 2026-12-06.
- v6 key: epic 9 (epics.md, archive-v6/). Migrated 2026-12-06.
