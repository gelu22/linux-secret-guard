# Security invariants

An invariant is a property the implementation must preserve. Each invariant needs an enforcement mechanism and a test. It is not a marketing claim.

| ID | Invariant | Required evidence |
|---|---|---|
| SI-01 | Private hardware-backed key bytes are never exported to application memory | Code review, provider tests and extraction attempts |
| SI-02 | Software keys are never labelled hardware-backed | Capability tests and downgrade tests |
| SI-03 | Untrusted clients cannot request unrestricted signing/decryption | Adversarial IPC and same-UID tests |
| SI-04 | Policy changes require an independently protected authority | Permission and tampering tests |
| SI-05 | Copied TPM-protected objects cannot be used on an unrelated TPM | Physical hardware test, not only emulator |
| SI-06 | Browser profile data is not readable by unrelated processes within the claimed boundary | Same-session adversarial test |
| SI-07 | DBSC renewal requires a valid device-bound proof as defined by the interoperable protocol | End-to-end test against controlled server |
| SI-08 | Secrets are not written to logs, crash reports or diagnostics | Canary-secret tests and crash tests |
| SI-09 | Core dumps and process inspection are restricted according to documented policy | ptrace, procfs and core-dump tests |
| SI-10 | Protected operations fail closed when hardware or policy is unavailable | Fault injection |
| SI-11 | No silent algorithm or provider downgrade occurs | Negative and capability tests |
| SI-12 | Network policy can be attributed to an application boundary, not just a username | cgroup/process attribution tests |

## Important qualification

Some invariants may prove unachievable against the primary same-UID attacker without introducing separate application identities, sandboxing or a privileged security boundary. If the boundary cannot be demonstrated, downgrade the claim rather than weakening the test.
