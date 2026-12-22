# ADR-005 — Licence rule: own code vs. Chromium/Brave-derived code

Status: **ACCEPTED, conditional** by the owner on 2026-12-22 (relayed via the owner's chat; recorded by the agent). The LICENSE (official Apache-2.0 text) and NOTICE files were added locally the same day; the condition below still applies to every future patch set.

## Context
Recommended licence for LSG-original code: Apache-2.0 (the README calls it "proposed"). Chromium code carries its own (BSD-style) licence and notices; brave-core is MPL-2.0 (S30/S08). A patch's licence depends on what it modifies and copies.

## Decision (proposed)
Apache-2.0 for code written for LSG. Code originating from, copied from, or modifying Chromium or Brave files **retains the corresponding licence and notices**; no single blanket declaration covers all future patches. Each future patch set gets a provenance and licence review before publication. Licence of Chromium files at the chosen revision must be checked from the tree (not done in M0 beyond the BSD-style headers seen in files read).

## Consequences
Mixed-licence repository layout may be needed (separate directories/repos for patches).

## Evidence
Headers of files read in S02–S05 (Chromium Authors BSD-style notice); S08 (MPL-2.0 via GitHub API).

## Falsified if
Legal review finds the proposed split incompatible with the intended distribution.

## Owner decision
Accepted 2026-12-22 (D1), conditional as stated. Not legal advice.
