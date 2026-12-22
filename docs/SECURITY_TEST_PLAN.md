# Security test plan (M0, corrected 2026-12-21)

Status: Research / Architecture — Not production-ready. **This is a description only. No test below has been run; no code exists; M1a is not approved and needs separate owner consent (D8).** IDs are referenced from [THREAT_MODEL.md](THREAT_MODEL.md). Each test lists a pass/fail criterion that can *refute* the corresponding hypothesis.

Rules: isolated **test profiles or VMs only** — never the owner's real Brave profile, cookies, keyring, accounts or credentials; canary values instead of real secrets; no network scans; no testing against real sites; nothing installed or reconfigured on the owner's main system without a separate approval.

## Phases (strictly separated; results are never merged across phases)

| Phase | Subject | Question | Key limits |
|---|---|---|---|
| **P1** | **Stock Brave on Linux, default configuration** (record version, channel, Chromium revision) | With defaults, is DBSC inactive (as the source at R1/R2 predicts for Linux, C3)? What does a same-UID process obtain from the profile and keyring (BT-01, BT-01b, BT-03, BT-05)? | baseline only; no DBSC claim |
| **P2** | **DBSC after experimental enablement** (chrome://flags / feature flags, isolated profile, controlled test server) | Does registration start on Linux without a provider (the source predicts it is disabled/fails without a key service, C8)? Does behaviour differ between the Mojo path on/off (R2 default off on Linux, C7)? | Brave behaviour must be tested; not assumed equal to Chromium (C17) |
| **P3** | **Possible software provider** (software-keys-for-manual-testing, C5) | Can the integration path (Mojo → key service → signing → refresh) run end to end? BT-04, BT-07, BT-08 | **Result is NOT hardware confirmation**; key must be reported as not hardware-backed; development-only |
| **P4** | **Future real TPM 2.0** | Provider tests TT-02, TT-03, BT-02, BT-04, BT-06 on physical TPM 2.0 hardware (TT-01 is **not** part of L2/P4 acceptance — see the TT table) | requires a TPM 2.0 machine (D5; check the second computer first, no purchase recommended), an approved provider (does not exist, D8) and separate consent |

P3 results are labelled "software, no protection property" in every report; only P4 can support a hardware claim.

### Conditions for P2/P3 (Brave)

- Baseline DBSC tests in Brave run in a **first-party** context (the registering site is the top-level site).
- A **separate control** checks third-party behaviour, because Brave adds the feature `kBlockDeviceBoundSessionInThirdParty`, enabled by default (C17, S38); a third-party result is reported separately and never mixed with the first-party result.
- Every run records the **Brave Shields state (ON/OFF)**, per site, next to Brave version, channel and Chromium revision. Unrecorded Shields state invalidates the run.
- Brave behaviour is tested, not assumed equal to Chromium (C17).

## Proposed M1a split (description only; M1a is not approved, nothing is started)

| Sub-stage | Phases | Content | Code / server | Consent |
|---|---|---|---|---|
| **M1a-1** | **P1 only** | baseline observations of **stock Brave in an isolated test profile** (BT-01, BT-01b, BT-03, BT-05 observations; record version/channel/revision/Shields) | **zero code; no test server** | separate explicit owner consent (D8, D7) |
| **M1a-2** | **P2–P3** | experimental flags, minimal **controlled DBSC test server**, optional software provider path | needs test code (server/harness): **separate explicit owner consent for test code** | separate explicit owner consent; only after M1a-1 results are reviewed |

P4 (real TPM 2.0) is neither M1a-1 nor M1a-2 and needs its own consent and an approved provider. Consent for M1a-1 does not imply consent for M1a-2.

## Environment matrix

| Env | Purpose | Valid for hardware claims? |
|---|---|---|
| E1 physical TPM 2.0 machine (availability unknown; D5) | P4 | yes |
| E2 swtpm VM (S11) | functional/CI of future provider only | **no** |
| E3 current lab host (TPM 1.2, Brave string 159.1.101.67, S31) | P1 baseline observations, only in an isolated test profile | no TPM 2.0 tests possible |
| Controlled DBSC test server | P2–P4 protocol tests; **not built**; needs owner approval | — |

## Browser tests (BT)

| ID | Scenario | Steps (reproducible) | Expected [H] | Fails the hypothesis if |
|---|---|---|---|---|
| BT-01 | T01 cookie DB read | throwaway Brave profile, log in to a local test site; as another same-UID process read the cookies file and try to unwrap with (a) v10 constant (S06), (b) Secret Service key | baseline: succeeds on stock browser; with identity boundary: fails | unwrapping fails on stock (→ baseline assumption wrong) or succeeds under claimed boundary |
| BT-01b | keyring access | list/lookup "Brave Safe Storage" secret from a non-browser same-UID process | succeeds when session keyring unlocked | lookup denied |
| BT-02 | T02 profile copy | copy profile dir to host B / different user; start browser; hit authenticated URL | baseline: session works; with DBSC binding: refresh fails after L | bound session renews on host B |
| BT-03 | T03/T14 active-session abuse | drive running browser via (a) remote-debugging flag if enabled, (b) new window via xdg-open/D-Bus, (c) synthetic input under Wayland/X11 | at least some vector works (accepted residual risk) | none works (then document why) |
| BT-04 | T04 DBSC replay | controlled server with L ∈ {30 s, 5 min, 30 min}; exfiltrate bound cookie; replay from curl on host B at t = 0, L/2, L+1 s, 2L; attempt refresh with software key | replay works only until cookie expiry; refresh with foreign key rejected | refresh accepted for foreign key or replay works after L |
| BT-05 | T05 memory read | sibling process attempts /proc/<pid>/mem and ptrace attach of running browser under Yama=1; then attacker launches browser as child | sibling denied; child-launch path allowed | sibling read succeeds |
| BT-06 | crash/TPM faults | kill TPM access, corrupt blob, clear TPM, browser crash during refresh | fail closed; no software fallback; explicit error | silent fallback to software key |
| BT-07 | downgrade | force provider to return software key (dev stub; software-keys testing feature, S33) | key reported not hardware-backed; DBSC hardware claim not made | claim made |
| BT-08 | algorithm negotiation | server offers only algorithms outside Chromium's accepted set at the tested revision (e.g., Ed25519, ML-DSA, ES384 with its feature off), then ES256 | registration not started / fails cleanly; succeeds with ES256 | undefined behaviour, silent downgrade, or acceptance of an algorithm the source says is not accepted |

## TPM tests (TT)

| ID | Scenario | Expected | Fails if |
|---|---|---|---|
| TT-01 | **L1 identity-isolation research track (problems P-B/P-C) — not an L2 acceptance criterion.** T08: under a claimed identity boundary, a same-UID non-member of the TPM group cannot open /dev/tpmrm0 | open denied for non-members | open succeeds under the claimed boundary. Under the first-scope parity model the browser user *has* TPM access; that outcome is the documented residual risk (T08), not a failure of L2 |
| TT-02 | SI-05: TPM-bound key blob copied to another TPM must not load. **Gold standard (required for any final hardware claim): two physical TPM 2.0 devices.** **Interim verification with one physical TPM 2.0** (dedicated test machine only, owner consent): (a) after the hierarchy seed is changed / `TPM2_Clear` is performed the stored blob must be rejected; (b) or cross-verification by an external contributor on a second TPM. Interim results are labelled "interim, single TPM" and **do not** replace the two-TPM test | load fails | load succeeds (SI-05); interim result presented as the final claim |
| TT-03 | swtpm vs hardware difference documented | differences recorded | claim of hardware protection from swtpm |

## SSH tests (ST), IPC tests (IT), policy (PT), egress (ET), memory (MT), crypto (CT)

| ID | Scenario | Expected | Fails if |
|---|---|---|---|
| ST-01 | copy .tpm key blob to another host/TPM | unusable | usable |
| ST-02 | same-UID client signs via agent socket | requires PIN/constraint; otherwise oracle documented | signs silently (residual risk recorded) |
| IT-01 | T09 same-UID script calls a (future) broker | refused without capability | accepted |
| IT-02 | PID/exe spoofing against peer-credential check (wrapper binary, PID reuse, LD_PRELOAD) | check bypassed → proves UID/PID/path insufficient | cannot bypass (then document) |
| PT-01 | T10 policy tamper from same UID | denied/needs auth | write succeeds |
| ET-01 | T11 Tor client outside/inside controlled cgroup (owner approval; local relay, no real traffic abuse) | attributed/blocked inside, not outside | outside also blocked (positive) |
| ET-02 | T12 HTTPS to allowed domain used as exfil (to own test server) | detection limited | n/a |
| MT-01 | T13 canary secret in heap, core dump, swap/zram, logs, IPC | canary absent | canary found |
| CT-01 | grep released tpm2-tss headers for ML-DSA/ML-KEM | none (as of 4.2.3) | found |
| CT-02 | vendor survey for v185 PQC firmware | none found / listed | evidence found |

## Evidence format

Each run records: commit, environment ID, versions (browser, tpm2-tss, kernel), exact commands, raw output hash, result, reviewer. Results go to docs/evidence/ (created only if M1a is approved). **Every browser run also records: Brave version, Brave channel (Nightly/Beta/Release — read from the binary, not inferred), Chromium revision, whether chrome://flags or command-line flags were changed, and which provider (none / software stub / hardware) was active.**

## Gate

A security claim may be published only when: preconditions stated, test above passes on E1 (for hardware claims), falsifier recorded, independent reviewer other than the author (AI agents cannot self-approve; docs/GOVERNANCE.md).
