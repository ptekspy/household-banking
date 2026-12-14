# E30-T1 · Qualify full synthetic household scenario

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E30 · Production readiness and external gates](../E30.md)

**Phase:** Local production readiness · **Ownership:** `release,compliance` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Run clean setup, joint budget, allocations, payment, return, dispute and restore.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

All implementation and qualification tasks in the preceding epics must be complete. The [dependency graph](../../Dependencies.json) enumerates every prerequisite.

- [E1 · Product scope and financial trust](../../E1-Product-scope-and-financial-trust/E1.md)
- [E2 · Money and accounting contracts](../../E2-Money-and-accounting-contracts/E2.md)
- [E3 · Double-entry ledger engine](../../E3-Double-entry-ledger-engine/E3.md)
- [E4 · Ledger queries and audit](../../E4-Ledger-queries-and-audit/E4.md)
- [E5 · Identity and household membership](../../E5-Identity-and-household-membership/E5.md)
- [E6 · Account and wallet lifecycle](../../E6-Account-and-wallet-lifecycle/E6.md)
- [E7 · Earmarks and committed balances](../../E7-Earmarks-and-committed-balances/E7.md)
- [E8 · Bills and obligations](../../E8-Bills-and-obligations/E8.md)
- [E9 · Payment intent and authorization](../../E9-Payment-intent-and-authorization/E9.md)
- [E10 · Rail adapters and incoming events](../../E10-Rail-adapters-and-incoming-events/E10.md)
- [E11 · Reconciliation and suspense](../../E11-Reconciliation-and-suspense/E11.md)
- [E12 · Returns disputes and complaints](../../E12-Returns-disputes-and-complaints/E12.md)
- [E13 · Deterministic fraud and risk controls](../../E13-Deterministic-fraud-and-risk-controls/E13.md)
- [E14 · Privacy and data access](../../E14-Privacy-and-data-access/E14.md)
- [E15 · Authentication and authorization](../../E15-Authentication-and-authorization/E15.md)
- [E16 · Customer applications](../../E16-Customer-applications/E16.md)
- [E17 · Operations and finance console](../../E17-Operations-and-finance-console/E17.md)
- [E18 · Notifications and communication](../../E18-Notifications-and-communication/E18.md)
- [E19 · API and external interoperability](../../E19-API-and-external-interoperability/E19.md)
- [E20 · Financial correctness and property tests](../../E20-Financial-correctness-and-property-tests/E20.md)
- [E21 · Security and operational resilience](../../E21-Security-and-operational-resilience/E21.md)
- [E22 · Performance and capacity](../../E22-Performance-and-capacity/E22.md)
- [E23 · Commitment-first product and accounting semantics](../../E23-Commitment-first-product-and-accounting-semantics/E23.md)
- [E24 · Commitment scheduling and deterministic forecasting](../../E24-Commitment-scheduling-and-deterministic-forecasting/E24.md)
- [E25 · Consent privacy and safe household collaboration](../../E25-Consent-privacy-and-safe-household-collaboration/E25.md)
- [E26 · Ledger invariants and payment integrity](../../E26-Ledger-invariants-and-payment-integrity/E26.md)
- [E27 · External account connectivity and settlement](../../E27-External-account-connectivity-and-settlement/E27.md)
- [E28 · Regulatory controls and financial operations depth](../../E28-Regulatory-controls-and-financial-operations-depth/E28.md)
- [E29 · Financial readiness and operations qualification](../../E29-Financial-readiness-and-operations-qualification/E29.md)

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- None.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Run clean setup, joint budget, allocations, payment, return, dispute and restore. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Independent tester verifies exact journal and role outcomes.

**Boundary input and expected result:** Missing provider or compliance proof cannot be counted as real-money readiness.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Independent tester verifies exact journal and role outcomes.
- [ ] Missing provider or compliance proof cannot be counted as real-money readiness.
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

- [E30-T2 · Complete independent compliance and operational gate](../E30-Task-2-Complete-independent-compliance-and-operational-gate/E30-Task-2.md)
