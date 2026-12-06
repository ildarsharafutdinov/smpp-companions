---
id: 6
type: epic
title: "Correct and document the proxy \u2014 the Kannel sandbox, composed conformance, and the operator docs surface"
parent: initiative-smpp-companions
covers: []
sources: []
companions: []
after: [epic-ship-both-deploy-shapes]
status: done
refined: true
risk: low
---

# Correct and document the proxy — the Kannel sandbox, composed conformance, and the operator docs surface

## Description

The proxy is proven correct against a real unmodified third-party SMPP stack and fully documented for operators. Correctness: a repo-local docker-compose sandbox launches Kannel 1.5.0 on both sides of the chain with the packaged proxy wedged in as the reverse.mode-b cell — a reproducible debugging playground plus correctness-proof journeys; the composed two-instance forward↔reverse flow and the packaged-shape journey matrix run their final conformance. Documentation: the complete operator surface ships per AD-31 — config reference, per-mode deployment guide, runbooks, cipher-allowlist policy, Mode B warning text.

## Outcome

Correctness is proven against a real stack, and an operator can deploy and run the proxy from the docs alone.

## Requirements

1. **R1** (NFR COMP-1/REL-3) Real-stack Kannel sandbox correctness journeys plus final composed and packaged-shape conformance.
2. **R2** (NFR OPS-1/OPS-2/MAINT-5) The complete AD-31 operator docs surface: config reference, per-mode guides, runbooks, cipher policy.

## Constraints

- Sandbox secrets-as-files (AD-18). The review never patches what it reviews (honest-exception pattern).

## Done when

- Sandbox journeys pass (happy send + DLR round trip, deliver_sm affinity, enquire_link, fail-closed denies); E2E-001 composed flow green on packaged shapes; AD-31 doc set complete.

## Boundaries

- The perf-report page is authored by Epic 7, not here..

## Notes

- Carry-forward (party-mode ROPC review): the deployment guide must state plainly that v1 authenticates via ROPC (Direct Access Grants) — a grant on a removal track (RFC 9700 / OAuth 2.1) — and that operators must pin their Keycloak build.

- v6 key: epic 6 (epics.md, archive-v6/). Migrated 2026-12-06.
