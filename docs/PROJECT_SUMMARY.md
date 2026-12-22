# Project summary

## Mission

Reduce the ability of malware running with ordinary Linux user privileges to steal, copy or misuse high-value credentials and authentication sessions.

## Central insight

The project must address two different security problems:

- **Secret extraction:** prevent private keys and protected data from being copied and reused elsewhere.
- **Secret use:** prevent malware on the same host from asking an authorized process, agent, broker or hardware device to use a secret on its behalf.

TPM 2.0 can materially improve key non-exportability and device binding. It does not automatically identify the legitimate application, protect plaintext already available to a process, or stop a Trojan from abusing a permitted signing interface.

## Initial product focus

The first practical security use case is browser authentication on Linux, concentrating on Brave/Chromium:

1. Understand and test the current Linux browser profile and cookie-storage protections.
2. Establish whether a useful process/user boundary can isolate a protected browser profile from ordinary same-UID applications without breaking desktop integration.
3. Evaluate native browser integration for hardware-backed key operations and DBSC.
4. Build a controlled test service that supports DBSC, so end-to-end behavior can be tested independently of banks and third-party websites.
5. Measure what remains vulnerable to malware already executing within the protected browser's security boundary.

## Supporting components

- A reusable hardware-backed key integration, only to the extent existing TPM tooling does not already solve the need.
- A strict application authorization model.
- Memory-security requirements across all processes.
- Auditing and reproducible adversarial tests.

## Independent modules

SSH integration, network egress control, encrypted data and files, and future agent-wallet research are independent modules. They must not be implemented merely because they appear in the long-term vision.

## What success means

A public, reproducible test suite demonstrates exactly which attacker actions are prevented, detected, mitigated or still possible. The project makes no blanket claim that it can stop all malware running as the user.
