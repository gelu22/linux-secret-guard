# Milestone 0 — instructions for Grok Bot

> **This is a historical input document of the M0 stage and is not updated with M0 results.** Binding and current findings (including the grant statuses D10–D12 and the resolution of the Anthropic plan name) are in [docs/M0_REPORT.md](M0_REPORT.md), [docs/DECISIONS_REQUIRED.md](DECISIONS_REQUIRED.md) and [grants/OWNER_ACTION_CHECKLIST.md](../grants/OWNER_ACTION_CHECKLIST.md).

## Role

Act as a senior Linux security architect, open-source project lead and technical researcher. The project owner is a non-specialist programmer and final decision-maker. Be critical. Do not agree with the brief merely because it was supplied by the owner.

## Objective

Produce an evidence-backed, reviewable foundation for Linux Secret Guard. M0 is research, architecture validation, public repository setup and grant readiness. It is not a production implementation milestone.

## Required work packages

### WP0 — repository foundation

- Inspect the supplied Markdown files.
- Identify contradictions, ambiguous requirements and unsupported claims.
- Prepare a public GitHub repository structure and safe configuration proposals.
- Confirm the proposed license with the owner before publishing it.
- Add branch protection, CODEOWNERS, issue templates and CI only after checking least-privilege permissions.
- Keep private grant data and personal identifiers outside the public repo.

### WP1 — threat model and security boundary

Analyze the attacker running as the logged-in user. Test the assumptions about same-UID access, browser data, application memory, IPC, TPM access, agents and network egress.

Produce reproducible scenarios for:
- cookie database access;
- full browser-profile copying;
- active-session abuse;
- DBSC renewal on another device;
- browser memory inspection;
- TPM key-object copying and TPM-use abuse;
- SSH file/agent abuse;
- broker/IPC abuse;
- same-UID policy tampering;
- unauthorized Tor and ordinary HTTPS egress;
- temporary memory, core dump, swap and logs.

For each state prevention/detection/mitigation and residual risk.

### WP2 — existing-project and standards audit

Inspect current primary sources and repositories. At minimum examine:
- Chromium DBSC and Linux unexportable-key code;
- Brave's current Chromium revision and patch mechanism;
- W3C DBSC specification;
- tpm2-tss and swtpm;
- ssh-tpm-agent and OpenSSH;
- systemd-creds, systemd sandboxing;
- AppArmor/SELinux;
- nftables, cgroups and eBPF/libbpf;
- NIST FIPS 203/204/205 and TPM 2.0 implementation status.

For each candidate, record maintenance status, license, maturity, supported platforms, actual relevant APIs, limitations and whether LSG should integrate, contribute upstream or avoid it.

### WP3 — architecture decision proposals

Compare at least:
- per-application TPM access;
- privileged central broker;
- hybrid architecture.

Do not preselect a broker. Explain how each option identifies an authorized application and resists a malicious process with the same UID. Analyze desktop integration costs for isolating Brave under a dedicated identity.

Provide context, component and sequence diagrams. Draft ADR proposals, not irreversible implementation decisions.

### WP4 — Browser Session Guard feasibility

This is the priority integration. Separate local browser profile/cookie protection from DBSC server-side device binding. Find exact current Chromium source points and Brave integration requirements. Determine whether an extension is insufficient (expected) and explain precisely which native components need changes.

Build a test plan using a controlled DBSC-capable test service. Do not promise that arbitrary banks, websites or API services support DBSC. Quantify the residual attack window for a stolen bearer cookie and explain refresh/revocation constraints. Do not propose 100ms cookie polling.

### WP5 — cryptography and PQC

Assess real TPM firmware and TSS support, not only specification text. Distinguish native hardware PQC from software PQC whose key-encryption key is TPM-protected. Verify algorithm compatibility with DBSC and OpenSSH. Never describe secp256k1 as post-quantum. Do not create custom cryptography or a proprietary DBSC extension.

### WP6 — modularity and roadmap

Classify every feature as:
- mandatory core;
- first integration;
- independent module;
- future/out of scope.

Expected default: Browser Session Guard is first integration; SSH and Egress are independent modules; Data Guard is later; Memory Security is cross-cutting; blockchain/agent wallet is out of scope. Change this only with evidence.

### WP7 — OSS governance and community

Prepare contributor and maintainer model, security disclosure flow, CODEOWNERS proposal, branch protections, CI, supply-chain and release policy. Identify concrete research issues that can attract Chromium, TPM, Linux security and cryptography specialists. Do not grant elevated repository permissions to new contributors.

### WP8 — grant and sponsor readiness

Read `grants/GRANTS_AND_SPONSORSHIP.md` and comply with the programme-specific instructions.

