# Scope and module boundaries

## Core (required)

The core is not synonymous with a large central daemon. It is the minimal set of shared security contracts and components needed by the first supported integration:

1. Threat model and security invariants.
2. Trust boundaries and application identity model.
3. Authorization model for protected operations.
4. Hardware-key abstraction and capability reporting, reusing existing providers where feasible.
5. Secure IPC only if a broker is justified by the chosen boundary.
6. Audit events that do not disclose secrets.
7. Memory-handling and process-hardening requirements.
8. Reproducible tests and security documentation.

The architecture review must decide whether a privileged broker is actually required. A broker can centralize policy, but also becomes a high-value attack surface and may become a signing oracle. Do not assume it is automatically safer than per-application TPM use.

## First product integration: Browser Session Guard

Priority 1. This is the first demonstrable use case and must be treated as a native system/browser integration, not an extension-only feature.

Separate the work into:

- local profile and cookie storage protection;
- browser process/profile isolation;
- DBSC key storage and signing provider;
- server-side DBSC registration/refresh support in a controlled reference service;
- session expiration, revocation and abuse-window measurements.

Do not conflate local cookie encryption with server-enforced device-bound renewal. The first protects data at rest; the second limits replay/renewal of supported sessions on another device.

## Independent modules

### SSH Guard

Integrate an existing TPM-capable SSH agent if its maintenance, security model and features meet requirements. Do not create a replacement agent by default.

### Egress Guard

An independent process/network containment module. Its goal is per-application egress policy and attribution, not merely Tor detection. It can be useful without TPM and must not be a dependency of Browser Session Guard.

### Data Guard

An integration with proven encrypted storage or secret-management tools. No custom filesystem or cryptographic format.

### PQC provider

A cryptographic capability and migration layer. Treat PQC as a design constraint, but do not claim hardware-backed PQC where the actual TPM does not implement it.

## Cross-cutting requirements

Memory security applies to every component. It is not a standalone daemon.

Auditing, fuzzing, dependency review, reproducible builds and vulnerability handling apply to the whole repository.

## Explicitly out of scope for initial release

- Blockchain or distributed key generation.
- Agentic cryptocurrency wallet.
- General-purpose antivirus or malware removal.
- Kernel security product competing with existing LSMs.
- Custom cryptographic algorithms.
- Proprietary DBSC protocol fork.
- Generic encrypted filesystem.
- GUI dashboard before a working security boundary exists.

## Scope-change rule

Any proposal to move an independent module into the core must explain:

1. the user threat it addresses;
2. why an existing project is insufficient;
3. the security boundary it introduces;
4. new attack surface and maintenance cost;
5. acceptance tests;
6. why it is necessary for the first supported use case.
