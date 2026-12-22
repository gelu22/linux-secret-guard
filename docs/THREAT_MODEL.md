# Threat model (M0 revision, corrected 2026-12-21)

Status: Research / Architecture — Not production-ready. Evidence labels: [F] fact, [A] assumption, [H] hypothesis, [Q] open question; source IDs refer to [SOURCES.md](SOURCES.md). Access date for all external sources: 2026-12-21. Chromium revisions R1/R2 and Brave B1/B2 are defined in SOURCES.md; unlabelled statements about Chromium/Brave refer to R1 and R2 jointly only where stated.

## 1a. Three problems that must not be mixed

| # | Problem | Scenarios | What DBSC does | LSG claim |
|---|---|---|---|---|
| P-A | cookie theft and transfer to another device | T01 (read), T02, T04 | makes use of stolen cookies on another device harder after the short-lived cookie expires — only on sites that adopt DBSC | candidate scope (hardware key provider, not yet existing) |
| P-B | active-session use by malware (drive the live browser, use the signing capability while the browser runs) | T03, T14 | nothing: protection against active resident malware is a spec non-goal (S01 §2.1) | **none** |
| P-C | access to the browser profile and process memory (cookie DB, keyring key, browser memory) | T01, T05, T13 | nothing | separate research track, **no promise** (needs identity boundary, ARCHITECTURE.md §4) |

DBSC is not protection against every infostealer.

## 1. Assets

- Browser session cookies and refresh credentials; the "Safe Storage" key that wraps cookie values at rest.
- Device-bound session private keys (DBSC) and TPM authorization values / key blobs.
- SSH private keys and the right to ask an agent to sign.
- API tokens and application credentials; user data keys.
- LSG policy, audit records, recovery material.

## 2. Primary attacker (same-UID)

A Trojan/infostealer running as the logged-in desktop user (no root, no kernel exploit). [A] It can: run any user-level program; read/write everything the user can (home directory, ~/.config, ~/.local, autostart entries, shell rc files, systemd --user units); talk to the user's D-Bus session and Secret Service; connect to Unix sockets owned by the user; spawn processes (including a *new* instance of the browser as its own child); make outbound connections, including Tor.

### Honest statement of the same-UID problem

1. [F] The Chromium project states that code running as the user "can do anything you can do" and that infected machines are outside Chromium's threat model (S07). Consequently upstream Chromium/Brave will not treat same-UID cookie theft as a vulnerability, and LSG cannot expect a "security bug fix" path; changes must be framed as features/hardening.
2. [F] The W3C DBSC draft itself says DBSC "will not prevent temporary access to the browser session while the attacker is resident on the user's device" and that "the signing capability will likely still be available for any program running as the user" (S01 §2.1). DBSC addresses **exfiltration and replay elsewhere** (problem P-A), not **use in place** (P-B) and not profile/memory access (P-C).
3. [F] On Linux, Yama ptrace_scope restricts attaching to non-descendant processes of the same UID (S16); on the lab host it is 1 (S31). A malicious process can still read the user's files and can start its own descendants. ptrace_scope is therefore a speed bump against memory reads of an *already running* browser, not an identity boundary.
4. [F] SO_PEERCRED returns peer PID/UID/GID of a Unix socket (S17). All same-UID processes share the UID, so UID-based peer checks cannot separate malware from the legitimate client. PID/exe-path checks are racy and spoofable by a same-UID process that can launch or wrap the client [H, test T09/T14].
5. Consequence: any boundary that separates LSG-protected applications from same-UID malware must be created by a **different identity** (dedicated Unix user, LSM label, separate namespace/cgroup, or hardware-enforced user presence) — not by a daemon that merely trusts the UID. Whether such a boundary is achievable without breaking desktop integration is **unproven** [Q, see ARCHITECTURE.md §4].

## 3. Out of scope (stronger attackers)

Root/kernel compromise, malicious firmware, physical probing, a compromised TPM implementation, and malware that already controls an authorized, running application (T14 is analysed to *measure* it, not to promise protection). LSG makes **no** claim of protection against these.

## 4. Lab observations (S31; one host, 2026-12-21; metadata only)

