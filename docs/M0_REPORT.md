# Milestone 0 report

**Status:** Research / Architecture — Not production-ready. No production code was written.
**Prepared by:** Linux Secret Guard agent (AI), for owner review. **Not yet human-reviewed.**
**Date / research window:** 2026-12-21 (Europe/Warsaw), initial report and correction pass the same day (see [M0_REVIEW_AND_CORRECTIONS.md](M0_REVIEW_AND_CORRECTIONS.md)). Chromium revisions: R1 = main @ 5b13a6302c97 (162.0.8231.0), R2 = tag 160.0.8195.60; Brave B1 = Nightly 1.104.9, B2 = Release 1.101.67 (definitions in [SOURCES.md](SOURCES.md)).
**Repository state (updated 2026-12-22):** public repository https://github.com/gelu22/linux-secret-guard, `main` protected (PR required). This report was written before publication; its text otherwise reflects the 2026-12-21 research state.
**Reading note:** M0 documents are AI-generated and need independent human review. D1–D14 were accepted by the owner on 2026-12-22; M1 and M1a still need separate consent.
Labels: [F] fact (source ID in [SOURCES.md](SOURCES.md)), [A] assumption, [H] hypothesis (test ID), [Q] open question.

## 1. Executive conclusion

1. The most evidence-backed first target is a **Linux hardware-backed DBSC session key for Chromium/Brave** [H]. Findings, kept separate: (a) experimental DBSC **is available** on Linux in Chromium — code built, chrome://flags entry exists [F: C1, C2; not run]; (b) `kDeviceBoundSessions` is **disabled by default on Linux** [F: C3]; (c) at the originally analysed revision 5b13a63 (and at 160.0.8195.60) there is **no hardware key provider for Linux** — `GetUnexportableKeyProvider()` returns Windows/Apple or nullptr [F: C4]; a software dev-only provider can be enabled for manual testing [F: C5]. The wider negative (nothing exists in other branches/history) is not verified.
2. Three separate problems: cookie theft/transfer, active-session use by malware, and profile/process-memory access. DBSC makes it harder to use **stolen cookies on another device** (window bounded by the server's cookie lifetime) [H: BT-04]; it does **not** protect against active malware, does not stop malware using the logged-in browser (non-goal, [F: S01 §2.1]), and is not protection against every infostealer.
3. Same-UID separation needs a **different identity**; UID/PID/path checks and SO_PEERCRED are not boundaries [F: S17; H: IT-02]. Whether a dedicated browser identity is usable on a real desktop is **unmeasured**.
4. PQC is not available end-to-end, and five layers are separate (CRYPTOGRAPHY.md): the Chromium JOSE mapping was widened on 16 Dec 2026 to Ed25519/ML-DSA names (R1 only, behaviour unchanged) [F: C11]; DBSC **accepts** only ES256/RS256 (+ES384 behind a default-off flag at R1) and builds JWKs only for P-256/P-384/RSA [F: C9, C10]; TPM spec v185 has ML-KEM/ML-DSA [F: C14]; tpm2-tss 4.2.3 has none (open PR #3046) [F: C13]; real v185 hardware is unknown [Q]. Any prototype stays classical (ES256, class C) because of these protocol/integration limits.
5. The development laptop has a **TPM 1.2**; hardware tests need another device [F: S31].
6. Funding: OpenAI — the only recommended funding path, after the owner publishes a clean M0 repo, with an honest research status and after the owner personally checks the terms (credits are not guaranteed funding); Anthropic — project too early, currently no strong basis to apply; NLnet — **do not submit without prior written NLnet confirmation of GenAI-policy compliance** (D10).
7. M0 is ready **for owner review as documentation**, not for approval of any implementation: feasibility is not proven, nothing was tested, and the gaps in §15 and in M0_REVIEW_AND_CORRECTIONS.md remain. All of D1–D14 await the owner. M1 and M1a have **not** been started.

## 2. Feasibility and scope recommendation

First release scope (proposal D3): Browser Session Guard L2 only (problem P-A) — Linux TPM 2.0 key provider for DBSC in a Chromium-derived browser, one distribution (Omarchy/Arch family as lab target), one TPM 2.0 device class, tested against a controlled DBSC server. L1 (profile isolation) is a separate research track until measured. Model (proposed, resolves the earlier Option A vs TT-01 conflict): parity with Windows/macOS — the browser process uses `/dev/tpmrm0` via tpm2-tss in the user's context (needs TPM-device permission); protection is **only** against transfer and refresh of a stolen session on another device; TPM use by active same-UID malware is a documented residual risk (S01 §2.1). Identity isolation (L1; problems P-B and P-C) is a separate research track, which owns TT-01.

WP6 classification:

| Feature | Class | Evidence |
|---|---|---|
| Threat model, invariants, tests | mandatory core | docs/SCOPE.md |
| Hardware-key provider (Linux, classical) | mandatory core for BSG | S02–S04 |
| Browser Session Guard | first integration | default confirmed |
| Identity boundary / profile isolation | first integration, **unproven** | ARCHITECTURE.md §4 |
| Broker | not selected; only if M1 proves need | ARCHITECTURE.md §5 |
| SSH Guard | independent module (later) — ssh-tpm-agent exists (S12) | no change |
| Egress Guard | independent module (later) | S18, S19 |
| Data Guard | later | no change |
| PQC provider | design constraint; not blocker | CRYPTOGRAPHY.md |
| Memory security | cross-cutting | no change |
| Blockchain / agent wallet | out of scope | no evidence to change |

## 3. Threat model findings

See [THREAT_MODEL.md](THREAT_MODEL.md): honest same-UID statement (§2), lab host observations (§4), 14 scenarios with prerequisites, class, residual risk, test and falsifier (§5). Lab observations (metadata only; one Omarchy host, 2026-12-21): kernel 7.3.8-4-omarchy; active LSMs lockdown, capability, landlock, yama, bpf, ima, evm (no AppArmor/SELinux); ptrace_scope=1; Brave 159.1.101.67 using gnome-libsecret; cookie DB and keyring files mode 0600 (readable by any same-UID process); TPM = TCG 1.2 with only /dev/tpm0; core dumps via systemd-coredump; zram swap. No secrets were read.

## 4. Attack scenarios and reproducible tests

14 scenarios → tests BT/TT/ST/IT/PT/ET/MT/CT in [SECURITY_TEST_PLAN.md](SECURITY_TEST_PLAN.md). **None has been executed against LSG code**; baseline tests on stock Brave in a throwaway profile are the proposed first M1 step (D8).

## 5. Browser Session Guard feasibility

See [BROWSER_SESSION_GUARD.md](BROWSER_SESSION_GUARD.md). Extension insufficient (native change points listed in §4 there). Residual window model: W_replay ≤ L (cookie lifetime) for sites adopting DBSC; unbounded for in-place use; no claim for arbitrary sites.

## 6. Chromium / Brave code locations and patch strategy

Chromium R1 (main @ 5b13a6302c97): `crypto/unexportable_key.cc` (provider selection), `crypto/unexportable_key.h` (provider interface, dev stub), `net/base/features.cc` (`kDeviceBoundSessions` default), `net/features.gni` (build flag), `net/device_bound_sessions/` (incl. `session_service.cc`), `components/unexportable_keys/` (`UnexportableKeyService`, task manager, Mojo), `chrome/browser/net/profile_network_context_service.cc` (Mojo wiring), `services/network/` (`UnexportableKeyServiceProxied`), `components/os_crypt/async/browser/posix_key_provider.cc` (constant v10 key). **Reference architecture:** browser-process `UnexportableKeyService` ↔ Mojo ↔ Network Service [F: C6]; the network-process factory fallback is legacy, still present at R1 and R2 [F: C8]; the Mojo path is on by default on all platforms at R1 but only Windows/macOS at R2 [F: C7].

Brave: **Nightly v1.104.9** uses Chromium 160.0.8195.60 (R2); Beta v1.103.52 the same; **Release v1.101.67** uses Chromium 159.0.8154.113; the lab host reports 159.1.101.67 = v1.101.67 (Release channel inferred) [F: C15, C16]. Brave has a DBSC browser test and a third-party-block feature, `patches/net-base-features.cc.patch` does not touch `kDeviceBoundSessions` [F: C17]. **Brave's DBSC behaviour on Linux is not verified and must not be assumed identical to Chromium.** Strategy: upstream-first; Brave patch as fallback (ADR-003); every test records Brave version, channel and Chromium revision.

## 7. TPM and Linux application-identity findings

tpm2-tss stable 4.2.3 is the integration point [F: S09]. TPM device access: on the lab host the device node is tss-owned, mode 0660, and the user is not in tss [F: S31] — so on that host direct TPM calls from user processes fail. **Under the proposed first-scope model the browser's user must be granted access to `/dev/tpmrm0`** (group or udev rule), after which any same-UID process may reach the TPM: this is the accepted residual risk of Option A (T08), not a defect to be tested away in L2. Whether a dedicated identity can keep the TPM away from malware is the L1 research track (TT-01) [H]. Flatpak/Snap sandboxes block `/dev/tpmrm0` by default, a limitation of Option A outside native packages (S40, S41). Identity mechanisms compared in ARCHITECTURE.md §4. systemd-creds can bind credentials to the local TPM2 but is system-service oriented [F: S14].

## 8. PQC hardware/software compatibility

See [CRYPTOGRAPHY.md](CRYPTOGRAPHY.md). N/S/C key classes; no shipping v185 hardware found in primary sources [Q]; OpenSSH 10.6 has a software hybrid ML-DSA-44+Ed25519 signature [F: S13].

## 9. Existing project reuse assessment

See [EXISTING_PROJECTS.md](EXISTING_PROJECTS.md): reuse tpm2-tss, swtpm (CI only), OpenSSH, ssh-tpm-agent (later), systemd, Landlock; contribute the Linux provider upstream; avoid eBPF for now; AppArmor/SELinux not audited in depth.

## 10. Architecture options comparison

| Option | Security boundary | Complexity | Same-UID resistance | Recommendation |
|---|---|---|---|---|
| A per-application provider (existing `UnexportableKeyService` + new Linux provider) | TPM device permissions | low–medium | none alone | first thing to study |
| B privileged broker | broker identity + IPC | high | oracle for any same-UID caller unless identity is solved | not built now; only if experiments show a need |
| C hybrid | provider + narrow broker | medium | = A + identity boundary | working hypothesis (ADR-001/002 proposed; hypothesis requiring an experiment; no central broker now) |

## 11. Recommended first release and acceptance tests

Acceptance for L2 / P-A (all must pass on a physical TPM 2.0 for hardware claims): BT-02/BT-04 (copied profile and replayed cookie cannot renew a bound session after L), BT-06/BT-07/BT-08 (fail closed, no silent downgrade, clean algorithm negotiation), TT-02 (blob not portable to another TPM; interim verification with one TPM allowed, gold standard two physical TPMs), plus a published list of what remains possible (BT-03, T14, T08: active same-UID malware can use the TPM and the live browser). **TT-01 is not an L2 acceptance criterion**: it moved to the separate identity-isolation research track (L1; problems P-B and P-C). Stated limitation in the README: does not stop active use of the live browser or the TPM by malware.

## 12. Technology stack and dependency risks

See [TECH_STACK.md](TECH_STACK.md). Main risks: Chromium rebase cost; build capacity (lab laptop too small [A]); tpm2-tss security fix cadence; no PQC in released TSS.

## 13. OSS governance and community plan

See [OSS_GOVERNANCE.md](OSS_GOVERNANCE.md): roles, branch ruleset, CODEOWNERS proposal, disclosure flow, least-privilege CI proposal (not enabled), release/supply-chain policy, 10 concrete research issues. No maintainers/contributors/users claimed.

## 14. Funding programme eligibility

Based on actual owner history, not LSG aspirations. Details and checklists: [../grants/OWNER_ACTION_CHECKLIST.md](../grants/OWNER_ACTION_CHECKLIST.md).

| Programme | Result (2026-12-21) | Basis |
|---|---|---|
| OpenAI Codex for Open Source | **The only recommended path: after the owner publishes a clean M0 repository, with an honest research status and a personal check of the terms**; credits are not guaranteed funding; research stage, no users | S25; repo not yet public; form fields and programme terms **not verified** by the agent |
| Anthropic Claude for Open Source | **Project too early; currently no strong basis to apply** | Programme criteria re-read 2026-12-21 (S26, C20): Maintainer Track thresholds, account ≥ 2 years, 90-day public OSS activity, OSI-licensed project. A read-only audit of the logged-in GitHub account found no external-contribution evidence for LSG; unrelated repositories are not LSG evidence (D14); account identity is unresolved (D13) |
| NLnet Restack | **Do not submit without prior written NLnet confirmation of GenAI-policy compliance** | S28/S36 (policy v2.0, FAQ): GenAI banned for proposal and funded artefacts (code, design, documentation); read-only uses allowed with disclosure; FAQ: AI as coding partner → ineligible; this M0 text is AI-generated and must be disclosed as pre-existing AI-generated material; deadline 3 Jan 2027 12:00 CET. Verify the policy again before any step |
| NLnet CodeSupply | not a fit | S29 |

Contradictions/ambiguities found in the supplied files (WP0):
1. grants/GRANTS_AND_SPONSORSHIP.md says the Anthropic page advertises "Claude Max 20x" while the terms say "Claude Ultra"; on 2026-12-21 both pages say **Claude Ultra** (S26). Resolved for today; re-check at redemption.
2. OpenAI form fields in the grants note are unverified from the agent's side (S25).
3. docs/MILESTONE_0.md referred to `../grants/GRANTS_AND_SPONSORSHIP.md` although the file is at `grants/`; **fixed** in the correction pass (path now `grants/GRANTS_AND_SPONSORSHIP.md`).
4. (Resolved locally 2026-12-22: LICENSE, CODE_OF_CONDUCT.md, security channel added; CI and CODEOWNERS enforcement remain with the owner.) README states "License: Apache-2.0 (proposed)" but the repo has **no LICENSE file**; CONTRIBUTING mentions a code of conduct but no separate file exists; no CI exists; SECURITY.md contact channel is not yet configured; CODEOWNERS uses a placeholder (all expected pre-publication tasks).
5. The brief for WP2 assumes "Chromium Linux unexportable-key code"; at R1 and R2 no Linux hardware provider exists (only a dev software stub); DBSC itself is compiled for Linux and can be enabled experimentally.
6. docs/SOURCES.md originally listed sources as "checked 21 December 2026" without exact files; replaced by a register with IDs, URLs and revisions.
7. The foundation says "Rust where memory safety justifies it" but the key integration point (Chromium) is C++; Rust has no role in the first experiment.
8. The licence combination Apache-2.0 + MPL-2.0 patches needs an explicit rule (D1).

## 15. Risks and unresolved questions

- No TPM 2.0 hardware on the lab laptop [F]; second machine unverified [Q].
- Same-UID boundary desktop-integration cost unmeasured [Q].
- Brave's own DBSC behaviour on Linux is not verified by test and not fully read in source [Q]; Brave channel/version/Chromium revision must be recorded per test (installed host Brave = v1.101.67 on Chromium 159, Release channel inferred; Nightly 1.104.9 is on Chromium 160).
- Whether the browser-process Mojo path works on Linux Brave Nightly (R2 default: off on Linux) and what the legacy fallback does is untested [Q].
- Upstream Chromium appetite for a Linux provider unknown [Q]; compromised-machine scenarios are out of upstream's threat model (S07).
- AppArmor/SELinux, cgroup v2, libbpf, Secret Service access control, Chromium Linux sandbox docs: **not reviewed in depth** (SOURCES.md).
- Real-world DBSC adoption by sites and typical cookie lifetimes not sourced [Q].
- Real PQC TPM hardware availability unknown [Q]; FIPS 203/204 errata pending (S23).
- All documents are AI-generated and unreviewed by a human or an independent security reviewer.
- Publication (state 2026-12-22): the repository is public; LICENSE, NOTICE, CODE_OF_CONDUCT.md, SECURITY.md and CODEOWNERS are published; private vulnerability reporting is enabled; ruleset `protect-main` requires a pull request. CI is not enabled. Remaining branch-protection proposals are in OSS_GOVERNANCE.md §2.

## 16. Decisions required from the owner

See [DECISIONS_REQUIRED.md](DECISIONS_REQUIRED.md) (D1–D14). D1–D14 were accepted on 2026-12-22. D1 and D2 are done as publication decisions. Still waiting: independent human review, the OpenAI decision, and separate consent before M1/M1a.

## 17. Review and corrections

See [M0_REVIEW_AND_CORRECTIONS.md](M0_REVIEW_AND_CORRECTIONS.md) for what changed after the first report, what was verified, which claims were wrong or incomplete, and the readiness verdict.

## 18. Sources

Register with exact URLs, versions/commits and access date (2026-12-21): [SOURCES.md](SOURCES.md).

---

**Stopped after the report. M1 and M1a have not been started and will not start without your explicit decision.**
