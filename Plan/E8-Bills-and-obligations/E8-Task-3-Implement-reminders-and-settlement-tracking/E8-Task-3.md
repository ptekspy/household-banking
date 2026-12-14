# E8-T3 · Implement reminders and settlement tracking

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E8 · Bills and obligations](../E8.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/obligations` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Link obligations to payment intent and reconciled posting with notification rules.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Establish reproducible synthetic workspace](../../E1-Product-scope-and-financial-trust/E1-Task-3-Establish-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU VM runs ledger fixtures with native PostgreSQL.
- [E23-T3 · Specify temporal commitment model](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-3-Specify-temporal-commitment-model/E23-Task-3.md) — Recurring rent and uncertain utility bill produce distinct future commitments.
- [E23-T5 · Specify ledger versus forecast invariants](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-5-Specify-ledger-versus-forecast-invariants/E23-Task-5.md) — Scenario simulation changes predicted cash, not posted account balance.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E8-T2 · Implement shared contribution calculation](../E8-Task-2-Implement-shared-contribution-calculation/E8-Task-2.md) — Two members split bills and totals equal actual obligation.
- [E24-T1 · Implement recurrence expansion](../../E24-Commitment-scheduling-and-deterministic-forecasting/E24-Task-1-Implement-recurrence-expansion/E24-Task-1.md) — 31 January monthly obligation expands to approved February date and March date.
- [E24-T2 · Implement expected income and uncertainty](../../E24-Commitment-scheduling-and-deterministic-forecasting/E24-Task-2-Implement-expected-income-and-uncertainty/E24-Task-2.md) — Delayed salary scenario shifts cash inflow and identifies uncovered bill.
- [E24-T3 · Implement commitment revision and lifecycle](../../E24-Commitment-scheduling-and-deterministic-forecasting/E24-Task-3-Implement-commitment-revision-and-lifecycle/E24-Task-3.md) — Changing future rent preserves old forecast snapshots and affects future periods only.
- [E24-T5 · Implement time-ordered cash-flow solver](../../E24-Commitment-scheduling-and-deterministic-forecasting/E24-Task-5-Implement-time-ordered-cash-flow-solver/E24-Task-5.md) — Cash path flags first shortfall on 7th and recovery on 15th.
- [E24-T6 · Implement deterministic scenario engine](../../E24-Commitment-scheduling-and-deterministic-forecasting/E24-Task-6-Implement-deterministic-scenario-engine/E24-Task-6.md) — Three-month income interruption shows which bills become underfunded first.
- [E24-T8 · Implement shared contribution formula](../../E24-Commitment-scheduling-and-deterministic-forecasting/E24-Task-8-Implement-shared-contribution-formula/E24-Task-8.md) — Three contributions sum to exact rent amount in minor units.
- [E24-T9 · Implement rolling forecast snapshot and comparison](../../E24-Commitment-scheduling-and-deterministic-forecasting/E24-Task-9-Implement-rolling-forecast-snapshot-and-comparison/E24-Task-9.md) — User sees why last week's forecast differs from today.
- [E24-T10 · Implement affordability explanation](../../E24-Commitment-scheduling-and-deterministic-forecasting/E24-Task-10-Implement-affordability-explanation/E24-Task-10.md) — New £30 monthly commitment produces dated impact and affected bill list.
- [E8-T4 · Implement obligation due window and status UI](../E8-Task-4-Implement-obligation-due-window-and-status-UI/E8-Task-4.md) — Upcoming shortfall displayed before due date with assumptions.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Link obligations to payment intent and reconciled posting with notification rules. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Paid bill closes exactly once and remaining obligations update.

**Boundary input and expected result:** Failed or returned payment reopens obligation with clear status.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Paid bill closes exactly once and remaining obligations update.
- [ ] Failed or returned payment reopens obligation with clear status.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E24-T1 · Implement recurrence expansion](../../E24-Commitment-scheduling-and-deterministic-forecasting/E24-Task-1-Implement-recurrence-expansion/E24-Task-1.md)
- [E24-T2 · Implement expected income and uncertainty](../../E24-Commitment-scheduling-and-deterministic-forecasting/E24-Task-2-Implement-expected-income-and-uncertainty/E24-Task-2.md)
- [E24-T3 · Implement commitment revision and lifecycle](../../E24-Commitment-scheduling-and-deterministic-forecasting/E24-Task-3-Implement-commitment-revision-and-lifecycle/E24-Task-3.md)
- [E24-T5 · Implement time-ordered cash-flow solver](../../E24-Commitment-scheduling-and-deterministic-forecasting/E24-Task-5-Implement-time-ordered-cash-flow-solver/E24-Task-5.md)
- [E24-T6 · Implement deterministic scenario engine](../../E24-Commitment-scheduling-and-deterministic-forecasting/E24-Task-6-Implement-deterministic-scenario-engine/E24-Task-6.md)
- [E24-T8 · Implement shared contribution formula](../../E24-Commitment-scheduling-and-deterministic-forecasting/E24-Task-8-Implement-shared-contribution-formula/E24-Task-8.md)
- [E24-T9 · Implement rolling forecast snapshot and comparison](../../E24-Commitment-scheduling-and-deterministic-forecasting/E24-Task-9-Implement-rolling-forecast-snapshot-and-comparison/E24-Task-9.md)
- [E24-T10 · Implement affordability explanation](../../E24-Commitment-scheduling-and-deterministic-forecasting/E24-Task-10-Implement-affordability-explanation/E24-Task-10.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E12-T1 · Implement payment return flow](../../E12-Returns-disputes-and-complaints/E12-Task-1-Implement-payment-return-flow/E12-Task-1.md)
- [E16-T1 · Implement accessible household dashboard](../../E16-Customer-applications/E16-Task-1-Implement-accessible-household-dashboard/E16-Task-1.md)
- [E30-T1 · Qualify full synthetic household scenario](../../E30-Production-readiness-and-external-gates/E30-Task-1-Qualify-full-synthetic-household-scenario/E30-Task-1.md)
