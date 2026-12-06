---
id: 3
type: epic
title: "Secure the transit \u2014 TLS modes A/B/C and OIDC ROPC password-grant adjudication"
parent: initiative-smpp-companions
covers: ["R5", "R6", "R7", "R8", "R9", "R10", "R11", "R12", "R13"]
sources: []
companions: []
after: [epic-transit-smpp-end-to-end]
status: done
refined: true
risk: low
---

# Secure the transit — TLS modes A/B/C and OIDC ROPC password-grant adjudication

## Description

The operator configures per-leg TLS by mode (A one-way, B plaintext-with-loud-warning, C mTLS with per-instance client certs) and delegates legacy password-grant validation to an operator-run OIDC provider (Keycloak ROPC / Direct Access Grants). The proxy fail-closed-denies every bind on indeterminate/missing/unverifiable verdicts, holds zero persisted credentials, and preserves system_id end-to-end. The two riskiest external dependencies — the deprecated ROPC grant and the preview StructuredTaskScope API — are validated here against a real Keycloak.

## Outcome

The legacy authentication weakness is confined to a trusted zone and every bind is adjudicated fail-closed.

## Requirements

1. **R1** (parent R5) — The proxy tier holds no SMPP passwords and no password vault; the SMSC remains the sole credential authority.
2. **R2** (parent R6) — Confine the legacy password-grant weakness to a trusted zone; never expose it unprotected on untrusted networks, except the explicitly accepted plaintext Mode B.
3. **R3** (parent R7) — Preserve end-to-end identity: legacy system_id == carrier system_id; no pooling, mapping, or surrogate identity.
4. **R4** (parent R8) — Consume operator-provided trust at runtime; do not bundle or run an authority provider, act as a CA, or issue certificates.
5. **R5** (parent R9) — Fail-closed: DENY a bind when the authority-provider verdict is unavailable or indeterminate; deny-on-ambiguous is the default.
6. **R6** (parent R10) — Delegate password-grant validation to an operator-run OIDC authority provider (Keycloak = reference target).
7. **R7** (parent R11) — Support mTLS client-certificate authentication (Mode C); do not mandate it (Modes A and B operate password-grant only).
8. **R8** (parent R12) — Use per-instance baked client certificates (Mode C); never a shared golden-image key.
9. **R9** (parent R13) — mTLS (Mode C) terminates the client-certificate handshake; CRL/OCSP revocation checking is out of v1.

## Constraints

- Fail-closed universal DENY on indeterminate verdicts (parent R9 / AD-11). Zero persisted credentials (parent R5 / AD-10). Per-instance certs, never shared keys (parent R12 / AD-13).

## Done when

- All three TLS modes land on the internet leg; the production ROPC adapter passes its verdict-mapping and concurrency ACs; no credential ever persisted.

## Boundaries

- CRL/OCSP out of v1 (parent R13); reverse proxy carries the adjudication (AD-12 amendment 2026-08-18)..

- v6 key: epic 3 (epics.md, archive-v6/). Migrated 2026-12-06.
