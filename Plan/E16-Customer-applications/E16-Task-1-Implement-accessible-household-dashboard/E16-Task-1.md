# E16-T1 · Implement accessible household dashboard

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E16 · Customer applications](../E16.md)

**Phase:** Local implementation and qualification · **Ownership:** `apps/web` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Show available, booked, reserved, upcoming and pending balances with provenance.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Establish reproducible synthetic workspace](../../E1-Product-scope-and-financial-trust/E1-Task-3-Establish-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU VM runs ledger fixtures with native PostgreSQL.
- [E23-T3 · Specify temporal commitment model](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-3-Specify-temporal-commitment-model/E23-Task-3.md) — Recurring rent and uncertain utility bill produce distinct future commitments.
- [E23-T5 · Specify ledger versus forecast invariants](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-5-Specify-ledger-versus-forecast-invariants/E23-Task-5.md) — Scenario simulation changes predicted cash, not posted account balance.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E4-T3 · Implement ledger replay and integrity verification](../../E4-Ledger-queries-and-audit/E4-Task-3-Implement-ledger-replay-and-integrity-verification/E4-Task-3.md) — Rebuilt balances match live projections after injected failure.
- [E7-T3 · Implement release and reallocation workflows](../../E7-Earmarks-and-committed-balances/E7-Task-3-Implement-release-and-reallocation-workflows/E7-Task-3.md) — Household reallocates reserve and sees reason on both statements.
- [E8-T3 · Implement reminders and settlement tracking](../../E8-Bills-and-obligations/E8-Task-3-Implement-reminders-and-settlement-tracking/E8-Task-3.md) — Paid bill closes exactly once and remaining obligations update.
- [E9-T3 · Implement outgoing payment reservation](../../E9-Payment-intent-and-authorization/E9-Task-3-Implement-outgoing-payment-reservation/E9-Task-3.md) — Concurrent outgoing payments respect committed and available funds.
- [E12-T3 · Implement complaint and resolution workflow](../../E12-Returns-disputes-and-complaints/E12-Task-3-Implement-complaint-and-resolution-workflow/E12-Task-3.md) — Resolved case produces reviewed compensation and customer record.
- [E14-T3 · Implement retention and deletion policies](../../E14-Privacy-and-data-access/E14-Task-3-Implement-retention-and-deletion-policies/E14-Task-3.md) — Fixture retention action deletes eligible data while preserving ledger evidence.
- [E15-T3 · Implement service roles and policy enforcement](../../E15-Authentication-and-authorization/E15-Task-3-Implement-service-roles-and-policy-enforcement/E15-Task-3.md) — Read-only operator cannot post or alter policy.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Show available, booked, reserved, upcoming and pending balances with provenance. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Members understand spendable money and shared obligations at a glance.

**Boundary input and expected result:** Stale/unknown balances visibly block unsafe assumptions.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Members understand spendable money and shared obligations at a glance.
- [ ] Stale/unknown balances visibly block unsafe assumptions.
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

- [E16-T2 · Implement payments and allocation journeys](../E16-Task-2-Implement-payments-and-allocation-journeys/E16-Task-2.md)
- [E16-T4 · Implement accessible forecast timeline and explanation](../E16-Task-4-Implement-accessible-forecast-timeline-and-explanation/E16-Task-4.md)
- [E30-T1 · Qualify full synthetic household scenario](../../E30-Production-readiness-and-external-gates/E30-Task-1-Qualify-full-synthetic-household-scenario/E30-Task-1.md)
