# Contributing

Thank you for considering a contribution to Linux Secret Guard.

## Current status

The project is in Research / Architecture. During Milestone 0, contributions should focus on evidence-backed research, threat analysis, documentation, reproducible attack scenarios and review of existing projects. Production implementation is not yet authorized.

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
