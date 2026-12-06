# Deferred Work — smpp-companions

Tracks real-but-deferred items surfaced during review. Not blocking; revisit at the noted story/epic.

## Deferred from: code review of story-1-1-gradle-two-module-substrate-and-ci-scaffold (2026-07-24)

- **AD-30 config formula-inputs deferred to Story 1.3** — `max_frame` / `max_inbound_depth` / `concurrent_pairs` / `safety_factor` not added in 1.1; the config-matrix story (1.3) will own all `companion.*` keys together. (Decision at code review 2026-07-24.) [Dev Notes AD-30; application.yml; CompanionProperties.java]
  **✅ RESOLVED 2026-08-03 (Story 1.3 T2/T5, simplified):** the three tunable AD-30 inputs
  (`max-inbound-depth`/`concurrent-pairs`/`safety-factor`) land in `application.yml` under
  `companion.memory.*`; the pure `MemoryBudget.compute(...)` formula is implemented (AC5).
  `max-frame`/`max-command-length` are NOT config keys — they ARE `SmppFrame.MAX_COMMAND_LENGTH`,
  referenced directly (RELAY-026 single-source; guarded by `Relay026ConstantContractTest`).
- **CODEC-039 / SEC-090 ArchUnit rules have no positive control today** — scaffold form accepted by AC3/AC7 ("locks the boundary before code exists"); SEC-090 (PKIX / `javax.net.ssl`, not just `sun.security`) tightens in Epic 3. [codec/proxy ArchUnit tests]
- **`--enable-preview` COMPILE/RUN not runtime-verified** — wiring present in `smpp.java-conventions`; only the test-JVM path is asserted. Future TestKit compile-arg hardening. [proxy/src/test/.../bootstrap/EnablePreviewArgTest.java]
  **↳ 2026-08-17 refresh (2.2 code review F2):** the COMPILE half is superseded by Story 2.2 T1's
  compiler-enforced gate (`PreviewFeatureCompileGateTest`). The RUN half (`bootRun`/`JavaExec`) remains
  ungated by owner-approved T1 deviation — ledgered below under the 2.2 review heading.
