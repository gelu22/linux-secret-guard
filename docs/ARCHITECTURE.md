# Architecture — options and ADR proposals (not an approved design)

Status: Research / Architecture — Not production-ready. **Nothing here is confirmed by an implementation experiment.** Labels: [F] fact, [A] assumption, [H] hypothesis, [Q] open question. Source and revision IDs → [SOURCES.md](SOURCES.md) (R1 = Chromium main @ 5b13a6302c97; R2 = Chromium tag 160.0.8195.60 @ c63758ea9983; B1 = Brave Nightly 1.104.9; B2 = Brave Release 1.101.67). Claims C1–C23 are in the SOURCES.md claims register. Verified 2026-12-21.

## 1. Evidence that shapes the options (revision-labelled)

1. [F, R1+R2] DBSC code is **built for Linux** (`enable_device_bound_sessions = is_win OR is_linux OR is_mac`, C1) and a chrome://flags switch exists for Linux (`enable-standard-device-bound-session-credentials`, C2). So experimental DBSC functionality is **available in Chromium on Linux**; it is not "absent".
2. [F, R1+R2] `kDeviceBoundSessions` is **disabled by default** on Linux (enabled by default only on Windows/macOS) (C3).
3. [F, R1+R2] There is **no hardware key provider for Linux**: `crypto::GetUnexportableKeyProvider()` handles Windows and Apple and otherwise returns `nullptr` (C4). Consequence at R1: when no provider can be created, the browser disables DBSC for the profile (C8).
4. [F, R1+R2] There is a **software, non-hardware** provider that can be switched on for manual testing on Linux (`kEnableBoundSessionCredentialsSoftwareKeysForManualTesting`; "development purposes only", C5). It shows the integration path can be exercised without a TPM; it provides **no** protection property.
5. [F, R1] **Current reference architecture** (C6): the browser process owns an `UnexportableKeyService` (per storage partition and purpose, created by the chrome/ factory); `ProfileNetworkContextService` creates a Mojo pipe; `UnexportableKeyServiceProxyImpl` serves it in the browser process; the Network Service receives the remote in `NetworkContextParams.bound_sessions_unexportable_key_service`, wraps it in `UnexportableKeyServiceProxied` and installs it into the `URLRequestContext`; `SessionService::Create` uses it. The mojom comment says the remote "should only be used for Device Bound Sessions and nothing else".
6. [F, R1 vs R2 differ] The Mojo path is gated by `network::features::kUseUnexportableKeyServiceInBrowserProcess`: **R1: enabled by default on all platforms** (now described as a kill switch to be removed); **R2: enabled by default only on Windows/macOS, disabled on Linux** (C7). Brave Nightly 1.104.9 (B1) is built on R2, so on a Brave Nightly Linux build that feature would have to be enabled explicitly for the browser-process path [H, P2].
7. [F, R1+R2] The **old fallback is still in the code** (C8): if the request context has no key service, `SessionService::Create` asks `net::device_bound_sessions::UnexportableKeyServiceFactory::GetShared()` — a key service created inside the network process; a `TODO(crbug.com/443932320)` says its usages should be replaced. Status: **present, marked for replacement, not removed** at R1 and R2. LSG does not design around it; its purpose here is to know what happens when the Mojo path is off.
8. [F] Algorithms: DBSC accepts ES256 and RS256 at R2; at R1 additionally ES384 behind a default-off feature; JWK creation supports only P-256/P-384/RSA (C9, C10). Details and the 16 Dec 2026 JOSE-mapping change: [CRYPTOGRAPHY.md](CRYPTOGRAPHY.md).
9. [F] Brave: version, channel and Chromium revision are separate attributes; Brave Nightly 1.104.9 uses Chromium 160.0.8195.60 (R2), Brave Release 1.101.67 uses Chromium 159.0.8154.113 (C15). Brave adds `kBlockDeviceBoundSessionInThirdParty` and a DBSC browser test (C17). **Brave's DBSC behaviour on Linux is not verified** by reading all relevant code or by any test [Q]. Do not assume identity with Chromium.
10. [F] The lab host has a TPM 1.2 (no /dev/tpmrm0), so it cannot test a TPM 2.0 provider (S31).