| Observation | Value | Relevance |
|---|---|---|
| Kernel / distro | 7.3.8-4-omarchy (Omarchy) | target distribution for first tests |
| Active LSMs | lockdown, capability, landlock, yama, bpf, ima, evm | **AppArmor and SELinux are not active**; Landlock and namespaces are the available unprivileged confinement primitives |
| Yama ptrace_scope | 1 | see §2.3 |
| Browser | Brave version string 159.1.101.67 (= Brave v1.101.67 on Chromium 159.0.8154.113; **Release channel inferred** from the version, not read from the binary; **not** the Nightly 1.104.9 on Chromium 160) launched with --password-store=gnome-libsecret | Cookie wrapping key comes from the Secret Service (gnome-keyring-daemon is running) |
| Cookie DB file mode | 0600, owner = user | readable by any same-UID process (T01) |
| Keyring file mode | 0600, owner = user | same |
| Brave extensions | the running Brave process on the lab host has `--load-extension` with several local extension paths (observed from the process command line on 2026-12-21; paths not recorded); its `--enable-features` list contains no DBSC-related feature | relevant to P-C and to isolation cost (ARCHITECTURE.md §7); **not** a DBSC test |
| TPM | /sys/class/tpm/tpm0: TCG version 1.2, tpm_version_major=1; only /dev/tpm0 (owner tss, mode 0660; group not captured), no /dev/tpmrm0 | **this machine has a TPM 1.2, not TPM 2.0**; tpm2-tss/ssh-tpm-agent/DBSC-TPM2 hardware tests cannot run here [F]. The user is not in group tss. |
| Core dumps | systemd-coredump pipe, ulimit -c unlimited | secrets in dumps (T13) |
| Swap | zram (7.6 GB) | secrets in swap are compressed RAM, not disk; zram contents are still memory (T13) |
| Tools present | nft, systemd 262 | tpm2-tools, swtpm, ssh-tpm-agent NOT installed |

No cookie contents, key material or keyring contents were read to obtain these facts.

## 5. Scenarios

Each row: prerequisites → execution → existing Linux defences → proposed LSG mechanism → class (P prevention / D detection / C containment / R recovery / M mitigation — reduces likelihood or impact or shortens the exposure window without preventing the attack) → residual risk → test ID (see [SECURITY_TEST_PLAN.md](SECURITY_TEST_PLAN.md)) → falsifier (what result would disprove the stated expectation). All expectations are [H] until the listed test is run.

