---
id: 9
type: epic
title: "The whole-codebase meaty review \u2014 review prep and the human read"
parent: initiative-smpp-companions
covers: []
sources: []
companions: []
after: [epic-make-it-observable-and-installable]
refined: false
risk: low
---

# The whole-codebase meaty review — review prep and the human read

## Description

The owner performs one meaty human read of the whole codebase — code and tests, every epic's output including Epic 8's — prepared by a review-prep package (change inventory, hot-spot map, risk annotations, recommended reading order) so the read is systematic instead of archaeological. Findings land in a triage ledger and bounce to their owning area (the honest-exception pattern: the review never patches what it reviews); fixes are taken in a follow-up round inside this epic.

## Outcome

Performance proofs (Epic 7) are built on reviewed ground, and the trust-model read is hardened (SM-2, partially).

## Requirements

1. **R1** (process) The review-prep package: change inventory, hot-spot map, risk annotations, recommended reading order.
2. **R2** (process) The triage ledger and the follow-up fix round inside this epic.

## Constraints

- The review never patches what it reviews; fixes bounce to owning areas.

## Done when

- The read completed systematically; every finding triaged to an owning area or ledgered; fix round closed.

## Boundaries

- No new main source; fix rounds touch owning packages only..

## Notes

- Entered the v7 tree empty (2026-12-06): the v6 Story 9.1 spec was un-opened before migration and lives in git history (git show 0a9b064). Re-plan with Sofia when opened.

- v6 key: epic 9 (epics.md, archive-v6/). Migrated 2026-12-06.
