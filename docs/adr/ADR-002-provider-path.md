# ADR-002 — Provider-first path via the existing UnexportableKeyService

Status: **PROPOSED** (hypothesis; not confirmed by any implementation experiment; implementation of a C++ provider is **not** approved — D8).

## Context
Reference architecture (R1): browser-process `UnexportableKeyService` ↔ Mojo ↔ Network Service (C6). No Linux hardware provider exists (C4). A software dev-only provider exists (C5). At R2 (Brave Nightly 1.104.9 base) the Mojo path is off by default on Linux (C7); the legacy network-service factory fallback still exists (C8) and is not a design basis.

## Decision (proposed)
Study, in this order: (1) the existing `UnexportableKeyService` and `crypto::UnexportableKeyProvider` interfaces; (2) the integration path with the software stub in an isolated lab; (3) a TPM 2.0-backed provider on real hardware — only after separate approval. **No central TPM broker now.** A broker is reconsidered only if experiments show a function that cannot be done in the per-application provider.

## Access model for the first scope (L2 / P-A)
**Decision for the first scope (proposed; L2 / problem P-A):** parity with the Windows/macOS model — the browser process uses `/dev/tpmrm0` through tpm2-tss **in the user's context**, which requires the user (or a udev rule/group such as `tss`) to have permission on the TPM device. This protects **only** against moving a stolen session to another device and refreshing it there. Use of the TPM by active same-UID malware is an **explicit, documented residual risk** (W3C DBSC §2.1, S01; T08, T14). It is not claimed to be prevented. TT-01 is moved out of L2 acceptance to the L1 identity-isolation track (see ADR-001); T08 is a documented residual risk. Flatpak/Snap sandboxes block `/dev/tpmrm0` by default (S40, S41), so the path targets native packages.

## Consequences
Work is anchored in an existing upstream abstraction; browser-process TPM access moves the TPM question out of the Network Service (sandbox constraints [Q]). Does not solve same-UID use of the signing capability: with TPM access granted to the user this is an accepted, documented residual risk (T08, T14), not something this ADR claims to prevent.

## Evidence
C4–C8, C15, C17; ARCHITECTURE.md §1, §5.

## Falsified if
The browser-process path cannot be enabled on a Brave build on Linux; the provider interface cannot represent TPM 2.0 keys; or upstream rejects a Linux provider.

## Owner decision
Awaiting owner approval (D4, D8).
