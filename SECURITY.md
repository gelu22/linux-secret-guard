# Security policy

## Current security status

Linux Secret Guard is a research/architecture project and is not production-ready. Do not rely on it to protect real credentials or systems.

## Scope and limits

- The project is in a **research / architecture phase**. There is **no production code** and no released software; most reports will concern documentation claims, the threat model or the cited sources. Correcting an overclaim counts as a fix.
- LSG makes **no promise of protection against root, kernel or firmware compromise**, and does not claim to stop active malware running as the same user from using a logged-in browser or the TPM (see docs/THREAT_MODEL.md).
- Vulnerabilities in third-party software (Chromium, Brave, tpm2-tss, …) should be reported to those projects through their own processes.

## Reporting a vulnerability

Use **GitHub private vulnerability reporting** for this repository (Security tab → "Report a vulnerability"). The repository owner enables this in the repository settings. Do not publish exploitable vulnerabilities in public issues; do not place private reports, exploit code or sensitive system data in public commits.

If private reporting is not yet enabled when you read this, open a GitHub Issue that contains **no technical details** and only asks for a private channel. No e-mail address or other contact is published here.

## What to include

- affected commit, version or component;
- threat-model assumptions;
- reproducible steps or proof of concept;
- expected and actual behavior;
- potential impact;
- suggested mitigation, if known.

Do not include real credentials, session cookies, API keys or personal data.

## Response

The project will acknowledge reports, assess severity, coordinate remediation and publish an advisory when disclosure is safe. Response times are not guaranteed while the project is in its initial research phase.

## Security claims

No feature may be described as protecting against a class of attack unless the threat preconditions, enforcement mechanism and reproducible tests are documented.
