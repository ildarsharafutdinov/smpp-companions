---

epic: 1
title: "Foundation — build substrate, pure SMPP 3.4 codec, and fail-fast configuration"
retrospective_date: 2026-08-08
project: smpp-companions
participants:
  - "Ildar (Project Lead)"
  - "Amelia (Developer)"
  - "Winston (System Architect)"
  - "Murat (Master Test Architect)"
  - "John (Product Manager)"
status: done
previous_retrospective: none (first retrospective)
type: retrospective
---

# Epic 1 Retrospective — Foundation

*Facilitated retrospective for Epic 1 of smpp-companions (SMPP 3.4 Security Proxy). Grounded in
an end-to-end read of all four story records (1.1–1.4) and the deferred-work ledger, synthesized
2026-08-08. One human developer (Ildar) working with AI agents; the same `glm-5.2` session authored
and reviewed every story — compensated with parallel adversarial review layers (Blind Hunter / Edge
Case Hunter / Acceptance Auditor), but the structural same-model risk was carried throughout.*

## Summary & Metrics

| Metric | Value |
|---|---|
| Stories delivered | **4 / 4** done, reviewed, FF-merged to `master` (1.1 substrate · 1.2 codec · 1.3 config-matrix · 1.4 null-safety) |
| Build | GREEN — `./gradlew clean build :buildSrc:test` on Temurin 25.0.3 + `--enable-preview` |
| Test growth | codec 26 → **81** (zero skips, 1.2); config-matrix 41 → **52** (1.3); monotonic across modules |
| Code hygiene | **0** `// FIXME` markers in source; deviations documented, not hidden |
| Review posture | adversarial layers on every story; same-model caveat flagged each time |
| Production / deployment | n/a — substrate epic, nothing deployed |
| Stakeholder acceptance | Ildar (sole stakeholder) — confirmed |

## Goal Achievement

**Largely achieved, with two important caveats.** The goal was a PURE, extractable,
conformance-proven + fuzz-hardened SMPP 3.4 codec + `companion.*` fail-fast config + a Spring Boot
substrate with a phase-ordered graceful-shutdown orchestrator.

- **1.1** — two-module Gradle substrate + CI gates (JDK 25 relaxed to an unpinned environment
  precondition after the vendor-pin was lifted).
- **1.2** — SMPP 3.4 codec, genuinely conformance-proven field-by-field against a jSMPP 3.0.2
  oracle (`CODEC-031`), golden-corpus backed, fuzz/jqwik-hardened, JMH-anchored, runtime purity
  held at `{io.netty}`+JDK.
- **1.3** — config fail-fast matrix, exhaustive role×mode + TLS + secrets + AD-30, **but
  completeness arrived in two passes** (a HIGH NPE false-RESOLVED + 14 silently-dead guards closed
  only by the post-merge `fc2c2fc` hardening).
- **1.4** — compile-time null-safety gate on both modules with a mutation-resistant AC4 control.

**Net:** the substrate Epic 2 mounts is real and the invariants are mechanically enforced *where
they bite* — but a meaningful fraction of the safety net only became trustworthy after post-merge
audits, and several items are explicitly deferred onto Epic 2. The goal is met at `master`; the
confidence in it was earned late and unevenly across stories.

## What Went Well (Strengths)

- **Independent oracle (`CODEC-031`, jSMPP 3.0.2)** — caught the catalog spec-error
  (`bind_transceiver = 0x09`, not the `0x0F` that is actually `ESME_RINVSYSID`) before it could
  break real-carrier interop in Epic 2, and surfaced a genuine representation difference. The codec
  was *falsifiable by an independent oracle*, not grading its own homework.
- **Post-merge fault-injection sweep (`fc2c2fc`, 1.3)** — a 33-guard audit that found 14
  silently-dead fail-fast guards and closed them (11 new biting tests, 2 eliminated, 1 documented).
  `CompanionConfigMatrixTest` grew 41 → 52. Exemplary test-efficacy follow-through.
- **Config-tree restructure retired `SEC-051` by construction (1.3)** — `forward×B` became
  impossible because `Forward` has no `mode-b` node. Making bad states unrepresentable > guarding
  against them.
- **Mutation-resistant AC4 contract (1.4)** — positive-fail + clean negative control + 3
  silent-bypass mutations (JSpecifyMode genuinely load-bearing). Sets the bar for future gates.
- **Codec tests bite on real regressions** — the `readAscii` double-read edit failed 16/32 tests,
  evidence the golden/jqwik/jSMPP coverage exercises non-empty C-octet fields.