Implication [H]: a Linux hardware-backed DBSC key is a **missing provider implementation** behind the existing `crypto::UnexportableKeyProvider` interface (`SelectAlgorithm`, `GenerateSigningKeySlowly`, `FromWrappedSigningKeySlowly`, stateful key listing/deletion; S03), consumed by the existing `UnexportableKeyService`. Whether that is sufficient, acceptable upstream, and secure against same-UID malware is **unproven**.

## 2. Context and trust-boundary diagram (reference, R1)

~~~mermaid
flowchart LR
  subgraph Host[Linux host, one user session]
    subgraph BP[Browser process]
      UKS[UnexportableKeyService<br/>per profile partition + purpose]
      PRX[UnexportableKeyServiceProxyImpl]
      PRV[crypto::UnexportableKeyProvider<br/>Linux hardware provider = MISSING<br/>software stub = dev only]
      UKS --> PRV
      PRX --> UKS
    end
    subgraph NS[Network Service process]
      UKSP[UnexportableKeyServiceProxied]
      SS[SessionService / DBSC<br/>register + refresh]
      SS --> UKSP
    end
    UKSP -- Mojo: UnexportableKeyService --> PRX
    PRV -.future.-> TSS[tpm2-tss ESAPI] -.-> TPM[(TPM 2.0)]
    M[Same-UID malware<br/>OUTSIDE any boundary today]
    KR[Secret Service / keyring]
  end
  SV[Controlled DBSC test server<br/>later]
  SS -- HTTPS register/refresh --> SV
  M -. read profile / D-Bus / drive browser .-> BP
~~~

Trust boundaries: host↔network (the server verifies signatures, S01 §5); browser process↔Network Service (Mojo; same UID, Chromium process sandbox applies to the network process [A, not reviewed]); user space↔TPM device; **same-UID malware↔browser: no boundary exists today** (THREAT_MODEL.md §2).

## 3. Component responsibility map

| Component | Responsibility | Reuse / new | Notes |
|---|---|---|---|
| `UnexportableKeyService` (browser process) | key generation/loading/signing API for DBSC; wraps a provider | **reuse** (existing, R1) | integration point to study first |
| Linux `UnexportableKeyProvider` | TPM 2.0-backed keys over tpm2-tss; `IsHardwareBacked()` true only for a real TPM | NEW, candidate upstream change | SI-01, SI-02; **not approved** (D8) |
| Software stub provider | integration-path testing only | reuse existing stub (`kEnableBoundSessionCredentialsSoftwareKeysForManualTesting`) | results are **not** hardware evidence |
| Network Service DBSC client | registration/refresh, signing requests via Mojo | reuse | unchanged |
| TPM 2.0 stack | key creation/signing/auth | reuse tpm2-tss (BSD-2) | no new TPM stack |
| Identity boundary | separate profile/keys from other same-UID processes | reuse OS primitives | unproven, separate research track |
| Broker | central policy/audit | **not built now** | only if experiments show need |
| Controlled DBSC server | test oracle | NEW (test tool) | needs owner approval; not built in M0 |

## 4. Process identity — what can distinguish a protected app from same-UID malware?

| Mechanism | What it identifies | Same-UID resistance | Desktop-integration cost | Verdict |
|---|---|---|---|---|
| UID/GID, SO_PEERCRED (S17) | user only | none | none | insufficient alone [F] |
| PID / exe path / cmdline | a process | spoofable/racy [H, IT-02] | none | insufficient alone |
| Dedicated Unix user for the browser | separate UID owns profile/keys | strong at file level (kernel DAC) | high, **unmeasured** [Q] | candidate (research track) |
| systemd service sandbox (S15) | process-group confinement | medium; user units are controlled by the same UID | medium | candidate for helpers |
| Landlock (S18) | self-restriction | protects the confined process, not others | low | complementary |
| AppArmor / SELinux (S21/S22) | label per executable | strong only with root-owned policy; **neither active on the lab host** (S31) | distro-dependent | [Q] not reviewed in depth |
| cgroup v2 + nft socket cgroupv2 (S19) | network attribution | egress only | medium | Egress Guard only |
| TPM policy/auth/PIN | knowledge/boot state, not caller | auth secret must live where malware cannot read | user-presence cost | complement, not identity |

