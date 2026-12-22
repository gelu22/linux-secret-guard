# Project status

**Current phase:** Milestone 0 — research and architecture validation.  
**Production code:** none authorized.  
**Security audit:** not performed.  
**Supported distributions/browsers:** none yet.  
**Security guarantee:** none; this repository is not a security product.
**Publication (2026-12-22):** public repository, `main` protected by a ruleset (PR required), private vulnerability reporting enabled, LICENSE/NOTICE/CODE_OF_CONDUCT/SECURITY/CODEOWNERS published. Owner applied to OpenAI Codex for Open Source; result pending. No other funding application submitted.

## Milestone 0 report

A reviewable M0 report exists (docs/M0_REPORT.md; AI-generated, not yet human-reviewed; corrected 2026-12-21, see docs/M0_REVIEW_AND_CORRECTIONS.md). Status: Research / Architecture — Not production-ready. M1 and M1a have not started; they need separate owner consent.

## Handoff

Current handoff and next steps for the leading agent: NEXT.md.

## Next owner decision

D1–D14 accepted by the owner on 2026-12-22. Waiting for: human review of docs/M0_REPORT.md, the OpenAI decision, and the owner's separate explicit consent before M1/M1a. No implementation milestone begins automatically.

## State note for agents (2026-12-22, public facts only)

- Verified: DBSC is compiled for Linux in Chromium but off by default; no hardware unexportable-key provider for Linux at the revisions checked (R1 main @ 5b13a63, R2 tag 160.0.8195.60, R3 main @ 50eb108; see docs/SOURCES.md C4, C24).
- Verified 2026-12-22: public Chromium Gerrit CLs 8871204, 8871205 and 8871206 propose a Linux TPM 2.0 provider that opens `/dev/tpmrm0`. They are work in progress, unmerged, and not in R3 (SOURCES.md C28–C30). This is not a shipping feature and was not built or run.
- Verified 2026-12-22: tpm2-tss udev rules grant group `tss` access to `/dev/tpmrm0`; tpm2-abrmd is not required when the in-kernel resource manager is present (SOURCES.md C31–C32). A process still needs permission to open the device node. Root is not required by the kernel RM itself.
- Not verified: DBSC behaviour in Brave on Linux (no tests run); installed Brave 1.101.67, DBSC-related work appears only in Nightly. Chromium Linux sandbox access to `/dev/tpmrm0`. Whether membership in group `tss` would be enough for a future provider.
- Hardware: the owner's laptops checked have only TPM 1.2 (not usable for the TPM 2.0 path). Continuation work uses the Omarchy desktop `tomek-omarchy`. Earlier owner probes (2026-12-22): `tpm_version_major` = 2, kernel driver `tpm_crb_acpi`, devices `/dev/tpm0` and `/dev/tpmrm0`; owner-run `tpm2_getcap` with sudo reported family 2.0, manufacturer AMD, firmware 0x3005E, RSA, SHA-256, ECDSA, ECC, NIST P-256 and P-384. Unprivileged re-probe the same day (S52, C34): `/dev/tpm0` is `tss:root` 0660; `/dev/tpmrm0` is `root:tss` 0660; udev rules match tpm2-tss (`GROUP="tss"` on `tpmrm`); group `tss` is empty; the ordinary user is not in `tss`; open and `tpm2_getcap` fail with Permission denied; `tpm2-abrmd` is not installed; Brave is `159.1.101.67`. Adding the user to group `tss` would give TPM access to every process of that user, including malware (THREAT_MODEL.md T08). That membership is a threat-model risk, not a target solution. A software key provider is relevant only as a DBSC test aid, not as a protection path.
- Funding: no programme currently fits; the plan is to build a public track record first. Private funding notes are kept outside this repository; do not copy them here.
- Rules: docs only, no code, no commits to main without a PR, no applications or terms accepted without the owner.
