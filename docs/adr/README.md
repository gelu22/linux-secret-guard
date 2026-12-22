# Architecture Decision Records (proposals)

Status: Research / Architecture — Not production-ready. ADR-004 and ADR-005 were **ACCEPTED** by the owner on 2026-12-22 (relayed via the owner's chat; recorded by the agent). ADR-001, ADR-002 and ADR-003 stay **PROPOSED**: they depend on experiments (M1a) that have **not** been run. Previously these were bullets inside docs/ARCHITECTURE.md §9; they were split out in the 2026-12-21 correction pass.

| ADR | Title | Status |
|---|---|---|
| [ADR-001](ADR-001-boundary-model.md) | Boundary model: dedicated identity or no claim | PROPOSED |
| [ADR-002](ADR-002-provider-path.md) | Provider-first path via the existing UnexportableKeyService | PROPOSED |
| [ADR-003](ADR-003-upstream-first.md) | Upstream-first for Chromium-level changes | PROPOSED |
| [ADR-004](ADR-004-no-claims-rule.md) | No security claim without preconditions, test and falsifier | ACCEPTED (2026-12-22) |
| [ADR-005](ADR-005-licence-rule.md) | Licence rule: own code vs. Chromium/Brave-derived code | ACCEPTED, conditional (2026-12-22) |

Template: Context · Decision (proposed) · Consequences · Evidence (claim IDs from docs/SOURCES.md) · Falsified if · Owner decision.
