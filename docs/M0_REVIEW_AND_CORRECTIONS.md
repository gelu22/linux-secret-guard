# M0 review and corrections (2026-12-21)

Status: Research / Architecture — Not production-ready. Documentation and research only: no code, no tests, no Chromium/Brave build, no system change, no publication, no commit, no application, no purchase. No decision was approved on the owner's behalf. Revisions R1/R2 and Brave B1/B2: [SOURCES.md](SOURCES.md) §1. All verification dates: 2026-12-21. Labels: [F] fact, [A] assumption, [H] hypothesis, [Q] open.

## 1. Why this pass

The first M0 report contained claims that were incomplete or wrong (§4). This pass re-verified the Chromium and Brave facts against source at labelled revisions, split conflated statements, and reworded the funding and decision documents.

## 2. What was corrected (by document)

| Document | Correction |
|---|---|
| SOURCES.md | rewritten: revision table (R1, R2, B1, B2), sources S01–S39, claims register C1–C23 with confidence and status, unconfirmed list |
| ARCHITECTURE.md | reference architecture = browser-process UnexportableKeyService ↔ Mojo ↔ Network Service; legacy fallback status stated; diagrams redrawn; options ordered provider-first, no broker now; hypothesis labelling; ADRs moved to docs/adr/ (all PROPOSED) |
| BROWSER_SESSION_GUARD.md | three problems separated (P-A/P-B/P-C); DBSC availability split into (a) experimental availability, (b) default off on Linux, (c) no hardware provider; Brave version/channel/Chromium separated; DBSC boundaries stated |
| CRYPTOGRAPHY.md | five layers separated (JOSE mapping / DBSC-accepted / TPM 2.0 / libraries / Linux hardware); 16 Dec 2026 commit included without over-claiming; classical-prototype rationale re-based on protocol/integration limits |
| THREAT_MODEL.md | §1a three-problem table; host Brave labelled correctly |
| SECURITY_TEST_PLAN.md | phases P1–P4 separated; software-provider results not hardware proof; version/channel/revision recorded per run; isolated profiles/VMs only; not run, M1a unapproved |
| TECH_STACK.md, EXISTING_PROJECTS.md | revision caveats; provider interface as integration point; Brave channels; accepted algorithms; build decision deferred (D6) |
| DECISIONS_REQUIRED.md | D1–D14 rewritten as specified; all "requires owner acceptance"; D5 purchase option removed; D11 reworded; D10 stricter |
| M0_REPORT.md | §1, §6, §10, §14, §15, header, closing reworded; link to this file |
| OSS_GOVERNANCE.md | §2a publication checklist; AI-disclosure wording; research issues 1 and 3 |
| grants/OWNER_ACTION_CHECKLIST.md | Anthropic status wording; NLnet FAQ detail; OpenAI unverified items |
| docs/MILESTONE_0.md | `../grants/` path fixed (one-line edit to a supplied file) |
| README.md, PROJECT_STATUS.md | AI/unreviewed notice (draft, D9), links, status unchanged |

## 3. What was verified (details and links in SOURCES.md)

| ID | Claim | Rev. | Confidence | Status |
|---|---|---|---|---|
| C1 | DBSC code is built for Linux (`enable_device_bound_sessions = is_win OR is_linux OR is_mac`) | R1, R2 | High | fact |
| C2 | chrome://flags entry for DBSC on Linux exists | R1 | High (presence); end-to-end function not run | fact / hypothesis |
| C3 | `kDeviceBoundSessions` default-off on Linux; ES384 feature default-off | R1, R2 | High | fact |
| C4 | no Linux hardware provider; `GetUnexportableKeyProvider()` → `nullptr`; no Linux provider commit in 15–21 Dec 2026 window | R1, R2 | High at revisions; wider negative unverified | fact (bounded) |
| C5 | software dev-only provider via manual-testing flag | R1 | High | fact |
| C6 | Mojo wiring browser-process key service → Network Service | R1 | High | fact |
| C7 | `kUseUnexportableKeyServiceInBrowserProcess`: on everywhere at R1, off on Linux at R2 | R1 ≠ R2 | High | fact |
| C8 | legacy fallback still present; at R1 DBSC disabled if no browser-process service | R1, R2 (branch only R1) | High | fact |
| C9–C10 | accepted algorithms ES256/RS256 (+ES384 flag at R1); JWK only P-256/P-384/RSA | R1, R2 | High | fact |
| C11–C12 | 16 Dec 2026 JOSE-mapping commit 4e60f34db9ac (R1 only); Mojo enum lists Ed25519/ML-DSA (enumeration only) | R1 | High | fact; **no inference of DBSC support** |
| C13–C14 | tpm2-tss 4.2.3 no PQC IDs; TPM 2.0 v185 spec has PQC | — | High / High (announcement) | fact |
| C15–C17 | Brave Nightly 1.104.9 = Chromium 160.0.8195.60; Release 1.101.67 = 159.0.8154.113; Brave DBSC code points | B1, B2 | High | fact; Linux behaviour untested |
| C18–C21 | NLnet policy v2.0 + FAQ; Anthropic and OpenAI pages re-fetched, identical | — | High for page text | fact |

