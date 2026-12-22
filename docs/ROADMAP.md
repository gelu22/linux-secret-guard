# Roadmap

## M0 — research, scope, public foundation and funding readiness

Deliverables:
- threat model and attack scenarios;
- core/module scope;
- current-project reuse assessment;
- browser profile and DBSC feasibility report;
- TPM/PQC compatibility report;
- architecture options and proposed ADRs;
- OSS governance and security reporting;
- CI/documentation foundation;
- grant eligibility and factual application readiness report.

Exit: owner approves the scope, threat model and first measurable security outcome. No production code is required.

## M1 — smallest falsifiable prototype

Only after approval. Select one narrow experiment based on M0 evidence. Preferred candidate: demonstrate a browser-session threat and a native browser/TPM or isolation mitigation in a controlled lab. No production-ready claims.

## M2 — first usable integration

Build the minimal Browser Session Guard capability that meets documented tests on a supported distribution/browser combination. Keep DBSC protocol compatibility explicit and use a controlled server for end-to-end tests.

## Later independent modules

- SSH Guard.
- Egress Guard.
- Data Guard.
- broader PQC provider support.

Each module requires a separate proposal, threat analysis, acceptance tests and owner approval.
