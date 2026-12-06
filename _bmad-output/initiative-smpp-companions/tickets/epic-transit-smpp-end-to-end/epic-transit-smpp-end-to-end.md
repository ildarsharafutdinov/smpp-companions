---
id: 2
type: epic
title: "Transit SMPP end-to-end \u2014 stateless relay with the A-1 session-affinity smoke test"
parent: initiative-smpp-companions
covers: ["R1", "R2", "R3"]
sources: []
companions: []
after: [epic-foundation]
status: done
refined: true
risk: low
---

# Transit SMPP end-to-end — stateless relay with the A-1 session-affinity smoke test

## Description

The operator runs a stateless relay that accepts legacy SMPP 3.4 binds, relays framed PDUs bidirectionally to the SMSC, returns DLRs via the same coupled channel pair (session affinity), and passes the conformance suite on both legs. Assumption A-1 (carrier allows multiple concurrent binds per system_id + DLR affinity) is smoke-tested against the in-JVM mock SMSC — the earliest genuine risk checkpoint; if A-1 is false the design escalates to stateful per AD-9 before any security investment.

## Outcome

Transit works end-to-end with the statelessness assumption retired by evidence rather than hope.

## Requirements

1. **R1** (parent R1) — Transit SMPP 3.4 traffic using a hybrid model: the proxy inspects and handles only the bind family and unbind; all other PDUs are relayed transparently as opaque bytes.
2. **R2** (parent R2) — DLRs (deliver_sm) flow back to the originating legacy bind via the same transparent passthrough (bind session affinity); no separate DLR path.
3. **R3** (parent R3) — Interoperate transparently with unmodified SMPP 3.4 stacks on both legs, passing an SMPP 3.4 conformance suite on each leg.

## Constraints

- Identity preserved end-to-end (parent R7 / AD-14). Security and observability stay contract-seed only (AD-12/AD-27 shapes).

## Done when

- Relay conformance green on both legs; A-1 session-affinity smoke passes; jSMPP interop counterpart proven.

## Boundaries

- No TLS, no real adjudication (always-allow stub); the ROPC contract-shape slice ratifies the port only..

## Notes

- Opener: the contract-shape validation slice (Story 2.1) ratified the BindCredentialVerifier port against a real Keycloak before relay finalization.

- v6 key: epic 2 (epics.md, archive-v6/). Migrated 2026-12-06.
