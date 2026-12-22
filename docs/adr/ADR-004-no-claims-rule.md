# ADR-004 — No security claim without preconditions, test and falsifier

Status: **ACCEPTED** by the owner on 2026-12-22 (relayed via the owner's chat; recorded by the agent). Already implied by SECURITY.md and AGENTS.md.

## Decision (proposed)
A security statement may appear in README or release material only if it lists attacker preconditions, the mechanism, a reproducible test and a falsifier, and the test has passed on the relevant environment (physical TPM 2.0 for hardware claims; a software-provider result is never evidence of hardware protection). DBSC is never described as protection against every infostealer or as full protection of an active session.

## Consequences
Early documents contain hypotheses, not guarantees.

## Evidence
AGENTS.md research standards; S01 §2.1; SECURITY_TEST_PLAN.md.

## Falsified if
A claim is found in published material without a matching test row.

## Owner decision
Accepted 2026-12-22.
