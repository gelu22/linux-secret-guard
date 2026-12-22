# Contributing

Thank you for considering a contribution to Linux Secret Guard.

## Current status

The project is in Research / Architecture. During Milestone 0, contributions should focus on evidence-backed research, threat analysis, documentation, reproducible attack scenarios and review of existing projects. Production implementation is not yet authorized.

## Good first tasks

These are research and review tasks. They do not authorize production code, M1 or M1a.

- Review [docs/THREAT_MODEL.md](docs/THREAT_MODEL.md) scenarios T01–T14 for missing attacks, and comment with sources.
- Review whether adding a desktop user to group `tss` is an acceptable lab step: it gives TPM access to every process of that user, including malware (T08). Do not treat that membership as the target design.
- On a TPM 2.0 host, record a read-only TPM inventory (`/dev/tpmrm0` ownership, group membership, whether an unprivileged open succeeds). Do not change device permissions.
- Check Chromium/Brave DBSC behaviour on Linux only as a documented research note: flags, channel and Chromium revision. No production provider.
- Re-read a cited primary source in [docs/SOURCES.md](docs/SOURCES.md) and report any claim that no longer matches the source.
- Review [docs/M0_REPORT.md](docs/M0_REPORT.md) as an independent human reader and list factual errors.

## Before opening an issue

- Search existing issues and documentation.
- State the security property or problem being addressed.
- Include exact versions, configuration and reproducible steps where possible.
- Distinguish observation from hypothesis.

## Pull requests

- Use a focused branch and a small change set.
- Explain why the change is needed.
- Include primary-source references for technical claims.
- Include tests for any claimed behavior.
- Update relevant documentation and ADRs.
- Never include credentials, secrets, private vulnerability details or personal grant data.

## Security-sensitive changes

Changes involving cryptography, TPM, authorization, IPC, browser session storage, process isolation, memory handling or release infrastructure require explicit maintainer review. Do not weaken tests or security checks to make a PR pass.

## AI-assisted contributions

Disclose material use of generative AI in the PR description, including the tool/model and the kind of assistance. The contributor remains responsible for understanding, testing and defending the change. AI-generated code receives the same review as all other code. Check programme-specific restrictions before work is charged to a grant; some funders prohibit AI-generated deliverables.

## Code of conduct

Be respectful, evidence-driven and transparent about uncertainty. Security disagreements should be resolved through reproducible tests and documented decisions, not authority or personal attacks.
