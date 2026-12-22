# Browser Session Guard — feasibility (M0, corrected 2026-12-21)

Status: Research / Architecture — Not production-ready. Labels: [F] fact, [A] assumption, [H] hypothesis, [Q] open question. Sources and revision IDs: [SOURCES.md](SOURCES.md) (R1 = Chromium main @ 5b13a6302c97; R2 = Chromium 160.0.8195.60; B1 = Brave Nightly 1.104.9; B2 = Brave Release 1.101.67). Verified 2026-12-21. Nothing here was run as a test.

## 1. Three separate problems (never conflated)

| # | Problem | Mechanism that could address it | Covered by DBSC? | LSG status |
|---|---|---|---|---|
| P-A | **Cookie theft and transfer**: stolen session cookies/profile files replayed on another device | server-verified device binding (DBSC) with a non-exportable key; short-lived bound cookie | **Partly**: makes replay on another device harder after the short-lived cookie expires (S01 §2, §5). Not for sites that do not adopt DBSC or that issue long-lived unbound cookies | in scope (hardware key provider research; D3) |
| P-B | **Active-session use by malware**: malware drives the running, logged-in browser, or uses the signing capability while it runs | none identified at M0; would need identity separation (ADR-001) | **No.** DBSC §2.1 lists protection against active resident malware as a non-goal (S01); malware can use the logged-in browser | **no claim** (T03, T14) |
| P-C | **Profile and process-memory access**: same-UID reading of cookie DB, keyring-held key, or browser memory | OS identity separation (dedicated user, MAC label), os_crypt key handling | **No** (not a DBSC function) | separate research track, **no promise** (D3) |

DBSC is therefore **not** protection against every infostealer. It is one mitigation for P-A only.

## 2. Availability of DBSC in Chromium on Linux — three separate facts

| | Fact | Evidence (revision) | Confidence | Status |
|---|---|---|---|---|
| (a) | Experimental DBSC is **available** on Linux: code is built (`enable_device_bound_sessions = is_win OR is_linux OR is_mac`) and a chrome://flags entry for Linux exists | `net/features.gni` line 73 (R1, R2); `chrome/browser/about_flags.cc` ~9998–10004 (R1); C1, C2 | High for presence in source; Low that it works end-to-end on Linux (not run) | confirmed fact (presence); hypothesis (works) |
| (b) | `kDeviceBoundSessions` is **disabled by default on Linux** (enabled by default on Windows/macOS only); ES384 feature is default-off | `net/base/features.cc` lines 547–550, 611 (R1); same at R2; C3 | High | confirmed fact |
| (c) | **No hardware key provider for Linux** at R1 (the originally analysed revision 5b13a63) — `GetUnexportableKeyProvider()` returns Windows/Apple provider or `nullptr`; same at R2; no Linux provider commit in the 15–21 Dec 2026 log window. Earlier history, other branches and private work were not checked | `crypto/unexportable_key.cc` lines 43–55; C4 | High at the revisions; Medium for "nothing exists anywhere" | confirmed fact (at revisions); the wider negative is unconfirmed |
| (d) | A **software, dev-only** provider can be enabled for manual testing (`kEnableBoundSessionCredentialsSoftwareKeysForManualTesting`; header: "development purposes only") | `unexportable_key_task_manager.cc` lines 104–112 (R1), `about_flags.cc` ~9724–9732; C5 | High | confirmed fact; not a protection property |

Statement to use: *"DBSC is experimentally present on Linux in Chromium but off by default and without a hardware key provider; a software test provider exists."* Not: "DBSC is unavailable on Linux".

## 3. Where signing/key handling happens (reference architecture)

[F, R1, C6] The browser process owns an `UnexportableKeyService`; `ProfileNetworkContextService` creates the Mojo pipe and passes the remote in `NetworkContextParams.bound_sessions_unexportable_key_service`; the Network Service wraps it (`UnexportableKeyServiceProxied`) and `SessionService::Create` uses it. Registration and refresh run in the Network Service (`RegistrationFetcher` → `Secure-Session-Response`, S05); key generation and signing happen in the browser-process service via Mojo.
[F, R1 vs R2, C7] The browser-process path is on by default on all platforms at R1; at R2 (Brave Nightly base) only on Windows/macOS.
[F, C8] The legacy network-process factory fallback is still in the code at R1 and R2 and is marked for removal; it is not the design basis. At R1 DBSC is disabled when no browser-process service can be created.
Diagram: [ARCHITECTURE.md §2](ARCHITECTURE.md).

**An extension cannot be the solution** [H, from source structure]: it has no hook to supply a platform key provider, change cookie storage, or isolate processes. This earlier conclusion stands, but the earlier wording that signing happens only in the network service was incomplete (corrected here).

## 4. Native change points (hypothesis; nothing approved or implemented)

