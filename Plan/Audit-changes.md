# Revision 2 audit changes

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Changes accepted from the technical audit

- New product direction: A commitment-first household financial operating system that models future obligations, uncertain income, consented multi-account balances and funding scenarios. An exact double-entry banking core and payment integrations remain optional regulated capabilities, gated separately.
- Early architecture, threat model and feasibility proofs; later epic IDs are not chronological.
- Concrete engineering slices with non-uniform task counts, feature-specific implementation, normal/failure scenarios and explicit handoff.
- Separate start and integration dependency graphs; actual release completion waits on all prior work.
- Operational design and rehearsals early; actual hosting, staging and production launch strictly final.
- Provisional measurable benchmark: Progressively benchmark toward one billion synthetic ledger entries subject to storage and VM capacity; publish actual row counts, p95 and invariant checks. Forecast oracle uses hand-computed timelines; zero duplicate postings, unauthorized disclosures or unbalanced entries.

## Scope and remaining planning uncertainty

This revision retains the original functional requirements, except where superseded by the accepted product direction. Original broad tasks remain integration envelopes, not parallel duplicate implementations. The release epic numbers changed because the planning repositories were not published. No existing code or completion history was migrated.

The previous audit's indicative task-count target was a decomposition estimate, not a quota. This revision contains 151 tasks, not a claim that all remaining fine-grained work is exhausted. Domain and feasibility owners may split complex tasks further after concrete contracts and benchmarks exist. No implementation, external approval, hardware qualification or publication has been performed by this revision.

## Graph corrections

No integration dependency cycles required removal.
