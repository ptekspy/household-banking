# E3-T3 · Implement reversals and corrections

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E3 · Double-entry ledger engine](../E3.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/ledger` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Reverse by linked compensating entries and preserve historical evidence.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Establish reproducible synthetic workspace](../../E1-Product-scope-and-financial-trust/E1-Task-3-Establish-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU VM runs ledger fixtures with native PostgreSQL.
- [E23-T3 · Specify temporal commitment model](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-3-Specify-temporal-commitment-model/E23-Task-3.md) — Recurring rent and uncertain utility bill produce distinct future commitments.
- [E23-T5 · Specify ledger versus forecast invariants](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-5-Specify-ledger-versus-forecast-invariants/E23-Task-5.md) — Scenario simulation changes predicted cash, not posted account balance.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E3-T2 · Implement concurrency and idempotency](../E3-Task-2-Implement-concurrency-and-idempotency/E3-Task-2.md) — Concurrent spends cannot exceed available funds under configured policy.
- [E26-T1 · Implement journal entry invariant validation](../../E26-Ledger-invariants-and-payment-integrity/E26-Task-1-Implement-journal-entry-invariant-validation/E26-Task-1.md) — Debit and credit totals match and entry is immutable after commit.
- [E26-T2 · Implement account type and chart rules](../../E26-Ledger-invariants-and-payment-integrity/E26-Task-2-Implement-account-type-and-chart-rules/E26-Task-2.md) — Customer deposit posts to correct liability and settlement asset.
- [E26-T3 · Implement reservation ledger with expiry](../../E26-Ledger-invariants-and-payment-integrity/E26-Task-3-Implement-reservation-ledger-with-expiry/E26-Task-3.md) — Two concurrent payments cannot reserve beyond available funds.
- [E26-T4 · Implement idempotency key request binding](../../E26-Ledger-invariants-and-payment-integrity/E26-Task-4-Implement-idempotency-key-request-binding/E26-Task-4.md) — Retry same intent returns existing result without extra entry.
- [E26-T5 · Implement serializable posting and retry discipline](../../E26-Ledger-invariants-and-payment-integrity/E26-Task-5-Implement-serializable-posting-and-retry-discipline/E26-Task-5.md) — Concurrent debits yield valid serializable balance and no overdraft violation.
- [E26-T6 · Implement reversal and correction chains](../../E26-Ledger-invariants-and-payment-integrity/E26-Task-6-Implement-reversal-and-correction-chains/E26-Task-6.md) — Refund creates new entries with full lineage.
- [E3-T4 · Implement ledger database constraints](../E3-Task-4-Implement-ledger-database-constraints/E3-Task-4.md) — Direct invalid posting fixture is rejected.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Reverse by linked compensating entries and preserve historical evidence. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Returned payment restores correct available balance without deleting history.

**Boundary input and expected result:** Duplicate or unauthorized reversal cannot change balance twice.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Returned payment restores correct available balance without deleting history.
- [ ] Duplicate or unauthorized reversal cannot change balance twice.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E26-T1 · Implement journal entry invariant validation](../../E26-Ledger-invariants-and-payment-integrity/E26-Task-1-Implement-journal-entry-invariant-validation/E26-Task-1.md)
- [E26-T2 · Implement account type and chart rules](../../E26-Ledger-invariants-and-payment-integrity/E26-Task-2-Implement-account-type-and-chart-rules/E26-Task-2.md)
- [E26-T3 · Implement reservation ledger with expiry](../../E26-Ledger-invariants-and-payment-integrity/E26-Task-3-Implement-reservation-ledger-with-expiry/E26-Task-3.md)
- [E26-T4 · Implement idempotency key request binding](../../E26-Ledger-invariants-and-payment-integrity/E26-Task-4-Implement-idempotency-key-request-binding/E26-Task-4.md)
- [E26-T5 · Implement serializable posting and retry discipline](../../E26-Ledger-invariants-and-payment-integrity/E26-Task-5-Implement-serializable-posting-and-retry-discipline/E26-Task-5.md)
- [E26-T6 · Implement reversal and correction chains](../../E26-Ledger-invariants-and-payment-integrity/E26-Task-6-Implement-reversal-and-correction-chains/E26-Task-6.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E4-T1 · Implement balance projections](../../E4-Ledger-queries-and-audit/E4-Task-1-Implement-balance-projections/E4-Task-1.md)
- [E6-T1 · Implement account opening and ownership](../../E6-Account-and-wallet-lifecycle/E6-Task-1-Implement-account-opening-and-ownership/E6-Task-1.md)
- [E7-T1 · Implement virtual pots and allocation ledger](../../E7-Earmarks-and-committed-balances/E7-Task-1-Implement-virtual-pots-and-allocation-ledger/E7-Task-1.md)
- [E20-T1 · Build independent ledger oracle](../../E20-Financial-correctness-and-property-tests/E20-Task-1-Build-independent-ledger-oracle/E20-Task-1.md)
- [E30-T1 · Qualify full synthetic household scenario](../../E30-Production-readiness-and-external-gates/E30-Task-1-Qualify-full-synthetic-household-scenario/E30-Task-1.md)
