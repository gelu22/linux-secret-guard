# ADR-003 — Upstream-first for Chromium-level changes

Status: **PROPOSED**.

## Context
Brave customises Chromium through patch files and `chromium_src` overrides (S08) and rebases on Chromium bumps; Brave Nightly 1.104.9 is on Chromium 160.0.8195.60, R1 (main) is 162.0.8231.0 — a Linux provider written against main may not apply to the Chromium revision a Brave channel uses. Chromium's security FAQ treats compromised machines as out of its threat model (S07), although DBSC is an upstream feature.

## Decision (proposed)
Design any Chromium-level change as upstreamable; carry Brave-only patches only as a stopgap; every experiment records the exact Brave version, channel and Chromium revision. Upstream appetite is unknown and must be asked before any code is written.

## Consequences
Slower, but lower rebase cost; no promise that upstream accepts.

## Evidence
S07, S08, C15; SOURCES.md §1.

## Falsified if
Chromium owners decline a Linux provider or require a different design.

## Owner decision
Awaiting owner approval.
