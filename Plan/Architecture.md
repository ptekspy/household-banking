# Architecture and product contract

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Product promise

A commitment-first household financial operating system that models future obligations, uncertain income, consented multi-account balances and funding scenarios. An exact double-entry banking core and payment integrations remain optional regulated capabilities, gated separately.

## Core system boundaries

Commitments / scenario projections / permission and consent / account connector adapters / immutable double-entry ledger / payment intents and reservations / rail outbox / reconciliation / operations and compliance. Keep forecast and financial posting authorities separate.

Keep cross-boundary messages versioned, with stable IDs, explicit authority and capability checks. Use the actual host constraints, avoid unsupported platform claims and publish an ADR with fixtures for every foundational choice. Contract examples below are proposals that the owner tasks must validate; they are not working API responses.

## Illustrative contract fixture

```text
obligation: {"id":"rent","currency":"GBP","minorUnits":"115000","due":"2027-01-07","owner":"household","recurrence":"monthly","status":"active"}; forecast event references source revision; journal {"id":"j1","postings":[{"account":"asset","debit":"100"},{"account":"liability","credit":"100"}]}.
```

## Reference journey

A household imports two simulated accounts, agrees recurring rent and bills, models a three-month income shock, identifies first uncovered commitment, reviews consent and contribution changes, then exercises an authorized synthetic payment through reservation, unknown outcome and reconciliation.

## Trust boundaries and limits

TypeScript/pnpm and PostgreSQL transactional authority; CPU-only local simulation; exact minor units/decimal policy; no AI/ML; independent provider, legal and compliance review for live rails, custody or regulated access.

Forecasts are not ledger balances, reservations, payment guarantees or financial advice. Never assume missing income equals zero or guaranteed funds. Shared commitments do not imply access to private account data. No real funds/PII in tests; live scope gated.

No unlicensed custody, payment initiation or regulatory compliance claim. No household member coerced into sharing or transferring funds.

## Implementation order

Start with the independent feasibility and security contracts in [E23 · Commitment-first product and accounting semantics](E23-Commitment-first-product-and-accounting-semantics/E23.md). They constrain the existing original feature epics and detailed work packages. Shared contract owners publish deterministic fixture revisions so independent contributors can develop simultaneously. Do not commit to a major model until its feasibility proof has passed. Where a proof fails, document the limitation, revisit scope and reject false claims. Operational design, data recovery and security are local engineering from the beginning; provisioning, hosted staging and production promotion are solely in the last epic.

## Provisional non-functional requirements

Progressively benchmark toward one billion synthetic ledger entries subject to storage and VM capacity; publish actual row counts, p95 and invariant checks. Forecast oracle uses hand-computed timelines; zero duplicate postings, unauthorized disclosures or unbalanced entries.

Record reference CPU, RAM, disk, kernel/browser/runtime versions, fixture seed, test commands and raw results. A target is not a demonstrated result. Revise thresholds via reviewed ADR with rationale, not by silently reducing benchmark size or dropping failures.

## Failure semantics

Prefer explicit unsupported, conflict, stale, denied, unknown and recoverable-error states over fabricated success. Persist evidence and preserve previously valid state. Use independent oracles and fault injection. No live regulated data or real payment/clinical action until independently authorized for precise scope.
