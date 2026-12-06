---
id: initiative-smpp-companions
type: initiative
title: "SMPP 3.4 Security Proxy — Companions v1"
covers: []
sources:
  - "{project-root}/_bmad-output/initiative-smpp-companions/prd-smpp-companions-2026-07-18/prd-smpp-companions-2026-07-18.md"
companions:
  - "{project-root}/_bmad-output/initiative-smpp-companions/architecture-smpp-companions-2026-07-19/architecture-smpp-companions-2026-07-19.md"
  - "{project-root}/_bmad-output/initiative-smpp-companions/brief-smpp-companions-2026-07-18/brief-smpp-companions-2026-07-18.md"
after: []
risk: low
---

# SMPP 3.4 Security Proxy — Companions v1

## Description

A headless, operator-configured, open-source SMPP 3.4 security-transit proxy — the first module of a planned family of non-invasive augmentation layers for legacy SMPP. One converged codebase plays both sides of the wire (enterprise/forward and carrier/reverse); the proxy confines the legacy password-grant weakness to a trusted zone, brokers a single credential end-to-end, and stays credential-free itself. Built on JDK 25 + Netty (event-loop relay) + Spring Boot; virtual threads own the control plane.

## Outcome

Operators of unmodifiable legacy SMPP 3.4 systems can exchange traffic with carrier SMSCs over untrusted networks without exposing their hard password-grant authentication weakness — the SMSC remains the sole credential authority, and compromise of the proxy yields network position only.

## Requirements

1. **R1** (FR-TRANSIT-1) — Transit SMPP 3.4 traffic using a hybrid model: the proxy inspects and handles only the bind family and unbind; all other PDUs are relayed transparently as opaque bytes.
2. **R2** (FR-TRANSIT-2) — DLRs (`deliver_sm`) flow back to the originating legacy bind via the same transparent passthrough (bind session affinity); no separate DLR path.
3. **R3** (FR-TRANSIT-3) — Interoperate transparently with unmodified SMPP 3.4 stacks on both legs, passing an SMPP 3.4 conformance suite on each leg.
4. **R4** (FR-TRANSIT-4) — The bind/unbind handling implements SMPP 3.4; SMPP 5.x is not implemented.
5. **R5** (FR-SEC-1) — The proxy tier holds no SMPP passwords and no password vault; the SMSC remains the sole credential authority.
6. **R6** (FR-SEC-2) — Confine the legacy password-grant weakness to a trusted zone; never expose it unprotected on untrusted networks, except the explicitly accepted plaintext Mode B.
7. **R7** (FR-SEC-3) — Preserve end-to-end identity: legacy `system_id` == carrier `system_id`; no pooling, mapping, or surrogate identity.
8. **R8** (FR-SEC-4) — Consume operator-provided trust at runtime; do not bundle or run an authority provider, act as a CA, or issue certificates.
9. **R9** (FR-SEC-5) — Fail-closed: DENY a bind when the authority-provider verdict is unavailable or indeterminate; deny-on-ambiguous is the default.
10. **R10** (FR-AUTH-1) — Delegate password-grant validation to an operator-run OIDC authority provider (Keycloak = reference target).
11. **R11** (FR-AUTH-2) — Support mTLS client-certificate authentication (Mode C); do not mandate it (Modes A and B operate password-grant only).
12. **R12** (FR-AUTH-3) — Use per-instance baked client certificates (Mode C); never a shared golden-image key.
13. **R13** (FR-AUTH-4) — mTLS (Mode C) terminates the client-certificate handshake; CRL/OCSP revocation checking is out of v1.
14. **R14** (FR-DEPLOY-1) — Ship two first-class, feature-equivalent shapes — runnable JAR and Docker image (packaging the same JAR).
15. **R15** (FR-DEPLOY-2) — One codebase plays both roles; role and mode are deployment-time configuration, not forks.
16. **R16** (FR-DEPLOY-3) — Validate configuration at startup and fail-fast on ambiguous, insecure, or missing configuration.
17. **R17** (FR-DEPLOY-4) — Provision certificates at deploy time; no runtime ACME/SPIFFE enrollment required to function.
18. **R18** (FR-OBS-1) — Structured JSON-lines operational logging; full PDU-body logging TRACE-only, off by default.
19. **R19** (FR-OBS-2) — Read-only Prometheus `/metrics` endpoint, loopback-only IPv4, bounded cardinality, never on the SMPP transit legs.

