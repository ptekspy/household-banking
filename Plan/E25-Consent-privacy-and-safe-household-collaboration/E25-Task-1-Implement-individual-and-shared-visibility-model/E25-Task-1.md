# E25-T1 · Implement individual and shared visibility model

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E25 · Consent privacy and safe household collaboration](../E25.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/policy,apps/customer` · **Kind:** engineering slice

- [ ] Complete and verified

## Deliverable and implementation boundary

Represent per-field permissions for balances, contribution, income and transactions; separate access from ownership.

This is a separately owned engineering slice. Keep the change bounded to the stated contract; use versioned fixtures for parallel producer/consumer work. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Establish reproducible synthetic workspace](../../E1-Product-scope-and-financial-trust/E1-Task-3-Establish-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU VM runs ledger fixtures with native PostgreSQL.
- [E23-T3 · Specify temporal commitment model](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-3-Specify-temporal-commitment-model/E23-Task-3.md) — Recurring rent and uncertain utility bill produce distinct future commitments.
- [E23-T5 · Specify ledger versus forecast invariants](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-5-Specify-ledger-versus-forecast-invariants/E23-Task-5.md) — Scenario simulation changes predicted cash, not posted account balance.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E5-T2 · Implement household roles and invitation](../../E5-Identity-and-household-membership/E5-Task-2-Implement-household-roles-and-invitation/E5-Task-2.md) — Partner sees only explicitly shared obligations and funds.
- [E23-T2 · Define regulatory and integration perimeter early](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-2-Define-regulatory-and-integration-perimeter-early/E23-Task-2.md) — Each feature has owner, data flow and activation gate.
- [E23-T4 · Specify time and currency semantics](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-4-Specify-time-and-currency-semantics/E23-Task-4.md) — Monthly due date at month-end and leap day recurs predictably.
- [E23-T6 · Define household privacy and anti-coercion threat model](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-6-Define-household-privacy-and-anti-coercion-threat-model/E23-Task-6.md) — Private individual account stays invisible to household while shared contribution is visible.
- [E23-T7 · Define payment state and unknown-outcome protocol](../../E23-Commitment-first-product-and-accounting-semantics/E23-Task-7-Define-payment-state-and-unknown-outcome-protocol/E23-Task-7.md) — Lost acknowledgement leaves payment pending reconciliation without second send.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Represent per-field permissions for balances, contribution, income and transactions; separate access from ownership. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Member sees shared rent payment status but not partner's private purchases.

**Boundary input and expected result:** Revoked permission blocks API and cached projection access.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Member sees shared rent payment status but not partner's private purchases.
- [ ] Revoked permission blocks API and cached projection access.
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

- [E5-T3 · Implement identity verification integration contract](../../E5-Identity-and-household-membership/E5-Task-3-Implement-identity-verification-integration-contract/E5-Task-3.md)
- [E14-T3 · Implement retention and deletion policies](../../E14-Privacy-and-data-access/E14-Task-3-Implement-retention-and-deletion-policies/E14-Task-3.md)
- [E25-T2 · Implement scoped consent grant and revocation](../E25-Task-2-Implement-scoped-consent-grant-and-revocation/E25-Task-2.md)
- [E25-T3 · Implement joint commitment approval](../E25-Task-3-Implement-joint-commitment-approval/E25-Task-3.md)
- [E25-T4 · Implement safe leave and household separation](../E25-Task-4-Implement-safe-leave-and-household-separation/E25-Task-4.md)
- [E25-T5 · Implement privacy-preserving notification delivery](../E25-Task-5-Implement-privacy-preserving-notification-delivery/E25-Task-5.md)
- [E25-T6 · Implement abuse reporting and safe access recovery](../E25-Task-6-Implement-abuse-reporting-and-safe-access-recovery/E25-Task-6.md)
- [E30-T1 · Qualify full synthetic household scenario](../../E30-Production-readiness-and-external-gates/E30-Task-1-Qualify-full-synthetic-household-scenario/E30-Task-1.md)