## 4. Claims that were wrong or incomplete

| Earlier claim | Problem | Now |
|---|---|---|
| "An extension cannot supply it (signing happens in the network service)" | incomplete architecture | browser-process key service + Mojo is the reference; network-process factory is legacy fallback |
| "DBSC disabled except Windows/macOS" / sometimes "unavailable on Linux" | conflated | (a) experimental availability, (b) default off, (c) no hardware provider — separate |
| "DBSC supports only ES256/ES384/RS256 (+none)" | not revision-specific; spec list ≠ Chromium accepted set | R2: ES256, RS256; R1: ES384 only behind default-off feature; "none" not accepted |
| "Brave 1.104.9 pins Chromium 160" | channel missing | 1.104.9 is **Nightly**; Release is 1.101.67 on Chromium 159 |
| "installed Brave one major behind master" / "stable vs 1.104.9" | misleading | host reports 1.101.67 (Release inferred); different channel, not "behind" |
| Chromium "signing only in network service" in change points | design built on legacy path | change points rewritten around `UnexportableKeyService` |
| DBSC described as covering "exfiltration and replay" without scope | boundaries unclear | P-A only; P-B and P-C stated as not covered |
| Anthropic "NOT ELIGIBLE YET" | too strong | "project too early, currently no strong basis to apply" (D11) |
| ADR-005 blanket Apache-2.0 + MPL split | too broad | conditional, per-patch provenance |
| D5 mentioned a purchase | not authorised | removed; check second computer first |
| MILESTONE_0 `../grants/` path | wrong root | fixed |

## 5. Audit of the M0 document set

