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

- Verified: DBSC is compiled for Linux in Chromium but off by default; no hardware unexportable-key provider for Linux at the revisions checked (R1 main @ 5b13a63, R2 tag 160.0.8195.60; see docs/SOURCES.md).
- Not verified: DBSC behaviour in Brave on Linux (no tests run); installed Brave 1.101.67, DBSC-related work appears only in Nightly.
- Hardware: the owner's laptops checked have only TPM 1.2 (not usable for the TPM 2.0 path). The second Omarchy desktop has a TPM 2.0 (read-only probe 2026-12-22: `tpm_version_major` = 2, kernel driver `tpm_crb_acpi`, ACPI TPM2 table from AMI firmware, devices `/dev/tpm0` and `/dev/tpmrm0`). Owner-run `tpm2_getcap` (2026-12-22, with sudo): family 2.0, manufacturer AMD (consistent with an AMD firmware TPM, not stated by the tool), firmware version 0x3005E, algorithms RSA, SHA-256, ECDSA and ECC present. Not yet verified: that the TPM is firmware-based, and Linux key-provider behaviour. `tpm2_getcap ecc-curves` (owner-run, 2026-12-22) lists NIST P-256, NIST P-384 and BN P-256; P-256 is the curve DBSC is expected to need (not re-verified here against the DBSC spec). The ordinary user is not in the `tss` group and `/dev/tpmrm0` is root-owned, so unprivileged access is not available as configured; tpm2-tools were installed by the owner afterwards; only `tpm2_getcap` read commands were run. Whether that is acceptable for the LSG threat model is an open question.
- Funding: no programme currently fits; the plan is to build a public track record first. Private funding notes are kept outside this repository; do not copy them here.
- Rules: docs only, no code, no commits to main without a PR, no applications or terms accepted without the owner.
