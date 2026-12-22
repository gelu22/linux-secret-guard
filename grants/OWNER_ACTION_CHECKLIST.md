# Owner-only funding action checklist (updated after M0 correction, 2026-12-21)

**Keep this file free of personal data. Do not commit personal details, account emails, handles, phone numbers, application screenshots, form answers or authentication information.** Private notes belong in `grants/private/` (git-ignored). No application was submitted, no terms accepted and no personal data entered by an agent; the owner submitted the OpenAI application personally.

## Before any application

- [x] D1–D14 accepted by the owner on 2026-12-22 (docs/DECISIONS_REQUIRED.md).
- [x] LICENSE (official Apache-2.0 text) and NOTICE added and published in the initial commit (2026-12-22).
- [x] CODE_OF_CONDUCT.md (Contributor Covenant 2.1) and SECURITY.md (private vulnerability reporting, no e-mail) added and published in the initial commit (2026-12-22).
- [x] .github/CODEOWNERS: real owner handle set; reviewer line commented out (D13 confirmed by the owner 2026-12-22).
- [x] Stale root files Archiwizuj.zip and m0_bundle.txt removed.
- [x] GitHub **private vulnerability reporting** enabled (2026-12-22).
- [x] Cleaned branch pushed as main of the public repository, status label "Research / Architecture — Not production-ready" (2026-12-22).
- [x] Branch ruleset applied (2026-12-22): PR required, no deletion or force-push on main, admin bypass via PR only. Add an independent-reviewer requirement when code appears.
- [x] Owner applied to OpenAI Codex for Open Source personally (2026-12-22). Result unknown; record date and response in `grants/private/` (git-ignored).
- [ ] Make the GitHub profile you will use public (only if comfortable) and confirm it is the intended account (D13).
- [ ] Do not claim adoption, users, external maintainers, merged external PRs or releases: none exist today.
- [ ] Re-read each programme's current terms on the day you apply (pages change; last checked by the agent 2026-12-21).

## OpenAI Codex for Open Source — facts prepared for your review

Source: https://openai.com/form/codex-for-oss/ and https://developers.openai.com/community/codex-for-oss (accessed 2026-12-21).