**OpenAI Codex for Open Source:**
- Check that the repository and founder's public GitHub profile are public.
- Prepare a factual application checklist and evidence summary.
- State honestly that LSG is in research/architecture and has no usage or adoption metrics yet.
- The official form asks for legal name, ChatGPT-associated email, public profile URL, public repository URL and primary/core maintainer role.
- The program is rolling; benefits for selected maintainers include six months of ChatGPT Pro with Codex, conditional Codex Security and possible API credits. API credits are not guaranteed.
- Do not fabricate an active user base, merged PRs, dependents or adoption.
- Present the application to the owner for approval. The owner must personally review all factual representations and terms. The agent may fill a draft form only after the owner has provided the required information. It must stop immediately before final submission and obtain explicit, current approval. Only then may it click Submit if the owner has authorized that specific action and the tool supports it. Never accept terms or grant OAuth scopes on the owner's behalf.

**Anthropic Claude for Open Source:**
- First check the owner's existing GitHub account age (at least two years), public OSS activity in the preceding 90 days, and whether at least one Maintainer Track threshold is met: 500 dependent repos, 100 dependent packages, 200,000 monthly downloads, recognized core maintainer status, 100 merged PRs in other people's repos within 12 months, 20 unique external contributors with merged PRs, or OpenSSF Criticality Score >=0.4.
- The discretionary Ecosystem Impact Track exists, but requires a project the ecosystem meaningfully depends on. A newly created LSG repository is unlikely to satisfy this by itself.
- If no qualifying evidence exists, record NOT ELIGIBLE YET and give the shortest truthful path to revisit. Do not inflate metrics or create artificial activity.
- The current public page advertises six months of Claude Max 20x; the terms page uses the name Claude Ultra. Flag this naming discrepancy and verify the actual benefit during application.
- The subscription is personal and non-transferable, not team API credits. Owner must sign in with GitHub and personally approve OAuth permissions. The agent may prepare fields after the owner supplies any necessary facts, but must stop before final submission and obtain explicit, current approval. It must not accept terms or OAuth scopes on the owner's behalf.

**NLnet Restack:**
- The current call deadline is 3 January 2027, 12:00 CET; first grants are EUR 5,000–50,000 and require a strong European dimension.
- Eligible activity can include FOSS development, technical validation, audits, CI/testing, documentation, standardization and project management.
- However, NLnet GenAI Policy v2.0 (20 October 2026) prohibits generative AI when writing proposals, including generating ideas, restructuring, shortening and translation. It also prohibits GenAI from producing artifacts of any kind for funded project work; read-only review is allowed. Significant AI-generated code in the existing or expected codebase must be disclosed.
- The LSG project owner intends to use AI coding agents. Do not draft, brainstorm, translate, edit or assemble NLnet proposal answers. Do not use any generated text in an NLnet proposal. Do not tell the owner that this grant is compatible without written clarification from NLnet about the intended AI-assisted development model.
- The agent may only summarize the policy, identify the conflict and recommend that the owner independently contact NLnet or decide not to apply. Do not submit an NLnet application on behalf of the owner.
- CodeSupply is not a current fit for the LSG core; do not prepare an application unless later scope genuinely concerns software supply-chain metadata/security.

**Submission rule:** no application is submitted, no legal terms are accepted, no OAuth permissions are granted and no personal data is disclosed without explicit owner approval. The owner must personally verify all declarations and terms. An agent may perform the final click only after explicit, current owner approval for that exact submission; otherwise the owner submits personally.

## Required M0 deliverables

Create/update:
- `docs/M0_REPORT.md`
- `docs/THREAT_MODEL.md`
- `docs/ARCHITECTURE.md`
- `docs/EXISTING_PROJECTS.md`
- `docs/BROWSER_SESSION_GUARD.md`
- `docs/CRYPTOGRAPHY.md`
- `docs/TECH_STACK.md`
- `docs/SECURITY_TEST_PLAN.md`
- `docs/OSS_GOVERNANCE.md`
- `docs/DECISIONS_REQUIRED.md`
- `grants/OWNER_ACTION_CHECKLIST.md` (no personal data)

## M0 exit criteria

- Every major claim has a primary source.
- Unknowns are explicitly listed.
- Scope is reduced to an achievable first use case.
- Browser attack and DBSC tests are defined.
- Same-UID threat is addressed honestly.
- Existing projects are reused where sensible.
- Grant eligibility is based on actual owner history, not LSG aspirations.
- The owner has a short list of decisions requiring explicit approval.
- No production code has been written.

Stop after presenting the report and requesting owner review. Do not automatically start M1.
