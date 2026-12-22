# Module catalogue

## 1. Browser Session Guard — first integration

**Purpose:** reduce local theft and cross-device reuse of browser authentication sessions.

Subproblems:
- browser profile and cookie database access;
- encryption at rest and wrapping-key protection;
- browser process/profile isolation;
- native DBSC key-provider support;
- server-side DBSC registration, refresh and revocation;
- active-session abuse by malware already inside the browser boundary.

Must be tested with a controlled DBSC server. Do not assume banks, API services or arbitrary websites support DBSC. Do not implement this as a browser extension alone.

## 2. SSH Guard — later integration

Audit `ssh-tpm-agent` and OpenSSH capabilities. Prefer contributing to or integrating an established agent. Test key non-exportability separately from agent-use authorization. Check host restrictions and user-presence support.

## 3. Egress Guard — independent module

Purpose: attribute and control outbound traffic per isolated application. Tor detection is only one signal; the design must also consider HTTPS C2, proxies, SSH tunnels, DNS and alternative transports. Evaluate nftables, cgroups/systemd and eBPF/libbpf. Egress Guard is not a dependency of the first browser MVP.

## 4. Data Guard — later integration

Integrate mature storage encryption and credential systems. No custom filesystem or encryption format. Explicitly distinguish data-at-rest protection from plaintext access after mounting/decryption.

## 5. Memory security — cross-cutting

Rust reduces some classes of memory-safety bugs but does not guarantee secret zeroization or prevent all memory disclosure. Review allocations, copies, FFI, IPC, registers, swap, core dumps, crash logs, ptrace/procfs and process isolation in each component.

## 6. Agentic wallet / blockchain — out of scope

No blockchain, wallet, distributed key generation or MPC feature in the initial project. Revisit only as a separate security domain after core controls have independent review.
