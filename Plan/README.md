# Household Banking · revised enterprise implementation plan

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md) · [Dependency graph](Dependencies.json) · [Release criteria](Release-criteria.md) · [Audit changes](Audit-changes.md)

**31 epics · 151 tasks.** Priority 3 (tied). Product ambition is enterprise-scale; the 15-engineer / 12-month baseline is a planning assumption, not a validated effort estimate. No code is implemented yet.

## Reference journey

A household imports two simulated accounts, agrees recurring rent and bills, models a three-month income shock, identifies first uncovered commitment, reviews consent and contribution changes, then exercises an authorized synthetic payment through reservation, unknown outcome and reconciliation.

## Start parallel work

The following 10 tasks have no hard start dependencies. Several are independent architectural specifications and proof-of-feasibility experiments. Shared schema owners should agree fixtures before locking contracts. All start-ready items below are real separate outcomes, not artificially duplicated setup work.

- [E1-T1 · Define commitment-first financial product](E1-Product-scope-and-financial-trust/E1-Task-1-Define-commitment-first-financial-product/E1-Task-1.md)
- [E1-T2 · Define regulatory perimeter and rail boundaries](E1-Product-scope-and-financial-trust/E1-Task-2-Define-regulatory-perimeter-and-rail-boundaries/E1-Task-2.md)
- [E1-T3 · Establish reproducible synthetic workspace](E1-Product-scope-and-financial-trust/E1-Task-3-Establish-reproducible-synthetic-workspace/E1-Task-3.md)
- [E23-T1 · Define commitment-first product proposition](E23-Commitment-first-product-and-accounting-semantics/E23-Task-1-Define-commitment-first-product-proposition/E23-Task-1.md)
- [E23-T2 · Define regulatory and integration perimeter early](E23-Commitment-first-product-and-accounting-semantics/E23-Task-2-Define-regulatory-and-integration-perimeter-early/E23-Task-2.md)
- [E23-T3 · Specify temporal commitment model](E23-Commitment-first-product-and-accounting-semantics/E23-Task-3-Specify-temporal-commitment-model/E23-Task-3.md)
- [E23-T4 · Specify time and currency semantics](E23-Commitment-first-product-and-accounting-semantics/E23-Task-4-Specify-time-and-currency-semantics/E23-Task-4.md)
- [E23-T6 · Define household privacy and anti-coercion threat model](E23-Commitment-first-product-and-accounting-semantics/E23-Task-6-Define-household-privacy-and-anti-coercion-threat-model/E23-Task-6.md)
- [E23-T7 · Define payment state and unknown-outcome protocol](E23-Commitment-first-product-and-accounting-semantics/E23-Task-7-Define-payment-state-and-unknown-outcome-protocol/E23-Task-7.md)
- [E23-T8 · Define local operational architecture and failure budgets](E23-Commitment-first-product-and-accounting-semantics/E23-Task-8-Define-local-operational-architecture-and-failure-budgets/E23-Task-8.md)

Use the graph for start and completion readiness. Its hard start critical path is 13 task layers; full completion graph has 41 layers including integration and the terminal launch gate. Layers are not calendar estimates.

## Schedule and execution

[E23 · Commitment-first product and accounting semantics](E23-Commitment-first-product-and-accounting-semantics/E23.md) is an **early** architecture epic despite its later numeric identifier. Do not read epic IDs as schedule order. Early security, feasibility and operations design are required, while actual hosting/provisioning waits for the final epic.

| Month | Indicative checkpoint |
| --- | --- |
| 1 | Contracts, threat model, feasibility and independent fixtures |
| 2 | Foundational stores, identity, protocol and integration proofs |
| 3 | First end-to-end vertical slice; start domain work in parallel |
| 4 | Core semantics and error handling |
| 5 | Expanded domain and compatibility functionality |
| 6 | Local reference journey, persistence and recovery |
| 7 | Independent feature modules and interoperable interfaces |
| 8 | Collaboration/orchestration/operations and boundary coverage |
| 9 | Compatibility, migration and extension depth |
| 10 | Performance, security, failure and recovery verification |
| 11 | Complete local qualification, review, external approvals where applicable |
| 12 | Final approved staging, rollout and deployment only |

## Epic directory