- **RELAY-026 single-source in purest form (1.3)** — `max-frame`/`max-command-length` ARE
  `SmppFrame.MAX_COMMAND_LENGTH`, referenced directly by `MemoryBudget`, never duplicated as config
  keys; codec source untouched (AD-7 inward-only respected).
- **Pragmatic two-lane CVE split (1.1)** — deterministic `enforceDependencyFloors` in `check`
  (Nimbus ≥ 10.0.2 / CVE-2025-53864) as the load-bearing control, OWASP as defense-in-depth CI only.
- **Blind Hunter probed real `:proxy:compileJava` / `:codec:compileJava` (1.4)** — validated the
  null-safety gate fires in production source under `--enable-preview`, not just the fixture.

## Challenges & Growth Areas

**1. Test efficacy — tests that stay green but do not bite when the guard is removed.** The single
most pervasive Epic 1 struggle, in four shapes:
- **Null-vs-blank binding trap (1.3):** tests remove the config key (Spring coerces missing → null)
  instead of binding the blank/invalid value the guard exists for → green whether the guard lives.
  Killed **14 / 33** config guards.
- **`RecordingAllocator`-bypass (1.2, 3×):** one `writeInbound(Unpooled.buffer())` short-circuits
  `MERGE_CUMULATOR` so the bounded-memory assertion holds tautologically for any decoder.
- **No-op / tautological tests (1.1):** `TestKit` controls invoked the gate task directly, so
  deleting the `check`-wiring left every control green (the `RELAY-018` silent-bypass).
- **Missing `isOpen()` assertions (1.2):** `ctx.close()` on reject paths had zero close assertions.

**2. Stale / over-optimistic records** — `RESOLVED` markers and patch summaries that did not survive
to merge in their stated form. From the headline false-RESOLVED to benign-but-misleading count
snapshots ("8 patches → 22 tests" superseded to 20; two patches not surviving as stated).

