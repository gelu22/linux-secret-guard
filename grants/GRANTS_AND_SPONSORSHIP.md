# Grants and model sponsorship — verified 21 December 2026

> **This is a historical input document of the M0 stage and is not updated with M0 results.** Binding and current findings (including the grant statuses D10–D12 and the resolution of the Anthropic plan name) are in [docs/M0_REPORT.md](../docs/M0_REPORT.md), [docs/DECISIONS_REQUIRED.md](../docs/DECISIONS_REQUIRED.md) and [grants/OWNER_ACTION_CHECKLIST.md](OWNER_ACTION_CHECKLIST.md).

This document is operational guidance, not a grant application. Recheck official terms immediately before applying because programmes may change or close.

## Executive recommendation

1. **OpenAI Codex for Open Source:** first target after a credible public repository and truthful maintainer profile exist. Rolling applications. Selected maintainers may receive six months of ChatGPT Pro with Codex, conditional Codex Security and API credits. API credits and Security are not guaranteed.
2. **Anthropic Claude for Open Source:** apply only if the owner personally meets at least one published maintainer/contributor criterion and all general requirements. Benefit is a personal six-month subscription, not team API credits.
3. **NLnet Restack:** technically relevant to open security infrastructure, but the AI policy is a material conflict with the intended AI-generated development workflow. Do not submit until the owner has independently obtained written clarification and is prepared to follow the policy strictly.
4. **NLnet CodeSupply:** not a fit for the current LSG scope.

## OpenAI — Codex for Open Source

Official application: https://openai.com/form/codex-for-oss/  
Programme information: https://developers.openai.com/community/codex-for-oss

Verified facts:
- Applications are reviewed on a rolling basis.
- Applicants are expected to be primary/core maintainers of active open-source projects.
- OpenAI considers meaningful usage, broad adoption or clear importance to the software ecosystem, plus evidence of active maintenance such as PR review, issue triage and release management.
- The form requests first/last name, the email associated with the ChatGPT account, public profile URL, public repository URL and whether the applicant is primary or core maintainer.
- Selected maintainers receive six months of ChatGPT Pro with Codex.
- Codex Security is conditional.
- API credits may be provided for core OSS work such as PR review, maintainer automation and release workflows; no guaranteed amount is published.
- OpenAI explicitly says developers may use their preferred coding environment, including Pi, OpenCode and Cline.

LSG readiness assessment:
- A newly created repository can be submitted because the programme accepts projects important to the ecosystem even if they do not neatly fit standard criteria.
- However, an empty new repository has weak evidence of active maintenance or ecosystem use. Do not invent adoption, usage, contributors, issues or releases.
- Best evidence before applying: public project foundation, detailed threat model, source-backed research, clear first milestone, visible issue triage, actual external technical review and maintainer activity.
- Application can be considered early, but explain that the project is at architecture stage and why the security gap matters.

Owner action:
- Confirm public GitHub profile and public repo URL.
- Review exact program terms.
- Enter real legal/contact details.
- Confirm maintainer role is accurate.
- Owner must review every declaration and the programme terms. An authorized agent may submit only after the owner gives explicit, current approval for that specific final submission. Do not store application personal data in this repository.

## Anthropic — Claude for Open Source

Programme page: https://claude.com/contact-sales/claude-for-oss  
Terms: https://www.anthropic.com/claude-for-oss-terms

The current programme page advertises six months of Claude Max 20x. The legal terms page refers to Claude Ultra; verify the exact plan shown at application/redemption because the naming differs across official pages.

At least one Maintainer Track criterion is required:
- projects maintained have 500+ dependent repositories or 100+ dependent packages;
- maintained packages have 200,000+ combined monthly downloads;
- listed committer/maintainer of a recognized foundation or language project;
- 100+ PRs authored and merged into public repositories not owned by applicant during the preceding 12 months;
- 20+ unique external contributors with merged PRs into a repository maintained by applicant during the preceding 12 months;
- a maintained repository has OpenSSF Criticality Score >=0.4.

There is a discretionary Ecosystem Impact Track for projects the open-source ecosystem meaningfully depends on. A brand-new LSG repo is unlikely to establish this on its own.

