# E24-T5 · Implement time-ordered cash-flow solver

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E24 · Commitment scheduling and deterministic forecasting](../E24.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/commitments,packages/forecast` · **Kind:** engineering slice

- [ ] Complete and verified

## Deliverable and implementation boundary

Sort same-day events using documented conservative order; evaluate balance and shortfall by obligation and funding pool.

This is a separately owned engineering slice. Keep the change bounded to the stated contract; use versioned fixtures for parallel producer/consumer work. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E24-T1 · Implement recurrence expansion](../E24-Task-1-Implement-recurrence-expansion/E24-Task-1.md) — 31 January monthly obligation expands to approved February date and March date.
- [E24-T2 · Implement expected income and uncertainty](../E24-Task-2-Implement-expected-income-and-uncertainty/E24-Task-2.md) — Delayed salary scenario shifts cash inflow and identifies uncovered bill.
- [E24-T3 · Implement commitment revision and lifecycle](../E24-Task-3-Implement-commitment-revision-and-lifecycle/E24-Task-3.md) — Changing future rent preserves old forecast snapshots and affects future periods only.
- [E24-T4 · Implement multi-account available funds projection](../E24-Task-4-Implement-multi-account-available-funds-projection/E24-Task-4.md) — Two accounts contribute only authorized available balances without double counting.
- [E1-T3 · Establish reproducible synthetic workspace](../../E1-Product-scope-and-financial-trust/E1-Task-3-Establish-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU VM runs ledger fixtures with native PostgreSQL.
- [E23-T3 · Specify temporal commitment model](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-3-Specify-temporal-commitment-model/E23-Task-3.md) — Recurring rent and uncertain utility bill produce distinct future commitments.
- [E23-T5 · Specify ledger versus forecast invariants](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-5-Specify-ledger-versus-forecast-invariants/E23-Task-5.md) — Scenario simulation changes predicted cash, not posted account balance.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E2-T1 · Implement exact monetary value types](../../E2-Money-and-accounting-contracts/E2-Task-1-Implement-exact-monetary-value-types/E2-Task-1.md) — GBP and multi-currency fixtures preserve exact values.
- [E23-T2 · Define regulatory and integration perimeter early](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-2-Define-regulatory-and-integration-perimeter-early/E23-Task-2.md) — Each feature has owner, data flow and activation gate.
- [E23-T4 · Specify time and currency semantics](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-4-Specify-time-and-currency-semantics/E23-Task-4.md) — Monthly due date at month-end and leap day recurs predictably.
- [E23-T6 · Define household privacy and anti-coercion threat model](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-6-Define-household-privacy-and-anti-coercion-threat-model/E23-Task-6.md) — Private individual account stays invisible to household while shared contribution is visible.
- [E23-T7 · Define payment state and unknown-outcome protocol](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-7-Define-payment-state-and-unknown-outcome-protocol/E23-Task-7.md) — Lost acknowledgement leaves payment pending reconciliation without second send.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Sort same-day events using documented conservative order; evaluate balance and shortfall by obligation and funding pool. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Cash path flags first shortfall on 7th and recovery on 15th.

**Boundary input and expected result:** Negative balance is surfaced; solver never silently drops obligations.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Cash path flags first shortfall on 7th and recovery on 15th.
- [ ] Negative balance is surfaced; solver never silently drops obligations.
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

- [E8-T3 · Implement reminders and settlement tracking](../../E8-Bills-and-obligations/E8-Task-3-Implement-reminders-and-settlement-tracking/E8-Task-3.md)
- [E24-T6 · Implement deterministic scenario engine](../E24-Task-6-Implement-deterministic-scenario-engine/E24-Task-6.md)
- [E24-T7 · Implement obligation priority and funding policy](../E24-Task-7-Implement-obligation-priority-and-funding-policy/E24-Task-7.md)
- [E24-T9 · Implement rolling forecast snapshot and comparison](../E24-Task-9-Implement-rolling-forecast-snapshot-and-comparison/E24-Task-9.md)
- [E24-T10 · Implement affordability explanation](../E24-Task-10-Implement-affordability-explanation/E24-Task-10.md)
- [E30-T1 · Qualify full synthetic household scenario](../../E30-Production-readiness-and-external-gates/E30-Task-1-Qualify-full-synthetic-household-scenario/E30-Task-1.md)
