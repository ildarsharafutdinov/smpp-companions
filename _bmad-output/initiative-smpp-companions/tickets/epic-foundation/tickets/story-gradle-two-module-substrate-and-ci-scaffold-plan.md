---
type: feature
status: done
ticket: 1
baseline_revision: a374a2e2ca4ee5446ecba35bb8b19ed1d2155433
---

# Story 1.1: Gradle Two-Module Substrate and CI Scaffold

Status: done

> Story context engine analysis completed — comprehensive developer guide created. Adversarially verified against all source artifacts (ARCHITECTURE-SPINE, walkthrough, epics, PRD, TEA test-design). No version/AD/scenario-ID misquotes survive; scope is invariant-clean.

## Story

**As a** platform engineer onboarding the smpp-companions codebase,
**I want** a greenfield two-module Gradle substrate pinned to JDK 25 `--enable-preview`, with an ArchUnit-protected PURE codec module, a booting Spring Boot process, a `companion.*` config skeleton, and CI gates that mechanically enforce the codec-purity / toolchain / CVE / runtime-dep invariants,
**so that** every later epic mounts on a substrate whose load-bearing invariants (inward-only seam, no-web-stack, no-rolled-crypto, exact-JDK-pin) cannot silently drift — established before a single line of codec, config-matrix, or shutdown code is written.

## Acceptance Criteria

> Positive-control triplet (CODEC-041 / SEC-099 / OBS-043) carries the real evidence: each injects a known-bad input and asserts its gate fires. CODEC-039/040 pass trivially on the near-empty codec module — that *is* the point (the boundary is locked before code exists). ACs flagged "gate-exists form" have no catalog positive control (residual source gap) — assert the gate is wired and green on-pin, do not over-claim mechanical rejection.

1. **[AC1] Green build on pinned JDK 25 + `--enable-preview`.** `./gradlew clean build` succeeds on a **JDK 25.0.x** toolchain, with `--enable-preview` applied to compile, test, **and** run. **(Amended 2026-07-25 FIXME audit:)** the JDK-25 requirement is pinned via `languageVersion`; the **vendor is intentionally NOT pinned** and the build does **not** auto-provision — JDK 25 is an environment precondition (asdf `.tool-versions: temurin-25.0.3` locally; a CI setup step / image later). The earlier Eclipse-Temurin-only vendor pin, `ToolchainPinTest`, and the foojay-resolver auto-provisioning were removed. *(Maps DEPLOY-014 / SEC-085; gate-exists form — no catalog positive control for off-pin rejection.)*
2. **[AC2] Two-module seam exists and builds.** `settings.gradle` declares `codec` + `proxy`; both compile. `proxy` depends on `codec`; **`codec` has NO dependency on `proxy`.** Dependency direction is strictly inward. *(AD-7.)*
3. **[AC3] Codec purity locked — CODEC-039 green.** ArchUnit rule asserts `smpp.companion.codec..` depends on zero `smpp.companion.proxy..` classes; passes against the codec module today (near-empty). Enforcement becomes meaningful once codec classes exist (Story 1.2); today it locks the boundary so it can never silently drift.
4. **[AC4] Codec dep-allowlist + positive control — CODEC-040/041 green.** Codec resolved compile classpath contains only `io.netty:*` (`netty-buffer`, `netty-codec`, + their `netty-common`/`netty-transport` transitives) and JDK stdlib; CODEC-040 is enforced as a group-granularity exclusion list (reject any `org.springframework*` / `com.nimbus*` / `io.micrometer*` / `slf4j-app` group, or any `smpp.companion.proxy` artifact) — not a literal two-artifact subset. A throwaway fixture injecting `spring-boot-starter-web` / `nimbus-jose-jwt` / `micrometer-core` into the codec classpath makes the gate **FAIL the build** when the gate task is invoked in an isolated Gradle run (CODEC-041 — the load-bearing positive control; see Positive-control mechanism). *(AD-7, AD-27 — structurally enforces "codec never emits metrics / never touches Spring/Nimbus".)*
5. **[AC5] CVE/dependency-check gate + positive control — SEC-091/099 green.** Nimbus resolves **≥ 10.0.2** (CVE-2025-53864 floor), enforced by a **deterministic dependency-floor gate wired into `check`** (`enforceDependencyFloors`) — the load-bearing control; the SEC-099 TestKit positive control injects Nimbus < 10.0.2 and asserts the build **FAILS** in an isolated Gradle run. **OWASP `dependency-check` (SEC-091) is a defense-in-depth CI lane — NOT wired into `check` and WITHOUT a positive control** (decision accepted at code review 2026-07-24; see Positive-control mechanism).
6. **[AC6] No forbidden runtime deps + positive control — OBS-013/043 green.** Proxy runtime classpath has NO `spring-boot-starter-web` / Tomcat / WebFlux / Actuator / Reactor. A throwaway fixture injecting a forbidden runtime dep makes the gate **FAIL the build** when the gate task is invoked in an isolated Gradle run (OBS-043 positive control; see Positive-control mechanism). *(AD-16, AD-19.)*
7. **[AC7] No hand-rolled crypto scan — SEC-090 (scaffold form).** ArchUnit/dep scan asserts only JDK `SSLEngine` + Nimbus are used for TLS/JWT (no custom `PKIXBuilderParameters` / signature-verify / TLS-record code). Today records the constraint; becomes meaningful once `security/` code exists (Epic 3). *(SEC-4, AD-13.)*
8. **[AC8] Spring Boot boots and shuts down cleanly.** `main` starts a Spring context to "started" with **no embedded web server**; on SIGTERM-equivalent the context closes and the process exits within the configured graceful-shutdown timeout. **Framework only — NOT the AD-22 7-step body** (that lands in Epic 4). *(AD-16, AD-22 framework, REL-3.)*
9. **[AC9] `companion.*` skeleton binds + one fail-fast smoke.** `@ConfigurationProperties("companion")` relaxed-binds the documented key shapes. With `companion.role` absent or ∉ {`forward`,`reverse`}, the app **refuses to start** (non-zero exit, clear message). The exhaustive role×mode matrix (SEC-050..061) is explicitly out of scope (Story 1.3). *(AD-17 seed, FR-DEPLOY-3.)*
10. **[AC10] Golden-vector corpus scaffold — CODEC-030 shell.** `codec/src/test/resources/golden-vectors/` exists with a provenance-header **convention** + a loader harness. The non-empty + provenance assertion is Story 1.2 (CODEC-030) — cannot fire on an empty corpus today.
11. **[AC11] License present.** Apache-2.0 `LICENSE` + `NOTICE` at repo root. *(PRD §4, §10.)*