- **`CompanionProperties` has no `tls` / `tls.protocols` null guards** — only `role` is fail-fast-guarded (AC9's one-smoke scope); a tls-absent NPE is a Story 1.3 concern. [proxy/src/main/java/.../config/CompanionProperties.java]
  **✅ RESOLVED 2026-08-03 (Story 1.3 T1):** `tls` is `@NotNull` (clear message) and the class-level
  `CompanionConfigValidator.validateTls` null-guards `tls`/`protocols` before deref — a missing `tls`
  block fails fast with a clear message, not an NPE.
  **⚠️ Attribution correction (2026-08-06 audit):** this "RESOLVED 2026-08-03 (T1)" marker was FALSE at
  the 78e4ff6 merge — Story 1.3's own 2026-08-04 code review (HIGH finding) proved `validateTls` did NOT
  null-guard at merge (it NPE'd on an omitted `companion.tls.*` block). The guard was re-added in the
  2026-08-04 review fix and is retained through the 2026-08-06 pre-pass refactor (still the root-level
  `@NotNull` blind-spot guard, mutation-verified LIVE by `omittedTlsBlockRefusesCleanly`). The ledger
  credited T1 for a guard T1 had removed — a re-occurrence of the false-RESOLVED failure mode; recorded
  here so the timeline is not misread as continuous correctness since 2026-08-03.
- **`contextCloseStopsLifecycleWithinGracefulTimeout` 30s-ceiling assertion is trivial** — stop()-ran IS checked (`isRunning` false); a meaningful upper-bound test lands with the AD-22 body in Epic 4. [proxy/src/test/.../bootstrap/BootstrapLifecycleTest.java]
  **✅ RESOLVED 2026-09-05 (Story 4.2 T4, commit `27d7c7b`; marker added 2026-09-10 by Story 4.4 T6):**
  the bound is meaningful — `contextCloseStopsLifecycleWithinGracefulTimeout` asserts the
  whole-context close lands under 5s (6x inside the 30s phase ceiling; rationale re-signed by
  Story 4.3 T6 for the drain deadline: the empty-registry short-circuit keeps the idle boot fast,
  and the non-idle margin 10s+6s+2s=18s stays inside the ceiling).
- **`BootstrapLifecycleTest` non-web assertion is tautological (forces `.web(NONE)`)** — AD-16 is guarded by OBS-013 + `spring.main.web-application-type: none`; the class-name check can't detect classpath drift. Cosmetic. [BootstrapLifecycleTest.java]
- **`CompanionLifecycle` phase ordering (default `MAX_VALUE` stops first) once a 2nd `SmartLifecycle` lands** — single bean today; Epic 4 manages phases. [proxy/src/main/java/.../bootstrap/CompanionLifecycle.java]
  **[RESOLVED 2026-08-15 (Story 2.2 T6): both lifecycles now carry EXPLICIT phases —
  `ProxyCompanionLifecycle.APP_PHASE = 0` and `RelayServerLifecycle.RELAY_ACCEPTOR_PHASE =
  APP_PHASE + 1000` — so the relay acceptor STOPS first (AD-22 step 1) instead of two default-phase
  beans racing. Pinned by `RelayServerLifecycleTest.relayAcceptorStopsBeforeTheAppLifecycle` (proven
  RED when the `getPhase()` override is removed — mutation M-E). The AD-22 7-step drain BODY itself
  remains Epic 4, as does any further phase management it needs.]**
- **SEC-099 has only a Nimbus floor — other deps unchecked** — AC5 is Nimbus-specific; the OWASP lane is the general scanner. Maintenance concern, not a 1.1 defect. [buildSrc/src/main/kotlin/smpp.dependency-floors.gradle.kts]

## Deferred from: code review of 1-4-compile-time-null-safety-enforcement (2026-07-25)

- **No dedicated NullAway mutation control for the `AnnotatedPackages` line** — the line is implicitly
  guarded by the AC4 positive control (a broken value → the violation stops firing →
  `UnexpectedBuildSuccess`), and the AC4 contract's three enumerated mutation controls are all present.
  Optional: add a 4th `manualFixture(annotatedPackages = false)` variant asserting the build then
  SUCCEEDS. [buildSrc/src/test/kotlin/smpp/companions/buildsrc/gates/NullSafetyGateTest.kt]
- **CODEC-040-blindness fixture verifies declaration-blindness only** — the "blind to the errorprone
  config" case never resolves the `errorprone` configuration (the gate scans only
  `compileClasspath`/`runtimeClasspath`), so it proves the deps don't leak by construction, not that
  they couldn't under a future `extendsFrom` change. Low value (reflects actual gate design); optional
  scope-note in the test name. [buildSrc/src/test/kotlin/smpp/companions/buildsrc/gates/CodecPurityGateTest.kt:90-104]

## Deferred from: story-1-2-smpp-3-4-codec (T1 — command-id source-of-truth, 2026-07-27)

- **RELAY-026 three-way max-frame constant assertion → Story 1.3** — T1 shipped the
  `MaxCommandLengthContractTest` stub pinning `SmppCommandIds.MAX_COMMAND_LENGTH == 65536` (AD-30).
  The full contract — codec-constant ≡ future `MaxDirectMemorySize` formula input
  (`max_frame × max_inbound_depth × concurrent_pairs × safety_factor`) ≡ `companion.*` config default
  all referencing ONE constant — lands when Story 1.3 owns the config keys + formula. (AC4 / RELAY-026.)
  **✅ RESOLVED 2026-08-03 (Story 1.3 T5, simplified):** the proxy-side `Relay026ConstantContractTest`
  guards (AST scan) that proxy main references `SmppFrame.MAX_COMMAND_LENGTH` with no magic `65536`
  literal. `max-frame`/`max-command-length` are NOT config keys (they can only be the codec constant —
  removed as redundant); the formula references the constant directly. The codec stub is the
  constant-side anchor.
- **Planning-doc literal correction pending** — `test-coverage-scenarios.md` CODEC-026 (:221) and
  CODEC-029 (:241) still assert `bind_transceiver = 0x0F` / `0x8000000F` (the `ESME_RINVSYSID` *status*
  code, not a command_id). Story 1.2 implemented the spec-correct `0x09` / `0x80000009` (verified vs
  `docs/SMPP_v3_4_Issue1_2.pdf` §5.1.2 + the jSMPP oracle, CODEC-031). Correct the catalog literals at
  the next planning-docs pass. Not code-blocking.
  **✅ RESOLVED 2026-08-03 (Story 1.3, opportunistic):** `test-coverage-scenarios.md` CODEC-026/CODEC-029
  literals corrected to `0x09` / `0x80000009`.

## Deferred from: code review of 1-2-smpp-3-4-codec (T3 — bind parser + encoder, 2026-07-29)

- **CODEC-024 P2 password `toString()` leak deferred to T6** — `SmppBindRequest` is a `record`, so its
  auto-generated `toString()` renders every component, calling `AsciiString.toString()` on the password
  (which caches a surviving `String`). Logging the PDU object (a plausible relay debug/error path) would
  leak it, and it would FAIL the deferred CODEC-024 P2 "no `String` from password octets" bytecode scan.
  The `AsciiString` password type is the user's 2026-07-28 override (kept); the fix — override
  `SmppBindRequest.toString()` to redact the password — is deferred to T6's CODEC-024 P2 enforcement.
  (Decision at T3 code review 2026-07-29.) [`codec/src/main/java/smpp/companion/codec/bind/SmppBindRequest.java:49`]

## Deferred from: code review of 1-2-smpp-3-4-codec (T4 — golden-vector corpus, 2026-07-29)

- **Golden negative vectors are not a biting oracle — the `CODEC-…` reject tag is never tied to the bytes.**
  `GoldenVectorCorpusTest` skips `assertWellFormedBindPdu` for negatives (`if (!negative)`), so a negative's bytes are
  parsed and discarded; the reject tag is checked for shape only. 2 of 5 negatives (`negative_unterminated_string`,
  `negative_body_shorter_than_fields`) are length-self-consistent with a bind-family `command_id`, so they would pass as
  valid positives if their ` ; reject: ` tag were dropped, and the framer-stage negatives (CODEC-005/008/009) have no
  bite-home in the golden oracle (`SmppFrameDecoderTest` proves those reject paths with its own hand-rolled bytes, not
  the golden vectors). Latent — the vectors are correct today; AC5's literal "tagged with its expected reject outcome" is
  met. **User decision 2026-07-29: defer to T5** — a T5 codec-conformance test will feed each golden negative through the
  real decoder + jSMPP and verify each rejects as tagged (strictly stronger than T4 structural assertions; requires a
  deliberate negative-reject test alongside CODEC-031, which is positive-only field-equality today).
  [codec/src/test/java/smpp/companion/codec/golden/GoldenVectorCorpusTest.java:70-93]
  **✅ RESOLVED 2026-07-30 (Story 1.2 T5):** `BindConformanceTest.negativeVectorRejectsAsTagged` (CODEC-033) now
  feeds every golden negative through the real `SmppFrameDecoder → SmppCodec` pipeline and asserts each rejects/
  awaits exactly as tagged — framer-reject (CODEC-005/008), await (CODEC-009), parser-reject (CODEC-021/022); no
  negative surfaces a typed PDU. (The loader code cited above moved to `GoldenVectors.java` in T5.)

- **No independent per-vector `command_id` pin in the golden loader — membership-only via `SmppCommandIds.isBindFamily`.**
  `GoldenVectorCorpusTest` asserts each positive vector's `command_id` is bind-family but does not pin the specific id
  expected for the named PDU (e.g. that `bind_transceiver_*` carries `0x09`). Deliberate T4 trade-off: it still catches
  the `0x09`↔`0x0F` constant drift (a vector encoding `0x09` would fail `isBindFamily` if the constant drifted to `0x0F`);
  only a wrong-but-bind-family id would slip. Closed by T5's jSMPP decode oracle (CODEC-031), which decodes each vector
  field-by-field and keys on `command_id`. [codec/src/test/java/smpp/companion/codec/golden/GoldenVectorCorpusTest.java:124]
  **✅ RESOLVED 2026-07-30 (Story 1.2 T5):** CODEC-031 (`BindConformanceTest.codecDecodeAgreesWithJsmpp`) decodes
  each golden vector via jSMPP and asserts the `command_id` (and every field) per vector.
- **`bind_transmitter_resp` (command_id `0x80000002`) has no positive golden vector — 5 of 6 `BIND_FAMILY` ids covered.**
  The corpus covers `0x01`/`0x02`/`0x09` (requests) and `0x80000001`/`0x80000009` (responses) but not `0x80000002`.
  The three bind-response ids parse identically (system_id C-octet + optional opaque TLVs) through one decode branch,
  so there is no untested code path; AC5 does not mandate one vector per id, and a 12th vector would be a near-no-op
  against an already-covered path. Add for 6-id symmetry only if desired. [codec/src/test/resources/golden-vectors/]

## Deferred from: code review of story-1-2-smpp-3-4-codec (T7 — JMH microbench, 2026-08-02)

- **PERF-004 (`-prof gc`) is not reproducibly wired — a one-shot manual measurement reverted from the
  committed build.** AC8/PERF-004 requires "`-prof gc` confirms per-op allocation is controlled." The
  committed `jmh {}` block (`proxy/build.gradle.kts:47-53`) sets only `jmhVersion`/`includeTests` — no
  `profilers = [gc]` line — and `CodecMicrobenchmarks` carries no `@Profiler` override (JMH gc profiling
  is CLI/plugin-config-driven, not annotation-driven). The Dev Record confirms `-prof gc` was added
  temporarily to record encode 172.3 B/op, decode 448 B/op, frame 104 B/op, then REVERTED "so default
  throughput runs stay clean"; a fresh `./gradlew :proxy:jmh` yields throughput only and does not
  reproduce the PERF-004 allocation evidence, so a future regression inflating per-op allocation would
  not be surfaced by re-running the committed benchmark. Mild: PERF-006's counting-allocator unit guard
  (`CodecAllocationGuardTest`, PR-tier `:codec:test`) is the durable substitute for the encode path, and
  the Dev Record is transparent about the revert + the substitute. **Deferred:** the no-profilers config
  is a deliberate, documented tradeoff (clean nightly throughput runs); permanently re-wiring `-prof gc`
  (e.g. `profilers = ["gc"]` in the `jmh {}` block, or a documented `./gradlew :proxy:jmh -Pprof=gc`
  invocation) is a design choice, not an unambiguous patch. (Decision at T7 code review 2026-08-02.)

## Deferred from: story-1-3-config-matrix (T5 — AD-30 config half + RELAY-026, 2026-08-03)

- **AD-30 live `ByteBufAllocatorMetric` startup self-check → Epic 2 (decision D1)** — AD-30 bundles two
  assertions: (1) the static RELAY-026 one-named-constant scan (SHIPPED in 1.3 — `Relay026ConstantContractTest`);
  and (2) a startup self-check reading LIVE `MaxDirectMemorySize` via `ByteBufAllocatorMetric` ≥ the
  computed `MemoryBudget` and failing fast (AD-17) if under-budget. The shared `PooledByteBufAllocator`
  (AD-21) + relay wiring land in Epic 2 — they do not exist in 1.3, so there is no live allocator metric
  to read. 1.3 ships the config inputs + formula + the static scan NOW; Epic 2 mounts the live
  self-check when the allocator exists (closes the JVM-flag gap the static scan cannot reach, per AD-30).
  (Decision D1 at Story 1.3 dev-story 2026-08-03.) [proxy/src/main/java/.../config/MemoryBudget.java; ARCHITECTURE-SPINE.md AD-30:235–238]
- **AD-34 per-egress-context cipher intersection → Epic 3 (decision D2)** — AD-34 names "EVERY context
  (ingress server + every egress target + the IdP mTLS client context)" for the empty-intersection
  fail-fast; those `SSLContext`s are built in Epic 3 (`proxy/security/`, package-info-only today). 1.3
  ships the config-side TLS floor (SEC-061) + a config-time intersection against a JDK-default
  `SSLContext`'s supported suites (proves the configured set is non-empty and JDK-supported); the
  per-egress-context intersection DEFERRED to Epic 3 when those contexts exist. 1.3 deliberately does
  NOT half-build SSLContexts in config validation (that would pre-empt Epic 3's SEC-087/088/089 runtime
  vectors). (Decision D2 at Story 1.3 dev-story 2026-08-03.) [proxy/src/main/java/.../config/CompanionConfigValidator.java; ARCHITECTURE-SPINE.md AD-34:259–262]

## Deferred from: code review of 2-1-security-port-contract-validation-slice (2026-08-10)

> All six are LOW-severity hardening in the **test-tier `RopcSlice` adapter** (`proxy/src/test`), owned by the **Epic 3
> production ROPC adapter**. The ratified `proxy/security/` port contract (AC8 immutable henceforth) is clean; these do
> not affect the port shape. Deferred because Epic 3 replaces this slice behind the unchanged port and should ship the
> production-grade version of each.

- **HTTP 429/404/403 → `DenyInvalid` semantic misclassification** [`RopcSlice.java:253`] — conforms to the story's
  explicit AD-11 refinement ("4xx → DenyInvalid"); both deny (identical fail-closed outcome); only the permit label
  differs. Semantic refinement (429=rate-limit, 404=config error, 403=authz → arguably `DenyIndeterminate`) belongs to
  the Epic 3 production verdict mapping. (Code review 2026-08-10.)
- **`execute()` after `close()` leaks the admission permit + skips zeroize** [`RopcSlice.java:117-126`] — use-after-close:
  `tryAcquire()` succeeds then `execute()` throws `RejectedExecutionException` outside the task's `try/catch` → permit
  permanently leaked (silent permanent saturation after `maxInflight` such calls) + password not zeroized. Requires
  use-after-close; trivial `try/catch(RejectedExecutionException){ release(); zeroize(); }` hardening for Epic 3.
- **JWT `typ` header not validated** [`RopcSlice.java:183-196`] — RFC 8725 §3.9 defense-in-depth against token-type
  confusion; signature + iss/aud/exp/nbf are already checked (no `Allow` leak). Not an AC2 requirement. Epic 3 hardening.
- **`AlwaysAllowBindCredentialVerifier` does not zeroize the password** [`AlwaysAllowBindCredentialVerifier.java:20-22`] —
  the stand-in never inspects the secret (always-allow, documented no-op `cancelHttp`); AC5 "on adjudication completion"
  ownership (verifier vs caller/relay) is ambiguous. Resolve with `relay/` wiring / Epic 3.
  **[RESOLVED 2026-08-15, Story 2.2 T7: ownership = the CALLER (the relay), per the T7 subtask.**
  `BindInterceptor` owns `cred.password().zeroize()` on every path — the verdict continuation's `finally`
  (Allow/Deny/exceptional) AND every teardown arm (`cancelAndWipePending()`: retry-bind, ingress/egress
  death, violation — idempotent, RELAY-005-safe), deliberately NOT at `verify()`-return (the Epic-3 ROPC
  adapter reads the secret while its future is pending; `SmppBytes` copies C-octet fields, so the wipe
  can never corrupt the AD-14 forwarded frame). Proven: the Allow-path zeroize assert
  (`BindInterceptorTest.allowForwardsTheOriginalFrameVerbatimToTheConfiguredEgress`) + the
  deny/teardown-path asserts, with mutation N2 (finally-zeroize removed) RED on exactly the Allow-path
  biter.]
- **`close()` does `shutdownNow()` with no `awaitTermination`** [`RopcSlice.java:353-356`] — cosmetic for the throwaway
  test slice (pool-task `finally` blocks still eventually run on daemon VTs); Epic 3 production adapter should drain
  (`awaitTermination` + fail-closed-log on timeout).
- **`asyncRefreshJwks` bypasses the admission gate + unconditionally nulls the cache** [`RopcSlice.java:312-321`] —
  submitted without `tryAcquire` (can exceed `maxInflight` under kid-rotation) and `jwksCache.set(null)` runs before
  re-fetch succeeds. Fail-closed holds; undermines the bounded-pool/cache invariants under the exact load the cache
  smooths. Epic 3 hardening.

## Deferred from: code review of 2-2-stateless-relay-and-a1-session-affinity-smoke (2026-08-12)

- **App-wide stance on `spring.main.lazy-initialization=true` is undecided** (added 2026-08-15, T5b review
  round 2) — with lazy init enabled, NO bean eagerly instantiates: the AD-30 self-check, the AD-17
  bind-time matrix, and (reproduced on Spring Boot 4.1.0) even a ZERO-BRANCH config boot silently instead
  of refusing. Not a T5b regression (the exposure pre-dates it and is app-wide), but the product's
  fail-closed posture (AD-17) is currently opt-out-able by a single Spring flag no artifact addresses.
  Decide app-wide at the architecture/deploy tier (Epic 5): refuse lazy init, or document it as an
  operator-accepted deviation. Not cell-scoped hardening — pinning only the self-check bean eager would
  leave the AD-17 matrix equally bypassed.
  **✅ RESOLVED 2026-09-10 (Story 5.1 T2, commit `4b69a43`) — decision: DOCUMENTED OPERATOR-ACCEPTED
  DEVIATION, no runtime guard.** The Epic-5 decision landed on the flag-contract page:
  `docs/operator-jvm-flag-contract.md` § "Lazy initialization — documented deviation, no runtime guard"
  records the owner decision (2026-09-10) and names exactly what defers to first use under
  `spring.main.lazy-initialization=true` (the AD-30 self-check and the AD-17 bind-time matrix — even a
  zero-branch config boot silently succeeds), with the operator who enables it accepting the deviation.
  No runtime guard exists; a behavioral deferral test was offered and owner-declined the same date
  (spec 5-1 change log). Fail-closed stays the default — the deviation is opt-in and documented at the
  single flag-contract home every `java -jar` launch is contractually launched with.

- **`DirectMemoryBudgetValidator.validate()` silently passes negative-equal inputs** (e.g. `validate(-1,-1)`)
  [`proxy/.../relay/netty/DirectMemoryBudgetValidator.java` — the `validate(long, long)` method] — latent: the sole
  caller feeds a non-negative budget from `MemoryBudget.compute` (which guards `product < 0`) and a ceiling from
  `liveDirectMemoryCeiling()` (explicit `-XX:MaxDirectMemorySize` parsed via `ManagementFactory`, else
  `Runtime.maxMemory()` — NOT `VM.maxDirectMemory()`, removed by Review Decision A). Note the parsing-based read
  can yield 0 (explicit `=0`), which strengthens the proposed guard.
  *(Corrected 2026-08-15, review round 2: the entry previously cited the superseded `VM.maxDirectMemory()`
  mechanism and a stale line anchor from the pre-Decision-A implementation.)*
  The method is a public static utility with no documented precondition; a `budget < 0 || liveCeiling <= 0` guard
  would convert the silent pass into a fail-fast. Upstream-guarded today, so not blocking.
- **No mechanical guard forces the Epic-3 widening of the mode-b self-check**
  [`proxy/.../relay/netty/DirectMemoryBudgetStartupCheck.java:34-44`] — `afterPropertiesSet()` no-ops unless
  `reverse.mode-b` is set (slice-correct for Story 2.2). The widen-to-forward/mode-a/c requirement lives on the
  load-bearing Javadoc/dev-notes, but no test/tracker bites if Epic 3 wires a non-mode-b relay allocator without
  widening the guard (AD-30's JVM-flag gap reopens for that cell). Proposed ArchUnit guards were unsound (the
  allocator `@Bean` is unconditional → would false-positive on every forward boot). Track via a sprint-status
  `action_item` anchored to the Epic 3 relay story.

  **✅ RESOLVED 2026-08-15 (Story 2.2 T5b, operator decision):** the self-check is now UNCONDITIONAL — the
  mode-b guard is gone; the check runs for every role×mode cell (every cell relays; the AD-17 constructor
  guarantees exactly one cell). No Epic-3 widening will ever be needed. The mechanical bite exists:
  `DirectMemoryBudgetStartupCheckTest.forwardAWithHugeBudgetRefusesToStart` boots a forward.mode-a full
  context with an over-ceiling budget and asserts the refusal — proven RED when the mode-b guard was
  reintroduced (mutation M2). Over-budget severity now follows `companion.memory.budget-check: fail | warn`
  (default `fail` — unchanged behavior; `warn` = loud accepted-risk banner + start). Spine AD-30 amended;
  see the `.memlog.md` 2026-08-15 entry.

## Deferred from: code review of 2-2-stateless-relay-and-a1-session-affinity-smoke (T6, 2026-08-15)

- **T6 wiring seam (`.childHandler` / `applyToIngress` call sites) has no RED-on-neuter pin**
  [`proxy/.../relay/netty/RelayServerLifecycle.java:87-88`] — dropping either line from `start()` keeps the
  whole suite GREEN: the full-boot test's TCP-connect probe cannot see an empty pipeline, `AUTO_READ=false`
  means nothing reads pre-T8, and the `ServerBootstrap` is a local variable (no structural pin either).
  Behaviorally unobservable until handlers exist. Bites from T7 (`BindInterceptor`) / T9 (the A-1 smoke
  drives real PDUs through the acceptor); **T7's review checklist must confirm a dropped wiring line goes RED.**
- **`RelayServerLifecycle.stop()` quiesces the shared event loop at acceptor phase (RELAY_ACCEPTOR_PHASE)**
  [`proxy/.../relay/netty/RelayServerLifecycle.java:113-115`] — from T7 every per-bind egress connection
  registers on the SAME `relayEventLoopGroup` bean, so acceptor-stop terminates all established legs before
  any app-phase drain could run; the javadoc's "owns only the acceptor window" vs "quiesce the shared event
  loop" tension resolves only when Epic 4's AD-22 7-step drain re-authors this stop body. Spec-mandated today
  (the T6 checkbox pins exactly this stop: close acceptor → `shutdownGracefully` awaited); recorded so T7
  review + Epic 4 own the ordering consciously.
  **✅ RESOLVED 2026-09-04 (Story 4.2 T2, commit `fe1fefb`; marker added 2026-09-10 by Story 4.4 T6):**
  the stop body was re-authored acceptor-close-only — the shared loop SURVIVES the acceptor phase
  (the deny continuations need it); the quiesce moved to the AD-22 coordinator's final step. Pinned
  by `RelayServerLifecycleTest.relayAcceptorStopsBeforeTheAppLifecycle` (the phase order) and — the
  loop provably LIVE post-stop — `.lateBindOnAnEstablishedSocketIsDeniedAndFreshConnectsAreRefused`
  (Story 4.3 T4, commit `6f38a74`: the OBS-017 gate's fail-closed deny executes on the surviving loop).
- **`shutdownGracefully()` default 2s quiet period costs every mode-b context close ≥2s**
  [`proxy/.../relay/netty/RelayServerLifecycle.java:115`] — no-arg = 2s quiet / 15s cap, awaited
  `syncUninterruptibly()`: ~+8-10s across the suite's mode-b boots (full suite 47s), 2s per production
  shutdown, up to ~17s of the 30s per-phase window. A documented deliberate choice (javadoc cites Netty's
  defaults); becomes a mini-drain feature once in-flight PDUs exist. Revisit with the Epic-4 drain work
  (or pass an explicit 0-quiet / shorter window then).
  **✅ RESOLVED 2026-09-04 (Story 4.2 T2, commit `fe1fefb`; marker added 2026-09-10 by Story 4.4 T6):**
  with the acceptor stop no longer quiescing the loop at all, the no-arg 2s-quiet/15s-cap awaited
  close is gone from every context close — the quiesce now lives once, at the app-phase coordinator,
  with EXPLICIT short args (100ms/2s;
  `ProxyCompanionLifecycleTest.theWalkOrderAndExplicitQuiesceAreSourcePinned` pins "never the
  no-args default"), and the acceptor-side stop is bounded by
  `RelayServerLifecycleTest.stopInvokesCallbackAndReleasesPort`.
- **Wildcard listener posture: the acceptor binds `0.0.0.0` with no bind-host key, connection cap, or idle
  timeout** (owner decision 2026-08-15, T6 code review) [`proxy/.../relay/netty/RelayServerLifecycle.java:89`;
  `ProxyCompanionProperties.Bind` is port-only] — accepted channels are inert-but-never-reaped until T7/T8
  (`AUTO_READ=false`, no handler): an unauthenticated, unbounded socket sink on every interface for a real
  mode-b boot. **Deferred to Epic 3**: the slice is in-JVM/loopback until then; Epic 3 adds bind-host +
  listener hardening (including the connection-cap decision) when it wires the production acceptors.
  **↳ 2026-08-17 refresh (2.2 code review F13):** the "inert" rationale is stale as written — post-T7/T8 an
  uncapped accept creates a LIVE coupled pair (registry entry + adjudication + SMSC egress connection + pooled
  buffers per bind), not an inert socket, so the unbounded-accept sink now allocates real per-connection
  resources. The Epic-3 deferral itself STANDS (owner 2026-08-15); this note only sharpens its weight — the
  connection-cap decision should account for coupled-pair memory residency (AD-30), not just socket count.
  **✅ RESOLVED 2026-08-26 (Story 3.3 T6, commit `35fd64d`; ledger marker added 2026-08-29 by Story 3.4 T7 — the
  work landed with 3.3, the entry was left unmarked):** the listener hardening landed — `companion.bind.host`
  (`@NotNull`+`@NotBlank`; default `0.0.0.0` = the pre-3.3 all-interfaces behavior, with the yml comment directing
  an internet-leg listener to a scoped value) replaces the keyless wildcard bind, and `ConnectionCapHandler` rides
  the acceptor's server pipeline (over-cap accept → `closeForcibly()` + WARN; the live count decrements
  exactly-once per child `closeFuture`). The cap reads `companion.memory.concurrent-pairs` DIRECTLY — the AD-30
  budget input itself, which is exactly the coupled-pair memory-residency accounting the refresh above demanded
  (the separate `bind.max-connections` knob and the cap≤budget validator guard were retired mid-review as a
  two-knobs-one-number drift surface; memlog 2026-08-26). Pinned by the `TlsModesLoopbackE2eTest` F13 cap row
  (mutation M6 RED-on-neuter). NOT claimed: this entry's third clause — an idle timeout for the accepted-but-
  never-binding socket — did not land (no idle handler exists in `relay/`); post-cap such a leg still holds its
  slot indefinitely, and that clause re-homes to the Epic-4 RELAY-020/021 timeout round with F10/F14.
  **✅ RESOLVED 2026-09-09 (Story 4.4 T4, commit `267abb8`; marker added 2026-09-10 by Story 4.4 T6):**
  the third clause landed — the `companion.bind.pre-couple-idle-timeout` watchdog bare-closes the
  accepted-but-never-binding socket at the configured window, and its close is what
  `ConnectionCapHandler`'s `closeFuture` release rides (the slot is reclaimed for the next accept).
  Pinned by `BindInterceptorTest.idleWatchdogBareClosesTheNeverBindingSocket` and
  `ConnectionCapHandlerTest.idleWatchdogReclaimReleasesTheCapSlotForTheNextAccept` (the first direct
  cap-handler-level coverage); PERF-2's coupled-idle-pairs-never-reaped negative is
  `BindInterceptorTest.coupledIdlePairIsNeverReapedByTheIdleWatchdog`. The catalog row is RELAY-028.

## Deferred from: owner notes during Story 2.2 T7 + owner-FIXME round (2026-08-16)

- **Refactor `BindInterceptor` to an explicit Strategy/state-object shape** (owner note 2026-08-16)
  [`proxy/.../relay/BindInterceptor.java`] — the interceptor's control flow is an implicit state machine
  branched in-method (`onRequest`/`onVerdict`/`channelInactive`/`exceptionCaught` each re-derive the state
  from the registry). Candidate state set, as the owner named it plus what the code actually encodes:
  `not-registered` (no `ConnectionRegistry` entry — before the first bind / after teardown),
  `not-spliced` (entry exists, handshake in flight — itself three sub-phases today: ADJUDICATING while
  `pendingVerdict != null`, CONNECTING between the Allow verdict and the egress listener, and
  AWAITING-BIND_RESP once `EgressLeg` is attached but `answered == false`), `spliced` (the AD-25 flip —
  T8's plane), and the transient terminal `tearing-down` (the entry's CAS mark). `EgressLeg.answered` is a
  per-leg mini-state of the same machine. A Strategy refactor (per-state handler objects replacing the
  if/else chains) would make illegal transitions unrepresentable instead of comment-enforced.
  **Revisit AFTER T8 lands** — T8 owns the flip and the post-flip plane, so the complete state set only
  becomes visible then; refactoring now would churn twice. Design constraint to reconcile: AD-32
  deliberately made the REGISTRY ENTRY the "bind in flight" predicate ("the entry's state, not a separate
  boolean") because the EgressLeg/T8 handlers and the teardown racers all share that one cross-handler
  truth — an explicit per-interceptor state field must either derive from it on every read or risk
  drifting from it (state duplication across the two legs + the continuation). Behavior-preserving bar:
  the 10 `BindInterceptorTest` behaviors (RELAY-004, both AD-33 arms, RELAY-002c, AD-14 verbatim,
  fail-closed, late-verdict no-op) stay green unchanged.

## Deferred from: owner note during Story 2.2 T8 review (2026-08-16)

- **Unify the pair-state vocabulary on `couple`-variants; retire `splice`/`flip` as state terms**
  (owner note 2026-08-16, T8 review) — today the CODE predicate is `ConnectionEntry.spliced()` /
  `flipSpliced()` (the AD-25 flag, the only runtime state) while the PROSE mixes three vocabularies:
  "coupled pair" (the ingress↔egress pairing, AD-8/AD-9 — broader than the flag: a pair is coupled
  from optimistic registration, RELAY-006), "pre-couple/post-couple" (the window, ≡ pre-flip/post-flip
  — the same instant), and "the flip"/"the splice" (the transition). Owner direction: ONE vocabulary,
  `couple`-variants (`coupled()` / `couple()` / pre-couple / post-couple), avoiding `splice`/`flip` in
  code and relay prose. **Rename blast radius:** the `spliced` field + both methods
  [`proxy/.../relay/ConnectionEntry.java:52,61-74`]; javadoc/comment prose across `RelayHandler`,
  `BindInterceptor`, `ConnectionRegistry`, both initializers; test names + helpers
  (`RelayHandlerTest.flipsOnlyOnDecodedRok…` / `coupleAndFlip()`, `ConnectionRegistryTest`'s
  `flipSpliced` CAS pins, `RelayPipelineInitializersTest`); the 2-2 story file's prose. **Two decisions
  the round must make first:** (a) the BINDING spine itself speaks splice/flip — AD-25's rule text
  ("the splice flag is flipped by exactly one unit"; the AD is literally titled "Bind→splice
  transition state machine") and AD-2's title ("coupling + framed-ByteBuf splice") — so renaming only
  the code re-creates the same code/prose split one level up; a full unification needs in-place spine
  amendments + `.memlog.md` entries (the contract-amendment discipline). (b) Whether the SEEDED
  `SpliceObserver` seam + its 4 methods rename too (`onFramedPdu` is already couple-neutral; the type
  name is not) — that is a ratified-contract change rippling through ARCHITECTURE-SPINE.md AD-27,
  `epics.md`, the TEA docs, and the readiness report (the 2026-08-11 `onByteTransfer` drop is the
  precedent for the amendment path). **Timing:** a standalone mechanical round AFTER Story 2.2
  completes (T9–T11 + their reviews still cite the current names; renaming mid-story churns review
  diffs twice) and BEFORE Epic 3 widens the relay surface; re-run the full mutation pass after — a
  rename can silently de-target RED-on-neuter biters (N1's neuter site is the `flipSpliced()` call).
  Pairs naturally with the T7-noted Strategy/state-object refactor above — do them together so the
  state names are chosen once.
- **Split `RelayHandler` — it is two direction-dictated state machines in one class** (owner note
  2026-08-16, T8 review) — the single class branches on its `direction` field at every
  pre-couple decision point, encoding two different per-leg machines: the EGRESS handler is the
  flip reader + AD-32 classifier (decoded ROK `bind_resp` → flip; `generic_nack` check on the one
  opaque header read → case-4 verbatim forward; other violations → close, letting `EgressLeg`'s
  AD-33 collapse run), while the INGRESS handler is the violation delegator (pre-couple non-bind →
  `BindInterceptor.teardownForPreCoupleViolation`, the cancelHttp+zeroize seam). Only the POST-flip
  plane is genuinely symmetric (opaque splice, write-completes-gates-read, low-water re-arm,
  pair teardown, exactly-once close). Branch sites today: `RelayHandler.channelRead` (the
  `direction == EGRESS && getInt(4) == GENERIC_NACK` conjunct and the `direction == INGRESS`
  delegation arm) and `peerOf()`. **Candidate shape:** two classes (`RelayIngressHandler` /
  `RelayEgressHandler`) over one shared post-couple splice component — the initializers already wire
  per-leg instances, so the split has ZERO wiring cost (`RelayIngressInitializer` /
  `RelayEgressInitializer` each instantiate their own), and it mirrors T7's own answer to the same
  asymmetry (the nested per-leg `BindInterceptor.EgressLeg`). **Constraints for the round:** the 12
  `RelayHandlerTest` behaviors stay green unchanged-in-intent (the real-pipeline discipline means the
  harness itself may need the class split mirrored); `RelayPipelineInitializersTest` pins
  `RelayHandler.class` by name and must be re-pointed deliberately (not silently); the
  `CLOSE_REASON`/`CLOSE_FIRED` attribute keys are class-scoped — two classes get two key namespaces
  (harmless: one handler per leg, but the marker init must move to both); the flip's structural
  single-site property (the ingress leg can never see a decoded `bind_resp`) should become
  structural-by-TYPE, which a split makes stronger — the flip call site exists only in the egress
  class. **Timing:** same combined post-2.2 / pre-Epic-3 cleanup round as the Strategy/state-object
  refactor and the couple-vocabulary unification above — all three touch the same cluster; do them
  once, together, with the full mutation pass re-run afterward.
- **Split `BindInterceptor` by ROLE — the forward and reverse bind-handshake roles are significantly
  different** (owner note 2026-08-16, T8 review) — today the interceptor is reverse.mode-b-ONLY by
  construction (the constructor refuses to build without `companion.reverse.mode-b.smsc`; every bind
  routes to the single configured egress, NO allow-list, NO routing table — the 2.2 slice scope), but
  the binding spine's FORWARD role adds materially different control-plane semantics when Epic 3
  wires it: the AD-29 1:1 routing table (`system_id` allow-list → the single egress target), the
  routing-miss deny arm (AD-11 fail-closed, AD-33-collapsed — this story explicitly deferred it to
  Epic 3 as "inapplicable to this reverse.mode-b slice"), per-target egress selection
  (`tlsContextId`, AD-34 per-egress cipher contexts), and forward-mode variants of the acceptor
  wiring. Growing the ONE class with `role ==` branches would fork every method; a split
  (per-role interceptors over the shared handshake skeleton — adjudication + `ScopedValue`
  `RequestContext`, the AD-33 deny synth, caller-owned zeroize, RELAY-004 retry-guard, the pinned
  teardown ordering) keeps each role's illegal states unrepresentable. **Enabler:** AD-17 guarantees
  exactly ONE role×mode cell per deployment, so `RelayIngressInitializer` can select the interceptor
  implementation at WIRING time — no runtime role branching anywhere on the hot path. **Split the
  DECISION from the EXECUTION:** choose the seam (shared base vs composed handshake component vs the
  queued Strategy/state-object shape) in the combined post-2.2 cleanup round, but EXECUTE the split
  when Epic 3's forward role actually lands — today a split yields a one-implementation strategy
  (speculative), and the state-machine refactor above is the better vehicle for the shared skeleton.
  **Bar:** the 10 `BindInterceptorTest` behaviors stay green unchanged-in-intent; the reverse.mode-b
  path must NOT grow an allow-list arm (2.2 AC2's scope note is slice-scoped, not contradicted);
  the RELAY-004/AD-33/zeroize pins are role-INDEPENDENT and belong in whatever shared skeleton
  survives. Related: `RelayServerLifecycle` carries the same mode-b-scoping question for Epic 3's
  acceptor widening.
- **Extract a `ConnectionEntry` STATE MANAGER — the handlers call it, it decides, it delegates the
  work back** (owner note 2026-08-16, T8 review) — today the pair's state machine is distributed
  across ~10 decision sites (`BindInterceptor.onRequest`/`onVerdict`/`denyAndTeardown`/
  `channelInactive`/`exceptionCaught`, `EgressLeg.channelRead0`/`channelInactive`,
  `RelayHandler.channelRead`/`channelInactive`/`exceptionCaught`) that each re-derive state from the
  registry entry and branch in-method; each handler knows the WHOLE machine. Owner direction: extract
  one class that MANAGES `ConnectionEntry` state — the handlers/interceptor CALL it, the MANAGER
  decides what to do, and DELEGATES the work back to the interceptor/handler (policy centralizes;
  the wire-effect mechanism — writes, closes, read-arming, `cancelHttp`, zeroize — stays in the
  handlers, which own the `ChannelHandlerContext`s). **Two implementation variants to weigh:**
  (1) a SINGLE manager covering both forward+reverse scenarios, vs (2) DISTINCT managers per role.
  Variant choice is the SAME decision as the `BindInterceptor` role-split note above at a different
  altitude — role split at the interceptor level vs at the manager level; treat them as ONE fork, not
  two. Mechanically, "delegates the work back" needs an executor-facing port (manager holds
  references to the interceptor/handler arms) OR the manager returns a sealed decision the caller
  executes — the latter avoids the circular manager↔handler dependency; record which when chosen.
  **Thread-bounding (the owner's explicit design axis): bound the code by the threads it rides.**
  Facts to design against: ALL entry/registry transitions today ride ONE Netty event loop per pair
  (AD-2 same-loop coupling — the per-bind egress `Bootstrap` groups on the ingress channel's loop),
  which is exactly why two CAS-once `AtomicBoolean`s + a `volatile` egress suffice (CAS only for the
  cross-leg/teardown race); the ONE off-loop entry point is the verdict continuation
  (`whenComplete` → `channel.eventLoop().execute(...)` hop) coming off the verifier's bounded VT
  executor (AD-5/AD-28 — `ScopedValue` `RequestContext` bound at verify-time, control plane). The
  extraction should make that confinement FIRST-CLASS: manager = event-loop-confined policy (like the
  handlers), with the continuation hop as its single off-loop entry; anything VT-side (adjudication
  kickoff) stays in the interceptor's control-plane half. **Two cautions:** (a) the POST-FLIP SPLICE
  is the hot path — every spliced PDU must remain a flag-read + forward, not a manager consultation
  (a virtual dispatch per PDU is a PERF regression Epic 6 would catch late; keep the manager on the
  handshake/teardown plane, or prove the indirection negligible); (b) AD-8 pins "the ONLY mutable
  runtime state is the ConnectionRegistry" — the manager must be POLICY over the registry's STORAGE,
  not a second state copy (the AD-32 rule "the entry's state, not a separate boolean" applies to the
  manager itself); absorbing the registry INTO the manager is an AD-8-adjacent restructuring that
  needs a spine note. **Timing + precedence:** same combined post-2.2/pre-Epic-3 round, and make this
  decision FIRST — it is the umbrella the Strategy/state-object, direction-split, and role-split
  notes fold into (they become "what the manager's executors look like"). **Bar:** the 10
  `BindInterceptorTest` + 12 `RelayHandlerTest` behaviors green unchanged-in-intent; RELAY-005/006
  idempotence + no-orphan pins survive; the CAS-once triggers (`onBindAccept` at the flip,
  `onConnectionClosed` exactly-once) stay exactly-once; RELAY-007 jcstress (nightly) targets the
  manager unchanged if the registry survives as storage.

## Deferred from: code review of 2-2-stateless-relay-and-a1-session-affinity-smoke (2026-08-17)

- **Relay-side adjudication-deadline enforcement (verdict-timeout arm) [F14|low]** — the relay computes and
  ships `companion.bind.adjudication-deadline: 4s` (fail-fast positivity guard included) but arms no timeout:
  its only consumer is `RequestContext.deadline` (`BindInterceptor.java:242-244`), so a never-settling verifier
  future pins the registry entry, the original bind frame, and the legacy client's socket until the client
  disconnects/rebinds/violates. Owner-deferred in story T7 honest-scope note (c) (2026-08-16, "the
  RequestContext deadline … is the verifier's budget"). Ledgered here under its own name because the catalog's
  RELAY-020 tag (`test-coverage-scenarios.md:435`) names a DIFFERENT scenario — post-Allow egress
  connect-refused no-hang — which T7 already implemented. Design fork when picked up:
  complete-exceptionally-at-deadline vs deny+teardown, and whether that obligates `VerdictRequest` to promise
  settlement on `cancelHttp()` (interlocks with review finding F7's frame-ownership question). Natural home:
  the later Epic-2 story / Epic 4 alongside RELAY-020/021 (story Out of scope :339).
  **✅ RESOLVED 2026-09-09 (Story 4.4 T3, commit `28b65d7`):** the deny+teardown arm landed, relay-side.
  `BindInterceptor.adjudicate` arms a per-channel scheduled task (the package-private `ChannelTimer`
  seam; production = `channel.eventLoop().schedule` — AD-2) at the configured `adjudication-deadline`;
  the fire body re-checks first (entry absent / tearing-down / coupled → no-op — convergence, not
  cancellation) then routes `denyAndTeardown(..., BIND_REJECTED)` through the one AD-32 teardown path
  (`cancelHttp` settles the pin `DenyIndeterminate`; the port was NOT amended — see the F7 decision
  below). Pinned by `BindInterceptorTest.neverSettlingVerifierIsDeniedAtTheConfiguredDeadline` (deny
  on the wire, entry released, `cancelHttp()==1`, zeroized, no `onBindReject`, armed delay == the
  configured millis), `.lateAllowAfterTheDeadlineFiredIsANoOpThatNeverCouples`,
  `.clientCloseThenTimerFireIsASingleTeardown`, and
  `GracefulShutdownRacesTest.deadlineTimerRacingSigtermConvergesOnDenyNeverCouples` (the
  deadline×SIGTERM race on the real stack). The catalog row is RELAY-027.

- **Ingress-leg `bind_*_resp` handling [F1|medium]** — a decoded bind response arriving on the INGRESS leg is
  released and dropped (`BindInterceptor.java:188-197`): no AD-32 bare-close pre-flip, no splice post-flip
  ("never a silent drop", spine :80 / AC7 :136); no test covers either window. **Owner (2026-08-17): defer** —
  the drop is kept (it incidentally seals the client-forged-ROK flip window: a forwarded pre-flip ROK would
  flip the pair without SMSC consent via `Relayer.channelRead:126-137`, so any future fix must bare-close
  pre-flip, not forward); the AD-32 letter + post-flip splice question rides with RELAY-020/021 in the later
  Epic-2 story.
  **✅ RESOLVED 2026-09-09 (Story 4.4 T2, commit `a409866`) — the PRE-COUPLE half this entry owns:**
  the silent drop is gone — a client-sent `bind_resp` pre-couple now takes the AD-32 bare-close
  (release frame → `beginTeardown` → stash `PRE_COUPLE_NON_BIND_PDU` → close legs, NO response PDU —
  the forged-ROK window stays sealed). Pinned by
  `BindInterceptorTest.clientBindRespBeforeAnyBindBareClosesWithNoResponse` and
  `.clientBindRespMidAdjudicationBareClosesCancelsAndZeroizes` (cancel called, zeroized, entry gone,
  `onBindReject` NOT fired, frame released exactly once). The post-couple plane needs no fix: past
  the couple the ingress leg IS the relay data plane (`CoupledRelayHandler` forwards every framed
  PDU — `smscRokBindRespIsForwardedVerbatim` / `smscNonRokBindRespIsForwardedVerbatimNotCollapsed`
  pin the egress-side forward verbatim), so "no silent drop post-flip" holds by construction.
- **Verdict-future frame ownership on cancellation [F7|medium]** — the `whenComplete` continuation is the only
  releaser of the in-flight `req.originalFrame()` (`BindInterceptor.java:271-274`); the four teardown arms'
  `cancelAndWipePending` (:336-347) never releases it, and the ratified port (`VerdictRequest.java:26-30`) does
  not promise `future()` settles on `cancelHttp()` — a never-settling cancelled verdict leaks one pooled direct
  buffer per abandoned adjudication (also: `eventLoop().execute()` rejection during loop shutdown strands the
  closure). **Owner (2026-08-17): defer to Epic 3** — latent under AlwaysAllow (pre-completed future); decide
  port-amendment (promise settlement on cancel — touches the AC8 ratified-immutable port) vs relay-side
  ownership (release at teardown, CAS/flag against the onVerdict racer arm :289) when the ROPC adapter can
  actually strand a future.
  **✅ DISPOSITION 2026-08-29 (Story 3.4 T7, closing the story's D4 fork): RE-HOMED to the Epic-4 RELAY-020/021
  timeout round — NOT absorbed relay-side.** The leak is closed at the SOURCE for the production adapter:
  `RopcBindCredentialVerifier` carries Story 3.2's AC5 settlement guarantee — "the adapter guarantees
  `future()` settles (fail-closed) after `cancelHttp()` — the port itself is silent on settlement, so promising
  it is additive, and it resolves the relay's cancelled-verdict frame leak at the source" —
  (`RopcVerdictRequest.cancelHttp()` completes the pin `DenyIndeterminate` on every path), and since the
  Story 3.4 T6 absorption every teardown routes through `RelayStateManager.beginTeardown`, whose single-sited
  hygiene calls exactly that
  `cancelHttp()`; the continuation therefore always runs and releases the frame on its losing-race no-op arm.
  The port-amendment arm was out of bounds for 3.4 anyway (the story freezes the AD-12 port shape), and the
  relay-side absorb arm (release at teardown + a racer flag, one pin) was consciously not taken mid-refactor —
  the frame is deliberately not entry state. RESIDUE for Epic 4: a verifier that violates the settlement
  discipline can still strand one pooled buffer per abandoned adjudication (the port stays silent) — it
  interlocks with F14 exactly as F14's entry above anticipates ("whether that obligates `VerdictRequest` to
  promise settlement on `cancelHttp()`").
  **🟡 DECIDED 2026-09-10 (Story 4.4 T6, per AC8):** the port is NOT amended — the AC8
  ratified-immutable `VerdictRequest` stays silent on cancel-settlement. The F14 relay-side arm
  (T3, `28b65d7`) CONSUMES `cancelHttp()` through the single-sited `beginTeardown` (its pin settles
  `DenyIndeterminate`, so the continuation always runs and releases the frame on its losing-race arm
  — the production adapter's AC5 guarantee holds), and the discipline-violating-verifier
  single-buffer strand stays a DOCUMENTED RESIDUAL of this entry (a verifier whose `future()` never
  settles after `cancelHttp()` leaks one pooled buffer per abandoned adjudication; AlwaysAllow
  pre-completes, ROPC settles per AC5).
- **Egress connect-phase bounding (blackholed SMSC) [F10|medium]** — the per-bind egress `Bootstrap` sets no
  `CONNECT_TIMEOUT_MILLIS` (`BindInterceptor.java:400-406`): a blackholed endpoint (SYN drop) hangs the legacy
  socket ~30s (Netty default, pinned 4.2.16.Final) while the 4s `adjudication-deadline` never bounds TCP
  establishment (~7.5x PERF-3's 2-5s fail-closed budget); RELAY-020-as-written (connect-refused, RST fails
  fast) passes without the option. **Owner (2026-08-17): defer** — folds into the RELAY-020/021 timeout work
  in the later Epic-2 story; ~30s worst case accepted for the plaintext test-tier slice.
  **✅ RESOLVED 2026-09-09 (Story 4.4 T1, commit `f60b82d`):** `RelayChannelOptions.applyToEgress`
  sets `ChannelOption.CONNECT_TIMEOUT_MILLIS` derived from
  `companion.bind.adjudication-deadline` (no new knob — the F13 one-number precedent), so a
  SYN-blackholing SMSC fails the dial at the deadline instead of Netty/OS's ~30s default. Pinned by
  `RelayChannelOptionsTest.connectTimeoutMillisDerivesFromTheAdjudicationDeadline`,
  `.egressBootstrapCarriesTheIdenticalSubstrate` (the flipped egress-only pin), and
  `BindInterceptorTest.blackholedEgressFailsAtTheDerivedConnectBoundAndCollapses`. The catalog
  amendment is the dated Status marker inside RELAY-020.
- **`EGRESS_CONNECT_FAILED` / `BIND_REJECTED` CloseReasons never fire [F9|low]** — `denyAndTeardown`
  (`BindInterceptor.java:321-333`) stashes no reason and `ConnectionRegistry` clears the entry attr before
  close, so deny/connect-fail closes surface as `OTHER` (the other 5 dead values are documented
  not-fired-by-design in the 2.2 Debug Log :742-757). **Owner (2026-08-17): defer to Epic 4** — firing
  semantics decided when the metrics observer consumes the taxonomy (needs hoisting the RelayHandler-private
  CLOSE_REASON key `RelayHandler.java:83-84` + a deny-variant→value mapping; may amend the ratified
  not-a-must-fire-list contract).
  **✅ RESOLVED across two landings (marker added 2026-09-10 by Story 4.4 T6):** the taxonomy was
  hoisted and the reasons FIRE. Story 4.1 T4 (commit `66d3a26`, 2026-09-03) hoisted the close-reason
  key and made the EgressLeg collapse stash its reason — `EGRESS_CONNECT_FAILED` pinned by
  `RelayEgressHandlerTest.egressPreCoupleNonBindPduIsNotLeaked` and
  `.headerOnlyBindRespTearsDownViaDecodeErrorNeverReachingIsOk` (the "4.1 T4 hoist" assertions);
  Story 4.4 T3 (commit `28b65d7`, 2026-09-09) armed the deadline deny that stashes `BIND_REJECTED` —
  pinned by `BindInterceptorTest.neverSettlingVerifierIsDeniedAtTheConfiguredDeadline`.
- **`onFramedPdu` pre-couple firing vs seam contract [F11|low]** — the interface javadoc says "pre- or
  post-couple" (`SpliceObserver.java:30-36`) but the sole fire site is post-flip
  (`RelayHandler.java:197`); the AD-14 verbatim bind forward (`BindInterceptor.java:427`) and the `bind_resp`
  forward (:511) cross uncounted (deny-synthesis + generic_nack forward likewise). **Owner (2026-08-17): defer
  to Epic 4** — folds into the PDU-count metric semantics decision (fire at the handshakes — flips three pinned
  tests RED — vs amend the javadoc to post-couple-only).
  **✅ RESOLVED 2026-09-03 (Story 4.1 T4, commit `66d3a26`; marker added 2026-09-10 by Story 4.4 T6):**
  the javadoc-amendment arm was taken — `RelayObserver.onFramedPdu` now documents "post-couple only"
  (the pre-couple bind-handshake plane — the AD-14 verbatim forward, the deny synthesis, the
  generic_nack forward — stays uncounted BY DESIGN), so the three pinned tests never flipped. The
  contract is pinned by `RelayObserverShapeTest` (the four-method interface + signature rows) and
  the fire-site path by `ThrowingObserverHardeningTest.throwingOnFramedPduStillForwardsTheFrame`
  (the sole fire site is `CoupledRelayHandler.relayFramedPdu`, post-couple by construction).
- **RELAY-014 backpressure behavioral test (re-affirmed) [F16|low]** — the writability CONDITION and the
  `channelWritabilityChanged` low-water body (`RelayHandler.java:200,219-231`) have no behavioral test (the
  re-arm happy path IS exercised on real sockets — multi-roundtrip traffic needs it; the forward itself is
  unconditional). **Owner (2026-08-17): RELAY-014 deferral re-affirmed** (catalog
  `test-coverage-scenarios.md:405-409`); ledgered here so it stops living only in the story's Out-of-scope.
- **AC9/AI-8 RUN-half `--enable-preview` gate deviation [F2|low]** — owner-approved T1 deviation
  (`PreviewFeatureCompileGateTest.java:29-33`; story Completion Notes :961-967): the RUN wiring
  (`bootRun`/`JavaExec`) is intentionally ungated; COMPILE + TEST are compiler-enforced. **Owner (2026-08-17):
  ledger here** (this entry); AC9 text left as-is with the story Completion Note as the recorded deviation;
  the stale pre-2.2 ledger line refreshed (see the ↳ note above).

## Deferred from: code review of 3-2-oidc-ropc-bind-adjudicator (2026-08-19)

- **Hostless OIDC provider-url passes the scheme-only `isHttps` check [low|pre-existing]** —
  `https://` or `https://:8443` binds and boots; `CompanionConfigValidator.requireOidc`
  (proxy/src/main/java/smpp/companion/proxy/config/CompanionConfigValidator.java:295-297) checks
  scheme only, never `URI.create(...).getHost() == null`. 2.1-era guard re-hung on the reverse
  validators by story 3.2 T1 (not introduced there). T2's discovery/HttpClient build fails
  confusingly on the hostless URL — add the host check when T2 lands (story 3.2 Task 2) or 3.3.
  Found by code review 2026-08-19 (Edge Case Hunter layer).
  **✅ RESOLVED 2026-08-19 (Story 3.2 T2 user-directed FIXME pass):** `Oidc.providerUrl` is now
  URI-typed and `requireOidc` refuses hostless URLs at bind time (SEC-053/054 message,
  `sec053_hostlessOidcProviderUrlRefuses` binds the exact bad value); the discovery build no
  longer validates shape at all.

## Deferred from: owner note during Story 3.2 T2 FIXME pass (2026-08-19)

- **Evaluate an OIDC-discovery/parsing library to replace the hand-rolled
  `OidcStartupDiscovery.{probe,parseDocument}` [low|working-and-tested, but decide BEFORE T4/T5]** —
  the current probe parses the discovery document with raw Nimbus `JSONObjectUtils` string-get
  (proxy/src/main/java/smpp/companion/proxy/security/OidcStartupDiscovery.java `parseDocument`).
  Preferred candidate: `com.nimbusds:oauth2-oidc-sdk` — `OIDCProviderMetadata.parse(json)` (typed
  issuer/endpoints/grant-types, same vendor as the pinned nimbus-jose-jwt 10.9.1, a superset of
  it). Timing: decide before T4 (JWKS) and T5 (RFC 7662 introspection) land — the same SDK ships
  both, so adopting it once avoids three parallel hand-rolled parsers; after T4/T5 the migration
  cost only grows. Constraints the swap must satisfy: (a) `probe` KEEPS the JDK
  `java.net.http.HttpClient` + the `IdpSslContextFactory` TLS context/params (AD-36: no SDK HTTP
  stack — `OIDCProviderMetadata.parse(String)` is a pure parser, use it for the document only);
  (b) the fail-closed refusal matrix stays bit-for-bit (non-200 / unparseable / missing field /
  unreachable → "(AD-12, fail-closed A-2)"; the T2 tests `OidcStartupDiscoveryTest` are the
  contract); (c) the exact `issuer == provider-url` equality and the DAG warning survive; (d) NO
  SDK type crosses the security/ boundary into port types (AC8-immutable port; the local
  `OidcProviderMetadata` record stays the consumed surface — map from the SDK type inside the
  bean); (e) `smpp.runtime-purity`, `smpp.dependency-floors` (needs a floor + CVE lane run), and
  the `NoRolledCryptoArchitectureTest` package allowlist (`com.nimbusds..` already allowed — no
  rule change expected); (f) Keycloak vendor SDKs remain banned regardless. Owner note 2026-08-19
  (recorded verbatim intent: "find a library for oidc discovery or parsing to replace
  OidcStartupDiscovery.{probe,parseDocument}").
  **✅ RESOLVED 2026-08-29 (Story 3.4 T9, owner-directed "simplify app"): SUPERSEDED BY REMOVAL —
  `OidcStartupDiscovery` is deleted whole (probe, parseDocument, the metadata record); nothing
  parses a discovery document anymore (the token endpoint is DERIVED from `provider-url` over the
  pinned-Keycloak realm path; Nimbus survives only as the token-response JSON parser), so there is
  nothing left for a discovery/parsing library to replace. The verbatim 2026-08-19 owner note above
  stands as history; the "decide before T4/T5" timing concern died with the T1/T2 arm removals
  (2026-08-27) and this removal.**

## Deferred from: Story 3.3 scoping decision (2026-08-21, owner-directed split)

- source_spec: none
  summary: The combined relay pre-widening refactoring round (couple-vocabulary unification, `RelayHandler` direction-split, `ConnectionEntry` state-manager extraction, `BindInterceptor` role-split seam decisions — the 2026-08-16 owner-note cluster) is deferred to Story 3.4, running POST-widening.
  evidence: Owner decision 2026-08-21 at the bmad-build Story-3.3 multi-goal checkpoint: 3.3 = TLS modes A/B/C machinery + forward-role relay wiring + F13 hardening (goals 2+3+4); the cleanup/decision round (goal 1) becomes Story 3.4, folded together with the wider refactoring. This consciously overrides the 2026-08-16 timing note ("AFTER Story 2.2, BEFORE Epic 3 widens the relay surface") — 3.3 does the widening first; 3.4 re-runs the full mutation pass after the renames/splits (the note's "a rename can silently de-target RED-on-neuter biters" caution applies with extra force over the widened surface). The state-manager decision still precedes the interceptor/relay-handler splits when 3.4 runs ("make this decision FIRST — it is the umbrella").

## Deferred from: Story 3.3 implementation close-out (2026-08-25, review waived by owner)

- source_spec: `3-3-tls-modes-and-forward-acceptor.md`
  summary: ROPC adjudication is not e2e-proven THROUGH the TLS path (loopback e2e uses the AlwaysAllow stand-in on the reverse).
  evidence: The implementer's close-out gap list; `VerifierWiringConfig` was spec-forbidden to touch, and 3.2's live Keycloak suite owns the production adapter — but no test drives a real (or stand-in) ROPC verdict across the new TLS legs. Candidate home: extend the T9-style live suite or the loopback e2e with a scripted verifier.
  **✅ RESOLVED 2026-09-16 (Story 6.2 T2, commit `9cc0eb9`; marker at T4): the real
  `RopcBindCredentialVerifier` now adjudicates through a real TLS leg inside a real composed
  chain.** `bootstrap/ComposedChainE2eTest` boots the `reverse.mode-c` FULL application context
  whose real adapter (selected by `VerifierWiringConfig`) exchanges credentials against the TLS
  token stand-in over the verified HTTPS leg: the allow arm yields a genuine Allow verdict (the
  bind couples end-to-end through the forward, the mTLS leg, and the SMSC dial), the parked-401
  arm yields DenyInvalid with the rich verdict only in the reverse's `bind_reject` line and
  counter — asserted with the ROPC-crossed-TLS latch (the token exchange really happened) plus
  the wire/log/metric surfaces. Both packaged rungs (T3, `ComposedPackagedE2eTest` /
  `ComposedDockerE2eTest`, commit `d18c71f`) carry the same real-adapter-over-TLS deny arm in
  the deploy shapes. The AlwaysAllow stand-in stays `TlsModesLoopbackE2eTest`'s lane by design
  (the anti-reinvention boundary); the live-Keycloak variant remains the 3.2 live suite's.
- source_spec: `3-3-tls-modes-and-forward-acceptor.md`
  summary: The AD-28 delegated-task executor's abort-on-saturation arm is verified in Netty sources only — no behavioral test drives it to saturation.
  evidence: Implementer close-out; the 3.2 F7/M-SETTLE double-coverage precedent suggests this may be structurally hard to bite — the attempt should record either a control or a reasoned non-control comment.
- source_spec: `3-3-tls-modes-and-forward-acceptor.md`
  summary: `companion.forward.tls-contexts` per-target override is unit-proven to resolve but no e2e dials with an override cert selected.
  evidence: Implementer close-out; one added loopback row (routing entry with `tls-context-id` pointing at a second client cert) would close it.

## Deferred from: code review of 3-3-tls-modes-and-forward-acceptor (2026-08-27)

- source_spec: `3-3-tls-modes-and-forward-acceptor.md`
  summary: Story contract text not swept to the re-keyed/retired config surface — AC5 names the retired `bind.max-connections` knob + the deleted cap≤budget startup guard; T2/T6 completion notes, I/O-matrix rows, Design Notes and File List name the retired top-level `tls.contexts` (as-built: `companion.forward.tls-contexts`; the F13 cap reads `companion.memory.concurrent-pairs`).
  evidence: Code review 2026-08-27 (acceptance-auditor + blind-hunter layers, source-verified); owner-ratified in the `.memlog.md` 2026-08-26 entry, which enumerates exactly this sweep as "NOT yet swept (deliberately deferred to the story-text pass at review wrap)".
  **✅ RESOLVED 2026-08-27 (commit `cda2013` — the review-wrap story-text pass; marker added 2026-08-29, Story 3.4
  T7):** the story contract text re-keyed to as-built — AC5, the T2/T6 completion notes, the I/O-matrix rows,
  Design Notes and File List now name `companion.forward.tls-contexts` and `companion.memory.concurrent-pairs`;
  the retired `bind.max-connections` knob + cap≤budget-guard references died with the re-key.
- source_spec: `3-3-tls-modes-and-forward-acceptor.md`
  summary: T8 RED-on-neuter mutation ledger stale against the reworked tree — M3 ran against the retired `companion.tls.contexts` sourcing; M4/M10 pin guards deleted with the knob; a fresh mutation pass on the re-keyed SEC-098 guard is owed (behavioral biters exist: `sec098_unknownTlsContextIdRefuses` + the factory re-check test).
  evidence: Code review 2026-08-27 (acceptance-auditor + blind-hunter); the memlog 2026-08-26 entry lists the fresh pass as not yet done.
  **✅ RESOLVED 2026-08-27 (commit `cda2013`; marker added 2026-08-29, Story 3.4 T7):** the fresh RED-on-neuter
  pass landed — M14 (the re-keyed SEC-098 validator arm) + M15 (the TLS-factory orphan eager-load guard) both RED
  against their biters, restored byte-identical, zero residue; M4/M10 struck with the retired knob, M3 superseded
  (it had run against the retired `companion.tls.contexts` sourcing).
- source_spec: `3-3-tls-modes-and-forward-acceptor.md`
  summary: Dev Agent Record verification counts stale — the story Debug Log claims 352 tests (+21 net new); the post-rework XML and the memlog gate line record 347.
  evidence: Code review 2026-08-27 (acceptance-auditor + blind-hunter); memlog gates: "`:proxy:test` 347 tests / 0 failed / 0 skipped (XML)".
  **✅ RESOLVED 2026-08-27 (commit `cda2013`; marker added 2026-08-29, Story 3.4 T7):** the Dev Agent Record was
  re-baselined to 352 tests / 0 failed / 0 skipped (347 + the 5 review tests, XML-verified) — the figure Story
  3.4 itself takes as its baseline count ("all 352 tests at `cda2013`").
- source_spec: `3-3-tls-modes-and-forward-acceptor.md`
  summary: Companion contract docs unswept after the [B] rework — `epic-3-context.md` documents the pre-[B] topology (inverted listener/dial roles), still says Story 3.3 is "not yet created", and promises a Mode A "loud startup warning" no code emits; `deferred-work.md:511` names the retired key; `sprint-status.yaml` keeps a "not yet created" comment directly above the in-progress row.
  evidence: Code review 2026-08-27 (blind-hunter, source-verified); enumerated in the memlog 2026-08-26 NOT-yet-swept list (deferred-work.md:511, epic-3-context.md).
  **✅ RESOLVED 2026-08-27 (commit `cda2013`; marker added 2026-08-29, Story 3.4 T7):** `epic-3-context.md`
  re-swept to the [B] topology + done status (its Mode A "loud startup warning" promise now matches the
  `CompanionModeAWarning` banner the review pass landed in `c4adb4e`); `sprint-status.yaml` flipped done; and
  this ledger's own retired-key reference (the override-cert entry above) was re-keyed to
  `companion.forward.tls-contexts` in the same commit.
- source_spec: `3-3-tls-modes-and-forward-acceptor.md`
  summary: (corroboration of the 2026-08-25 close-out entries — no new action) ROPC-through-TLS e2e gap and the override-cert e2e row were independently re-surfaced and confirmed by this review's verification-gap + acceptance-auditor layers.
  evidence: Code review 2026-08-27; see the existing entries under "Deferred from: Story 3.3 implementation close-out (2026-08-25)".

## Deferred from: code review of 3-4-relay-refactoring-round (2026-09-01)

- source_spec: `3-4-relay-refactoring-round.md`
  summary: Unguarded RelayObserver callbacks — none of the four production fire sites (onBindReject in the verdict continuation, onBindAccept at the couple, onFramedPdu per relayed PDU, onConnectionClosed at channelInactive) isolates a throwing implementation, and the RelayObserver interface documents no "must not throw" contract. Worst arm: onBindReject runs in an event-loop task (no exceptionCaught net) — a throwing observer leaks the original frame, skips the AD-33 deny, and hangs the client until TCP timeout; onFramedPdu leaks one frame per PDU pre-write. NoopRelayObserver (the current bean) cannot throw; the exposure materializes when Epic 4 swaps in the production Micrometer observer — harden the seam (try/catch or a documented throw contract) at that story.
  evidence: Code review 2026-09-01 (edge-case-hunter layer, source-verified at `BindInterceptor.java:370`, `RelayEgressHandler.java:70`, `CoupledRelayHandler.java:159,274`); pre-existing 2.2-era seam posture — Story 3.4 moved/renamed the sites (T4/T5) without changing guard behavior.
  **✅ RESOLVED 2026-09-03 (Story 4.1 T4, commit `66d3a26`; marker added 2026-09-10 by Story 4.4 T6):**
  the seam is hardened — every fire site routes `CoupledRelayHandler.fireGuarded(...)`
  (onBindReject/onBindAccept/onFramedPdu/onConnectionClosed), isolating a throwing implementation
  (logged, never propagated: the deny still synthesizes, the frame still forwards, teardown stays
  exactly-once). Pinned by `ThrowingObserverHardeningTest`
  (throwingOnBindRejectStillSynthesizesTheDenyAndTearsDown,
  throwingOnBindAcceptLeavesTheCoupleAndRelayIntact, throwingOnFramedPduStillForwardsTheFrame,
  throwingOnConnectionClosedKeepsTeardownAndExactlyOnce, fullCycleWithEveryTriggerThrowingHoldsEveryInvariant).
- source_spec: `3-4-relay-refactoring-round.md`
  summary: OPERATOR_WARNING per-bind flooding — the T9 starred banner (~14 lines) logs on EVERY denied bind with no once-per-condition/rate bound; a dead or typo'd provider under sustained binds floods the log (up to max-in-flight concurrent), undermining the "unmissable in any log aggregation" intent. Bounding options considered: first-banner + one-liner-per-bind, once-per-condition, keep per-bind.
  evidence: Code review 2026-09-01 (blind-hunter + verification-gap layers, source-verified at `RopcBindCredentialVerifier.java:406-411`). Deferred by owner 2026-09-01: Epic 4 owns operator logging — decide with the production observer it lands.
  **✅ RESOLVED 2026-09-03 (Story 4.1 T5, commit `695ebaa`; marker added 2026-09-10 by Story 4.4 T6):**
  bounded once-per-condition — the starred banner fires once, then `OPERATOR_WARNING_REPEAT` (one
  contextual line per bind). Pinned by
  `RopcBindCredentialVerifierTest.deadProviderFloodLogsBannerOnceThenOneLinerPerBind` and
  `.statusArmFloodIsBoundedPerCondition`.
- source_spec: `3-4-relay-refactoring-round.md`
  summary: Non-JWT (opaque-token) WARN inconsistent with the operator-banner pattern — not starred, carries no tokenEndpoint/providerUrl context (a multi-cell operator cannot tell which provider issued the opaque token), and repeats per bind; should align with whatever bound the OPERATOR_WARNING item above picks.
  evidence: Code review 2026-09-01 (blind-hunter layer, source-verified at `RopcBindCredentialVerifier.java:448-450`). Deferred by owner 2026-09-01: Epic 4 owns operator logging — decide with the production observer it lands.
  **✅ RESOLVED 2026-09-03 (Story 4.1 T5, commit `695ebaa`; marker added 2026-09-10 by Story 4.4 T6):**
  aligned with the banner pattern — `OPAQUE_TOKEN_WARNING` carries the tokenEndpoint/providerUrl
  context with the same once-then-`OPAQUE_TOKEN_WARNING_REPEAT` bound. Pinned by
  `RopcBindCredentialVerifierTest.opaqueTokenWarningIsBoundedAndContextualized`.
- source_spec: `3-4-relay-refactoring-round.md` (chunk B — test tier, 2026-09-01)
  summary: No standing ArchUnit rule for registry-mutating transitions, and the AC6 couple-forbid rule matches only the no-arg `couple()` signature — raw `ConnectionRegistry.register/attachEgress/beginTeardown` calls outside `RelayStateManager` are guarded only by the T11 grep evidence (single-siting verified once, not enforced), and a future `ConnectionEntry.couple(...)` overload would escape the `callMethod` match. Mirror the `RelayCoupleSiteArchitectureTest` idiom (forbid + positive control) for registry-mutating calls and widen the couple rule to any-arity.
  evidence: Code review 2026-09-01, chunk B (blind-hunter layer, source-verified at `RelayCoupleSiteArchitectureTest.java:43-53`, `RelayStateManager.java`). Deferred: hardening beyond any AC — AC6 mandates the couple-site pin only; single-siting is grep-proven in T11's Debug Log. Epic-4 candidate.
  **✅ RESOLVED 2026-09-05 (Story 4.3 T1, commit `a074b41`; marker added 2026-09-10 by Story 4.4 T6):**
  the fence is standing — `ConnectionRegistryMutationFenceArchitectureTest` (the forbid +
  positive-control idiom) pins the registry-mutating single-siting and the any-arity couple rule.
- source_spec: `3-4-relay-refactoring-round.md` (chunk B — test tier, 2026-09-01)
  summary: No wiring-level pin that `RelayIngressInitializer` and `RelayEgressInitializer` share ONE manager/registry singleton — the test harnesses hand-share the pair, `RelayPipelineInitializersTest` uses deliberately disjoint pairs, and `VerifierWiringConfigTest` covers the security wiring only. Spring singleton injection makes divergence unlikely, but AD-25's premise (the couple unit must resolve the registry the ingress arm wrote) is unpinned at the wiring level; a context-level same-bean assertion in one full boot would close it.
  evidence: Code review 2026-09-01, chunk B (blind-hunter layer, source-verified at `RelayPipelineInitializersTest.java:54`, `RelayTestFixtures.java`, `RelayNettyConfig` wiring). Deferred: hardening beyond any AC. Epic-4 candidate.
  **✅ RESOLVED 2026-09-09 (Story 4.4 T5, commit `bbe935e`; marker added 2026-09-10 by Story 4.4 T6):**
  pinned at the wiring level — `RelayWiringConfigTest.bothLegInitializersShareTheOneManagerAndRegistryBeans`
  (one full reverse-B boot: BOTH per-leg initializers carry the context's ONE `RelayStateManager`,
  the manager wraps the ONE `ConnectionRegistry`) + `.theSameBeanComparisonDistinguishesDisjointManagers`
  (the disjoint-pairs positive control).

## Deferred from: code review of 4-1-structured-logs-and-loopback-metrics (2026-09-03)

- source_spec: `4-1-structured-logs-and-loopback-metrics.md`
  summary: The Epic-1 `System.err` mode-warning banners (`CompanionModeAWarning`/`CompanionModeBWarning`, multi-line plain text via `System.err.println`) are the one remaining non-JSON stream in a "stdout is pure JSON-lines" deployment — container/deploy shapes that merge stdout+stderr get boot-time plain-text blocks a JSON-lines shipper chokes on; `StructuredLogTest.fullBootEmitsPureJsonLinesStdout` swaps only `System.out`, so stderr is structurally untested.
  evidence: Code review 2026-09-03 (blind-hunter layer, source-verified at `CompanionModeAWarning.java:45`, `CompanionModeBWarning.java:47` — named in the story's own Code Map, untouched by the diff). Deferred: pre-existing Epic-1 surface, not caused by this story; the banners are boot-time-once and bounded. Natural home: the Epic-5 deploy-shapes story (decide stderr posture — route through logback as WARN-level JSON, or document the split-stream contract for shippers).
  **✅ RESOLVED 2026-09-10 (Story 5.1 T3, commit `60cd03d`) — the "route through logback as WARN-level JSON" arm of this entry's own fork.** `CompanionModeAWarning`/`CompanionModeBWarning` no longer touch `System.err`: each emits ONE WARN-level JSON line on the logback stream via `@Slf4j`. `CompanionModeBannerTest` captures a full context boot and asserts the JSON line lands with zero plain-text stderr, and the packaged smoke re-proves it in the deployed shape (the Mode B banner arrives as a WARN JSON line on the packaged stdout — `PackagedBootSmokeTest`, Story 5.1 T5, commit `69697c1`). No split-stream contract remains to document: the banners ride the same stdout JSON-lines stream as everything else.
- source_spec: `4-1-structured-logs-and-loopback-metrics.md`
  summary: The scraped registry carries no JVM/process metrics — `ObservabilityConfig` builds a bare `PrometheusMeterRegistry` and, with Actuator purity-banned, nothing binds `JvmMemoryMetrics`/`JvmGcMetrics`/`ProcessorMetrics`/`UptimeMetrics`, so a scrape shows only the relay counters + the two custom gauges (no memory/GC/uptime/thread view); `ResourceMetrics`' javadoc even reasons about `jvm_threads_*` as if bound.
  evidence: Code review 2026-09-03 (blind-hunter layer, repo-wide grep — no binder anywhere in main; `ResourceMetrics.java:26`). Deferred: the story's ratified metric surface (frozen block) enumerates exactly the relay counters + resource gauges; binder binding is deliberate new scope. The misleading javadoc wording is being patched in this review; the binder decision (bind the non-web Micrometer binders vs. record the exclusion in the spine) is an Epic-4-later/Epic-5 candidate.
  **✅ RESOLVED 2026-09-10 (Story 5.1 T4, commit `d4daa99`) — the bind arm of the entry's own fork.** The standard JVM binder set is bound on the one registry: `ObservabilityConfig` now contributes `JvmMemoryMetrics`, `JvmGcMetrics`, `JvmThreadMetrics`, `ProcessorMetrics`, and `UptimeMetrics` beans beside the `PrometheusMeterRegistry`, and `ResourceMetrics`' "deliberate exclusion" javadoc is amended to match. `MetricsEndpointTest`'s scrape asserts the binder gauge families (`jvm_memory_used_bytes`, `jvm_gc_live_data_size_bytes`, `jvm_threads_live`, `system_cpu_count`, `process_uptime_seconds`) beside the custom relay/resource gauges, and `PackagedBootSmokeTest` re-asserts them on the real jar's `/metrics` (Story 5.1 T5, commit `69697c1`).

- source_spec: `/home/ildar/Documents/smpp-bmad/_bmad-output/initiative-smpp-companions/tickets/epic-operate-the-proxy-in-production/tickets/story-graceful-shutdown-deny-on-live-loop-plan.md`
  summary: The shutdown walk's step-4 AD-10 effects (release()'s provider-client close + client-secret zeroize) are observed by no test — deleting both lines keeps every suite GREEN.
  evidence: Verified by the 4.2 review verification-gap pass: every test that executes release()/close() asserts around the tail (settle done, DenyIndeterminate, group terminated, no-op re-fires), none observe the client or the secret; grep for zeroize/clientSecret across proxy/src/test finds only ClientSecretTest unit-testing the wrapper itself. Pre-existing since the 3.2 fused close (the split did not weaken it), but the coordinator javadoc now makes it the documented contract of a new production path (ProxyCompanionLifecycle step 4). Needs a test-visible ClientSecret seam (shared-backing-array all-zero probe, the idiom the races row already uses for the bind password).
  **✅ RESOLVED 2026-09-09 (Story 4.3 T6, commit `90c1356`; marker added 2026-09-10 by Story 4.4 T6):**
  both step-4 effects are now observed — `AdjudicationLifecycleTest.theWalksReleaseClosesTheClientAndZeroizesTheSecret`
  asserts the ONE shared provider client closed exactly once (`http.closeCount()==1`) AND the client
  secret's backing array all-zero after the walk (the shared-backing-array probe this entry asked
  for; the row's comment names the 4.2 verification gap it closes — deleting either line in
  `release()` can no longer stay GREEN).
- source_spec: `/home/ildar/Documents/smpp-bmad/_bmad-output/initiative-smpp-companions/tickets/epic-operate-the-proxy-in-production/tickets/story-graceful-shutdown-deny-on-live-loop-plan.md`
  summary: The coordinator walk's internal step order (deny → drain seam → release → quiesce) and its throw-path quiesce (finally runs even when a step throws) are pinned only by the source-scan test, never behaviorally.
  evidence: 4.2 review: theWalkOrderAndExplicitQuiesceAreSourcePinned matches source text, not executed behavior; no test injects a throwing step to prove the quiesce still ran. Today the order is behaviorally near-unobservable (once-guards make release-before-deny contract-identical; no new adjudication can race in after the acceptor closed), but story 4.3 lands the drain body exactly between deny and release, where both the order and the throw path become load-bearing — pin them there.
  **✅ RESOLVED 2026-09-09 (Story 4.3 T6, commit `90c1356`; marker added 2026-09-10 by Story 4.4 T6):**
  pinned behaviorally — `GracefulShutdownRacesTest.theWalksSixEventOrderingChainAcceptorDeniedDrainReleasedExit`
  (the OBS-016 causal chain: acceptor-stopped ≤ adjudications-denied ≤ drain-started ≤
  drain-completed ≤ vt-drained ≤ exit) and
  `ProxyCompanionLifecycleTest.aThrowingDrainStepSkipsReleaseAndStillQuiescesTheLoop` (the
  injected-throwing-step quiesce).
- source_spec: `/home/ildar/Documents/smpp-bmad/_bmad-output/initiative-smpp-companions/tickets/epic-operate-the-proxy-in-production/tickets/story-graceful-shutdown-deny-on-live-loop-plan.md`
  summary: The walk's final quiesce (shutdownGracefully(100ms, 2s).syncUninterruptibly()) has no outer bound — a loop task wedged in a handler delays termination past the 2s cap and the uninterruptible wait stalls the shutdown thread past every ceiling, with no log line.
  evidence: 4.2 review: Netty's 2s caps the graceful period, not thread death; syncUninterruptibly ignores both interrupts and Spring's per-phase timeout. Same shape as the pre-4.2 quiesce in RelayServerLifecycle (relocated, not introduced, by this story); until 4.3/4.4 land the drain body and relay timeouts the loop carries live splice traffic at quiesce time. Revisit with 4.3/4.4 or the Epic 6 under-load proof (PERF-061); candidate shape: bounded await + WARN-and-proceed, mirroring release()'s defensive timeout arm.
  **✅ RESOLVED 2026-09-09 (Story 4.4 T5, commit `bbe935e`; marker added 2026-09-10 by Story 4.4 T6):**
  the candidate shape landed verbatim — `QUIESCE_AWAIT_BOUND_MS` (3s = the 2s graceful cap + 1s
  thread-death slack) bounds a termination await with ONE WARN-and-proceed (fail-closed in outcome;
  the destroy backstop still guarantees loop death), the interrupt flag saved/cleared/restored
  around the await so the drain's fail-closed break cannot degrade the join. Pinned by
  `ProxyCompanionLifecycleTest.aWedgedLoopTaskCannotStallShutdownPastTheQuiesceBound` (stop()
  returns inside the bound, exactly ONE WARN, the wedged thread provably outlives the walk).
- source_spec: `/home/ildar/Documents/smpp-bmad/_bmad-output/initiative-smpp-companions/tickets/epic-operate-the-proxy-in-production/tickets/story-graceful-shutdown-deny-on-live-loop-plan.md`
  summary: oidc.timeout's [2s, 5s] operator window (PERF-3) is documented-not-validated — an out-of-window value (e.g. 60s) makes release()'s awaitTermination budget 61s and the walk exceeds the 30s per-phase shutdown ceiling.
  evidence: 4.2 review: ProxyCompanionProperties.Oidc.timeout javadoc explicitly says the window and the <= adjudication-deadline relation are an OPERATOR CONTRACT, NOT validated; the coordinator's Bounded-exit claim rests on it (javadoc reworded this review to name the dependency). Whether to add a bind-time guard is a config-matrix decision (a new validation can fail existing operator configs), out of 4.2's No-new-config-keys scope.
  **✅ RESOLVED 2026-09-09 (Story 4.4 T5, commit `bbe935e`; marker added 2026-09-10 by Story 4.4 T6):**
  validated at bind time now — `CompanionConfigValidator.requireOidc` refuses reverse-cell boots with
  `oidc.timeout` outside the INCLUSIVE [2s, 5s] PERF-3 window or above
  `companion.bind.adjudication-deadline`. Pinned by
  `CompanionConfigMatrixTest.outOfWindowOidcTimeoutRefuses` (4 cases),
  `.oidcTimeoutAboveTheAdjudicationDeadlineRefuses`, and
  `.oidcTimeoutAtTheInclusiveWindowEdgesBoots` (the 2s/5s edges).
- source_spec: `/home/ildar/Documents/smpp-bmad/_bmad-output/initiative-smpp-companions/tickets/epic-operate-the-proxy-in-production/tickets/story-graceful-shutdown-deny-on-live-loop-plan.md`
  summary: The zero-orphans row's walk bound (assertThat(walkMs).isLessThan(OIDC_TIMEOUT + 1s = 1500ms)) couples whole-context close() wall-clock to the release-await budget — typical ~700-800ms leaves ~2x headroom, so a CI-load-stalled healthy walk false-REDs indistinguishably from the wedged-drain it exists to catch.
  evidence: 4.2 review (edge-case + blind passes, independently): the bound includes Spring lifecycle-processor overhead, three 500ms-budget TLS aborts, http.close, destroy backstops, and the 100ms-quiet quiesce; the precise pin would be the drain-timeout WARN's absence, but no log-capture idiom exists in the test tier (grep for ListAppender/captureLog is empty). Tuning strictness vs flake-tolerance is a judgment call left to the owner; introducing a log-capture fixture is the suggested shape.
- source_spec: `/home/ildar/Documents/smpp-bmad/_bmad-output/initiative-smpp-companions/tickets/epic-operate-the-proxy-in-production/tickets/story-graceful-shutdown-deny-on-live-loop-plan.md`
  summary: The 4.2 suites fork the parked-IdP / reverseBProperties / respond / drain / realmBase fixtures three ways (AdjudicationLifecycleTest, ProxyCompanionLifecycleTest, GracefulShutdownRacesTest) and rebindableProbe twice more (RelayServerLifecycleTest, GracefulShutdownRacesTest) instead of extending testsupport/.
  evidence: 4.2 review: the parked-401 vs armed-200 IdP variants are already diverging across the copies; the repo maintains RelayTestFixtures and OidcDiscoveryStandIn for exactly this purpose. Consolidation is a mechanical refactor beyond this story's diff — do it before 4.3 adds a fourth consumer (the drain-deadline rows).
  **✅ RESOLVED 2026-09-05 (Story 4.3 T2, commit `6c58076`; marker added 2026-09-10 by Story 4.4 T6):**
  folded — the triplicated parked-IdP / reverseBProperties / respond / drain / realmBase fixtures
  live in `testsupport/` (`TokenIdpStandIn` + `RelayTestFixtures`, five consumer suites),
  consolidated before the fourth consumer landed.

## Deferred from: Story 5.2 close-out (2026-09-12)

- source_spec: `5-2-distroless-docker.md`
  summary: Packaged-shape e2e covers the reverse-B allow journey only — mode A/C cells and auth-DENY journeys have no e2e row in EITHER shape. The Docker parity claim (DEPLOY-005) rests on the smoke journeys plus structural sameness (one jar, one arg channel, one flag set); DENY-adjacent outcomes in the Docker shape are pinned only as startup refusals (DEPLOY-009, the AD-17 zero-branch refusal), never as an in-session auth-deny relay round.
  evidence: 5.2 T3/T4 suite scope (`DockerImageBootSmokeTest`, `DockerSecretsE2eTest` — both launch the reverse-B cell); the DEPLOY-005/015 catalog markers' scope-honesty notes (2026-09-12). Same scope in the JAR shape since 5.1 (`PackagedBootSmokeTest`). Epic 6 owns the final conformance run on the packaged shapes — natural home for widening the journey matrix if wanted.
  **↳ 2026-09-13 (Story 6.1 T4): VISIBLY RE-HOMED to 6.2 — no journey was widened by 6.1.** The
  evidence POINTER the 6.1 deployment guide owed is landed:
  `docs/deployment-guide.md` § "What is machine-proven about these shapes" states the exact scope
  (DEPLOY-015/005 reverse-B allow-path + the DEPLOY-009 startup refusals; "mode A and mode C
  cells have no e2e row in either shape, and neither do auth-DENY journeys") and names the
  widening itself as "Story 6.2's explicit decision to make (deferred-work, the 5.2 close-out)".
  The decision now lives nowhere else — 6.2 takes it or explicitly drops it.
  **✅ RESOLVED 2026-09-16 (Story 6.2 T2/T3, commits `9cc0eb9`+`d18c71f`; marker at T4): the
  decision was TAKEN and EXECUTED — WIDEN via the composed flow, the ratified default (owner
  2026-09-13; no dispatch-time amendment).** Mode C composed + the in-session auth-DENY round
  now run e2e in BOTH packaged shapes (`bootstrap/ComposedPackagedE2eTest` — two `java -jar`
  subprocesses under the operator flag set with file-path secrets; `bootstrap/ComposedDockerE2eTest`
  — two containers through the folded rig) beside the in-JVM rung (`bootstrap/ComposedChainE2eTest`,
  which also carries the full-boot Mode C REQUIRE-negative arm). Mode A stays with
  `TlsModesLoopbackE2eTest` (composed mode A at relay altitude) + this entry's own
  structural-sameness argument (one jar, one arg channel, one flag set) — recorded, not silently
  ignored: the dated scope note lives on the E2E-001 and DEPLOY-005 catalog markers and in
  `docs/deployment-guide.md` § "What is machine-proven about these shapes" (trued 2026-09-16).
- source_spec: `5-2-distroless-docker.md`
  summary: `:proxy:dockerImage` is deliberately OUTSIDE the `build`/`check` graph — the image lives in the Docker daemon, invisible to Gradle, so a tracked output would UP-TO-DATE-skip after a `docker rmi`/daemon restart and silently skip rebuilds; docker's own layer cache is the incrementality. The E2E suites build the image themselves via Testcontainers `ImageFromDockerfile` from the same assembled context (`:proxy:assembleDockerContext`, cacheable, daemon-free — that one IS wired into `test`).
  evidence: 5.2 T2/T3 spec Implementation Notes; `buildSrc/src/main/kotlin/smpp/deploy/DockerImageTask.kt` (not cacheable, no task wiring) vs `AssembleDockerContextTask.kt`. Recorded so a future story does not "fix" this into `check` (a daemon-less CI would break) — if release/publish tooling ever lands (explicitly untouched, owner 2026-09-11), it owns the decision of when the image builds.
  **✅ CLOSED 2026-09-29 (Story 8.3 T3 — the publish lane owns the "when"): stance upheld, wiring
  unchanged.** The release/publish tooling this entry parked on (owner stance 2026-09-11:
  untouched) now exists — the CI publish lane (`.github/workflows/ci.yml`, commit `738015b`,
  2026-09-27) — and it answered the when-does-the-image-build question exactly as this entry
  demanded: the lane invokes `:proxy:dockerImage` BY NAME (the workflow's "Build the proxy
  image (docker-build proof)" step, after the "Build and test" gate that runs
  `./gradlew clean build`), and the task stays unwired from `build`/`check`
  (`DockerImageTask.kt` untouched — not cacheable, no task wiring; the workflow's own comment
  in that step's preamble cites this 5.2 stance). No story "fixed" the wiring; the E2E suites keep building
  via `assembleDockerContext` as before.
- source_spec: `5-2-distroless-docker.md`
  summary: The distroless base image is pinned only by the mutable tag `gcr.io/distroless/base-debian12:nonroot` — no digest pin and no dated owner policy on base-image drift; everything else in the deploy shape is deliberately pinned (JDK via asdf/toolchain, flags via the contract page, module set via jdeps), but a rebuild after an upstream push can change glibc, the base env, and the recorded size/cold-start actuals silently.
  evidence: 5.2 review round 1 (BH6, 2026-09-12): `proxy/src/docker/Dockerfile:18`. Digest pinning trades CVE-freshness (distroless base updates) for reproducibility — an owner decision that belongs with the release/publish-tooling stance (explicitly out of scope, owner 2026-09-11), not a direct correction of a demonstrated defect.
  **✅ RESOLVED 2026-09-13 (Story 6.1 T2 authored the policy; marker added at T4): the DOCUMENT
  arm — the ratified default, no dispatch-time owner amendment existed in this run.**
  `docs/deployment-guide.md` § "Base-image policy — mutable tag, documented (BH6)" records the
  dated owner decision (2026-09-12): keep the mutable tag, document the CVE-freshness vs
  rebuild-reproducibility tradeoff inline, and name the release/publish tooling (owner stance
  2026-09-11: untouched) as the future home of any digest pin — with the interim operator
  remediation (pin the digest in your own pipeline, knowingly giving up the freshness half).
  No digest was pinned; the Dockerfile is unchanged.
  **✅ CLOSED 2026-09-29 (Story 8.3 T7 — the publish-tooling half): resolved-keep-tag.** The
  release/publish tooling this entry parked the decision on now exists — Story 8.3's CI publish
  lane (`.github/workflows/ci.yml`, T3, landed 2026-09-27) — and the question closed as **keep
  the mutable base tag** (owner decision Q5, story planning 2026-09-22): the lane builds from
  the same mutable-tag Dockerfile (`proxy/src/docker/Dockerfile:18` unchanged), so base
  CVE-freshness keeps flowing into every publish. `docs/deployment-guide.md` § "Base-image
  policy — mutable tag, documented (BH6)" records the close, adding the publish-era
  reproducibility note (every publish's `sha-<short>` tag is an immutable record of a complete
  image — pull it instead of rebuilding for an exact repeat). No digest pinned anywhere.
- source_spec: `5-2-distroless-docker.md`
  summary: The `DockerRig` inner class (~200 lines: close/connectLegacy/cellArgs/launchReverseBCell/assertContextAssembled/awaitStartupSummary/stdout/stderr/execProbe/assertRokBindResp) is duplicated wholesale between `DockerImageBootSmokeTest` and `DockerSecretsE2eTest` and has already drifted (T4 grew a live-inspect `isRunning`/`exitCode` pair; T3 still calls `container.isRunning()`).
  evidence: 5.2 review round 1 (BH7, 2026-09-12). The repo's own precedent (the 4.2 fixture triplication, resolved 2026-09-05) consolidates into `testsupport/` before the NEXT consumer — Epic 6's conformance run on the packaged shapes would be the third; fold it there.
  **↳ 2026-09-13 (Story 6.1 T4): VISIBLY RE-HOMED to 6.2 (per the story's routing — 6.1 owns a
  pointer, not the consolidation).** The deployment guide's evidence section names it as 6.2's:
  "6.2 also owns the DockerRig test-fixture consolidation (BH7) before its third consumer."
  6.1 authored zero test code and consolidated nothing (docs-only story); the duplication and
  its drift stand exactly as this entry records them until 6.2.
  **✅ RESOLVED 2026-09-16 (Story 6.2 T1, commit `cca0500`; marker at T4): folded BEFORE the
  third consumer, per this entry's own precedent rule.** The rig is ONE public final class,
  `proxy/src/test/java/smpp/companion/proxy/testsupport/DockerRig.java` (private ctor, static
  factories, caller-owned handles — image, temp dir, env map, capture lists — javadoc naming
  both folded consumers); the recorded T3/T4 drift is reconciled in it ONCE (the LIVE-inspect
  `isRunning`/`exitCode` pair is the rig's single behavior — `awaitStartupSummary` fails fast
  naming the live exit code, `awaitContainerExit` covers the refusal shape; the cached
  `container.isRunning()` arm is gone, both suites consume the live pair); both 5.2 suites are
  re-pointed with every row/literal byte-identical (7 rows re-run GREEN against the daemon), and
  zero private rig-family duplicates remain outside `testsupport/` (the T1 structural sweep,
  RED-verified by a deliberate re-duplication mutation). The THIRD consumer landed with T3 as
  planned: `DockerRig.launchComposedModeCChain` — `bootstrap/ComposedDockerE2eTest`, the composed
  two-container rung. The composed family received the same discipline a task early:
  `testsupport/ComposedJourney` is the ONE home for the three rungs' shared wire/log/scrape
  primitives, folded before its second and third consumers.
- source_spec: `5-2-distroless-docker.md`
  summary: No operator-facing `docker run` recipe exists for the Docker shape — the canonical invocation (world-readable-or-65532-owned `/run/secrets` mounts, published SMPP port only, no-args → AD-17 refusal, `docker stop` → exit 143) lives only in test code and story/catalog notes; the flag-contract page covers flags and build invocation but not the run itself.
  evidence: 5.2 review round 1 (BH15, 2026-09-12): `docs/operator-jvm-flag-contract.md` (trued for flags/artifacts only) vs the rigs' `launchReverseBCell` mounts. Epic 6 owns the operator docs surface — carry this there as the deploy-guide seed.
  **✅ RESOLVED 2026-09-13 (Story 6.1 T2 authored the recipe; marker added at T4): the canonical
  `docker run` recipe EXISTS as operator commands — `docs/deployment-guide.md` § "Shape 2 — the
  canonical `docker run` recipe"** (the `/run/secrets` read-only mounts with the UID-65532
  readability rule and the SEC-060 refusal texts for wrong perms/missing/typo'd mounts, the
  published SMPP port only with the no-`-p 9090` rationale, the no-args AD-17 zero-branch
  refusal quoted, `docker stop --timeout 30` → exit 143 with the 137 explanation, no
  `--memory` cap below the AD-30 budget, no env flag-fork). Written with no Testcontainers and
  no Java, and PROVEN not transcribed: T2's zero→running mutation executed the page's own text
  live on the dev box (boot to `startup_summary` + the Mode B WARN, `docker port` showing only
  2775, exit 143), including four refusal arms executed live.

## Deferred from: code review of 6-1-operator-docs-surface (2026-09-13)

- source_spec: `6-1-operator-docs-surface.md`
  summary: ru configuration page — the retired-keys section inverts the fail-closed causality («Несмотря на `ignoreUnknownFields = false`» = "despite", vs the original's because-of claim at `docs/configuration.md:307-310`) and drops two normative sentences ("not a deprecation cycle — there are no transition shims and no dual-bind windows"; "speculative" in the typo'd/speculative/retired triad).
  evidence: Review round 1, finding #3 (medium, verified against the EN original and the ru page :308-311 by all four layers independently). The fix was deliberately left unapplied at the owner's direction ("fix all except 3"); the story then closed with the item outstanding ("flip the story", 2026-09-13) — the ru wording is owner-governed terminology per the docs/ru glossary workflow.

## Deferred from: owner note during the docs/ru translation round (2026-09-13)

- source_spec: none
  summary: Make the public docs human-friendly and readable — a distant-future readability pass over the `docs/` pages (English originals and their `docs/ru/` translations). Today they are written in the repo's review-grade register — dense cross-reference chains, inline AD-xx/SEC-xx/Story tag citations mid-sentence, long parentheticals, high terminology load — which serves the page↔reality review duty but is hard reading for an operator meeting the proxy for the first time. Candidate shape: plain-language leads (what/why before the oracle-grade detail), progressive disclosure of the ratification tags, worked per-variant examples, separating "what an operator needs now" from "ratification archaeology" — WITHOUT dropping the normative content (oracle pointers, verbatim refusal strings, the AD-30 interlock formula) or breaking the review-coherence rule (a key change goes through a story that touches the page; nothing in the repo parses it).
  evidence: Owner note 2026-09-13, surfaced by the docs/ru translation + terminology pass (the repeated hand-edit rounds kept simplifying register — variant for cell, connection for dial, intentional for deliberately, parameter for knob, set for suite — indicating the desired plainness level the originals do not yet meet). Timing: distant future by owner decision — after the doc set is complete (it completed 2026-09-13 with Story 6.1 — only Epic 7's perf-report page remains outstanding) and Epic 7 publishes the perf numbers, so the pass reworks a complete, stable surface once instead of churning with each landing.

## Deferred from: code review of 6-2-composed-packaged-conformance (2026-09-16)

- source_spec: `6-2-composed-packaged-conformance.md`
  summary: No standing "one DockerRig" structural guard — T1's BH7 sweep (manual greps + a planted-then-reverted re-duplication) enforces nothing going forward; a fourth consumer could re-introduce a private rig-family copy silently, the exact drift failure mode BH7 recorded. Candidate shape: the `ConnectionRegistryMutationFenceArchitectureTest` forbid+positive-control idiom pinning "one `class DockerRig`, zero folded-family private definitions outside `testsupport/`".
  evidence: Code review 2026-09-16 (blind-hunter + acceptance-auditor layers, source-verified: no such rule exists; the folded-family grep runs only in the story's Debug Log). Deferred: pre-existing posture — the 4.2/4.3 fixture folds (`TokenIdpStandIn`, the parked-IdP consolidation) carry no standing guard either; pick up if/when a fourth rig consumer nears.
- source_spec: `6-2-composed-packaged-conformance.md`
  summary: The daemon-less expectation of AC-8 and `docs/deployment-guide.md` § conformance run ("without a daemon the Docker rung skips with its stated reason and the other two rungs still run — 5 rows") has never been observed on this machine: `~/.testcontainers.properties` pins `docker.client.strategy=UnixSocketClientProviderStrategy`, so both override attempts reached the real socket (the Dev Record discloses this). The `@Testcontainers(disabledWithoutDocker = true)` attribute is present on all three Docker suites and the skip mechanism is standard Testcontainers behavior, so the claim is credible — just never executed.
  evidence: Code review 2026-09-16 (acceptance-auditor + verification-gap layers, corroborating the Dev Record's own disclosure at the T2 daemon-less entry). Deferred: settles the first time the build runs on any daemon-less machine; no change is possible or needed on this box.
- source_spec: `_bmad-output/initiative-smpp-companions/tickets/epic-correct-and-document-the-proxy/tickets/story-kannel-sandbox-plan.md`
  summary: Sandbox rig supply-chain hardening + the never-exercised cold-build path — `postgres:latest` floats while everything else is pinned; the Kannel source tarball is fetched `curl -k` with no checksum; exact PGDG RPM URLs (devel 15.15 vs runtime libs 15.17) will rot; the "clean checkout" clauses of the story's AC lines 88/93 were proven warm-machine only (T1's full layer-cache hit, disclosed in its completion notes).
  evidence: Frozen decision ports the playground Dockerfile byte-for-byte, so hardening exceeds the story's ratified shape; settling evidence = one `docker build --no-cache` of the kannel image + a fresh-checkout runbook bring-up to `bind_accept coupled` (would also settle the clean-checkout AC clause); pin postgres to the tested version and add a §10 deltas note.
- source_spec: `_bmad-output/initiative-smpp-companions/tickets/epic-correct-and-document-the-proxy/tickets/story-kannel-sandbox-plan.md`
  summary: No recurring check that `git check-ignore sandbox/secrets/oidc-client-secret` still returns 0 — the single `.gitignore` line is the sole AD-18 "the live OIDC secret never enters the repo" guard.
  evidence: Verification-gap layer's repo-wide searches (trusted as filed): nothing recurring reads `.gitignore`; the only checks ever run were the one-time live `git check-ignore`/`git status` executions in the T2/T5 debug logs; a future ignore-file narrowing would silently stage the live secret while `./gradlew clean build` stays GREEN, and a Java test asserting ignore state would break the story's Gradle-inertness property and the owner's no-doc-oracle test rule.

## Deferred from: observability audit of 8-1-observability-audit-and-gap-close (Task 1, 2026-09-19)

- source_spec: `_bmad-output/initiative-smpp-companions/tickets/epic-make-it-observable-and-installable/tickets/story-observability-audit-and-gap-close-plan.md`
  summary: No active-connections gauge — PRD addendum A2's gauge list names "active connections", but no scrape series reads the live pair count (`ConnectionRegistry` exists, nothing gauges it; `ResourceMetrics` registers exactly two gauges). Outside Story 8.1's ratified close scope (histograms only — a new gauge is new surface), but A2 names it, so it must not vanish; audit gap row G3.
  evidence: `_bmad-output/initiative-smpp-companions/observability-audit-2026-09-19.md:133` (gap row G3; citing `_bmad-output/initiative-smpp-companions/prd-smpp-companions-2026-07-18/addendum.md:30` — the A2 gauge list; the audit's live scrapes of both cells — no such series; `proxy/src/main/java/smpp/companion/proxy/observability/ResourceMetrics.java:58-73`). Revisit: no Epic-8 story owns new product meters (8.2 is sandbox-only scrape access, 8.3 is CI/publish) — a future observability story decides the gauge, to be pre-registered under AD-19's unchanged cardinality mechanism.
- source_spec: `_bmad-output/initiative-smpp-companions/tickets/epic-make-it-observable-and-installable/tickets/story-observability-audit-and-gap-close-plan.md`
  summary: No file log destination — FR-OBS-1 names "stdout/file" but the shipped config is stdout-only JSON-lines (a single CONSOLE appender, the container-first deploy contract). A file appender means new config keys and a rotation policy, both outside Story 8.1's Never-list; audit gap row G6, low.
  evidence: `_bmad-output/initiative-smpp-companions/observability-audit-2026-09-19.md:136` (gap row G6; citing `_bmad-output/initiative-smpp-companions/prd-smpp-companions-2026-07-18/prd-smpp-companions-2026-07-18.md:131` — FR-OBS-1; `proxy/src/main/resources/logback-spring.xml:10-19`; the documented stdout contract at `docs/runbooks.md:152-157`).
- source_spec: `_bmad-output/initiative-smpp-companions/tickets/epic-make-it-observable-and-installable/tickets/story-observability-audit-and-gap-close-plan.md`
  summary: Zero ERROR-level emissions from product code — FR-OBS-1's "errors" event class is carried entirely at WARN (throwables under `stack_trace`), so an operator alerting on `level=ERROR` never fires on proxy-originated lines. Introduce ERROR for genuine faults vs keep the WARN register is an owner-owned severity-register decision, not closable as a histogram-gap side effect; audit gap row G7, low.
  evidence: `_bmad-output/initiative-smpp-companions/observability-audit-2026-09-19.md:137` (gap row G7; citing the audit's grep over `proxy/src/main` — zero `log.error`/`System.err` hits; the severity note and WARN catalog at `docs/runbooks.md:156-157,164`).

## Deferred from: code review of 8-1-observability-audit-and-gap-close (2026-09-20)

- source_spec: `_bmad-output/initiative-smpp-companions/tickets/epic-make-it-observable-and-installable/tickets/story-observability-audit-and-gap-close-plan.md`
  summary: The dead-peer drop branch's zero-fire is unpinned — no test drives a PDU arriving with a live coupled entry whose peer channel is already inactive, so the runbook's explicit drop-case promise ("a PDU dropped to a dead peer records nothing — nothing was relayed", `docs/runbooks.md` `relay_pdus_transit_seconds` row) and its identical non-fire for the pre-existing `relay_pdus_total{direction}` counter ride unobserved; hoisting the transit record above the dead-peer check (`CoupledRelayHandler` ~:193-203) would pass every suite.
  evidence: Verification-gap layer (pre-verified as filed): repo-wide search of fire-count emptiness pins finds five hits, all pre-couple/violation rows; the nearest (`RelayIngressHandlerTest` RELAY-009(b)) drives the entry-absent prelude branch instead, and the EmbeddedChannel harness cannot reach the dead-peer branch today — closing the peer fires `channelInactive` → teardown removes the entry first. Settling evidence = a fixture that suppresses the peer's entry teardown before close so the entry survives (then: fire `onFramedPdu` zero times, `relay_pdus_transit_seconds_count` and `relay_pdus_total` untouched); deferred because the race-window fixture is new rig work and the counter twin was already unpinned before this story.
- source_spec: `_bmad-output/initiative-smpp-companions/tickets/epic-make-it-observable-and-installable/tickets/story-observability-audit-and-gap-close-plan.md`
  summary: Spine AD-27's live trigger sentence still lists "`kid`-miss" among non-verdict denial causes routed to the unlabeled counter — dead vocabulary since Story 3.4 T1+T2 (2026-08-27) killed local JWT verification; the spine's own AD-33 (~:258) records the cause's death.
  evidence: Blind-hunter layer (source-verified against both spine sites); harmless as a rule — a dead cause trivially never routes through `onBindReject` — but freshly amended normative text carrying a concept the same document declares dead invites reader confusion. Pre-existing (the clause predates this story; T6's amendment rewrote the surrounding enumeration, not this sentence); sweep at the next full spine re-distill, which the frozen epics `[AD-N]` mirror bullets are already flagged for.

## Deferred from: code review of 8-2-sandbox-prometheus (T4 round, 2026-09-21)

- source_spec: `_bmad-output/initiative-smpp-companions/tickets/epic-make-it-observable-and-installable/tickets/story-sandbox-prometheus-plan.md`
  summary: A8's corrected `_max`-inclusive timer fan-out (124 forward / 123 reverse, the arithmetic of record for the next live conformance check) is pinned by no test — `MetricsEndpointTest.scrapeCarriesBothHistogramFamiliesPreRegistered` still asserts only `_bucket`/`_count`/`_sum` rows, the exact undercount the T2 correction fixed.
  evidence: Verification-gap layer (pre-verified as filed): repo-wide `grep -rn '_max' --include='*.java'` over `proxy/src`, `buildSrc/src`, `codec/src` returns zero; the scraped body in that very test already contains the `_max` rows unasserted (`PrometheusMeterRegistry` rendering; the T1 idle count of 37 rows across both families only adds up with one `_max` per timer). A Micrometer/registry change dropping `_max` stays GREEN across all 550 tests while the recorded baseline silently disagrees — surfacing only at the next manual live check. Cannot land inside 8.2 (frozen AC4: the story's whole diff touches nothing under `proxy/`); a standalone test-only commit or Story 8.3 carries it — extend the histogram assertions with the zero-valued `_max` rows in the existing assertion style.
- source_spec: `_bmad-output/initiative-smpp-companions/tickets/epic-make-it-observable-and-installable/tickets/story-sandbox-prometheus-plan.md`
  summary: No repeatable check that the sandbox `prometheus` fixture still resolves — nothing recurring reads `sandbox/compose.yml` or `sandbox/prometheus/prometheus.yml`, so the service's designed-silent failure modes (a mount-path typo makes the daemon create a directory at the bind source — the documented §8 class that bit the T1 proof itself; no healthcheck/`depends_on` by design) leave a dead metrics consumer invisible to every automated gate until an operator happens to run the §4 `/-/ready` curl.
  evidence: Verification-gap layer (pre-verified as filed): searches over `buildSrc/src`, `proxy/src`, `codec/src`, all `*.gradle*`, and `.github` find zero references outside sandbox docs and `_bmad-output`; the story's own verification (compose config parse + the `909[01]` grep + `clean build`) is one-time manual commands recorded in Implementation Notes, and `clean build` never reads sandbox files. The story's Never clause assigns CI/`.github` work to Story 8.3 — wire `docker compose config` (+ config sanity) into that story's automation.
  **✅ CLOSED 2026-09-29 (Story 8.3 T3): the recurring check exists — `ci.yml`'s sanity step.**
  `cd sandbox && docker compose config` runs as a named step in the CI lane
  (the workflow's "Compose config sanity" step, `.github/workflows/ci.yml`,
  commit `738015b`, 2026-09-27) — on every push to `main`,
  every publish run, and every dispatch — so a `sandbox/compose.yml` edit that stops resolving
  fails the lane red instead of hiding until an operator's §4 curl. Scope note, kept honest:
  the step is config-parse only (the entry's own ask); the daemon-side silent classes (a bind
  source the daemon materializes as a directory, the no-healthcheck-by-design posture) stay
  runtime behavior, documented for operators as the README §8 class — the automation was never
  going to catch those, and does not claim to.
- source_spec: `_bmad-output/initiative-smpp-companions/tickets/epic-make-it-observable-and-installable/tickets/story-sandbox-prometheus-plan.md`
  summary: Possibly carried-over evidence value — the adjudication `_sum` 0.183 s appears identically in the T1 proof run and the T2 landed-service run (story Implementation Notes + the A8 bullet); two independent boots each measuring their single adjudication at the same millisecond value is improbable, so the T2 figure may be a copy-paste from T1 rather than an observation.
  evidence: Maybe-false (would be MEDIUM if carried over — evidence-record integrity in the story's own notes and in the PRD addendum's dated bullet). Settling evidence: a fresh §6.1 journey's `relay_binds_adjudication_seconds_sum` (compare against 0.183; a materially different value on the same rig suggests the T2 figure was carried), or the T2 session's raw scrape output if retained. If carried over, correct the T2 note and the A8 bullet; if genuine, add the "same value again" remark the note style calls for.

## Deferred from: code review of 8-2-sandbox-prometheus (story-close round, 2026-09-21)

- source_spec: `_bmad-output/initiative-smpp-companions/tickets/epic-make-it-observable-and-installable/tickets/story-sandbox-prometheus-plan.md`
  summary: The always-configured 9091 target's UP arm is config-derived only — every live observation to date (T1 proof, T2 A8 check) ran the rig's default single-instance reverse posture, so README §5.6's "9091 UP while a two-instance runbook pair runs" sentence (round-2 B11 markers, EN+RU) and the a/c runbook rows have never been observed live.
  evidence: Blind-hunter layer (story-close round, verified against the T5 note's own honesty scope and the A8 bullet): the pend lived only in the in-prose "first live confirmation pending" markers — no ledger row, while the same-class `_sum` identity pend has one. Settle by running any two-instance runbook pair (§5.6 a or c) and observing the 9091 target UP + both instances' series in the TSDB; confirm or annotate the §5.6 sentence and runbook rows then.
- source_spec: `_bmad-output/initiative-smpp-companions/tickets/epic-make-it-observable-and-installable/tickets/story-sandbox-prometheus-plan.md`
  summary: A8's forward-cell / N-id scrape formula (39+N observer meters, 122+N scrape rows forward under the `_max`-corrected arithmetic) has never been checked live — the 2026-09-20 first live check ran the lone-reverse posture (empty routing table), and the A8 dated bullet records the forward arm as unexercised, "deferred to whenever a forward rig runs".
  evidence: Blind-hunter layer (story-close round): the pend lived only as the A8 bullet's closing "Unexercised arm" sentence. Settle by running the §5.6 composed-runbook forward shape with a non-empty routing table (N ids), reconciling the scrape rows against 122+N (plus the 5 Prometheus-side scrape-health series), and appending the dated confirmation bullet to A8.

## Deferred from: code review of 8-3-github-ci-and-docker-hub-publish (2026-09-29)

- source_spec: `_bmad-output/initiative-smpp-companions/tickets/epic-make-it-observable-and-installable/tickets/story-github-ci-and-docker-hub-publish-plan.md`
  summary: The published release channel ships above-gate CVEs with no operator-surface disclosure — `v0.1.0`/`latest` (the tag every doc references) is built from netty 4.2.16.Final carrying CVE-2026-75595 (9.1 CRITICAL, mTLS/SNI auth bypass in `netty-handler` — the product's core path; fixed upstream 4.2.17/4.2.18) plus ~25 more NVD findings above the CVSS-5 gate, yet the deployment guide's publish-path section and the runbooks present `latest` as the stable release channel with no security note, and the root README's owasp badge reads red indefinitely with nothing on the page explaining it.
  evidence: Story 8.3 review, adversarial lens finding 4 (2026-09-29; owner triage: defer). The story's OWASP disposition (Implementation Notes, 2026-09-27) already parks every remediation path outside the story (`*.gradle.kts` frozen — the netty/Spring bumps + justified suppressions are separate story work); this entry carries the disclosure half the review surfaced: name the red owasp lane as the security tracker on the operator surfaces (a short security note in the deployment guide's publish path and/or a README badge caption), so the channel's known-CVE state is visible to operators. Settling evidence: the dependency-bump story and the disclosure note landing together.
  **✅ RESOLVED 2026-12-06 (Story 9.1):** netty bumped 4.2.16.Final → 4.2.21.Final at both pins (proxy property + bom, codec bom) — CVE-2026-75595 structurally retired (fixed 4.2.17+; latest 4.2.x, verified against Central 2026-12-06). Disclosure descoped by owner (2026-12-06): the deployment-guide security note and the README badge caption were each written and removed on owner instruction — no explicit disclosure prose; the owasp badge and its lane are the disclosure. Gate verification settled after four dispatches: run 1 exposed the remainder of the set (Spring Framework 7.0.8 critical cluster, log4j 2.25.4, jackson-databind 2.21.4 — all real, all NVD-range-verified), cleared by Boot 4.1.3 (framework 7.0.11, log4j 2.25.5) + a jackson-databind 2.21.8 floor; run 2 died pre-analysis on a suppression-path CWD bug; run 3 cleared every runtime finding but the checker suppression did not match its virtual shaded-guava entry; run 4 — the final state, squashed story commit — GREEN: zero unmitigated findings at CVSS ≥ 5.0, the only accepted risk being the dated suppression (dataflow-errorprone's shaded guava, annotation-processor configurations only, never shipped). Green owasp run on Actions, 2026-12-06, is the evidence; the full build suite was verified GREEN locally over each intermediate state.
- source_spec: `_bmad-output/initiative-smpp-companions/tickets/epic-make-it-observable-and-installable/tickets/story-github-ci-and-docker-hub-publish-plan.md`
  summary: Nothing automated observes the Kannel published-image contract — `kannel-image.yml` has no `pull_request` trigger (PRs editing `sandbox/kannel/**` merge with zero build validation; ci's PR lane parses compose.yml only), the version literal `1.5.0` lives in three files on three trigger paths (`sandbox/compose.yml`'s six `image:` pins, `kannel-image.yml`'s build/push tags, `sandbox/kannel/Dockerfile`'s source URL) with no tag-sync check, and no lane verifies the pinned tag exists on Docker Hub (`docker manifest inspect` appears nowhere in the repo).
  evidence: Story 8.3 review, 2026-09-29 — adversarial finding 6 + edge-case finding 7 + the verification-gap finding, one cluster (owner triage: defer). Two drift arms, both invisible to CI today: silent (Dockerfile bumped to a 1.5.1 source while the workflow still pushes `1.5.0` — the mutable tag quietly carries new binaries while README §4 claims the exact-version-pin idiom) and loud-but-green (compose pins a tag no lane ever pushed — every lane green, failure surfaces only at an operator's `docker compose up -d`). The cold-pull AC is held by exactly one live event (the 2026-09-29 round). Guards when picked up: a PR lane building the kannel image without login/push; deriving the pushed tag from the Dockerfile (single source of truth); an anonymous `docker manifest inspect` existence line in ci (works on PRs).

- source_plan: `_bmad-output/initiative-smpp-companions/tickets/epic-the-whole-codebase-meaty-review/tickets/story-owasp-compliance-round-plan.md`
  summary: Story 9.1's ticket text (R11 disclosure clause and verify line) requires operator-surface disclosure prose the owner removed everywhere mid-build (README caption and deployment-guide note each written then deleted on instruction) — the Refined Story file was left untouched.
  evidence: Story 9.1 quick review 2026-12-06 finding 1, plus the owner's same-day removal instructions. The build workflow may not edit ticket files; align the story text with the owner's no-disclosure-prose call via Sofia (bmad-agent-po) whenever the ticket is next touched.

- source_plan: none
  summary: DockerSecretsE2eTest class disabled pending rethink — the scan-coverage metering is environment-coupled and deterministically red on GHA runners (the tally counts tar-declared, i.e. compressed, blob sizes while the coverage floor compares docker history's UNCOMPRESSED layer bytes), green on the local uncompressed-export daemon.
  evidence: Two runner failures 2026-12-06 — DockerSecretsE2eTest.java:434 (absolute 100 MB pin, red BEFORE the netty bump) and :444 (relative ≥95%-of-history-bytes floor) — with local green both times; mechanism by code read: scanImageSave sums the tar header's declared size per entry, scanRegion inflates gzip blobs for marker scanning but the inflated byte count is never tallied. Owner call: disable and rethink in the Epic 9 code+tests / test-review stories rather than patch again mid-release. The rethink must decide like-for-like metering (tally the bytes actually streamed, inflated; or verify coverage against the export's own manifest/index inventory) and confirm the runner's actual export format before re-enabling. While disabled, FR-DEPLOY-4/SEC-098 has no automated artifact-boundary secret scan — a deliberate, bounded gap owned by this row.
