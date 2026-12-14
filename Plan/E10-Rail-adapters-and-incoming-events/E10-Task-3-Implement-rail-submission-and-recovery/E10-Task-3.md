# E10-T3 · Implement rail submission and recovery

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E10 · Rail adapters and incoming events](../E10.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/rails` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Persist outbox, submit with provider key, reconcile uncertain outcomes by status lookup.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Establish reproducible synthetic workspace](../../E1-Product-scope-and-financial-trust/E1-Task-3-Establish-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU VM runs ledger fixtures with native PostgreSQL.
- [E23-T3 · Specify temporal commitment model](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-3-Specify-temporal-commitment-model/E23-Task-3.md) — Recurring rent and uncertain utility bill produce distinct future commitments.
- [E23-T5 · Specify ledger versus forecast invariants](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-5-Specify-ledger-versus-forecast-invariants/E23-Task-5.md) — Scenario simulation changes predicted cash, not posted account balance.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E10-T2 · Implement inbound payment processing](../E10-Task-2-Implement-inbound-payment-processing/E10-Task-2.md) — Incoming salary posts once and triggers allowed allocation.
- [E27-T1 · Implement consented read-only account adapter contract](../../E27-External-account-connectivity-and-settlement/E27-Task-1-Implement-consented-read-only-account-adapter-contract/E27-Task-1.md) — Two banks import into separate namespaces and preserve source provenance.
- [E27-T4 · Implement rail submission outbox](../../E27-External-account-connectivity-and-settlement/E27-Task-4-Implement-rail-submission-outbox/E27-Task-4.md) — Crash after commit before send resumes same reference.
- [E27-T5 · Implement inbound webhook verification and replay protection](../../E27-External-account-connectivity-and-settlement/E27-Task-5-Implement-inbound-webhook-verification-and-replay-protection/E27-Task-5.md) — Duplicate signed event yields one settlement.
- [E27-T8 · Implement external service outage recovery](../../E27-External-account-connectivity-and-settlement/E27-Task-8-Implement-external-service-outage-recovery/E27-Task-8.md) — Provider outage shows stale accounts and queued eligible requests.
- [E10-T4 · Implement provider capability and error taxonomy](../E10-Task-4-Implement-provider-capability-and-error-taxonomy/E10-Task-4.md) — Simulator reports supported operations and structured transient error.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Persist outbox, submit with provider key, reconcile uncertain outcomes by status lookup. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Crash between submission and response recovers without duplicate payment.

**Boundary input and expected result:** Provider outage queues or blocks requests explicitly.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Crash between submission and response recovers without duplicate payment.
- [ ] Provider outage queues or blocks requests explicitly.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E27-T1 · Implement consented read-only account adapter contract](../../E27-External-account-connectivity-and-settlement/E27-Task-1-Implement-consented-read-only-account-adapter-contract/E27-Task-1.md)
- [E27-T4 · Implement rail submission outbox](../../E27-External-account-connectivity-and-settlement/E27-Task-4-Implement-rail-submission-outbox/E27-Task-4.md)
- [E27-T5 · Implement inbound webhook verification and replay protection](../../E27-External-account-connectivity-and-settlement/E27-Task-5-Implement-inbound-webhook-verification-and-replay-protection/E27-Task-5.md)
- [E27-T8 · Implement external service outage recovery](../../E27-External-account-connectivity-and-settlement/E27-Task-8-Implement-external-service-outage-recovery/E27-Task-8.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E11-T1 · Implement statement ingestion](../../E11-Reconciliation-and-suspense/E11-Task-1-Implement-statement-ingestion/E11-Task-1.md)
- [E13-T1 · Implement configurable transaction rules](../../E13-Deterministic-fraud-and-risk-controls/E13-Task-1-Implement-configurable-transaction-rules/E13-Task-1.md)
- [E19-T1 · Implement versioned public API](../../E19-API-and-external-interoperability/E19-Task-1-Implement-versioned-public-API/E19-Task-1.md)
- [E20-T1 · Build independent ledger oracle](../../E20-Financial-correctness-and-property-tests/E20-Task-1-Build-independent-ledger-oracle/E20-Task-1.md)
- [E30-T1 · Qualify full synthetic household scenario](../../E30-Production-readiness-and-external-gates/E30-Task-1-Qualify-full-synthetic-household-scenario/E30-Task-1.md)