Verified programme facts: rolling review; for maintainers of active OSS projects with meaningful usage, broad adoption or clear ecosystem importance; reviewed signals include usage, ecosystem importance, evidence of active maintenance (PR review, issue triage, releases); benefits: 6 months ChatGPT Pro with Codex, conditional Codex Security (core maintainers with write access, case by case), API credits for qualifying workflows (no guaranteed amount); projects that do not fit the criteria may still apply and explain; by applying you accept the programme terms.
**Not verified:** the exact form fields and the programme terms document (the form page was not readable by the agent's fetch tool; re-fetched 2026-12-21 with identical content). The earlier note that it asks for name, ChatGPT email, profile URL, repo URL and maintainer role comes from the foundation notes, not from the agent's own reading.

Truthful facts you may use (all must be re-verified by you): the project is a research/architecture-stage open-source security project; it has a documented threat model, a source-backed ecosystem audit, a test plan and a first-use-case decision (this M0 branch, AI-assisted, not yet human-reviewed); it has **no** users, dependents, downloads, contributors or releases; the relevant gap found: Chromium has no Linux hardware unexportable-key provider (at the revisions checked) and DBSC is off by default on Linux, although experimentally available (docs/SOURCES.md C1–C4). Recommended timing: after the owner has published a clean M0 repository, with an honest research-stage status; API credits are not guaranteed funding; the owner submitted the application personally on 2026-12-22 (result pending).

- [x] Open the official form yourself (or give explicit, current approval for an exact submission). (done by the owner, 2026-12-22)
- [x] Use the email associated with your ChatGPT account (do not store it here). (done by the owner, 2026-12-22)
- [x] Select "primary maintainer" only if accurate. (done by the owner, 2026-12-22)
- [x] Review the programme terms; submit personally. (done by the owner, 2026-12-22)
- [ ] Record date and response outside the public repo; do not assume acceptance or API credits.

## OpenAI Codex for Open Source — verified facts for the form's description field

Use only if still true on the day you apply; verify each item yourself against the repository you publish. Contains no personal data and no metrics beyond what exists. Not submitted by any agent (the owner submitted the form personally).

1. Linux Secret Guard (LSG) is a **research / architecture-stage** open-source security project. Status in the repository: "Research / Architecture — Not production-ready". There is **no implementation, no released software and no test results** yet.
2. Goal: reduce credential theft and unauthorised credential use by malware running with ordinary Linux user privileges; the first focus is hardware-backed device-bound session keys (DBSC) for Chromium/Brave on Linux.
3. The repository contains the Milestone 0 research package: a threat model (14 scenarios, each with a test ID and a falsifier), a source register with revision-labelled claims (docs/SOURCES.md), a security test plan that has **not been run**, architecture options with proposed ADRs (ADR-004 and ADR-005 ACCEPTED 2026-12-22, ADR-001..003 PROPOSED), and a list of owner decisions (D1–D14, accepted by the owner 2026-12-22).
4. Technical finding verified against Chromium source on 2026-12-21 (main @ 5b13a6302c97 and tag 160.0.8195.60): DBSC code is built for Linux and can be enabled experimentally, it is off by default on Linux, and no hardware key provider for Linux exists at those revisions; only a software, development-only provider exists. Brave behaviour on Linux is **not** verified.
5. Scope limits stated in the repository: DBSC protects against moving/refreshing a stolen session on another device; it does not stop active same-UID malware using the live browser or the TPM; profile isolation is a separate research track with no promise.
6. Honest metrics: users 0; external contributors 0; releases 0; dependents 0; stars/forks 0 (as of publication — re-check the live repository). No adoption or maintenance history is claimed.
7. AI use: the M0 documents were generated by an AI agent under the owner's direction and have not yet had independent human review (disclosed in README).
8. Licence: Apache-2.0 (LICENSE file in the repository; accepted by the owner 2026-12-22, D1). Code derived from Chromium/Brave keeps its own licences (ADR-005).

Do not add: claims of usage, ecosystem importance, protection effectiveness, funding eligibility, or maintainer status you cannot document. Select maintainer role only if accurate; read the current programme terms and form yourself (form fields and terms were not fully verified by the agent).

## Anthropic Claude for Open Source — status: project too early, currently no strong basis to apply

Source: https://claude.com/contact-sales/claude-for-oss and https://www.anthropic.com/claude-for-oss-terms (accessed 2026-12-21).

- General requirements (terms): natural person ≥18; Claude.ai-available location, no sanctions restriction; GitHub account in good standing ≥ 2 years old; public OSS contribution activity in the preceding 90 days; maintain or contribute to at least one OSI-licensed project; not an Anthropic affiliate. Programme cap: 10,000 recipients.
- Maintainer Track (≥1 needed): ≥500 dependent repos or ≥100 dependent packages; ≥200,000 monthly downloads; recognised foundation/language committer; ≥100 merged PRs in repos you do not own in the last 12 months; ≥20 unique external contributors with merged PRs in a repo you maintain (last 12 months); a maintained repo with OpenSSF Criticality Score ≥0.4.
- Agent's read-only audit of the GitHub account logged in on your computer (public data; no new scopes; identifier withheld): account age >2 years (✓); public activity in last 90 days: a few pushes/release on one public repo licensed CC BY-SA 4.0 (a data/text licence, **not** OSI-approved) and one public MIT repo with commits until 2026-10-09; merged PRs into others' repos: **0**; external contributors: **0–2 contributors** on the two public projects, none verified as external-merged; stars/forks: 0; dependents: not verifiable via API (assumed none); OpenSSF Criticality Score: not computed. **No Maintainer Track threshold is met.** The Ecosystem Impact Track needs a project the ecosystem depends on — not met by a new repository.
- Criteria re-read and re-fetched 2026-12-21 (identical content); re-verify on the official page and terms before any decision.
- Naming discrepancy flagged earlier (Max 20x vs Ultra): on 2026-12-21 **both** the programme page and the terms say "Claude Ultra". Re-check at redemption.
- Shortest truthful path to revisit: sustained real contributions to others' projects or a maintained project that attracts genuine external contributors. Do not create artificial activity.
- [ ] Do not apply now. If you revisit later: sign in with GitHub yourself, approve OAuth yourself, submit personally.

## NLnet Restack — policy conflict (no application text is prepared by agents)

Source: https://nlnet.nl/foundation/policies/generativeAI/ (Version 2.0, 20 Oct 2026), https://nlnet.nl/restack/, https://nlnet.nl/restack/eligibility/ (accessed 2026-12-21). Deadline 3 Jan 2027, 12:00 CET.

- FAQ (https://nlnet.nl/foundation/policies/generativeAI/faq/, read 2026-12-21): **allowed read-only uses** include having AI review human-authored architecture/documentation and having AI test the human's tests, with the human writing fixes and tests; **not compliant**: AI coding assistants writing most of the code and/or documentation, and AI as a coding partner ("the short answer is yes" it is ineligible); pre-existing LLM-generated code does not disqualify but must be disclosed in the form's AI-disclosure section; work done while an application is processed counts as pre-existing; non-grant parts may be AI-made but this is "not the intent", must be disclosed and is weighed; exceptions only for NGI Zero transitional arrangements and the accessibility exception. The propose form fetch timed out, so form fields are unverified.
- **Do not submit without prior written NLnet confirmation of GenAI compliance.**
- Policy summary: no GenAI when writing proposals or answering evaluation questions (including ideas, restructuring, shortening, translation; accessibility exception only); no GenAI for producing artefacts in funded work — "code, design, and documentation"; read-only AI review allowed and must be disclosed; costs of AI usage not reimbursable; must disclose an existing/expected significant AI-generated codebase; non-compliance may mean rejection, non-payment or termination.
- Conflict: LSG's stated development method uses AI agents for substantial work, and the current repository documents were AI-generated.
- [ ] Decide D10. If you wish to explore, contact NLnet yourself and obtain written clarification; write everything yourself.
- [ ] Do not ask any AI tool to draft, edit, translate, brainstorm or review proposal wording.

## NLnet CodeSupply

Not a fit for current scope (supply-chain metadata focus; https://nlnet.nl/codesupply/, accessed 2026-12-21). No action.

## Recordkeeping

Store confirmation emails and application details outside the public repository.