| # | Component | Change needed (if ever approved) | Upstreamable? |
|---|---|---|---|
| 1 | `crypto/unexportable_key.cc GetUnexportableKeyProvider()` (S02) | Linux branch returning a TPM 2.0-backed `crypto::UnexportableKeyProvider` (interface in S03: SelectAlgorithm, GenerateSigningKeySlowly, FromWrappedSigningKeySlowly, stateful key ops) | yes, needs Chromium OWNERS' agreement [Q] |
| 2 | new Linux provider sources over tpm2-tss ESAPI | hardware-backed flag only for a real TPM; wrapped-key format; auth handling | yes |
| 3 | `net/base/features.cc` `kDeviceBoundSessions` (S04); `network::features::kUseUnexportableKeyServiceInBrowserProcess` (S33) | enablement for Linux builds/flags; at R2 the Mojo-path feature must be enabled explicitly on Linux | yes, after maturity |
| 4 | browser-process `UnexportableKeyService` factory and Mojo wiring (S32) | probably none if the provider interface suffices; sandbox/permission path for TPM access in the browser process [Q] | — |
| 5 | Brave patches/chromium_src (S08, S38) | carry 1–3 until upstream; Brave code is MPL-2.0 | Brave-only fallback |
| 6 | Profile placement / launch identity | outside Chromium: systemd unit or wrapper with dedicated identity | no (LSG-owned; separate track) |

The earlier design that listed the net/ and chrome/ factories as the TPM access path is superseded: the browser-process service is the reference.

## 5. Brave — version, channel and Chromium revision are separate

| Item | Value | Source | Status |
|---|---|---|---|
| Brave **Nightly** v1.104.9 | Chromium 160.0.8195.60 (= R2), published 2026-12-21T01:11:54Z | official brave-browser release list (S08, C15) | confirmed fact |
| Brave **Beta** v1.103.52 | Chromium 160.0.8195.60 | same | confirmed fact |
| Brave **Release** v1.101.67 | Chromium 159.0.8154.113, published 2026-12-18 | same | confirmed fact |
| Lab host Brave string "159.1.101.67" | maps to v1.101.67; **Release channel inferred from the version string, not read from the binary** | S31 | inference |

Do not describe 1.104.9 as a stable release, and do not describe the host browser as "one major behind master" or as "stable vs 1.104.9". Brave-specific code at v1.104.9: `kBlockDeviceBoundSessionInThirdParty` (default on) and an ephemeral-storage DBSC browser test that enables `kDeviceBoundSessions` plus the software-keys testing feature; its patch file does not touch `kDeviceBoundSessions` (S38, C17). **DBSC behaviour in Brave on Linux is not verified by any test and not fully read in source**; Brave must not be assumed to behave as Chromium. Every future test records Brave version, channel and Chromium revision.

## 6. Other facts

- [F] Cookie wrapping at rest: with no keyring a constant "v10" key; with Secret Service a keyring-held key (S06); the lab host browser runs with `--password-store=gnome-libsecret` (S31). The key is probably available to any process able to query the same Secret Service session [H, BT-01b].
- [F] Algorithms DBSC accepts: see [CRYPTOGRAPHY.md](CRYPTOGRAPHY.md): ES256/RS256 (R2); plus ES384 behind a default-off feature (R1). The spec's "none" is not accepted by Chromium's parser.

## 7. Test plan (description only)

[SECURITY_TEST_PLAN.md](SECURITY_TEST_PLAN.md): four phases — P1 stock Brave defaults; P2 DBSC after experimental enablement; P3 possible software provider; P4 future real TPM 2.0. A software-provider result is never hardware confirmation. Controlled DBSC server is not built; M1a is unrealised and needs separate owner consent (D8). **No claim** that any real site supports DBSC; adoption is per-site opt-in (S01 §5).

## 8. Residual attack window for a stolen bearer cookie (quantification model)

Let L = lifetime of the bound short-lived cookie chosen by the server, t_steal the moment of exfiltration, R = remaining lifetime of the cookie issued most recently before t_steal (0 < R ≤ L).

- Replay of the stolen cookie elsewhere works for at most R (plus any server-side grace) — **W_replay ≤ L** [F by protocol design, S01 §5; H for real servers, BT-04].
- After R the attacker needs a valid signature over the current challenge with the registered key; without the key, refresh fails (S01 §5, §8.8) [H, BT-04].
- **Not covered (this is problem P-B/P-C):** (a) sites that also issue long-lived unbound cookies; (b) in-place use on the infected host (unbounded while the browser runs, S01 §2.1); (c) the registration moment (S01 §2.1); (d) legitimate-key use via a malicious same-UID driver (T03/T14).
- Real deployed L values are **not sourced** [Q]; a lab would measure W_replay for L ∈ {30 s, 5 min, 30 min} against a controlled server.
- Refresh/revocation per spec: refresh blocks the original request; 4xx on refresh terminates the session; 5xx backs off (S01 §8.8); browsers may rate-limit TPM signing (S05). Do not poll cookies at high frequency; refresh scheduling belongs to the browser (S01 §6).

## 9. Isolation feasibility (problem P-C)

A dedicated identity for Brave is the only mechanism identified that gives file-level separation from same-UID malware (ARCHITECTURE.md §4). Desktop-integration cost is **unmeasured** [Q]. The lab-host Brave uses `--load-extension` for local extensions and `--password-store=gnome-libsecret` (S31); a dedicated identity would not see the user's Secret Service by default, so the cookie-key path changes. No promise.

## 10. Verdict (M0)

- P-A (hardware-backed DBSC key on Linux) is **technically plausible but requires a new provider**; nothing confirms it works end to end. Candidate scope: Chromium/Brave on Linux, one TPM 2.0 device class, one controlled server. [H]
- P-B: no claim. P-C: uncertain; no promise until tests and integration-cost measurement exist.
- No production claim; no promise for arbitrary sites.
