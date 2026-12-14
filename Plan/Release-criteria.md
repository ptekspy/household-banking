# Release criteria and evidence gates

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Local qualification (before hosting)

- [ ] Reference journey works from fresh CPU-only checkout without Docker, AI/ML or paid external infrastructure.
- [ ] All feature tasks completed with actual positive, failure and integration evidence; unresolved unsupported combinations excluded from support claims.
- [ ] Early threat model and architecture decisions reviewed, high/critical security findings fixed and independently rechecked; permissions and recovery exercised.
- [ ] Reproducible artifacts, pinned dependencies, license/SBOM inventory, versioned migration and rollback; backup restored and verified locally. No credentials or private records committed.
- [ ] Operational topology, monitoring, capacity, failure drills, upgrade, incident response, operator/user docs and support matrix rehearsed with local fixtures.
- [ ] Performance: Progressively benchmark toward one billion synthetic ledger entries subject to storage and VM capacity; publish actual row counts, p95 and invariant checks. Forecast oracle uses hand-computed timelines; zero duplicate postings, unauthorized disclosures or unbalanced entries. Actual observed numbers and limitations must be recorded.

## Product-specific gate

Forecasts are not ledger balances, reservations, payment guarantees or financial advice. Never assume missing income equals zero or guaranteed funds. Shared commitments do not imply access to private account data. No real funds/PII in tests; live scope gated.

No unlicensed custody, payment initiation or regulatory compliance claim. No household member coerced into sharing or transferring funds.

The local candidate and regulated/live approval are separate evidence: synthetic development is possible without access to live systems. Actual external authorizations, approved specialist reviews and security/operational evidence must exist before any affected production scope can launch. No unchecked approval can be inferred from a software test.

## Final hosting and deployment only

Follow [E31 · Hosting and final deployment](E31-Hosting-and-final-deployment/E31.md) only after [E30 · Production readiness and external gates](E30-Production-readiness-and-external-gates/E30.md) is complete. Select approved infrastructure, configure production secrets and network policies, provision hosted staging, rehearse rollback and restore, perform smoke checks, then launch approved scope. No production resources are created by this planning repository.