| ID | Attack | Attacker preconditions | Existing defence | LSG mechanism (proposed) | Class | Residual risk | Test | Falsifier |
|---|---|---|---|---|---|---|---|---|
| T01 | Read cookie DB / key | same-UID code exec; profile on disk; keyring unlocked | file mode 0600 does not stop same UID; Chromium wraps values with a key from Secret Service (S31) or a hard-coded v10 key when no keyring (S06) | (a) profile under a different identity/namespace; (b) DBSC-bound cookies so stolen values expire quickly | P for at-rest read only if identity boundary exists; else M | an attacker who can query the Secret Service as the user can unwrap cookies | BT-01 | If a non-browser same-UID process can read and decrypt cookies on a profile claimed protected → claim false |
| T02 | Copy whole profile to another host | profile readable (T01); sessions not DBSC-bound | none | DBSC key not exportable → refresh on other host fails (S01 §5) | M (only DBSC sites) | non-DBSC sites fully replayable; cookie remains valid until its expiry (window ≤ cookie lifetime) | BT-02 | If copied profile renews a bound session on host B → DBSC binding not effective |
| T03 | Use running browser as confused deputy | malware on same host while browser runs; can drive it (CDP flag, extensions, input injection, new window via D-Bus/xdg-open) | none for same UID | out of promised scope; detection/audit only | D at best | full account actions possible during infection | BT-03 | If any control stops all driving vectors for same-UID → improves claim; expectation is that it does not |
| T04 | Reuse DBSC cookie elsewhere | cookie exfiltrated; key not available | DBSC (S01) on supporting browser+server | none needed (protocol) ; LSG supplies the Linux key provider | P for renewal, M for window | window ≤ cookie lifetime + server grace; headers like Secure-Session-Registration only on sites that adopt DBSC | BT-04 | Server accepts refresh signed by a software key not matching the registered JWK |
| T05 | Read browser memory | same-UID; browser running | Yama ptrace_scope=1 (S31); Chromium multi-process sandbox (not reviewed in depth, S-open) | dedicated identity / no-new-privs / Landlock for helper processes; disable core dumps | M | child-spawn bypass (attacker launches browser), LD_PRELOAD via launcher tampering | BT-05 | /proc/<pid>/mem read succeeds from sibling process under ptrace_scope=1 → defence nil |
| T06 | Copy SSH key file | same-UID; key on disk | file mode | TPM-sealed key (ssh-tpm-agent, S12): key blob bound to TPM | P (exfil) | blob + TPM-use abuse (T07) | ST-01 | .tpm blob usable on a second TPM (swtpm vs HW differ) |
| T07 | Abuse SSH agent / TPM sign | same-UID; agent socket path known | socket 0700 dir only (same UID passes) | agent PIN/user-presence/host constraints (OpenSSH destination constraints; ssh-tpm-agent PIN, S12/S13) | M | signing oracle while unlocked | ST-02 | A same-UID client obtains a signature with no prompt/constraint |
| T08 | Call TPM directly | same-UID; access to /dev/tpmrm0 (needs tss group or udev rule) | desktop `/dev/tpmrm0` is `root:tss` mode 0660 (S52); the ordinary user is not in group `tss` (C34) | **First scope (L2/P-A, proposed): none — parity with Windows/macOS: the browser uses `/dev/tpmrm0` via tpm2-tss in the user's context, so TPM access is granted to the user.** Adding the user to group `tss` would grant that access to **every process of that user, including malware**. That membership is a threat-model risk (this row), not a target solution. L1 research track only: dedicated identity / per-app boundary so that other same-UID code cannot reach the TPM | n/a for L2 (accepted residual risk); P only if the L1 boundary is proven | **explicit residual risk:** once the user has TPM access, active same-UID malware can use the TPM (and loaded keys without auth) as a signing oracle while it runs (S01 §2.1); DBSC still limits transfer/refresh of a stolen session to another device | TT-01 (L1 track, not L2 acceptance) | L1 track: a non-privileged same-UID process loads/uses a TPM key without auth under the claimed boundary |
| T09 | Abuse LSG broker | broker exists; same-UID client | SO_PEERCRED gives UID only (S17) | no broker until identity boundary proven; if built: separate UID + per-client capability + LSM label | C | signing oracle for any caller passing the check | IT-01 | A script with the same UID obtains an operation allowed to the legitimate client |
| T10 | Tamper with policy | same-UID write to policy files/units | none | policy owned by another identity (root/system) or signed; changes need auth | P | root-level malicious change out of scope | PT-01 | User-level write changes effective policy |
| T11 | Tor egress | same-UID; network | none by default; owner's firewall blocks Tor at network edge (owner statement; not verified here) | out of M0 scope; Egress Guard module concept (nft socket cgroupv2, S19) | D/C | attribution only for processes inside LSG cgroups | ET-01 | Tor process outside the cgroup connects unnoticed |
| T12 | HTTPS C2 | same-UID; allowed 443 | none | per-cgroup nft rules (S19); Landlock network rules are per **port** only (S18) | C | domain-fronting/legit-service abuse | ET-02 | Allowed 443 destination used for exfil undetected |
| T13 | Secrets in temp memory/dumps/swap/logs | crash, core dump enabled, swap, verbose logs | systemd-coredump; zram swap | canary-secret tests; PR_SET_DUMPABLE=0, mlock; no secrets in logs | M | register/stack copies; Rust does not guarantee zeroization (docs/MODULES.md) | MT-01 | Canary found in core/log/swap |
| T14 | Abuse trusted app | app already authorized | none | not preventable by LSG; measure and document | — | accepted residual risk | BT-03 | — |

## 6. Success criteria

Claims must be tied to reproducible adversarial tests. A passing test on swtpm is not proof of hardware-backed protection (and this host has no TPM 2.0 at all). A cookie encrypted at rest is not proof that an active session is protected. A denied file read is not proof that an attacker cannot use an authorized application as a proxy.