**3. Spec / catalog errors caught only at implementation time** — load-bearing factual errors in
planning artifacts (`bind_transceiver=0x0F`; the nonexistent `com.uber.nullaway` plugin id — NullAway
is an Error Prone check; "OWASP runs in the build" — it's a CI lane). Each forced in-flight
reconciliation against the SMPP PDF / primary source. One correction was only 2-of-3
(`CODEC-017:169` still carries `0x0F`).

**4. In-flight design reversals** — framer reversed to an `LFBD` subclass (invalidating signed-
`getInt` comments); `companion.*` redesigned from flat scalars to a tree; AC9 fail-fast migrated to
Spring `@Validated`/`@NotNull`. None fatal; each caused rework + stale-reference cleanup.

**5. Same-model self-review efficacy risk** — `glm-5.2` authored and reviewed every story,
violating the fresh-context + different-LLM recommendation. Compensated consistently with adversarial
subagents and still surfaced real issues — but the structural risk was carried throughout.

## Key Insight — The False-RESOLVED / Silent-Bypass Systemic Finding

**FALSE-RESOLVED is a recurring failure mode, not a one-off — and it shares a single root cause
with the silently-dead-guard sibling.**

Headline instance: `deferred-work.md` marked *"`validateTls` null-guards `tls`/`protocols` before
deref — RESOLVED 2026-08-03 (T1)"* but this was **false at the `78e4ff6` merge**. The ledger credited
T1 for a guard T1 had *removed*; the validator NPE'd on an omitted `companion.tls.*` block. It stood
unchecked until the 2026-08-04 review flagged it HIGH. **Root cause:** a `@ConstraintValidator` runs
in the same Hibernate pass as `@NotNull` — *before* field guarantees hold — so helpers cannot assume
non-null params. The ledger's own 2026-08-06 annotation now calls it "a re-occurrence of the
false-RESOLVED failure mode."

The same root produced the 14 silently-dead guards via the null-vs-blank trap. **The corrective
discipline, proven by the `fc2c2fc` audit:** a fault-injection / mutation pass that proves
**RED-on-neuter** is the *only* reliable proof a guard is alive. Every `RESOLVED` marker must be
re-verified against the actual codebase at merge time AND backed by a test that binds the specific
non-null-but-invalid value and goes red when the guard is removed. A marker credited to an earlier
task without re-verification is untrusted.

## Readiness Assessment

- **Testing & Quality:** Solid at `master`, confidence earned in multiple passes. Mutation-resistance
  now *asserted* (1.3 re-verified RED-on-neuter for 11 new tests; 1.4's 3 silent-bypass mutations);
  `CODEC-031` is a genuine independent falsifier. **Weaknesses that survive to master:** `CODEC-039` /
  `SEC-090` ArchUnit rules are scaffold-form with no positive control; the OWASP lane has no positive
  control and `failOnUnscored` is unset; test sources are uncovered by NullAway (main-only v1); perf
  characterization is NOT CI-protected (`:proxy:jmh` is nightly-tier; only PERF-006's alloc guard
  bites in-CI).
- **Codebase Health:** Build GREEN. Invariants hold where they bite (codec purity, inward-only seam,
  null-safety gate on both modules, role×mode matrix now zero silently-dead, RELAY-026 biting
  source-scan). **Carried-forward concerns:** JDK 25 vendor unpinned + CI image undefined;
  `--enable-preview` COMPILE/RUN verified by config inspection only (test-JVM path asserted); AD-30
  live self-check absent; header-only non-ROK `bind_resp` strict-rejected (loses typed denial codes).
- **Production / Deployment:** n/a (substrate epic).
- **Stakeholder Acceptance:** Ildar (sole) — confirmed.
- **Unresolved blockers carried to Epic 2:** AD-30 live self-check deferred; CODEC-024 P2 password
  leak deferred; header-only non-ROK `bind_resp` shape; JDK 25 vendor/CI image; `--enable-preview`
  runtime verification; Story 3.1 ROPC probe NOT run (already late); Keycloak 26.x fixture absent;
  per-context TLS cipher intersection deferred to Epic 3; Error Prone + preview on preview-*using*
  source unverified (Epic 2 STS will require it).

## Discoveries That Shape Epic 2 (no replan — direction is right; bake into stories at create-time)

1. **The codec is bind-only by design (AD-3).** Every non-bind PDU is an opaque framed ByteBuf.
   Epic 2's relay handles the full mix as opaque splice units; the A-1 smoke test exercises exactly
   that. No typed surface to lean on for non-bind PDUs.
2. **Header-only non-ROK `bind_resp` is strict-rejected + closed.** A real SMSC frequently returns a
   bare denial with no body — the relay treats it as "connection failed," losing the typed denial
   code. Epic 2 diagnostics must account for it.
3. **Password `AsciiString→char[]` is a genuine Epic 2 seam.** AD-12's `BindCredential` takes
   `char[]`; the codec hands `AsciiString`; a single `toString()` caches a surviving `String`. The
   relay/adapter must never `toString()` the password; CODEC-024 P2 is the durable fix.
4. **Catalog literals can be wrong on load-bearing values** — verify against the SMPP 3.4 PDF + an
   independent oracle before coding.
5. **`jqwik @Property` must carry NO Jupiter annotations** (`@DisplayName`/`@Tag`) — silent skip,
   green build. Class-level only.
6. **Structural config trees retire invariants by construction** (the `SEC-051` win) — prefer making
   bad states unrepresentable.
7. **`@ConstraintValidator` runs before `@NotNull` field guarantees hold** — every helper needs its
   own null guard (root of the headline false-RESOLVED).
8. **No `com.uber.nullaway` Gradle plugin id exists** — NullAway is an Error Prone BugChecker on the
   `errorprone` configuration; the `net.ltgt.errorprone` plugin is a separate version number;
   NullAway 0.13.8 JSpecify support is incomplete for library-method return propagation.
9. **`@NullMarked` does NOT propagate to sub-packages** — Epic 2's `relay/`, `security/`,
   `observability/` each need their own `package-info.java`.
10. **`RecordingAllocator`-bypass is a named anti-pattern** — feed input in multiple chunks and route
    through `ctx.alloc()` to make allocator/DoS assertions bite.

## Next Epic Preview — Epic 2: Transit SMPP end-to-end (stateless relay + A-1 smoke test)

**Verdict: YES — Epic 1 is solid enough to build Epic 2 on.** Dependencies are met: codec framer +
bind parser + `command_id` SoT + `isOk()` splice-flip predicate in place; config fail-fast matrix +
TLS + secrets + AD-30 budget met via 1.3; two-module seam, Spring `SmartLifecycle` harness, JDK 25 +
`--enable-preview`, JSpecify/NullAway gate all in place.

**Dependencies on Epic 1:** the codec (bind-only), the config matrix, the substrate, the null-safety
gate — all consumed by the relay.

**The opener (gating slice):** a thin **contract-shape validation slice** that makes a *real*
Keycloak 26.x ROPC call to ratify the `BindCredentialVerifier` / `Verdict` / `BindCredential` /
`verify(ScopedValue<RequestContext>)` shape (incl. `cancelHttp()` per AD-32) **before `relay/`
commits** — this earns the port's "immutable henceforth" claim.

**Single most important thing to do first:** the **Story 3.1 ROPC viability probe**, run in parallel
with standing up the Keycloak 26.x fixture and authoring the port types. `epics.md` mandates "3.1
finishes during Epic 1, before the opener runs" — it is already late. ROPC is the most fragile
external dependency in the trust model (removal track); the opener must consume 3.1's fallback
decision rather than rediscover ROPC-removal mid-slice.

## Action Items (9 — all kept)

| # | Lane | Action | Owner |
|---|------|--------|-------|
| 1 | process / standing gate | RED-on-neuter verification gate: every `RESOLVED` re-verified against the codebase at merge; every fail-fast guard backed by a fault-injection test binding the invalid value, not a removed key; lint on the deferred-work ledger (no marker closes without a cited biting test). | Murat |
| 2 | technical / critical-now | Run Story 3.1 ROPC viability probe (Keycloak 26.x, DAG enabled); write the fallback DECISION into the AD-12 risk register before the opener is sliced. | Winston |
| 3 | technical / critical-now | Provision Keycloak 26.x local Docker test fixture (test user, confidential client mTLS/secret, reachable JWKS URI, DAG enabled). Shared gating infra for 3.1 + opener. | Winston |
| 4 | technical / critical | Author `proxy/security/` port types the opener ratifies: `BindCredentialVerifier`, sealed `Verdict` (Allow/DenyInvalid/DenyIndeterminate), `BindCredential(SystemId, char[])`, `VerdictRequest` (`future()` + `cancelHttp()`), `RequestContext`. | Winston |
| 5 | technical / critical | Resolve password `AsciiString→char[]` seam; ship CODEC-024 P2 (`toString()` redact + no-String-from-password); prove zeroization per AD-12. Before Epic 2 relay logging. | Amelia |
| 6 | technical / with-relay | Mount AD-30 live `ByteBufAllocatorMetric` startup self-check on the shared allocator; fail-fast if live `MaxDirectMemorySize` < computed `MemoryBudget`. | Amelia |
| 7 | documentation / ongoing | Codify four traps into the test-design playbook: null-vs-blank binding, `RecordingAllocator`-bypass, gate-must-run-in-`check`, jqwik-no-Jupiter-on-`@Property`. | Murat |
| 8 | technical / with-relay | Pin JDK 25 vendor (or define CI image) + runtime-assert `--enable-preview` on COMPILE/RUN, not just test-JVM. | Winston |
| 9 | documentation / ongoing | Fix surviving `bind_transceiver=0x0F` at `test-coverage-scenarios.md CODEC-017:169` (correct `0x09`) + sweep planning docs. | John |

## Agreed Sequencing (Critical Path)

1. **[2] + [3] in parallel now** — Story 3.1 ROPC probe + Keycloak 26.x fixture (both unblocked, zero
   Epic 1 dependency).
2. **[4] alongside** — author the `proxy/security/` port types.
3. **The opener slice** — contract-shape validation against real Keycloak ROPC; ratify the port shape
   before `relay/` commits.
4. **`relay/` commits** — with [5] (password seam), [6] (AD-30 live check), [8] (JDK pin + preview
   assert) landing as the relay wiring takes shape.
5. **[1]** is the standing process gate (applies to every story henceforth); **[7]** and **[9]** are
   ongoing hygiene.

## Commitments & Next Steps

- Carry the false-RESOLVED / RED-on-neuter discipline into Epic 2 *actively*: the AD-30 live
  self-check, the password zeroization seam, and the new `relay/security/observability` guards all
  ship with a mutation-resistant test from day one.
- Author Epic 2's opener + relay stories with the 10 shape-discoveries baked in at create-time.
- Do NOT start `relay/` commits until 3.1 reports and the opener ratifies the port shape.
- Review these action items at the next checkpoint; ownership is clear above.

---

*Epic 1 delivered 4 stories with a green build and mechanically-enforced invariants. The
retrospective surfaced one systemic lesson (false-RESOLVED / silent-bypass → RED-on-neuter gate),
10 Epic-2-shaping discoveries, and a clear critical path. The team is well-positioned for Epic 2
success — provided 3.1 + the Keycloak fixture land first.*
