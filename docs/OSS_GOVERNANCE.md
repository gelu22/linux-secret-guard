# OSS governance and community plan (M0 proposal)

Status: Research / Architecture — Not production-ready. These are **proposals**; nothing here has been applied to any GitHub repository. Existing rules in [GOVERNANCE.md](GOVERNANCE.md), [AI_DEVELOPMENT_POLICY.md](AI_DEVELOPMENT_POLICY.md), [CONTRIBUTING.md](../CONTRIBUTING.md) and [SECURITY.md](../SECURITY.md) remain in force. No contributor, maintainer or user numbers exist or are claimed: **as of M0 the project has one human owner and no external contributors, releases or users** [F: repository contents].

## 1. Roles (no invented status)

| Role | Holder today | Permission rule |
|---|---|---|
| Owner | the repository owner (identity not recorded in this public file) | admin; sole holder of release and settings permissions |
| Maintainer | none yet | appointed by the owner by written decision; scoped by CODEOWNERS path; no admin |
| Security reviewer | none yet [Q: needs recruiting] | required for cryptography/authorization/isolation changes |
| Contributor | open | fork + PR only; never gets write access merely for participating |
| AI agent | used under owner direction | cannot approve, merge, tag or release; provenance recorded |

## 2. Branch protection (to apply after the repo is public; owner action)

GitHub ruleset on the default branch: require pull request; require ≥1 approving review; require review from Code Owners; dismiss stale approvals; require status checks (docs lint, link check, secret scan, CodeQL when code exists); block force-push and deletion; require linear history; require conversation resolution. **Recommendation for the single-owner stage (variant (a), proposed; owner acceptance pending, D2):** a solo owner cannot satisfy "≥1 approval from someone else", so the owner is a **bypass actor only for documentation-only pull requests**. Changes to code and to security-sensitive paths (the CODEOWNERS block in §3: SECURITY_INVARIANTS, THREAT_MODEL, CRYPTOGRAPHY, .github/, SECURITY.md) **require an independent reviewer** and Code Owner review with no owner bypass. Until an independent reviewer exists, no code or security-path change is merged. Variant (b) (recruit a second reviewer before publishing) remains an alternative. Decision in DECISIONS_REQUIRED.md.

## 2a. Publication readiness checklist (state on 2026-12-21; nothing was published)

| Item | State | Owner action |
|---|---|---|
| LICENSE file | **added locally 2026-12-22** (official Apache-2.0 text) + NOTICE ("Linux Secret Guard contributors", 2026); uncommitted | owner commits |
| CODEOWNERS | **real owner handle set locally 2026-12-22**; reviewer line commented out until a real reviewer exists | owner commits |
| Security contact | SECURITY.md now points to GitHub private vulnerability reporting (no e-mail published) | **owner enables private vulnerability reporting in repository settings** |
| CODE_OF_CONDUCT.md | **added locally 2026-12-22** (Contributor Covenant 2.1; reports via private vulnerability reporting/Issues) | owner commits |
| Branch protection / ruleset | not applied (repo not published) | §2 |
| CI | none | §5, after owner confirms settings |
| README/PROJECT_STATUS status line and AI notice | present: "Research / Architecture — Not production-ready"; AI-generated/unreviewed notice added as an unapproved draft (D9) | review wording |
| Private grant data | `grants/private/` is git-ignored | verify before publishing |

All of D2 must be satisfied before publishing. The agent does not publish.

## 3. CODEOWNERS proposal (placeholder kept until the owner supplies the handle)

Keep the existing file and add a security-sensitive block (handles are placeholders):

~~~
* @OWNER_GITHUB_HANDLE
/docs/SECURITY_INVARIANTS.md @OWNER_GITHUB_HANDLE @SECURITY_REVIEWER
/docs/THREAT_MODEL.md @OWNER_GITHUB_HANDLE @SECURITY_REVIEWER
/docs/CRYPTOGRAPHY.md @OWNER_GITHUB_HANDLE @SECURITY_REVIEWER
/.github/ @OWNER_GITHUB_HANDLE
/SECURITY.md @OWNER_GITHUB_HANDLE
/grants/ @OWNER_GITHUB_HANDLE
~~~

