# NEXT — handoff for the project-leading agent (2026-12-22)

Public facts only. Never put personal data, private funding notes, tokens or form answers here.

## Roles
- Owner/project manager: Tomasz Paruszewski (Polish-speaking; answers in Polish, very concise). Decides scope, consents, funding.
- Leading agent (Cursor): runs the project day to day. **No code at this stage**: only checks, inventory, research and documentation.

## State
- Repo: https://github.com/gelu22/linux-secret-guard (public, Apache-2.0). `main` is protected: changes go through a PR; the agent may merge docs-only PRs itself and report afterwards.
- Phase: Milestone 0, Research / Architecture, not production-ready. D1–D14 accepted by the owner on 2026-12-22. M1 and M1a are NOT started.
- Verified: DBSC is compiled for Linux in Chromium but off by default; no hardware key provider for Linux at the checked revisions, including R3 main @ 50eb108 (docs/SOURCES.md). Unmerged Chromium Gerrit CLs 8871204–8871206 propose a `/dev/tpmrm0` provider; they are not in main.
- Lab host: desktop `tomek-omarchy` only. The HP laptop has TPM 1.2 and is not used for continuation work.
- Hardware (desktop, 2026-12-22): TPM 2.0, manufacturer AMD in udev; `/dev/tpmrm0` is `root:tss` 0660; user not in empty group `tss`; unprivileged open denied; tpm2-tools installed; tpm2-abrmd absent; Brave 159.1.101.67. Adding the user to `tss` would give TPM access to every process of that user, including malware (THREAT_MODEL.md T08); that is a threat-model risk, not a target solution.
- Software keys: only as a possible DBSC test aid, not a protection path.
- Not verified: DBSC in Brave on Linux; TPM use after a permission change.
- Owner applied personally to OpenAI Codex for Open Source on 2026-12-22; no answer yet. No other funding application. Funding plan is private and outside the repo.

## Rules
1. Read README.md, AGENTS.md, docs/MILESTONE_0.md, PROJECT_STATUS.md first.
2. Commands, tests and continuation work run on the desktop lab host. Commands that need sudo: give the owner the full command, ready to copy and paste; he returns with the output. Prefer read-only commands. Commands that do not need root may be run by the agent.
3. Do not start M1/M1a, write code, submit applications, accept terms or add personal data without the owner's explicit consent.
4. No invented data or sources; do not claim users, adoption or protection against root/kernel. No custom cryptography.
5. Record results in PROJECT_STATUS.md or docs via a PR; keep it factual.

## Next steps (proposals, need the owner's go-ahead where marked)
1. Prepare an M1a-1 plan (P1: stock Brave, isolated profile, zero code, no server) for owner approval [consent needed].
2. Done 2026-12-22 (docs/SOURCES.md C24–C34): Chromium main still returns no Linux hardware provider; unmerged Gerrit CLs exist; desktop `/dev/tpmrm0` is `root:tss` 0660 and unprivileged open is denied because the user is not in `tss`.
3. Independent human review of docs/M0_REPORT.md: waiting for the owner.
4. Waiting for: OpenAI decision; owner's separate consent for M1/M1a.
