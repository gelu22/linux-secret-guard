# ADR-001 — Boundary model: dedicated identity or no claim

Status: **PROPOSED** (not accepted; owner decision pending; evidence not yet produced).

## Context
A same-UID infostealer shares the UID of the browser. UID, PID and executable-path checks and SO_PEERCRED do not separate them (THREAT_MODEL.md §2; S17). DBSC itself does not stop use of the live browser (S01 §2.1). Three problems are distinct: (1) theft and transfer of session cookies; (2) use of the active session by malware; (3) access to the browser profile and process memory.

## Decision (proposed)
LSG makes a protection claim about a problem only if the mechanism for **that** problem is identified, tested and has a stated falsifier. DBSC-style binding is only claimed for problem (1). For problems (2) and (3) no claim is made unless a boundary based on a **different identity** (dedicated Unix user, root-owned MAC label, or comparable) is demonstrated. Profile isolation is a separate research track (DECISIONS D3).

## Relation to Option A, T08 and TT-01
The first scope (L2, problem P-A) does **not** rely on this boundary: under the proposed parity model (ADR-002) the browser uses `/dev/tpmrm0` in the user's context, so same-UID malware that is active can use the TPM; this is a documented residual risk (T08, T14; S01 §2.1), not a contradiction. TT-01 (TPM device access denied to non-members) tests the identity boundary and therefore belongs to the L1 research track for problems P-B and P-C; it is not an L2 acceptance criterion.

## Consequences
No claim of protection against active malware; publish residual risk (T03, T14). Isolation costs for the desktop must be measured before any promise.

## Evidence
THREAT_MODEL.md §2; ARCHITECTURE.md §4; claims C1–C8 (SOURCES.md); S01 §2.1.

## Falsified if
A same-UID process, without elevated rights, can read the protected profile or drive the protected browser under the claimed boundary (tests BT-01, BT-03, BT-05).

## Owner decision
Awaiting owner approval (D3/D4).