All general requirements include:
- applicant is a natural person;
- at least 18 or age of majority;
- legal residence in a place where Claude.ai is available and no applicable export/sanctions restriction;
- existing GitHub account in good standing at least two years old;
- public OSS contribution activity within the preceding 90 days;
- maintain or contribute to at least one OSI-licensed project;
- not an Anthropic employee/contractor/agent or immediate household/family member as described in terms.

The application signs in with GitHub and asks for email, intended use and a justification of up to 500 words. The subscription is for the approved individual only, non-transferable and cannot be shared with a team. It is not API credit or cash.

LSG readiness assessment:
- First inspect the owner's pre-existing GitHub activity. The new LSG repo cannot create the required two-year account age or 90-day history.
- If an objective criterion is met, prepare an evidence list and let the owner apply.
- If not, mark NOT ELIGIBLE YET. Do not manufacture activity, contributors, dependencies or downloads.

Owner action:
- Review eligibility evidence and current terms.
- Authenticate with GitHub personally and approve OAuth scopes.
- Review every field and the terms. An agent may click final Submit only after explicit, current owner approval; otherwise submit personally.

## NLnet — Restack

Programme: https://nlnet.nl/restack/  
Eligibility: https://nlnet.nl/restack/eligibility/  
Application form: https://nlnet.nl/propose/  
GenAI policy: https://nlnet.nl/foundation/policies/generativeAI/

Current call facts (verified 21 December 2026):
- second call opened 3 November 2026;
- deadline 3 January 2027, 12:00 CET;
- first grant EUR 5,000–50,000;
- strong European dimension required; an obvious route is team members from Horizon Europe-eligible countries receiving at least 60% of funds;
- eligible work can include FOSS development, validation, software engineering, audits, security proofs, testing/CI, documentation, standards, packaging, research, community events, project management and essential infrastructure;
- outputs must be under a recognized free/open-source license and contribute to the Open Internet Stack.

### Critical AI-policy issue

NLnet GenAI Policy v2.0 dated 20 October 2026 states:
- GenAI must not be used when writing proposals or answering interactive proposal evaluation; this includes idea generation, restructuring, shortening and translation.
- GenAI must not produce artifacts delivered as part of funded work, including code, design and documentation.
- Read-only review, such as asking AI to identify security flaws without generating the fixes, is allowed and should be transparent.
- The application asks whether GenAI was used to write the proposal, requests prompts/interactions/output, asks whether the project builds on or expects significant AI-generated code, and requests a high-level disclosure.
- Failure to comply may result in rejection, non-payment or termination.

The LSG owner intends to use AI coding agents for substantial code development. This is a material compatibility issue, not a minor disclosure checkbox. The project is not itself an AI product, but its development method and funded deliverables matter.

Policy-compliant path, if the owner wishes to explore it:
1. Owner independently reads the policy and contacts NLnet for written clarification about a project whose non-funded codebase is developed with AI assistance but whose proposed grant-funded work would be entirely human-produced.
2. Owner makes all application ideas and text independently, without GenAI assistance. Do not ask an AI agent to brainstorm, draft, translate, rewrite or review the proposal wording.
3. If submitted, disclose prior and expected AI-generated code fully and accurately.
4. Ensure no GenAI produces funded code, design, documentation or other deliverables; AI read-only review only.
5. Maintain human provenance and time/cost records.

If the owner will continue using AI to generate funded code or documentation, do not apply to Restack for that work. Do not attempt to bypass the policy by splitting repositories, invoices or milestones.

Other caution: Restack says AI-related projects are outside scope except for a very widely deployed class; LSG is a security/infrastructure project rather than an AI product, but the AI-assisted development policy still applies.

## NLnet — CodeSupply

Current call page: https://nlnet.nl/codesupply/ (verify availability and current terms)

CodeSupply focuses on software supply-chain information and metadata such as provenance, license, vulnerability and package-quality data. That does not match the current LSG core, which focuses on endpoint credential/session protection. Do not apply unless the project later develops a genuine supply-chain security component.

## What this funding does and does not solve

- OpenAI: personal Pro/Codex benefit and possible API credits; not a guaranteed team compute budget.
- Anthropic: personal subscription benefit; not transferable to a team and not an API grant.
- NLnet: project grant for eligible human-produced deliverables; not funding for AI usage and subject to its no-GenAI-artifacts rule.

Do not plan delivery dates or staffing on the assumption any application will be accepted.
