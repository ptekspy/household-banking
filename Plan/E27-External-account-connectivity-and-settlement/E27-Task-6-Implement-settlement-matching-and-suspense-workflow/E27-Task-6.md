# E27-T6 · Implement settlement matching and suspense workflow

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E27 · External account connectivity and settlement](../E27.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/connectors,packages/rails,packages/reconcile` · **Kind:** engineering slice

- [ ] Complete and verified

## Deliverable and implementation boundary

Match provider confirmation, bank statement, reservation and ledger with explicit rules and discrepancy reason.

This is a separately owned engineering slice. Keep the change bounded to the stated contract; use versioned fixtures for parallel producer/consumer work. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E27-T2 · Implement duplicate and pending transaction reconciliation](../E27-Task-2-Implement-duplicate-and-pending-transaction-reconciliation/E27-Task-2.md) — Pending card payment becomes posted once, with original lineage.
- [E27-T3 · Implement statement parsing and currency normalization](../E27-Task-3-Implement-statement-parsing-and-currency-normalization/E27-Task-3.md) — Known synthetic statement imports exact transactions and totals.
- [E27-T4 · Implement rail submission outbox](../E27-Task-4-Implement-rail-submission-outbox/E27-Task-4.md) — Crash after commit before send resumes same reference.
- [E27-T5 · Implement inbound webhook verification and replay protection](../E27-Task-5-Implement-inbound-webhook-verification-and-replay-protection/E27-Task-5.md) — Duplicate signed event yields one settlement.
- [E1-T3 · Establish reproducible synthetic workspace](../../E1-Product-scope-and-financial-trust/E1-Task-3-Establish-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU VM runs ledger fixtures with native PostgreSQL.
- [E23-T3 · Specify temporal commitment model](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-3-Specify-temporal-commitment-model/E23-Task-3.md) — Recurring rent and uncertain utility bill produce distinct future commitments.
- [E23-T5 · Specify ledger versus forecast invariants](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-5-Specify-ledger-versus-forecast-invariants/E23-Task-5.md) — Scenario simulation changes predicted cash, not posted account balance.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E2-T3 · Implement versioned financial event schemas](../../E2-Money-and-accounting-contracts/E2-Task-3-Implement-versioned-financial-event-schemas/E2-Task-3.md) — Events round-trip across storage, API and test oracle.
- [E10-T1 · Define provider-independent rail interface](../../E10-Rail-adapters-and-incoming-events/E10-Task-1-Define-provider-independent-rail-interface/E10-Task-1.md) — Synthetic provider covers success, pending, duplicate and failure.
- [E23-T2 · Define regulatory and integration perimeter early](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-2-Define-regulatory-and-integration-perimeter-early/E23-Task-2.md) — Each feature has owner, data flow and activation gate.
- [E23-T4 · Specify time and currency semantics](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-4-Specify-time-and-currency-semantics/E23-Task-4.md) — Monthly due date at month-end and leap day recurs predictably.
- [E23-T6 · Define household privacy and anti-coercion threat model](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-6-Define-household-privacy-and-anti-coercion-threat-model/E23-Task-6.md) — Private individual account stays invisible to household while shared contribution is visible.
- [E23-T7 · Define payment state and unknown-outcome protocol](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-7-Define-payment-state-and-unknown-outcome-protocol/E23-Task-7.md) — Lost acknowledgement leaves payment pending reconciliation without second send.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Match provider confirmation, bank statement, reservation and ledger with explicit rules and discrepancy reason. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Settled transaction matches all four references.

**Boundary input and expected result:** Unknown settlement enters suspense case without fabricated account posting.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Settled transaction matches all four references.
- [ ] Unknown settlement enters suspense case without fabricated account posting.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- None.

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E11-T3 · Implement reconciliation operations](../../E11-Reconciliation-and-suspense/E11-Task-3-Implement-reconciliation-operations/E11-Task-3.md)
- [E27-T7 · Implement return and chargeback accounting](../E27-Task-7-Implement-return-and-chargeback-accounting/E27-Task-7.md)
- [E27-T8 · Implement external service outage recovery](../E27-Task-8-Implement-external-service-outage-recovery/E27-Task-8.md)
- [E30-T1 · Qualify full synthetic household scenario](../../E30-Production-readiness-and-external-gates/E30-Task-1-Qualify-full-synthetic-household-scenario/E30-Task-1.md)