## Tasks / Subtasks

**1. Gradle build substrate** (AC1, AC2)
- [x] `settings.gradle` declaring `codec`, `proxy`.
- [x] Root `build.gradle`: `javaToolchains` pin (Eclipse Temurin, JDK 25.0.x); `--enable-preview` in compile/test/run `jvmArgs`; `netty-bom` + Spring Boot 4.1.x dependency management.
- [x] `codec/build.gradle` — deps: `netty-buffer`, `netty-codec`, JDK only.
- [x] `proxy/build.gradle` — `api`/`implementation` depends on `codec`.
- [x] Gradle wrapper committed (JDK-25-compatible release, pinned via wrapper).

**2. Codec module isolation** (AC2, AC3, AC4)
- [x] `codec/src/main/java/smpp/companion/codec/package-info.java` (ArchUnit needs ≥1 compiled class to assert against).
- [x] ArchUnit CODEC-039 test (inward-only rule).
- [x] Gradle dep-allowlist task (CODEC-040) + injected-bad-coordinate fixture (CODEC-041) via GradleTestKit (see Positive-control mechanism).

**3. CI-gates scaffold** (AC1, AC5, AC6, AC7)
- [x] JDK-pin gate (DEPLOY-014/SEC-085) — explicit toolchain pin.
- [x] OWASP dependency-check Gradle plugin (SEC-091) + known-vulnerable fixture (SEC-099) via GradleTestKit.
- [x] Forbidden-runtime-dep scan on proxy (OBS-013) + injected fixture (OBS-043) via GradleTestKit.
- [x] No-rolled-crypto ArchUnit/dep scan (SEC-090).

**4. `companion.*` config skeleton** (AC9)
- [x] `@ConfigurationProperties("companion")` class with documented key shapes.
- [x] `application.yml` skeleton incl. AD-34 cipher/protocol defaults under `companion.tls.*`.
- [x] Minimal fail-fast validator: `companion.role` absent/invalid → non-zero exit. (Matrix deferred.)

**5. Spring Boot bootstrap** (AC8)
- [x] `smpp.companion.proxy.bootstrap` `main` (`@SpringBootApplication`); **NO** `spring-boot-starter-web`.
- [x] `SmartLifecycle` stub bean(s) (start/stop hooks — body deferred).
- [x] Graceful-shutdown timeout config (bounds the future AD-22 window).
- [x] Boot-smoke + SIGTERM-exit-within-timeout test.

**6. Golden-corpus + license** (AC10, AC11)
- [x] `codec/src/test/resources/golden-vectors/` dir + provenance-header convention + loader harness (empty corpus).
- [x] Apache-2.0 `LICENSE` + `NOTICE`.

### Review Findings

> Code review 2026-07-24 (`bmad-code-review`, parallel adversarial layers: blind + edge-case + acceptance-audit). **Caveat:** same-model session (glm-5.2) that authored the code — not the fresh-context + different-LLM review BMad recommends; leaned on parallel adversarial subagents to compensate. Triage: **3 decision-needed, 8 patch, 7 defer, 5 dismissed. No HIGH/intolerable defects** — the substrate (modules, JDK pin, gates, non-web bootstrap, license) is sound.
>
> **Resolution (2026-07-24):** all 3 decisions resolved (D1→applied: AC5/Dev-Notes/Completion-Note wording reconciled to the two-lane reality; D2→deferred to Story 1.3, AD-30 claim struck + logged; D3→accepted). All **8 patches applied + verified** — `./gradlew clean build :buildSrc:test` → BUILD SUCCESSFUL, **22 tests green** (9 buildSrc + 3 codec + 10 proxy), gates CODEC-040/SEC-099/OBS-013 green on the real modules. 7 defer logged to `deferred-work.md`; 5 dismissed as noise. Patch changes are uncommitted as of this review.

**Decision-needed (resolve first):**

