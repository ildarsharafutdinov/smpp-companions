---
id: 1
type: story
title: "OWASP compliance round"
parent: epic-the-whole-codebase-meaty-review
covers: ["R11"]
okrs: []
invariants: []
context: ["_bmad-output/initiative-smpp-companions/deferred-work.md"]
after: []
refined: true
hitl: false
risk: medium
---

# OWASP compliance round

## Description

Clears the OWASP dependency gate before any review pass runs: bump the dependencies the gate names (netty first — the mTLS/SNI auth-bypass CVE rides the product's core path), justify or suppress whatever legitimately stays above gate, and disclose the accepted risk on the operator surface so the README's owasp badge stops reading red in a vacuum. Advances R11.

## Requirements

- **R11 — gate green:** WHEN the OWASP dependency-check workflow runs on the bumped tree, it shall report zero unmitigated findings at CVSS ≥ 5.0.
- **R11 — netty bump:** The proxy module shall ship netty 4.2.17 or later, retiring CVE-2026-75595 from the mTLS/SNI path.
- **R11 — suppression discipline:** IF a finding stays above the gate, THEN its suppression shall carry a dated justification tied to a ledgered accepted risk.
- **R11 — disclosure:** WHEN risks remain accepted, the deployment guide's publish path and the README badge caption shall name them for operators.

## Invariants & Boundaries

- Binding invariants: none on this legacy tree — the epic Constraints bind (review never patches what it reviews; fixes touch owning packages only).
- Must not change: relay, adjudication, and codec behavior (dependency versions and docs text only); `./gradlew clean build` stays GREEN; the kannel image contract deferral stays parked (not gate work).

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| R11 — gate green | owasp workflow run on the bumped tree | zero unmitigated above-gate findings; the red-on-CVSS≥5 arm stays armed | workflow run on main |
| R11 — netty bump | resolved dependency tree of `proxy` | io.netty resolves ≥ 4.2.17 everywhere (version property, bom, floors agree) | Gradle dependency insight |
| R11 — suppression discipline | any suppression added for a staying finding | dated justification names the ledgered accepted risk | suppression file read |
| R11 — disclosure | deployment-guide publish path + README badge | an accepted-risk note an operator can find | doc read |
| regression | `./gradlew clean build` | GREEN, including the TLS/relay suites over the bumped netty | CI / local build |

Verify: a fresh owasp workflow run on main is green with every suppression carrying a dated justification, and the deployment guide names the accepted-risk channel.

## References

- parent — `_bmad-output/initiative-smpp-companions/tickets/epic-the-whole-codebase-meaty-review/epic-the-whole-codebase-meaty-review.md`, section Requirements
- ledger — `_bmad-output/initiative-smpp-companions/deferred-work.md`, "Deferred from: code review of 8-3-github-ci-and-docker-hub-publish" (the CVE cluster: netty 4.2.16.Final, ~25 above-gate NVD findings, red badge)
- gate — `.github/workflows/owasp.yml` (failBuildOnCVSS at 5.0, red run is the signal)
- docs — `docs/deployment-guide.md`, `README.md`

## Notes

- Decision: 2026-12-06 — consumes the 8.3 deferred CVE entry; resolve that ledger row in this story. The kannel-image contract entry stays parked.
- Decision: 2026-12-06 — "above-gate" means the workflow's configured CVSS ≥ 5.0 threshold as it stands today (owner confirmed).
