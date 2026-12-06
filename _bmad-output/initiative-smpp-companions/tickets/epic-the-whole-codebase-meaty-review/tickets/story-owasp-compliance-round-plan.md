---
title: 'Story 9.1 — OWASP compliance round'
type: chore
ticket: 1
created: '2026-12-06'
status: built
baseline_revision: '14a8456691010e1d131e845ad524cc20fe2adc2d'
route: oneshot
route_source: auto
risk: medium
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: ['_bmad-output/initiative-smpp-companions/deferred-work.md']
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Traces:** R11

**Problem:** The shipped dependency set carries above-gate CVEs — netty 4.2.16.Final includes CVE-2026-75595 (mTLS/SNI auth bypass in `netty-handler`, the product's core path) plus ~25 more NVD findings above the CVSS ≥ 5.0 gate — while the operator surface presents `latest` as a clean release channel and the README's owasp badge reads red with nothing explaining it.

**Approach:** Bump both netty pins to 4.2.19.Final (the latest 4.2.x on Central; the deferral names 4.2.17/4.2.18 as the fix floor — latest clears the most findings with the fewest suppressions), run `:proxy:dependencyCheckAnalyze`, add dated-justification suppressions only for findings that legitimately stay above gate, disclose the accepted-risk state on the operator surface (deployment-guide publish path + README owasp badge caption), and resolve the deferred-work CVE cluster row with evidence.

</frozen-after-approval>

## Implementation Notes

Oneshot because the change is ~6 lines of build-script version edits plus short docs notes; the only emergent part is the sweep result driving suppression content, which builds on this session's investigation, not a fresh subagent's.

Key facts from investigation (2026-12-06):
- Pins: `proxy/build.gradle.kts:23` `extra["netty.version"] = "4.2.16.Final"` + `:30` `platform("io.netty:netty-bom:4.2.16.Final")`; `codec/build.gradle.kts:20` the same bom. The comment above the proxy pin (lines 21–22, "Spring Boot 4.1.0 manages 4.2.15") updates with the bump.
- Gate: `dependencyCheck` block at `proxy/build.gradle.kts:196-206` — `failBuildOnCVSS = 5.0f`, `failOnError = true`, NVD key from env, formats HTML/JSON/SARIF/JUNIT. No `suppressionFiles` configured yet; no suppression file exists anywhere (verified) — add `suppressionFile` wiring only if the post-bump sweep still trips.
- The sweep is CI-invoked by name (`.github/workflows/owasp.yml`, weekly cron + dispatch, needs `NVD_API_KEY` secret); locally `./gradlew :proxy:dependencyCheckAnalyze --no-parallel` works with a warm local NVD DB (owasp.yml notes).
- SEC-099 deterministic floors (`buildSrc .../smpp.dependency-floors.gradle.kts`) are minimums — the raise keeps them satisfied; codec runtime purity is group-based (`io.netty` allowlist) so the version bump cannot trip it.
- Disclosure surfaces: `docs/deployment-guide.md` "The publish path — where the image comes from" section; `README.md:3` badges row (owasp badge last).
- Deferred-work row to resolve: the CVE cluster entry under "Deferred from: code review of 8-3-github-ci-and-docker-hub-publish" in `_bmad-output/initiative-smpp-companions/deferred-work.md`. The kannel-image entry beside it stays parked.

Implementation record (2026-12-06):
- Version correction (review findings 5 + re-check): the original pin 4.2.19.Final was NOT the latest 4.2.x — my Central query used a regex (`4\.2\.1[0-9]`) that could not see past 4.2.19, and the reviewer's counter-claim of 4.2.20 was itself stale. Central metadata (re-fetched 2026-12-06) says latest/release = 4.2.21.Final (pom resolves, HTTP 200). Pins moved 4.2.19 → 4.2.21.Final; the "latest 4.2.x" comment is now true. The frozen Approach's "4.2.19.Final" is superseded by its own criterion (latest 4.2.x) — recorded here and in the Plan Change Log, frozen block untouched.
- Verification results: `./gradlew clean build` GREEN over 4.2.19.Final (BUILD SUCCESSFUL in 2m 55s, 2026-12-06) — the TLS/relay/Docker suites passing over the bumped netty re-exercise the deny-on-saturation posture `TlsWiringConfig`'s javadoc documents; re-run GREEN required over 4.2.21.Final before finalize. Version grep per the corrected expectation below.
- Local gate run could NOT complete: NVD returned 429 (no `NVD_API_KEY` locally → unauthenticated throttled API) and `failOnError` aborted the analysis rather than judge on stale data. Honest fallback per plan: the gate run rides the `owasp` workflow dispatch after push; the first post-bump run must be checked before the CVE state is called clean. No suppressions added — none were observed, nothing to justify. The deferred-work row is marked PARTIALLY RESOLVED accordingly (disclosure + bump landed; gate verification explicitly open).
- Owner renegotiation mid-build: a README badge caption was written, then removed on owner instruction ("the badge is obvious, no need for explicit prose"). Disclosure lives solely in the deployment-guide publish-path note. This supersedes the frozen Approach's README-caption half (owner's call; story 9.1's disclosure clause still names the caption — deferred-work row added for the Sofia-side ticket alignment).
- `TlsWiringConfig.java:26` javadoc ("4.2.16.Final sources") left verbatim — it records which netty sources a behavioral claim was verified against (history, not a pin). `buildSrc` CodecPurityGateTest's 4.2.16.Final literals left — arbitrary test data for the purity gate. The grep verification therefore means: zero pin-bearing references (build scripts + pin comments), which holds.
- Files touched: `proxy/build.gradle.kts`, `codec/build.gradle.kts`, `docs/deployment-guide.md`, `_bmad-output/initiative-smpp-companions/deferred-work.md`, this plan. `README.md` was edited and reverted — net zero.
- Final file state (after the third owner instruction, same day): `docs/deployment-guide.md` also restored to original — net zero. The shipped diff is exactly: the two build-script netty pins (+ their rewritten reference-free comments), `deferred-work.md`, and this plan. This supersedes the disclosure-surface statements in the earlier bullets; the Plan Change Log's third entry is the authoritative record of the descope.

Gate-round record (2026-12-06, the owasp dispatch the plan named): the first dispatched run came back red over the bumped netty — netty itself fully cleared (zero io.netty findings), the remainder was the rest of the set: Spring Framework 7.0.8 (17 CVEs stamped across aop/beans/context/core/expression — verified REAL, not a CPE artifact: NVD lists e.g. CVE-2026-47884 at 7.0.0–7.0.8; unreachable vector in a headless proxy, but the gate is version-based), log4j-api/to-slf4j 2.25.4 (CVE-2026-49844, fixed exactly at 2.25.5), jackson-databind 2.21.4 (CVE-2026-54515, fixed on the 2.21.x tail; 2.22.0 is itself listed as affected), and dataflow-errorprone's shaded guava 7.1 (build-time-only). Fixes applied per the owner's call (Boot 4.1.3 over 4.2.0 — patch line, framework 7.0.11 + log4j 2.25.5 via the BOM; the framework minor stays a separate deliberate round): Boot plugin 4.1.0 → 4.1.3; jackson-databind constrained to 2.21.9 (the encoder's transitive is outside Boot's 3.x jackson BOM); first sanctioned suppression added (dataflow-errorprone / CVE-2023-2976, dated justification: annotation-processor classpath only, never shipped) in `proxy/config/dependency-check-suppressions.xml`, wired via `suppressionFile`. Netty 4.2.21 property override keeps winning over the 4.1.3 BOM's 4.2.20. Awaiting: clean build over the 4.1.3 stack, then re-dispatch and a green read closes the loop.

Dispatch-loop record (same day, four dispatches): (1) red on the findings above — the dependency round fixed; (2) died pre-analysis: the suppressionFile's relative path resolved against the CI working directory, not the project dir — fixed to an absolute path; (3) ran clean, all dependency findings cleared, the lone above-gate row was the suppressed one NOT matching: the report artifact shows the shaded guava as a virtual entry whose filePath is the pom.xml INSIDE the jar (no packageUrl), so the jar-suffixed regex never matched — corrected to an unanchored `.*dataflow-errorprone.*` scoped with the exact CVE; (4) GREEN — zero unmitigated findings at CVSS ≥ 5.0; the deferred-work CVE row is closed RESOLVED with the loop's evidence. The story's six commits were squashed into one at owner request (same tree, plus the closure records).

## Plan Change Log

- 2026-12-06, review finding 1 (owner renegotiation, surfaced by the quick lens): the README owasp-badge caption named in the frozen Approach was written and then removed on the owner's mid-build instruction — the badge is self-explanatory. Amended: disclosure surface = the deployment-guide publish-path note only; README untouched. Known-bad avoided: caption prose the owner explicitly rejected surviving into the shipped docs. KEEP: the deployment-guide note's mechanism content (lane, gate, badge pointer) — reviewed and softened per finding 6. The frozen block is untouched per the lock rule; this entry + Implementation Notes carry the renegotiation.
- 2026-12-06, review finding 5 (wrong "latest" claim, compounded by a stale re-check): pins moved 4.2.19.Final → 4.2.21.Final after re-fetching Central metadata (latest/release = 4.2.21.Final, 2026-11-16; pom verified). Amended: both boms, the version property, and both pin comments; the Verification grep expectation rewritten to enumerate the six intentional non-pin occurrences. Known-bad avoided: a factually wrong "latest 4.2.x" comment in the exact spot the next bump decision reads, and a pin a release behind the fix line. KEEP: the clean-build verification was re-run over the final pin before status `built`.
- 2026-12-06, owner instruction (third renegotiation, same day): the deployment-guide `Dependency security` paragraph removed outright — the disclosure prose is descoped everywhere (README caption earlier, guide note now); the owasp badge and its lane are the disclosure. Amended: guide restored to its original text (header changelog line included); both build-file pin comments rewritten without story refs/dates per the owner's standing rule — any comment touched from now on carries no story/AD/FR-style references, while untouched comments keep theirs. Known-bad avoided: rejected prose surviving in shipped docs, and fresh comment lines re-seeding the spec-id references story 9.6 exists to strip. KEEP: the R11 gate-and-bump substance, which this does not touch; the descope is recorded in the deferred-work marker and the epic ticket stays the owner's to align via Sofia.

## Review Triage Log

Quick lens, 2026-12-06 — six findings, five patched, one half-patched/half-deferred, none rejected as false:

1. README caption named in frozen Approach but absent (owner renegotiation) — medium, real: patched by recording the renegotiation in the Plan Change Log; the ticket-text alignment half deferred to deferred-work.md (build may not edit ticket files).
2. Verification grep failed as written (six live non-pin occurrences) — medium, real: patched; the Verification expectation now enumerates the six intentional occurrences (TlsWiringConfig history javadoc + purity-gate fixtures) and demands zero pin-bearing references, which holds.
3. clean-build result unrecorded; TLS javadoc cites 4.2.16 sources under a 4.2.21 runtime — medium, real as a record gap: patched by recording both GREEN builds (2m 55s over 4.2.19; 2m 53s over 4.2.21); the suites passing over the bumped netty re-exercise the deny-on-saturation posture the javadoc documents; the javadoc itself stays verbatim as history.
4. Deferred-work row marked ✅ RESOLVED before verification existed — high, real (the ledger's own documented false-RESOLVED trap): patched; marker downgraded to ◐ PARTIALLY RESOLVED naming the exact settling action (dispatch the owasp workflow once landed on main; green closes, red gets fixes or dated suppressions).
5. "Latest 4.2.x on Central" factually wrong — medium, real, and the reviewer's own counter (4.2.20) was stale too: patched after independent re-fetch (metadata latest/release = 4.2.21.Final, 2026-11-16, pom HTTP 200); pins moved to 4.2.21.Final and the clean build re-run GREEN over it.
6. Guide's "green run means clean" overstated vs the build's unscored-CVE caveat — medium, real when filed: mooted by the owner removing the entire paragraph the same day; no shipped text remains to soften, and the caveat lives on in the build file's own comments.

## Verification

**Commands:**
- `./gradlew clean build` -- expected: GREEN (TLS/relay/Docker suites over the bumped netty; SEC-099 floors and purity gates pass).
- `./gradlew :proxy:dependencyCheckAnalyze --no-parallel` -- expected: exit 0 — zero unmitigated findings at CVSS ≥ 5.0 after bumps + justified suppressions. If the local sweep cannot complete (cold NVD DB, no key), the gate run rides the `owasp` workflow dispatch once this work is pushed — say so in the report instead of claiming it green.
- `grep -rn "4.2.16.Final" proxy/ codec/ buildSrc/` -- expected: six non-pin occurrences only, each enumerated and intentional: `proxy/src/main/java/smpp/companion/proxy/tls/TlsWiringConfig.java:26` (javadoc recording which netty sources a behavioral claim was verified against — history, not a pin) and `buildSrc/src/test/kotlin/smpp/companions/buildsrc/gates/CodecPurityGateTest.kt` lines 30/47/81/100/118 (arbitrary fixture coordinates for the purity gate). Zero pin-bearing references: the property, both boms, and the pin comments read 4.2.21.Final.

**Manual checks:**
- `docs/deployment-guide.md` publish-path section carries the security note naming the accepted-risk state; `README.md` badge row carries a caption/line explaining the owasp badge as the security tracker; every suppression entry carries a dated justification tied to the risk it accepts.
- The deferred-work CVE cluster row records its resolution with a pointer to this story.
