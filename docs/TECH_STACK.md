# Technology assessment (M0 revision)

Status: Research / Architecture — Not production-ready. Defaults from the supplied foundation are kept, now annotated with evidence. Sources → [SOURCES.md](SOURCES.md), accessed 2026-12-21.

| Area | Choice (proposed) | Evidence / decision rule | Risk |
|---|---|---|---|
| Chromium integration | C++ — **hypothesis, not approved (D8)**: a Linux `crypto::UnexportableKeyProvider` consumed by the existing browser-process `UnexportableKeyService` (S03, S32), plus feature enablement | provider interface is the supply point (S02–S05, S32); revisions R1/R2 differ in defaults (C7); Brave patch mechanism (S08) | Chromium bump every ~4 weeks; Brave rebase; MPL-2.0 on patched Brave files |
| TPM access | tpm2-tss ESAPI (BSD-2) via kernel resource manager (/dev/tpmrm0), **in the browser user's context** (parity with the Windows/macOS model; needs TPM-device permission such as group `tss` or a udev rule; active same-UID malware can then also reach the TPM — documented residual risk, T08). **Flatpak/Snap sandboxes block `/dev/tpmrm0` by default** (Snap `tpm` interface, auto-connect: no; Flatpak has no TPM-specific permission; S40, S41): a limitation of Option A outside native packages | active, stable 4.2.3 (S09) | **PQC unavailable in released API** (S09); 11 CVEs fixed in 4.2.0 changelog → track releases |
| Core helper services | Rust only where a helper is justified (policy/audit); none required for first experiment | no broker until boundary proven (ARCHITECTURE.md §5) | zeroization not guaranteed by Rust (docs/MODULES.md) |
| Process isolation (L1 research track; TT-01) | dedicated identity first; systemd service sandboxing, Landlock for helpers; AppArmor/SELinux deferred | lab host has neither AppArmor nor SELinux active (S31); Landlock available (S31 LSM list, S18) | desktop integration unmeasured |
| Network enforcement | nftables + cgroup v2 (socket cgroupv2, S19) — Egress Guard only, later | Landlock network rules are per port only (S18) | attribution limited to processes inside controlled cgroups |
| eBPF/libbpf | not in M1/M2 | S20; complexity | avoid until simpler tools fail |
| IPC | none for first experiment (in-process provider). If a broker is later justified: choose one of Unix socket or D-Bus, not both | SO_PEERCRED gives only UID/PID/GID (S17) | oracle risk (T09) |
| TPM testing | swtpm (BSD-3, S11) for functional CI; **physical TPM 2.0 for any hardware claim**; lab host has TPM 1.2 only (S31) | SI-05 | need a TPM 2.0 device [Q: owner decision] |
| SSH (later) | ssh-tpm-agent (MIT, S12) + OpenSSH (S13) | active; v0.9.0 | single-maintainer [Q] |
| PQC | no dependency in M1/M2 | see CRYPTOGRAPHY.md | tpm2-tss PR #3046 open |
| Rust tests | cargo test, cargo-fuzz, cargo-audit, cargo-deny | only when Rust code exists | — |
| C++ tests | GoogleTest, sanitizers, libFuzzer, Chromium test harness | Chromium-native; Brave browsertests exist (S08) | long build times; the lab host (i7-6600U, 2c/4t, ~7.6 GB RAM) **cannot realistically build Chromium** [A] — use CI/another machine [Q] |
| CI | GitHub Actions with permissions: contents: read default, pinned action SHAs | proposed in OSS_GOVERNANCE.md; not enabled | supply-chain risk of third-party actions |
| Static analysis | CodeQL + clang-tidy/clippy on PR | proposed | — |
| Supply chain | SBOM, signed tags, Sigstore/cosign, provenance before any binary release | OpenSSF Scorecard/Best Practices as checklists (not reviewed in depth) | — |
| Docs | Markdown + ADRs; MkDocs optional | current repo is plain Markdown | — |

## Revision caveat

R1 (Chromium main 162.0.8231.0) and R2 (160.0.8195.60, base of Brave Nightly 1.104.9) differ in DBSC defaults and accepted algorithms (SOURCES.md C7, C9). Brave Release 1.101.67 is on Chromium 159.0.8154.113 and was not read at source level. Any build or test must pin Chromium revision, Brave version and channel.

## Avoid premature complexity (confirmed)

No eBPF first; no broker before the identity boundary is proven; no D-Bus plus custom IPC together; no TPM abstraction duplicating tpm2-tss; no PQC library chosen only because a crate exists.

## Resource constraint found in M0

Building Chromium/Brave is infeasible on the 4-thread/7.6 GB lab laptop [A: published Chromium build requirements not re-checked in M0]. The decision is deferred until baseline research ends (D6); the laptop is not assumed sufficient, and no Chromium/Brave build was attempted in M0 [Q].