Conclusion [H]: separating protected apps from same-UID malware needs a **different identity** (or a root-owned MAC label). Profile isolation is a **separate research problem**; no effectiveness is promised before tests (D3).

## 5. Options (working direction: hybrid, provider first — a hypothesis, not a decision)

| Option | Security boundary | Complexity | Same-UID resistance | Main risks | Assessment |
|---|---|---|---|---|---|
| A — per-application provider (existing `UnexportableKeyService` + new Linux provider) | whoever may open the TPM device | low–medium | none by itself (T08) unless identity boundary/auth added | TPM permissions; auth secret storage | **first thing to study** |
| B — privileged system broker | broker identity + IPC authentication | high | oracle for any same-UID caller unless identity solved (T09) | large attack surface | **not built now**; possible later only if experiments show a need that A cannot meet |
| C — hybrid: A first; narrow broker only for functions A cannot do | provider for browser keys; broker for system-owned state | medium | = A + identity boundary | two moving parts | **working hypothesis**: order of work A → measure → decide on broker |

### 5a. Resolution of "Option A vs TT-01" (proposed; owner acceptance pending, D4)

**Decision for the first scope (proposed; L2 / problem P-A):** parity with the Windows/macOS model — the browser process uses `/dev/tpmrm0` through tpm2-tss **in the user's context**, which requires the user (or a udev rule/group such as `tss`) to have permission on the TPM device. This protects **only** against moving a stolen session to another device and refreshing it there. Use of the TPM by active same-UID malware is an **explicit, documented residual risk** (W3C DBSC §2.1, S01; T08, T14). It is not claimed to be prevented. Under this model T08 (direct TPM use by same-UID code) is a **residual risk of the first scope**, and TT-01 (open of /dev/tpmrm0 denied to a non-member) is **not** an L2 acceptance test: it belongs to the separate identity-isolation research track (L1; problems P-B and P-C), where a dedicated identity or MAC label would be tested for keeping other same-UID code away from the TPM. Options B and C remain unchanged hypotheses.

**Packaging limitation of Option A [F, docs read 2026-12-21; S40, S41]:** Flatpak and Snap sandboxes do not give access to `/dev/tpmrm0` by default — Snap needs the `tpm` interface (documented "Auto-connect: no"); Flatpak has no TPM-specific permission, only broad ones such as `--device=all`. Option A therefore targets native packages; sandboxed Brave packages would need extra permissions that weaken their sandbox, and that trade-off is not evaluated in M0.

Order of work (documentation only; nothing started): (1) study the existing `UnexportableKeyService` and provider interface at the chosen Chromium revision; (2) exercise the integration path with the **software** stub in an isolated lab (P2/P3 in [SECURITY_TEST_PLAN.md](SECURITY_TEST_PLAN.md)); (3) only then consider a TPM 2.0 provider on real hardware (P4); (4) evaluate an identity boundary as a separate track; (5) broker only if (2)–(4) show a concrete need. **Not confirmed implementationally.** Falsified if: the browser-process path cannot be enabled in a Brave build on Linux; the provider interface cannot express TPM 2.0 key handling; or Chromium owners reject a Linux provider (then reconsider scope).

## 6. Sequence diagrams

### 6.1 Key creation and use (target flow, hypothesis; Linux hardware provider does not exist)