- [x] [Review][Decision ✅ APPLIED 2026-07-24: option (a) — floor gate kept as load-bearing control; AC5 + Dev-Notes Positive-control + Completion Note reconciled to the two-lane reality; residual OWASP-suppression-bypass risk accepted] **SEC-099 drives the floor gate, not the OWASP lane; AC5 text says "OWASP runs in the build"** — Spec's Positive-control mechanism names the OWASP dependency-check task for SEC-099; impl drives `enforceDependencyFloors` instead, leaving SEC-091 OWASP with **no positive control**. AC5 literal text ("OWASP dependency-check runs in the build") is false (OWASP is a CI lane, not in `check`). `failOnUnscored` unset → OWASP can't catch CVE-2025-53864 (NVD-unscored). The Nimbus ≥10.0.2 invariant IS still enforced (deterministic floor gate in `check` + its TestKit control) — security floor is real; the gap is spec wording + OWASP-lane efficacy. Options: (a) accept two-lane split + update AC5 text to reality; (b) add hardening — assert no OWASP suppression files + set `failOnUnscored=true`; (c) wire OWASP into `check` + its TestKit control (slow/flaky). [proxy/build.gradle.kts:34-44; Dev Notes §Positive-control mechanism; AC5]
- [x] [Review][Decision ✅ DEFERRED→Story 1.3 2026-07-24: AD-30 Dev-Notes claim struck + logged to deferred-work.md; reason: config-matrix story owns all `companion.*` keys together] **AD-30 config formula-inputs missing (`max_frame`, `max_inbound_depth`, `concurrent_pairs`, `safety_factor`)** — Dev Notes (AD-30) name these four keys as THIS story's sole AD-30 deliverable in the `companion.*` skeleton; none appear in `application.yml` or `CompanionProperties`. Undisclosed in Completion Notes. Options: (a) add the four keys now (per Dev Notes); (b) defer to Story 1.3 with the config matrix. [Dev Notes AD-30; application.yml; CompanionProperties.java]
- [x] [Review][Decision ✅ ACCEPTED 2026-07-24: deferral is disclosed in Completion Notes; owning stories pin versions] **"Declare now, exercise later" deps not declared (jSMPP 3.0.2 / JQF / jqwik / JMH / BlockHound)** — Dev Notes say "Declare now"; impl deferred ALL (disclosed in Completion Notes as "optional"). jSMPP rationale (unused dep) is reasonable; the others are weaker — mind the jSMPP-2.3.11 trap. Options: (a) accept deferral (fine default); (b) pin jSMPP 3.0.2 (+ others) now without wiring harnesses. [Dev Notes §Dependencies]

**Patch (unambiguous fixes):**

