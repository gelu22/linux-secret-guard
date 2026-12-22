# NEXT — handoff for the project-leading agent (2026-12-22)

Public facts only. Never put personal data, private funding notes, tokens or form answers here.

## Roles
- Owner/project manager: Tomasz Paruszewski (Polish-speaking; answers in Polish, very concise). Decides scope, consents, funding.
- Leading agent (Cursor): runs the project day to day. **No code at this stage**: only checks, inventory, research and documentation.

## State
- Repo: https://github.com/gelu22/linux-secret-guard (public, Apache-2.0). `main` is protected: changes go through a PR; the agent may merge docs-only PRs itself and report afterwards.
- Phase: Milestone 0, Research / Architecture, not production-ready. D1–D14 accepted by the owner on 2026-12-22. M1 and M1a are NOT started.
- Verified: DBSC is compiled for Linux in Chromium but off by default; no hardware key provider for Linux at the checked revisions, including R3 main @ 50eb108 (docs/SOURCES.md). Unmerged Chromium Gerrit CLs 8871204–8871206 propose a `/dev/tpmrm0` provider; they are not in main.
- Hardware: HP laptop has TPM 1.2 (unusable). Desktop `tomek-omarchy` has an AMD TPM 2.0 (RSA, ECC with P-256/P-384, ECDSA, SHA-256); `/dev/tpmrm0` is root-only; tpm2-tools installed.
- Not verified: DBSC in Brave on Linux; whether Linux software can use this TPM for browser session keys without root, as the desktop is configured today.
- Owner applied personally to OpenAI Codex for Open Source on 2026-12-22; no answer yet. No other funding application. Funding plan is private and outside the repo.

## Rules
1. Read README.md, AGENTS.md, docs/MILESTONE_0.md, PROJECT_STATUS.md first.
2. Commands that need sudo: give the owner the full command, ready to copy and paste; he returns with the output. Prefer read-only commands.
3. Do not start M1/M1a, write code, submit applications, accept terms or add personal data without the owner's explicit consent.
4. No invented data or sources; do not claim users, adoption or protection against root/kernel. No custom cryptography.
5. Record results in PROJECT_STATUS.md or docs via a PR; keep it factual.

## Next steps (proposals, need the owner's go-ahead where marked)
1. Prepare an M1a-1 plan (P1: stock Brave, isolated profile, zero code, no server) for owner approval [consent needed].
2. Done 2026-12-22 (docs/SOURCES.md C24–C33): Chromium main still returns no Linux hardware provider; unmerged Gerrit CLs exist; no-root access is a device-permission question (`/dev/tpmrm0` + group `tss`), not a need for tpm2-abrmd on a kernel with the in-kernel RM. Desktop re-probe of udev/ownership still open.
3. Independent human review of docs/M0_REPORT.md: waiting for the owner.
4. Waiting for: OpenAI decision; owner's separate consent for M1/M1a.