## Constraints

- Fail-closed posture: indeterminate verdicts DENY (FR-SEC-5 / AD-11).
- Zero persisted credentials on the proxy tier (FR-SEC-1 / AD-10).
- Identity forwarded, never mapped (FR-SEC-3 / AD-14).
- Bind-family-only inspection; everything else opaque passthrough (FR-TRANSIT-1).
- Three mutually exclusive deployment modes A/B/C (PRD §2).
- Substrate: JDK 25 + Netty event-loop relay + Spring Boot; virtual threads own the control plane (PRD §3).

## Done when

- All 19 FRs above are delivered and verified per their epics' plans.
- Both deploy shapes (JAR + distroless Docker) are feature-equivalent and the image is published via CI.
- Real-stack correctness is proven in the Kannel sandbox and the composed conformance suites pass on both legs.
- The operator docs surface (config reference, per-mode guides, runbooks, cipher policy) ships complete.
- Performance bets are validated and published with the disclosure/report gates (Epic 7, deferred to last).

## Boundaries

- No SMPP 5.x; no management API (no runtime query/drain/reload/rotate).
- No bundled trust infrastructure (IdP, PKI, cert issuance) — trust is consumed, not provided.
- CRL/OCSP out of v1; rotation is re-deploy.

## References

- Sources: `prd-smpp-companions-2026-07-18/` (the PRD, final 2026-07-20)
- Companions: `architecture-smpp-companions-2026-07-19/` (the architecture spine + reviews), `brief-smpp-companions-2026-07-18/`, `brainstorm-smpp-security-proxy-2026-07-18/`
- v6 tracking sources (epics.md, sprint-status.yaml, epic context caches) are folded unchanged in `archive-v6/`.

## Notes

- Execution priority (owner direction 2026-09-19): E6 → E8 → E9 → E7 — Epic 7 deferred to last, unchanged in substance.
- Dependency chain: E1 → E2 → E3 → E4 → E5 → {E6, E7}; E8 → E9 (E8 also depends on E5 + E6).
- Action item (epic 1, Murat, process/standing gate, open): RED-on-neuter verification gate — every deferred-work RESOLVED marker re-verified at merge; every fail-fast/fail-closed guard backed by a fault-injection test binding the specific invalid value; lint on the deferred-work ledger.
- Action item (epic 1, Winston, technical/critical-now, open): Provision a Keycloak 26.x local Docker test fixture — test user + confidential client + reachable realm JWKS URI + DAG explicitly enabled.
- Action item (epic 1, Winston, technical/critical, open): Author the proxy/security/ contract types the opener ratifies — BindCredentialVerifier, sealed Verdict, BindCredential, VerdictRequest, RequestContext.
- Action item (epic 1, Amelia, technical/critical, open): Resolve the password AsciiString→char[] conversion seam and ship CODEC-024 P2 (redacting toString + no-String-from-password scan; zeroization proven per AD-12).
- Action item (epic 1, Murat, documentation/ongoing, open): Codify four test-authoring traps into the test-design playbook (null-vs-blank; RecordingAllocator bypass; gate-must-run-in-check; jqwik/no-Jupiter-annotations rule).
- Action item (epic 1, Winston, technical/with-relay, open): Pin the JDK 25 vendor (or explicit CI image) and assert --enable-preview on COMPILE and RUN.
- Action item (epic 1, John, documentation/ongoing, open): Correct the bind_transceiver literal at test-coverage-scenarios.md CODEC-017:169 (0x0F → 0x09) and sweep planning docs; verify catalog literals against the SMPP 3.4 PDF.
- Migrated from v6 (2026-12-06): entries derived from build records + tracker (epics.md defined no story sections); see `../migration-v6-v7/migration-v6-v7.md`.