| Epic | Tasks | Phase |
| --- | ---: | --- |
| [E1 · Product scope and financial trust](E1-Product-scope-and-financial-trust/E1.md) | 3 | Architecture and feasibility |
| [E2 · Money and accounting contracts](E2-Money-and-accounting-contracts/E2.md) | 4 | Local implementation and qualification |
| [E3 · Double-entry ledger engine](E3-Double-entry-ledger-engine/E3.md) | 4 | Local implementation and qualification |
| [E4 · Ledger queries and audit](E4-Ledger-queries-and-audit/E4.md) | 5 | Local implementation and qualification |
| [E5 · Identity and household membership](E5-Identity-and-household-membership/E5.md) | 4 | Local implementation and qualification |
| [E6 · Account and wallet lifecycle](E6-Account-and-wallet-lifecycle/E6.md) | 5 | Local implementation and qualification |
| [E7 · Earmarks and committed balances](E7-Earmarks-and-committed-balances/E7.md) | 4 | Local implementation and qualification |
| [E8 · Bills and obligations](E8-Bills-and-obligations/E8.md) | 4 | Local implementation and qualification |
| [E9 · Payment intent and authorization](E9-Payment-intent-and-authorization/E9.md) | 5 | Local implementation and qualification |
| [E10 · Rail adapters and incoming events](E10-Rail-adapters-and-incoming-events/E10.md) | 4 | Local implementation and qualification |
| [E11 · Reconciliation and suspense](E11-Reconciliation-and-suspense/E11.md) | 4 | Local implementation and qualification |
| [E12 · Returns disputes and complaints](E12-Returns-disputes-and-complaints/E12.md) | 4 | Local implementation and qualification |
| [E13 · Deterministic fraud and risk controls](E13-Deterministic-fraud-and-risk-controls/E13.md) | 4 | Local implementation and qualification |
| [E14 · Privacy and data access](E14-Privacy-and-data-access/E14.md) | 4 | Local implementation and qualification |
| [E15 · Authentication and authorization](E15-Authentication-and-authorization/E15.md) | 4 | Local implementation and qualification |
| [E16 · Customer applications](E16-Customer-applications/E16.md) | 4 | Local implementation and qualification |
| [E17 · Operations and finance console](E17-Operations-and-finance-console/E17.md) | 4 | Local implementation and qualification |
| [E18 · Notifications and communication](E18-Notifications-and-communication/E18.md) | 4 | Local implementation and qualification |
| [E19 · API and external interoperability](E19-API-and-external-interoperability/E19.md) | 4 | Local implementation and qualification |
| [E20 · Financial correctness and property tests](E20-Financial-correctness-and-property-tests/E20.md) | 4 | Local implementation and qualification |
| [E21 · Security and operational resilience](E21-Security-and-operational-resilience/E21.md) | 4 | Local implementation and qualification |
| [E22 · Performance and capacity](E22-Performance-and-capacity/E22.md) | 4 | Local implementation and qualification |
| [E23 · Commitment-first product and accounting semantics](E23-Commitment-first-product-and-accounting-semantics/E23.md) | 8 | Architecture and feasibility |
| [E24 · Commitment scheduling and deterministic forecasting](E24-Commitment-scheduling-and-deterministic-forecasting/E24.md) | 10 | Local implementation and qualification |
| [E25 · Consent privacy and safe household collaboration](E25-Consent-privacy-and-safe-household-collaboration/E25.md) | 6 | Local implementation and qualification |
| [E26 · Ledger invariants and payment integrity](E26-Ledger-invariants-and-payment-integrity/E26.md) | 10 | Local implementation and qualification |
| [E27 · External account connectivity and settlement](E27-External-account-connectivity-and-settlement/E27.md) | 8 | Local implementation and qualification |
| [E28 · Regulatory controls and financial operations depth](E28-Regulatory-controls-and-financial-operations-depth/E28.md) | 8 | Local implementation and qualification |
| [E29 · Financial readiness and operations qualification](E29-Financial-readiness-and-operations-qualification/E29.md) | 5 | Local implementation and qualification |
| [E30 · Production readiness and external gates](E30-Production-readiness-and-external-gates/E30.md) | 3 | Local production readiness |
| [E31 · Hosting and final deployment](E31-Hosting-and-final-deployment/E31.md) | 3 | Final hosting and deployment |

## Product constraints

TypeScript/pnpm and PostgreSQL transactional authority; CPU-only local simulation; exact minor units/decimal policy; no AI/ML; independent provider, legal and compliance review for live rails, custody or regulated access.

Forecasts are not ledger balances, reservations, payment guarantees or financial advice. Never assume missing income equals zero or guaranteed funds. Shared commitments do not imply access to private account data. No real funds/PII in tests; live scope gated.

Local qualification is [E30 · Production readiness and external gates](E30-Production-readiness-and-external-gates/E30.md); final hosting is [E31 · Hosting and final deployment](E31-Hosting-and-final-deployment/E31.md). Read [release criteria](Release-criteria.md) before making support claims.
