# Household Banking

A commitment-first household financial operating system that models future obligations, uncertain income, consented multi-account balances and funding scenarios. An exact double-entry banking core and payment integrations remain optional regulated capabilities, gated separately.

**Status:** Planning only · **Priority:** 3 (tied) · **Licence:** Apache-2.0

## Product target

A household imports two simulated accounts, agrees recurring rent and bills, models a three-month income shock, identifies first uncovered commitment, reviews consent and contribution changes, then exercises an authorized synthetic payment through reservation, unknown outcome and reconciliation.

## Technical constraints

TypeScript/pnpm and PostgreSQL transactional authority; CPU-only local simulation; exact minor units/decimal policy; no AI/ML; independent provider, legal and compliance review for live rails, custody or regulated access.

Forecasts are not ledger balances, reservations, payment guarantees or financial advice. Never assume missing income equals zero or guaranteed funds. Shared commitments do not imply access to private account data. No real funds/PII in tests; live scope gated.

## Start here

- [Plan and parallel starting tasks](Plan/README.md)
- [Architecture and product contract](Plan/Architecture.md)
- [All 151 tasks](Plan/Tasks.md)
- [Contributor/agent workflow](Plan/Working-on-a-task.md)
- [Decision register](Plan/Decisions.md)
- [Release gates](Plan/Release-criteria.md)
- [Audit changes](Plan/Audit-changes.md)
- [Dependency graph](Plan/Dependencies.json)

The 31-epic plan is locally verifiable first, with hosting and deployment last. No features are implemented or verified yet. All code and future contributions are subject to the [licence](LICENSE) and [security policy](SECURITY.md).
