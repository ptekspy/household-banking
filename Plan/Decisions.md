# Decision register

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Accepted product direction

A commitment-first household financial operating system that models future obligations, uncertain income, consented multi-account balances and funding scenarios. An exact double-entry banking core and payment integrations remain optional regulated capabilities, gated separately.

Forecasts are not ledger balances, reservations, payment guarantees or financial advice. Never assume missing income equals zero or guaranteed funds. Shared commitments do not imply access to private account data. No real funds/PII in tests; live scope gated.

These constraints supersede the previous plan where it conflicts. Engineering implementation choices remain proposals until reviewed. The new early contract epic [E23 · Commitment-first product and accounting semantics](E23-Commitment-first-product-and-accounting-semantics/E23.md) owns feasibility and formal interfaces.

## D1 · Product and regulatory perimeter

**Open for engineering verification.** Obtain independent review separating synthetic budgeting and regulated financial capabilities.

Owner: [E1-T1 · Define commitment-first financial product](E1-Product-scope-and-financial-trust/E1-Task-1-Define-commitment-first-financial-product/E1-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D2 · Accounting model

**Open for engineering verification.** Agree currency precision, accounting conventions, posting and reservation invariants.

Owner: [E2-T1 · Implement exact monetary value types](E2-Money-and-accounting-contracts/E2-Task-1-Implement-exact-monetary-value-types/E2-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D3 · Authorization and joint finances

**Open for engineering verification.** Agree privacy, member permissions and payment approval rules.

Owner: [E5-T1 · Implement account enrollment and synthetic identity](E5-Identity-and-household-membership/E5-Task-1-Implement-account-enrollment-and-synthetic-identity/E5-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D4 · Rail and settlement contracts

**Open for engineering verification.** Choose approved integration boundaries and unknown-payment handling.

Owner: [E10-T1 · Define provider-independent rail interface](E10-Rail-adapters-and-incoming-events/E10-Task-1-Define-provider-independent-rail-interface/E10-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D5 · Live scope and approval

**Open for engineering verification.** Obtain actual partner, legal/compliance and operational approval before handling real funds.

Owner: [E30-T1 · Qualify full synthetic household scenario](E30-Production-readiness-and-external-gates/E30-Task-1-Qualify-full-synthetic-household-scenario/E30-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.

## Cross-cutting open decisions

- Reference VM capabilities and benchmark hardware; capture actual evidence before claiming support.
- Shared contract versioning, schema migrations and data retention/recovery targets; decide early with domain owners.
- Final production provider and hosting region; defer procurement and provisioning until the terminal deployment epic.
- For regulated projects, qualified independent approval of scope, interfaces, safety, privacy and operational responsibilities; never substitute agent judgement for required approval.
