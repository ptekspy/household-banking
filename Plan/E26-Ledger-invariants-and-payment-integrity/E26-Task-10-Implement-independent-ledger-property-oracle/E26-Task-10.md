# E26-T10 · Implement independent ledger property oracle

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E26 · Ledger invariants and payment integrity](../E26.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/ledger,tests/ledger` · **Kind:** engineering slice

- [ ] Complete and verified

## Deliverable and implementation boundary

Generate deterministic operation histories including concurrent events; compare SQL state with pure reference model.

This is a separately owned engineering slice. Keep the change bounded to the stated contract; use versioned fixtures for parallel producer/consumer work. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E26-T1 · Implement journal entry invariant validation](../E26-Task-1-Implement-journal-entry-invariant-validation/E26-Task-1.md) — Debit and credit totals match and entry is immutable after commit.
- [E26-T3 · Implement reservation ledger with expiry](../E26-Task-3-Implement-reservation-ledger-with-expiry/E26-Task-3.md) — Two concurrent payments cannot reserve beyond available funds.
- [E26-T5 · Implement serializable posting and retry discipline](../E26-Task-5-Implement-serializable-posting-and-retry-discipline/E26-Task-5.md) — Concurrent debits yield valid serializable balance and no overdraft violation.
- [E26-T6 · Implement reversal and correction chains](../E26-Task-6-Implement-reversal-and-correction-chains/E26-Task-6.md) — Refund creates new entries with full lineage.
- [E26-T8 · Implement payment reservation-to-settlement mapping](../E26-Task-8-Implement-payment-reservation-to-settlement-mapping/E26-Task-8.md) — Settled payment consumes hold and posts exactly once.
- [E1-T3 · Establish reproducible synthetic workspace](../../E1-Product-scope-and-financial-trust/E1-Task-3-Establish-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU VM runs ledger fixtures with native PostgreSQL.
- [E23-T3 · Specify temporal commitment model](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-3-Specify-temporal-commitment-model/E23-Task-3.md) — Recurring rent and uncertain utility bill produce distinct future commitments.
- [E23-T5 · Specify ledger versus forecast invariants](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-5-Specify-ledger-versus-forecast-invariants/E23-Task-5.md) — Scenario simulation changes predicted cash, not posted account balance.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E2-T1 · Implement exact monetary value types](../../E2-Money-and-accounting-contracts/E2-Task-1-Implement-exact-monetary-value-types/E2-Task-1.md) — GBP and multi-currency fixtures preserve exact values.
- [E2-T2 · Model account and posting invariants](../../E2-Money-and-accounting-contracts/E2-Task-2-Model-account-and-posting-invariants/E2-Task-2.md) — Balanced journal examples calculate expected balances independently.
- [E23-T2 · Define regulatory and integration perimeter early](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-2-Define-regulatory-and-integration-perimeter-early/E23-Task-2.md) — Each feature has owner, data flow and activation gate.
- [E23-T4 · Specify time and currency semantics](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-4-Specify-time-and-currency-semantics/E23-Task-4.md) — Monthly due date at month-end and leap day recurs predictably.
- [E23-T6 · Define household privacy and anti-coercion threat model](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-6-Define-household-privacy-and-anti-coercion-threat-model/E23-Task-6.md) — Private individual account stays invisible to household while shared contribution is visible.
- [E23-T7 · Define payment state and unknown-outcome protocol](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-7-Define-payment-state-and-unknown-outcome-protocol/E23-Task-7.md) — Lost acknowledgement leaves payment pending reconciliation without second send.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Generate deterministic operation histories including concurrent events; compare SQL state with pure reference model. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Millions of synthetic operations preserve all invariants.

**Boundary input and expected result:** Inject one invalid posting and verify oracle fails.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Millions of synthetic operations preserve all invariants.
- [ ] Inject one invalid posting and verify oracle fails.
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

- [E4-T3 · Implement ledger replay and integrity verification](../../E4-Ledger-queries-and-audit/E4-Task-3-Implement-ledger-replay-and-integrity-verification/E4-Task-3.md)
- [E20-T3 · Test time currency and rounding boundaries](../../E20-Financial-correctness-and-property-tests/E20-Task-3-Test-time-currency-and-rounding-boundaries/E20-Task-3.md)
- [E30-T1 · Qualify full synthetic household scenario](../../E30-Production-readiness-and-external-gates/E30-Task-1-Qualify-full-synthetic-household-scenario/E30-Task-1.md)