Files located (not assumed): README.md, PROJECT_STATUS.md, AGENTS.md, CONTRIBUTING.md, SECURITY.md, .github/CODEOWNERS, docs/* (supplied: MILESTONE_0, MODULES, GOVERNANCE, ROADMAP, SCOPE, SECURITY_INVARIANTS, AI_DEVELOPMENT_POLICY, PROJECT_SUMMARY, M0_REPORT_TEMPLATE; phase-1: M0_REPORT, THREAT_MODEL, ARCHITECTURE, EXISTING_PROJECTS, BROWSER_SESSION_GUARD, CRYPTOGRAPHY, TECH_STACK, SECURITY_TEST_PLAN, OSS_GOVERNANCE, DECISIONS_REQUIRED, SOURCES), grants/*. Findings:

- **Consistency:** DBSC availability, algorithm lists, Brave labelling and architecture were made consistent across ARCHITECTURE, BROWSER_SESSION_GUARD, CRYPTOGRAPHY, THREAT_MODEL, TECH_STACK, EXISTING_PROJECTS, M0_REPORT, DECISIONS_REQUIRED.
- **ADRs vs conclusions:** ADR-001..005 are PROPOSED, now in docs/adr/; ADR-002 and ADR-005 were rewritten to match the corrected evidence.
- **Supplied files left unchanged** (not edited, except the one path): docs/MILESTONE_0.md line ~107 and grants/GRANTS_AND_SPONSORSHIP.md line ~71 still use the phrase "NOT ELIGIBLE YET" as generic instructions; for D11 the wording in DECISIONS_REQUIRED.md governs. docs/SCOPE.md, MODULES.md, ROADMAP.md, GOVERNANCE.md, SECURITY_INVARIANTS.md, AI_DEVELOPMENT_POLICY.md, PROJECT_SUMMARY.md, AGENTS.md, CONTRIBUTING.md, SECURITY.md were reviewed for conflicts with the corrected facts only at a keyword level (searches for Brave/DBSC/ES384/stable/network-service/eligibility/purchase) — **not** re-read line by line [limit].
- **Scope contradiction noted:** the foundation mentions Rust where justified, but the integration point is C++ in Chromium (M0_REPORT §14 item 7).
- **Unjustified claims removed/qualified:** "not present on Linux", "one major behind", broad ADR-005 licence claim, the claim that the extension question was settled by the network-service architecture.

## 6. Publication readiness (not published at review time)

Later state, 2026-12-22: the owner published the repository. LICENSE, NOTICE, CODEOWNERS, CODE_OF_CONDUCT.md and SECURITY.md are published; private vulnerability reporting is enabled; ruleset `protect-main` is applied. CI is still absent. Current checklist: [OSS_GOVERNANCE.md](OSS_GOVERNANCE.md) §2a.

| Item | State |
|---|---|
| LICENSE | missing at review time; **added 2026-12-22** after owner acceptance of D1 (official Apache-2.0 text; NOTICE added) |
| CODEOWNERS | placeholder at review time; **real handle set 2026-12-22** (D13) |
| Security contact | not configured at review time; **2026-12-22:** SECURITY.md points to private vulnerability reporting (owner must enable it) |
| CODE_OF_CONDUCT.md | missing at review time; **added 2026-12-22** (Contributor Covenant 2.1) |
| Branch protection | not applicable until published; rules in OSS_GOVERNANCE §2 |
| CI | none |
| README / PROJECT_STATUS | status line "Research / Architecture — Not production-ready" kept; AI notice added (draft) |
| Privacy | no GitHub handle, e-mail or token written in repo files (PII scan, §10) |

## 7. Research still needed (none done here)

1. Brave behaviour of DBSC on Linux (Nightly and Release), including chrome://flags exposure and the effect of the Mojo-path default (R2: off on Linux) — requires P1/P2 tests.
2. Brave Release 1.101.67 (Chromium 159.0.8154.113) at source level — not read.
3. When and why the browser-process path became default at R1 (commit not located in the 15–21 Dec 2026 window); behaviour with the legacy fallback.
4. Chromium sandbox constraints for TPM device access from the browser process; whether a Linux provider fits the `UnexportableKeyProvider` interface; upstream appetite.
5. Complete history/branch search for any Linux provider work (only a 6-day window checked).
6. Same-UID identity-boundary desktop-integration cost; Secret Service access control; AppArmor/SELinux, cgroup v2, libbpf, Chromium Linux sandbox docs not reviewed in depth.
7. Real v185 PQC TPM hardware; real-site DBSC adoption and cookie lifetimes.
8. NLnet propose form (fetch timed out); OpenAI form fields and terms; Anthropic criteria re-verification at decision time.
9. Independent human review of every M0 document.

## 8. Is M0 ready for approval?

**Ready for owner review as a documentation/research package — not ready to be approved as proof of feasibility.** Reasons at review time: nothing was tested; Brave's Linux DBSC behaviour is unverified; the hybrid architecture is a hypothesis; documents are AI-generated and not independently reviewed; publication prerequisites were missing; D1–D14 were undecided. Later state, 2026-12-22: D1–D14 were accepted and the repository was published; independent human review is still pending. Approval of M0 should be limited to "the research baseline and its stated uncertainties are accepted" — which only the owner can decide.

## 9. What must hold before M1a (M1a is not approved and not started)

1. Owner's explicit written consent for M1a, naming its scope (research/test only, phases P1–P4 in SECURITY_TEST_PLAN.md).
2. D7 accepted: isolated test profiles or VMs only, never the real Brave profile, cookies, keyring or accounts.
3. A pinned test matrix: Brave version, channel (read from the binary), Chromium revision, flags used.
4. Decision on P4 hardware (D5): second computer checked for TPM 2.0; swtpm results never presented as hardware proof.
5. D3/D4 accepted as scope and hypothesis; D8 decided (no C++ provider implied by M1a).
6. Build environment decision (D6) if any Chromium/Brave build were ever required; none is.
7. Independent human review of the M0 documents or an explicit owner decision to proceed without it.
8. D10 unaffected: no NLnet submission without written NLnet confirmation; no funding step implied.

## 10. Checks run on the documents

Relative links resolve; code fences balanced; no GitHub handle, e-mail address or token in repo files; no source-code files added (Markdown only); at that correction pass, changes were uncommitted in the working tree on branch `m0/research-report`. Results are in the final report to the owner's agent.

## 11a. Finalization pass (second correction, 2026-12-21)

Documentation only; no code, tests or commits. Changes:
- **Option A vs TT-01 resolved (proposed):** first scope (L2 / P-A) uses the Windows/macOS-parity model — browser process uses `/dev/tpmrm0` via tpm2-tss in the user's context; protects only against moving/refreshing a stolen session on another device; TPM use by active same-UID malware is a documented residual risk (S01 §2.1). TT-01 removed from L2 acceptance and moved to the L1 identity-isolation research track (P-B/P-C). Updated: M0_REPORT §2, §7, §11; ARCHITECTURE §5a, §8, §10; THREAT_MODEL T08; SECURITY_TEST_PLAN TT-01; TECH_STACK; ADR-001, ADR-002 (still PROPOSED).
- Flatpak/Snap limitation of Option A added (C22; S40, S41).
- SECURITY_TEST_PLAN: M1a split into M1a-1 (P1 only, zero code, no server) and M1a-2 (P2–P3, separate consent for test code); first-/third-party and Brave Shields conditions; TT-02 interim single-TPM verification beside the two-TPM gold standard.
- THREAT_MODEL: class M defined; `--load-extension` added to host observations, **re-read from the lab host's Brave process command line on 2026-12-21** (C23).
- M0_REPORT §4: "D8a" → "D8"; owner's name removed from this file; whole-repo PII scan run (result in the final report).
- MILESTONE_0.md and GRANTS_AND_SPONSORSHIP.md: two-sentence historical-input note under H1 (rest untouched).
- OSS_GOVERNANCE §2: single-owner variant (a); DECISIONS_REQUIRED recommendations updated (D10 do not submit; D11 do not apply; D12 the only recommended path after publishing a clean repo); OWNER_ACTION_CHECKLIST: verified fact list for the OpenAI form.

## 11. Unresolved problems and decisions

Unresolved: §7. Decisions requiring the owner's personal acceptance: all of D1–D14 ([DECISIONS_REQUIRED.md](DECISIONS_REQUIRED.md)); in particular D10 (NLnet, deadline 3 Jan 2027 12:00 CET), D13 (GitHub account), D2 (publication prerequisites).