~~~mermaid
sequenceDiagram
  participant NS as Network Service (SessionService)
  participant PRX as UnexportableKeyServiceProxyImpl (browser)
  participant UKS as UnexportableKeyService (browser)
  participant PRV as Linux provider (MISSING)
  participant T as TPM 2.0 via tpm2-tss
  NS->>PRX: Mojo GenerateSigningKey([ES256,...], priority)
  PRX->>UKS: GenerateSigningKeySlowlyAsync
  UKS->>PRV: GenerateSigningKeySlowly
  PRV->>T: create ECC P-256 key under SRK
  T-->>PRV: wrapped key blob (this TPM only)
  PRV-->>UKS: key; IsHardwareBacked()=true only for real TPM
  UKS-->>NS: key id, SPKI, wrapped key (Mojo result)
  NS->>PRX: Sign(key id, data)
  PRX->>UKS: SignSlowlyAsync
  UKS->>PRV: SignSlowly -> T: sign -> signature
~~~

### 6.2 DBSC registration and refresh (S01 §5, §8.8)

~~~mermaid
sequenceDiagram
  participant Br as Browser (Network Service)
  participant Sv as Server
  Sv-->>Br: Secure-Session-Registration: (ES256);path="/register";challenge="c1"
  Br->>Br: create key pair (key service)
  Br->>Sv: POST /register, Secure-Session-Response (JWT, header jwk)
  Sv-->>Br: session JSON + short-lived bound cookie
  Note over Br,Sv: cookie expires
  Br->>Sv: POST /refresh, Sec-Secure-Session-Id + Secure-Session-Response (signed challenge)
  Sv-->>Br: new cookie + new Secure-Session-Challenge
~~~

Failure semantics: 4xx on refresh terminates the browser-side session; ≥500 backs off (S01 §8.8 steps 19–20).

## 7. Desktop-integration cost of isolating Brave under a dedicated identity [Q]

Not measured. Items to measure later (each pass/fail): Wayland/X11 socket access, GPU/video decode, file chooser/downloads, clipboard, native messaging hosts, Secret Service access, auto-update, extensions loaded via `--load-extension` (the lab host loads several, S31), URL handler registration, screen sharing. Until measured, no claim that isolation is usable.

## 8. Failure and recovery

Fail closed for protected operations; explicit recovery, no silent software fallback (SI-10, SI-11).

| Event | Required behaviour |
|---|---|
| TPM unavailable / locked out | refuse a hardware claim; existing sessions fail to refresh → site may terminate the session (S01 §8.8) |
| TPM cleared/replaced, blob lost/corrupt | sessions lost; user re-authenticates; documented |
| Browser update changes provider/service interface | fail closed; run provider tests per Chromium bump |
| Server unavailable | browser backs off (S01 §8.8 step 20) |
| TPM device permission missing for the browser user, or browser running in a Flatpak/Snap sandbox | no hardware key can be created; fail closed, explicit error, no silent software fallback (SI-10, SI-11); documented limitation of Option A (§5a) |
| Provider is the software stub | key must be labelled not hardware-backed (SI-02); stub is dev-only |
| Mojo path disabled (kill switch / R2 Linux default) | behaviour falls to the legacy network-service factory (C8); must be tested, not assumed [Q] |

## 9. ADR proposals

ADRs are now separate files in [adr/](adr/README.md): ADR-001 boundary model, ADR-002 provider path, ADR-003 upstream-first, ADR-004 no-claims rule, ADR-005 licence rule. **ADR-004 and ADR-005 were accepted by the owner on 2026-12-22; ADR-001..003 remain PROPOSED.**

## 10. Open issues

[Q] Which user/group/udev rule gives the browser user TPM access, and how that interacts with distro defaults (parity model, §5a); behaviour of Flatpak/Snap Brave packages; whether a dedicated identity (L1 track, TT-01) can keep other same-UID code away from the TPM without breaking the browser; Brave Linux DBSC behaviour; Brave's chrome://flags exposure; when/why the Mojo path was enabled on all platforms at R1 (commit not located in the 15–21 Dec 2026 window); behaviour with the kill switch off; Secret Service access control; Chromium sandbox constraints on TPM device access; upstream appetite. See [DECISIONS_REQUIRED.md](DECISIONS_REQUIRED.md).