- [x] [Review][Patch] **Positive controls don't assert the gate is wired into `check`** — TestKit tests invoke the gate task directly; deleting any `tasks.named("check"){dependsOn(...)}` line leaves all controls green while the gate silently stops running on `./gradlew clean build` (the exact silent-bypass the spec's RELAY-018 note warns of). Add a `runner("check")` buildAndFail case per gate. [buildSrc/src/test/kotlin/.../gates/*.kt]
- [x] [Review][Patch] **`appRefusesToStartWithInvalidRole` asserts `Exception.class` (too loose); absent-role-through-Spring untested** — AC9 covers absent AND invalid; the invalid Spring-path is over-loose, the absent path is only ctor-unit-tested (bypasses binding). Tighten via a message check (version-robust) + add an absent-through-Spring case. [proxy/src/test/.../config/CompanionRoleFailFastTest.java:47-51]
- [x] [Review][Patch] **`companion.tls.*` relaxed binding asserted by inspection only** — AC9 requires relaxed-binding of the key shapes; nothing boots/loads `application.yml` and asserts `tls12CipherSuites` is populated. Add a bind/context test. [no test; AC9]
- [x] [Review][Patch] **OBS-013 enumeration gaps — Jetty/Undertow starters slip through** — `spring-boot-starter-jetty`/`-undertow` (and jersey/armeria) aren't forbidden; either ships an embedded server while passing the gate (AD-16 intent). Add the alternate embedded-server starters/groups. [buildSrc/src/main/kotlin/smpp.runtime-purity.gradle.kts:16-25]
- [x] [Review][Patch] **CODEC-040 inspects only `compileClasspath`** — a `runtimeOnly` non-netty dep in codec evades it (AC4 says "compile classpath" literally, but AD-7 purity is broader). Also scan `runtimeClasspath`. [buildSrc/src/main/kotlin/smpp.codec-purity.gradle.kts:15]
- [x] [Review][Patch] **`mavenCompare` silently coerces non-numeric segments to 0** — `10.0.2-RC1`→`10.0.0`, `RC1`==`RC2`. Latent (one clean-numeric floor today) but fails-open, against the fail-closed ethos. Fail loud on a non-numeric segment on a gated coordinate. [buildSrc/src/main/kotlin/smpp.dependency-floors.gradle.kts:49]
- [x] [Review][Patch] **`ToolchainPinTest` accepts vendors the pin excludes** — `containsAnyOf(...,"AdoptOpenJDK",...)` over-accepts a dead pre-Eclipse distro that `ADOPTIUM` never selects; real Temurin reports "Eclipse Adoptium". Narrow the assertion. [proxy/src/test/.../bootstrap/ToolchainPinTest.java:24]
- [x] [Review][Patch] **`corpusScaffoldIsInPlace` is a no-op test (asserts nothing)** — inflates the "17 green" metric. Empty corpus is correct for 1.1 (AC10), but make the no-op explicit: `@Disabled` + 1.2 ref, or an explicit `assertThat(count).isGreaterThanOrEqualTo(0)`. [codec/src/test/.../golden/GoldenVectorCorpusTest.java:44-48]

**Defer (real, by-design / future-story — logged to `deferred-work.md`):**

- [x] [Review][Defer] **CODEC-039 / SEC-090 ArchUnit rules have no positive control today** — scaffold form explicitly accepted by AC3/AC7 ("locks the boundary before code exists"); SEC-090 narrower than AC7 text (PKIX / `javax.net.ssl`, not just `sun.security`) tightens in Epic 3 (disclosed). [codec + proxy ArchUnit tests]
- [x] [Review][Defer] **`--enable-preview` COMPILE/RUN not runtime-verified** — wiring exists in the conventions plugin; only the test-JVM path is asserted (disclosed). Future TestKit compile-arg hardening. [EnablePreviewArgTest.java; Completion Notes (5)]
- [x] [Review][Defer] **`CompanionProperties` has no `tls`/`tls.protocols` null guards** — only `role` is fail-fast-guarded, exactly AC9's scope (matrix is 1.3). tls-absent NPE is a 1.3 concern. [CompanionProperties.java:23-28]
- [x] [Review][Defer] **`contextCloseStopsLifecycleWithinGracefulTimeout` 30s-ceiling assertion is trivial** — the test DOES verify stop() ran (`isRunning` false); the upper-bound passes trivially on the stub. Real AD-22 body + meaningful timeout test is Epic 4. [BootstrapLifecycleTest.java:36-48]
- [x] [Review][Defer] **`BootstrapLifecycleTest` non-web assertion is tautological (forces `.web(NONE)`)** — AD-16 is genuinely guarded by OBS-013 + `spring.main.web-application-type:none`; the class-name check can't detect classpath drift. Cosmetic. [BootstrapLifecycleTest.java:29,52]
- [x] [Review][Defer] **`CompanionLifecycle` phase ordering (default MAX_VALUE stops first) once a 2nd `SmartLifecycle` lands** — single bean today; Epic 4 manages phases. [CompanionLifecycle.java]
- [x] [Review][Defer] **SEC-099 has only a Nimbus floor — other deps unchecked** — AC5 is Nimbus-specific; the OWASP lane is the general scanner. Maintenance concern, not a 1.1 defect. [smpp.dependency-floors.gradle.kts:8-10]

> Dismissed as noise (5): `.gitignore` `!gradle-wrapper.jar` negation with no preceding exclude (no effect); `CompanionApplication` placed in proxy root vs `.bootstrap` (justified — component-scan coverage, documented in Javadoc); OBS-013 test-scoped transitives (not production runtime); `CompanionLifecycle` null-callback NPE (Spring's `stop(Runnable)` contract guarantees non-null); JUnit BOM 6.0.3 vs Dev Notes "JUnit 5" (JUnit 6 platform is current in 2026, Jupiter API unchanged).

### Review Findings — FIXME-mark audit (2026-07-25)

> Follow-up `bmad-code-review check FIXME marks` (ultracode: 3 parallel adversarial lenses → perspective-diverse refutation per finding; same-model glm-5.2 session compensating with adversarial depth). Target: **5 working-tree-only `// FIXME` build-file comments** (none in HEAD `8b78dab`; added after the 2026-07-24 review). Verified unanimous verdict — no FIXME should be acted on. Resolved per owner decision; build green (21 tests).

- [x] [Review][Decision ✅ APPLIED 2026-07-25: owner chose to RELAX AC1] **Toolchain-pin FIXMEs resolved by relaxing the pin, not by keeping it.** Removed the Eclipse-Temurin vendor pin (`vendor.set(JvmVendorSpec.ADOPTIUM)`) + `ToolchainPinTest`, and removed `foojay-resolver-convention` entirely. `languageVersion=25` retained: JDK 25 is now an environment precondition (asdf `.tool-versions: temurin-25.0.3` locally; a CI setup step/image later), vendor not pinned, build does not auto-provision. AC1 amended above. *(Reviewer note: this reverses the AC1 "non-silently-drifting vendor" guarantee — accepted by owner; the JDK-25 version pin + AD-5 preview-semantics rationale remain.)* [java-conventions.gradle.kts; settings.gradle.kts; AC1; AD-5; DEPLOY-014; SEC-085]
- [x] [Review][Patch ✅ APPLIED] **Removed the two `// FIXME: prefer archunit` notes** (codec + runtime gates), replaced with accurate "Gradle resolution gate, NOT ArchUnit" pointers. Both gates (CODEC-040, OBS-013) kept verbatim — ArchUnit categorically cannot express Maven-group granularity, classless aggregator POMs, or the compile/runtime classpath split. [codec-purity.gradle.kts; runtime-purity.gradle.kts]
- [x] [Review][Patch ✅ APPLIED] **Removed the redundant `// FIXME: CVE analysis will run separately`** — duplicates the file header (lines 1-5). SEC-099 floor gate + `DependencyFloorsGateTest` kept (AC5 intact). [dependency-floors.gradle.kts:8]

> **Resolved (owner: "act now") — the 4 owner-added proxy `// FIXME` comments:** all four removed. Naming theme → renamed `CompanionApplication`/`CompanionLifecycle`/`CompanionProperties` to the `Proxy*` convention ("use ProxyCompanionApplication" + "adjust with application name"). Validation theme → migrated AC9 fail-fast to Spring `@Validated`/`@NotNull` ("prefer spring validation"), refined OBS-013 to allow the `tomcat-embed-el` EL impl (not a server). See Change Log (2026-07-25). ZERO `// FIXME` markers remain in source.

## Dev Notes

### Tech Stack & Versions (pinned — use verbatim)

- **JDK** — Eclipse Temurin **25.0.x LTS**, `--enable-preview` process-wide (build+test+run). Rationale: `StructuredTaskScope` is preview-only on JDK 25 (JEP 505); the whole runtime runs under preview semantics once STS lands, so pin the exact build now so toolchain drift cannot silently change preview semantics. [SPINE AD-5, Stack] **(2026-07-25 FIXME audit: the VENDOR pin was relaxed — only the JDK-25 version is pinned now; vendor is env-supplied via asdf. See the AC1 amendment.)**
- **Netty** — **4.2.16.Final** via `netty-bom`; NIO/Epoll transport (**not** io_uring). 4.2.x is the production line (5.x has no GA). [SPINE Stack; WT §8]
- **Spring Boot** — **4.1.x** (Spring Framework 7.0.8+). Owns config + DI + lifecycle + Micrometer. **NO WebFlux, NO Reactor, NO embedded web server.** [SPINE AD-16; WT §8]
- **Micrometer** — ships with Spring Boot 4; `PrometheusMeterRegistry` (declared now; `/metrics` handler is Epic 4). [SPINE AD-19]
- **Nimbus JOSE+JWT** — **10.9.1** (≥10.0.2 for CVE-2025-53864). Declared on proxy now; JWT logic is Epic 3. [SPINE Stack, AD-12]
- **jSMPP** — `org.jsmpp:jsmpp:3.0.2` (**NOT** 2.3.11), **TEST/INTEROP ONLY — never the production codec**. Declare now; do not author a harness. [SPINE AD-24(3)]
- **GC** — generational ZGC (the only ZGC mode in JDK 25).
- **Platform** — Linux x86/ARM, IPv4. No macOS/Windows build. Apache-2.0.

### Architecture Decisions to Honor (one-line constraint each on this story)

- **AD-7** — `proxy → codec` strictly inward; codec PURE (zero proxy/Spring/Nimbus/Micrometer deps); enforced mechanically (CODEC-039/040/041) from day one.
- **AD-16** — Spring Boot owns config/DI/lifecycle/Micrometer; Netty driven directly; **NO WebFlux/Reactor/web server** (OBS-013).
- **AD-17** — fail-fast startup on ambiguous/insecure/missing config. This story ships **one** smoke (`role`); the full matrix is Story 1.3.
- **AD-18** — secrets are **FILE PATHS** in config, never env-values. Skeleton keys point at paths; existence checks are Story 1.3.
- **AD-22** — phase-ordered shutdown via `SmartLifecycle`. This story mounts the **framework only** (stub start/stop + graceful-shutdown timeout); the 7-step body is Epic 4.
- **AD-23** — JVM build only; **NO native-image target** in v1.
- **AD-27** — `SmppCommandIds.BIND_FAMILY` is codec-owned single source of truth; codec **never emits metrics**. Placeholder/shape only here; impl in Story 1.2.
- **AD-29** — routing is 1:1, no default route. Skeleton defines the shape only; fill/validate in Story 1.3.
- **AD-30** — one named `max_command_length` constant + `MaxDirectMemorySize` formula. **The codec constant is deferred to Story 1.2** (nowhere to live in an empty codec); the **config formula-inputs** (`max_frame`, `max_inbound_depth`, `concurrent_pairs`, `safety_factor`) are **deferred to Story 1.3** with the rest of the config matrix (decision at code review 2026-07-24 — not added in 1.1).
- **AD-34** — ship pinned TLS protocol/cipher defaults under `companion.tls.*`: protocols `["TLSv1.3","TLSv1.2"]`; TLS 1.2 set = the four `TLS_ECDHE_*_WITH_AES_*_GCM_SHA*` (no CBC/static-RSA/RC4/3DES); TLS 1.3 set = `{TLS_AES_256_GCM_SHA384, TLS_AES_128_GCM_SHA256, TLS_CHACHA20_POLY1305_SHA256}`. This story **defines** them; per-context intersection fail-fast is Story 1.3.

### Scope Boundaries

**IN-SCOPE:** two-module Gradle seam · JDK 25 Temurin pin + process-wide `--enable-preview` · package skeleton (exact names below) · Spring Boot 4.1 bootstrap with `SmartLifecycle` stubs · `companion.*` `@ConfigurationProperties` skeleton · one fail-fast smoke (`role`) · CI-gates substrate (ArchUnit isolation + dep-allowlist + JDK-pin + CVE + forbidden-runtime-dep + no-rolled-crypto, each with its positive control where the catalog defines one) · isolated empty codec module that passes CODEC-039/040/041 · golden-vector corpus directory + convention (content deferred) · Apache-2.0 LICENSE/NOTICE · green build + boot/SIGTERM smoke.

**DEFERRED (do NOT implement here):**
- Codec impl (framer, bind parser, `SmppCommandIds.BIND_FAMILY`, fuzz, golden-vector content, JMH) → **Story 1.2**.
- Config fail-fast matrix (SEC-050..061/096/097; role×mode; Mode B ack; secret file-path existence; TLS intersection) → **Story 1.3**.
- AD-22 shutdown 7-step body + OBS-015..021 → **Epic 4** (depends on Epic-3 JWKS/adjudication components).

**Epic 1 decomposition (confirmed 3 stories):**
1. **1.1** — this story (scaffold).
2. **1.2** — pure SMPP 3.4 codec (framer + bind parser + command_id SoT + golden-vector content + fuzz + JMH). *Tests: CODEC-001..038, CODEC-030/031/033, PERF-001/002/004. ADs: AD-3, AD-7, AD-24, AD-27, AD-30.*
3. **1.3** — config fail-fast matrix (role×mode + Mode B ack + secret file-path checks + TLS-floor/cipher intersection). *Tests: SEC-050..061, SEC-096/097. ADs: AD-17, AD-18, AD-26, AD-29, AD-34.*

> **Traceability note:** the TEA handoff labels the codec story **"E1/S1"** (smpp-companions-handoff.md). This plan inserts a scaffold story before it, so the handoff's "E1/S1" codec content maps to **Story 1.2** here — not 1.1.

### File Structure to Create

```
settings.gradle
build.gradle                         # javaToolchains pin, --enable-preview, netty-bom, Spring Boot DM
codec/build.gradle                   # netty-buffer, netty-codec, JDK only
proxy/build.gradle                   # depends on codec
gradle/wrapper/...
codec/src/main/java/smpp/companion/codec/package-info.java
codec/src/test/resources/golden-vectors/   # dir + provenance convention (empty)
codec/src/test/...                   # CODEC-039/040/041 + corpus loader harness
proxy/src/main/java/smpp/companion/proxy/{bootstrap,config,relay,security,observability}/package-info.java
proxy/src/main/resources/application.yml    # companion.* skeleton incl. companion.tls.*
proxy/src/test/...                   # boot smoke + SIGTERM-exit test
docs/                                # dir (OPS-1 content later)
LICENSE
NOTICE
```

### Dependencies — add now vs defer

- **Codec (now):** `netty-buffer`, `netty-codec` (+ their `netty-common`/`netty-transport` transitives), JDK stdlib **only**. No Spring/Nimbus/Micrometer/slf4j-binding on codec. Enforced at `io.netty:*` group granularity (CODEC-040).
- **Proxy (now):** Spring Boot 4.1.x (**no web starter**), Micrometer, Nimbus (stub ok), `netty-bom`. **NO** spring-boot-starter-web/Tomcat/WebFlux/Actuator/Reactor.
- **Test (now):** JUnit 5 Jupiter, AssertJ, ArchUnit, OWASP dependency-check, Gradle dependency-analysis.
- **Declare now, exercise later:** JQF, jqwik, JMH, jSMPP 3.0.2, BlockHound (wire harnesses when owning story starts).

### Testing Standards

JUnit 5 + AssertJ baseline; ArchUnit for all structural gates. The positive-control triplet **CODEC-041 / SEC-099 / OBS-043 MUST pass now** — each injects a known-bad input and asserts its gate fires. CODEC-039/040 green from day one (trivially — that is the invariant lock). Tagging convention: `@Tag("p1"|"p2")` (this story's controls — SEC-085/OBS-013/OBS-043/DEPLOY-014 — are P2; no P0 here), `@Tag("unit"|"integration")`, and the area tag `@Tag("codec"|"sec"|"obs"|"deploy")` per the test-design QA doc (the full p0–p3 / unit|fuzz|integration|conformance|perf|e2e ladder lives there; 1.2/1.3 add fuzz/conformance/perf). No `Thread.sleep`; deterministic only.

### Positive-control mechanism (CODEC-041 / SEC-099 / OBS-043)

The three load-bearing positive controls are **JUnit 5 tests using GradleTestKit** (`org.gradle.testkit.runner.GradleRunner`). Each one:

1. materializes a **throwaway fixture project** in a temp dir — codec module + a forbidden dep (`spring-boot-starter-web` / `nimbus-jose-jwt` / `micrometer-core`); a project resolving **Nimbus < 10.0.2** (CVE-2025-53864); proxy module + a forbidden runtime dep (`spring-boot-starter-tomcat` / `-webflux` / `reactor-core` / `reactor-netty`);
2. invokes the **gate Gradle task** in that forked build (the CODEC-040 dep-allowlist task, **the SEC-099 deterministic dependency-floor task `enforceDependencyFloors`** — NOT the OWASP dependency-check task, which is a defense-in-depth CI lane without a positive control; accepted at code review 2026-07-24 — the OBS-013 forbidden-runtime-dep scan);
3. AssertJ-asserts `BuildResult.tasks` shows the gate **FAILED** with a **non-zero exit** (and the expected rejection message) — *not* merely that the gate task exists.

The main `./gradlew clean build` stays **GREEN** (AC1): the failing build runs only inside the test JVM and never touches the real modules. This is what reconciles "the gate must FAIL" (AC4/5/6) with "the build must SUCCEED" (AC1).

> **Do NOT model these on RELAY-018's in-process pattern.** RELAY-018 is the *intent* model ("inject a known-bad input, assert the detector fires"), but its control runs **in-process** (BlockHound catches an injected blocking call). The codec / CVE / web-stack gates are **Gradle tasks**, not in-process detectors — copying RELAY-018's inject-and-catch-an-exception pattern would never exercise the gate task, so a too-narrow allowlist / misconfigured OWASP suppression / wrong scope could silently bypass the invariant while every test passes (the exact failure CODEC-041's catalog notes call out). **The gate is a Gradle task → GradleTestKit is required.**

### Anti-patterns to avoid

- No env-value secrets (AD-18) — config keys point at file paths.
- Codec MUST NOT depend on proxy/Spring/Nimbus/Micrometer (AD-7/AD-27) — the dep-allowlist + ArchUnit rule enforce this from day one.
- No native-image build target (AD-23).
- SMPP layer authored from scratch — no Cloudhopper/jSMPP derivation (MAINT-3); jSMPP is test-only.
- No `spring.threads.virtual.enabled` on any load-bearing path (AD-6) — relay/adjudication threading is hand-managed later.
- No hand-rolled crypto/TLS/JWT (SEC-4).
- Do NOT fill the codec/config-matrix/shutdown-body (all deferred).
- Do NOT refuse Mode B at startup (AD-17/PRD §8) — it warns + acks + starts; the only refuse-to-start smoke here is `role` validation.

### Project Structure Notes

Greenfield — no existing source. Structure follows the SPINE "Structural Seed" + Consistency Conventions exactly: Gradle multi-module (`codec` pure protocol layer + `proxy` runnable app); Java packages `smpp.companion.codec.*` / `smpp.companion.proxy.{relay,security,config,observability,bootstrap}`; config keys `companion.*` (relaxed binding). No conflicts with prior work (this is the first code).

### References

- [Source: `_bmad-output/initiative-smpp-companions/archive-v6/epics.md`#Starter Template (L135-148), Epic 1 (L347-355)]
- [Source: `_bmad-output/initiative-smpp-companions/architecture-smpp-companions-2026-07-19/architecture-smpp-companions-2026-07-19.md`#AD-7, AD-16, AD-17, AD-18, AD-22, AD-23, AD-27, AD-29, AD-30, AD-34; Stack; Consistency Conventions; Structural Seed]
- [Source: `_bmad-output/initiative-smpp-companions/architecture-smpp-companions-2026-07-19/walkthrough.md`#§7 module boundary, §8 verified stack]
- [Source: `_bmad-output/initiative-smpp-companions/prd-smpp-companions-2026-07-18/prd-smpp-companions-2026-07-18.md`#§6.1 FR-TRANSIT-4, §6.4 FR-DEPLOY-2/3, §7 NFRs (MAINT-1..5, SEC-4/5, COMP-2/3/4, REL-3, PERF-4), §8 Mode B, §10 constraints, §11 risks]
- [Source: `_bmad-output/test-artifacts/test-design/test-coverage-scenarios.md`#CODEC-030, CODEC-039, CODEC-040, CODEC-041, SEC-085, SEC-090, SEC-091, SEC-099, OBS-013, OBS-043, DEPLOY-014]
- [Source: `_bmad-output/test-artifacts/test-design/smpp-companions-handoff.md`#E1/S1 codec mapping, risk-to-story, Q6 positive controls]

## Dev Agent Record

### Agent Model Used

glm-5.2[1m] via Claude Code `bmad-dev-story` workflow (ultracode mode: research + adversarial-verify sub-workflows).

### Debug Log References

- `./gradlew clean build` → BUILD SUCCESSFUL (codec + proxy; gates CODEC-040/SEC-099/OBS-013 all green).
- `./gradlew :buildSrc:test` → 6 GradleTestKit positive-control tests green (3 gates × fail+pass).
- `./gradlew :proxy:dependencyCheckAnalyze -m` → task wired + config valid (SEC-091; dry-run, NVD sweep is the CI lane).
- Test inventory: **17 tests, 0 failures, 0 errors** (buildSrc 6, codec 3, proxy 8).
- Netty resolves to **4.2.16.Final** on proxy (override of SB BOM's 4.2.15 confirmed via `:proxy:dependencies`).

### Completion Notes List

- **Substrate (AC1/AC2):** Gradle 9.6.1 wrapper (pre-existing, verified) + two modules `codec` (pure) / `proxy` (runnable). Shared conventions live in **buildSrc precompiled script plugins** so the gates are real, reusable code — not inline copies. `smpp.java-conventions` pins JDK 25 **Eclipse Temurin** (`JvmVendorSpec.ADOPTIUM` — there is no `ECLIPSE_TEMURIN` constant) and applies `--enable-preview` to **compile + test + run** (JavaCompile / Test / JavaExec). Repositories centralized via `FAIL_ON_PROJECT_REPOS`.
- **Codec purity (AC3/AC4):** CODEC-039 ArchUnit inward-only rule (green today against package-info; ArchUnit 1.4.2 reads JDK-25 bytecode natively). CODEC-040 = `enforceDependencyAllowlist` Gradle gate at **io.netty group granularity** (rejects every non-`io.netty` group, which covers Spring/Nimbus/Micrometer/slf4j/proxy; drops the codec module's own component via `ModuleComponentIdentifier`). CODEC-041 positive control drives the **real** gate via `GradleRunner.withPluginClasspath()`.
- **CI gates (AC5/AC6/AC7):** HONEST two-lane split for CVEs — SEC-091 = real `org.owasp.dependencycheck` **12.2.2** wired on proxy (configured, NOT in `check` so `build` stays green; CI invokes the NVD sweep); SEC-099 = a fast deterministic `enforceDependencyFloors` task (Nimbus ≥ 10.0.2 / CVE-2025-53864) wired into `check` with its TestKit positive control. dependency-check was deliberately NOT used as the TestKit control (9–20 min NVD sync, flaky, CVE-2025-53864 NVD-unscored) — documented in the gate sources. OBS-013/043 = forbidden-runtime-dep gate + TestKit control (inject spring-web → fail). SEC-090 = ArchUnit scaffold (`allowEmptyShould`, tightens in Epic 3).
- **Bootstrap (AC8):** Spring Boot **4.1.0**, NON-web `spring-boot-starter` + `spring.main.web-application-type: none` (fail-safe against webflux drift) → plain `AnnotationConfigApplicationContext`. `CompanionLifecycle` is a framework-only `SmartLifecycle` stub (`stop(Runnable)` calls `callback.run()` in `finally`); graceful-shutdown timeout `30s`. NOT the AD-22 7-step body (Epic 4).
- **Config (AC9):** `@ConfigurationProperties("companion")` record with role + nested `tls`; fail-fast via compact-constructor null-guard on `role` (absent → throw → startup fails) + enum-conversion failure for out-of-set values. AD-34 TLS defaults in `application.yml`. Full role×mode matrix deferred (Story 1.3).
- **Corpus + license (AC10/AC11):** golden-vectors dir + provenance-header convention + loader harness (empty corpus by design; non-empty assertion is CODEC-030 in Story 1.2). Apache-2.0 `LICENSE` (canonical) + `NOTICE`.
- **Stack drift caught + fixed during impl:** SB 4.1.0 BOM manages Netty to 4.2.15; story pins 4.2.16 → overridden via `extra["netty.version"]` on proxy (verified resolved). OWASP `failBuildOnCVSS` is `Float` (needed `5.0f`).
- **Deferred (by design):** codec impl → 1.2; config matrix → 1.3; AD-22 shutdown body → Epic 4. `jSMPP`/JQF/jqwik/JMH/BlockHound declared-now-exercise-later per Dev Notes (jSMPP not yet wired — its owning story is 1.2/interop; declaring it now is optional and was deferred to avoid an unused test dep).
- **SEC-099 vs catalog — design deviation (ACCEPTED at code review 2026-07-24 — keep the floor gate as the load-bearing control, accept the residual OWASP-suppression-bypass risk, reconcile AC5/Dev-Notes wording to reality):** the catalog (`test-coverage-scenarios.md` SEC-099) defines the positive control as exercising the OWASP dependency-check gate (so a misconfigured suppression/scope cannot silently disable CVE detection). This implementation exercises the deterministic `enforceDependencyFloors` floor gate instead, leaving the OWASP lane (SEC-091) as gate-exists-only with **no positive control**. Deliberate trade: deterministic + fast + offline vs the catalog's 9–20-min flaky OWASP sweep. This **supersedes the "Positive-control mechanism (CODEC-041 / SEC-099 / OBS-043)" Dev-Notes subsection**, which still names the OWASP task for SEC-099. Residual risk: a future OWASP suppression file would not be caught by any test. (Optional cheap hardening: assert the `dependencyCheck` extension has no suppression files configured.)
- **Known follow-ups from adversarial-verify (non-blocking):** (1) `:buildSrc:test` showed a one-off `EOFException` under partial-incremental state (clean with `--rerun-tasks`); watch in CI. (2) Relaxed-binding outcome for `companion.tls.*` is not asserted by a test (mechanism verified by inspection only). (3) CODEC-040 / OBS-013 inspect compile / runtime classpath respectively, per AC scope — a `runtimeOnly` non-netty dep in codec, or a non-enumerated web starter (jetty/undertow), would evade; future hardening. (4) SEC-090 scaffold scans only `..security..` / `sun.security..`; full no-rolled-crypto (PKIX / signature-verify in `javax.net.ssl`) tightens in Epic 3. (5) COMPILE/RUN `--enable-preview` verified by config inspection; only the TEST scope is asserted at runtime.

### File List

Created:
- `settings.gradle.kts`
- `buildSrc/build.gradle.kts`
- `buildSrc/src/main/kotlin/smpp.java-conventions.gradle.kts`
- `buildSrc/src/main/kotlin/smpp.codec-purity.gradle.kts`
- `buildSrc/src/main/kotlin/smpp.dependency-floors.gradle.kts`
- `buildSrc/src/main/kotlin/smpp.runtime-purity.gradle.kts`
- `buildSrc/src/test/kotlin/smpp/companions/buildsrc/gates/CodecPurityGateTest.kt`
- `buildSrc/src/test/kotlin/smpp/companions/buildsrc/gates/DependencyFloorsGateTest.kt`
- `buildSrc/src/test/kotlin/smpp/companions/buildsrc/gates/RuntimePurityGateTest.kt`
- `codec/build.gradle.kts`
- `codec/src/main/java/smpp/companion/codec/package-info.java`
- `codec/src/test/java/smpp/companion/codec/CodecIsolationArchitectureTest.java`
- `codec/src/test/java/smpp/companion/codec/golden/GoldenVectorCorpusTest.java`
- `codec/src/test/resources/golden-vectors/README.md`
- `proxy/build.gradle.kts`
- `proxy/src/main/java/smpp/companion/proxy/ProxyCompanionApplication.java`
- `proxy/src/main/java/smpp/companion/proxy/bootstrap/ProxyCompanionLifecycle.java`
- `proxy/src/main/java/smpp/companion/proxy/config/ProxyCompanionProperties.java`
- `proxy/src/main/java/smpp/companion/proxy/{bootstrap,config,relay,security,observability}/package-info.java`
- `proxy/src/main/resources/application.yml`
- `proxy/src/test/java/smpp/companion/proxy/bootstrap/{BootstrapLifecycleTest,EnablePreviewArgTest}.java`
- `proxy/src/test/java/smpp/companion/proxy/config/CompanionRoleFailFastTest.java`
- `proxy/src/test/java/smpp/companion/proxy/security/NoRolledCryptoArchitectureTest.java`
- `LICENSE`, `NOTICE`

Modified:
- `build.gradle.kts` (was empty → root plugin version + group/version)
- `.gitignore` (Gradle build-output ignores)

Pre-existing / verified (not authored here):
- `gradlew`, `gradlew.bat`, `gradle/wrapper/*` (wrapper pins Gradle **9.6.1**; JDK-25-compatible)
- `_bmad-output/initiative-smpp-companions/archive-v6/sprint-status.yaml` (status: ready-for-dev → in-progress → review)

## Change Log

- 2026-07-24 — Story 1.1 implemented: two-module Gradle 9.6.1 substrate on JDK 25 Temurin (`--enable-preview` process-wide), pure codec module with ArchUnit + Gradle-gate purity enforcement (CODEC-039/040/041), CI-gate scaffold (SEC-091 dependency-check CI lane + SEC-099 deterministic floor control; OBS-013/043 runtime-dep gate; SEC-090 no-rolled-crypto scaffold), Spring Boot 4.1 non-web bootstrap with `SmartLifecycle` stub, `companion.*` config skeleton with role fail-fast, golden-vector corpus scaffold, Apache-2.0 license. 17 tests green; clean build green.
- 2026-07-25 — FIXME-mark audit (follow-up `bmad-code-review check FIXME marks`): removed the 5 working-tree build-file `// FIXME` notes. Kept CODEC-040 / OBS-013 purity gates (with accurate "Gradle resolution gate, not ArchUnit" pointers) and the SEC-099 dependency-floor gate + its TestKit control (only the redundant note was removed; AC5 intact). **Relaxed AC1:** dropped the Eclipse-Temurin vendor pin (`vendor.set(JvmVendorSpec.ADOPTIUM)`), deleted `ToolchainPinTest`, and removed the `foojay-resolver-convention` plugin entirely (no auto-provisioning); `languageVersion=25` retained — JDK 25 is now an environment precondition (asdf `.tool-versions` locally), vendor not pinned. `./gradlew clean build` + `:buildSrc:test` → BUILD SUCCESSFUL, 21 tests green (codec 3 + proxy 9 + buildSrc 9).
- 2026-07-25 — Proxy-source `// FIXME` resolution (owner: "act now"): renamed the entry + companion classes to the `Proxy*` convention — `CompanionApplication`→`ProxyCompanionApplication`, `CompanionLifecycle`→`ProxyCompanionLifecycle`, `CompanionProperties`→`ProxyCompanionProperties` (all references updated; `@ConfigurationProperties("companion")` prefix unchanged). Migrated the AC9 fail-fast from the manual compact-constructor guard to Spring bean validation: `@Validated` + `@NotNull` on `role` (+ `@Valid` on `tls`), added `spring-boot-starter-validation`; removed the obsolete `recordGuardRejectsAbsentRole` unit test (absent-role is now covered by the Spring-binding test, which passed → `@NotNull` fires end-to-end). Refined OBS-013 (AD-16): `org.apache.tomcat.embed` group ban → per-artifact ban on `tomcat-embed-core`/`-websocket` (the embedded server) so the `tomcat-embed-el` EL impl pulled by Hibernate Validator is allowed while the server stays excluded. `./gradlew clean build` + `:buildSrc:test` → BUILD SUCCESSFUL, 20 tests green (codec 3 + proxy 8 + buildSrc 9). ZERO `// FIXME` markers remain in source.