The proposal block above keeps placeholders on purpose; the real `.github/CODEOWNERS` already uses the owner's handle (set 2026-12-22 at the owner's confirmation), with the reviewer line commented out.

## 4. Security disclosure flow

1. Enable GitHub **private vulnerability reporting** (owner action) and publish it as the primary channel in SECURITY.md (already worded this way).
2. Security contact: decided 2026-12-22 — private vulnerability reporting only; no personal address is published.
3. Triage: acknowledge → reproduce → classify (does it break a documented invariant SI-xx?) → fix/downgrade the claim → advisory. While the project has no protective software, most reports will concern **documentation claims**; correcting an overclaim counts as a fix.
4. Coordinated disclosure with upstreams (Chromium/Brave/tpm2-tss) for issues found in their code; follow each project's process (Chromium's FAQ says compromised-machine scenarios are out of its threat model, S07).

## 5. CI proposal (not enabled; least privilege)

A docs-only workflow is sufficient for M0: markdown lint, link check, a secret/PII scan, and a check that every security claim row has a test ID. Required properties: `permissions: contents: read` at workflow level; no `pull_request_target`; no secrets; third-party actions pinned to full commit SHAs; no write tokens on forks; Dependabot for actions. Not added to the repo in M0 because the owner must first confirm the repository settings and permissions (WP0 rule: check least privilege before adding CI).

## 6. Supply-chain and release policy

- No binary releases until: signed tags, SBOM, provenance attestation (Sigstore/cosign) and an independent review of the release workflow exist.
- Dependencies pinned and reviewed; Rust: cargo-audit/cargo-deny; C++: Chromium's own dependency rules.
- OpenSSF Scorecard and Best Practices are used as checklists; their scores are **not** claimed or relied on for funding (Anthropic's criticality criterion concerns a different metric, S26).
- Releases only by the owner; AI agents never tag or publish.

## 6a. AI-assisted work (recorded because funders ask)

All M0 documents in this branch were produced by an AI agent under the owner's direction and have **not** been reviewed by a human yet. They must be marked so in provenance (tool: Linux Secret Guard agent / Grok Bot; date 2026-12-21; scope: docs/ + grants/OWNER_ACTION_CHECKLIST.md, README.md, PROJECT_STATUS.md; human reviewer: pending; independent human review is required before any claim is relied on). The README discloses AI use (NLnet requires disclosure of AI-generated material in its form's AI-disclosure section, S28/S36; no such rule was found for Anthropic/OpenAI in S25/S26, which does not mean none exists). Disclosure does not make a project compliant with NLnet's policy (D10).

## 7. Concrete research issues to attract specialists (proposed, bounded)

| # | Title | Audience | Deliverable |
|---|---|---|---|
| 1 | Linux crypto::UnexportableKeyProvider behind the browser-process UnexportableKeyService: design review (hypothesis, no code) | Chromium/TPM | 1-page design + objections |
| 2 | Which Chromium process may open /dev/tpmrm0 under the Linux sandbox? | Chromium sandbox | experiment write-up |
| 3 | Should kDeviceBoundSessions be enabled on Linux, and what blocks it? Status of the legacy network-process key-service fallback? | Chromium net | answer + issue links |
| 4 | Same-UID identity boundary candidates: measure desktop-integration cost of a dedicated browser user | Linux desktop | checklist results |
| 5 | Secret Service: can access be limited per application? | gnome-keyring/KWallet | findings |
| 6 | Reference DBSC test server: protocol-conformance checklist against W3C ED | web security | test vectors |
| 7 | TPM v185 PQC hardware availability survey | TPM/crypto | table with sources |
| 8 | Review threat-model scenarios T01–T14 for missing attacks | security researchers | issue comments |
| 9 | swtpm vs hardware TPM behavioural differences relevant to SI-05 | TPM | notes |
| 10 | Review of AI-provenance format (machine-readable) | OSS maintainers | proposal |

Do not grant elevated repository permissions to respondents; link issues from README only after the repository is public and the owner approves.

## 8. Contributor flow

Fork → branch → PR using the template; claims need sources (S-IDs) and tests; AI assistance disclosed; maintainers/reviewers appointed only by owner decision.
