# Record the Architecture Decision

## Goal
Record a constrained design choice for the first policy pilot and test it through a citation-cache leak tabletop.

## Steps taken
1. Wrote ADR 0001 comparing PostgreSQL/pgvector, managed search and non-generative search, each with one advantage and one drawback tied to a Halyard constraint.
2. Rewrote revisit triggers so each is observable.
3. Added the citation cache leak tabletop to the readiness plan, ending in no-go with containment, rollback, cache invalidation, owner and re-test.
4. Found that no existing row would have caught the leak; added a debt row and a readiness row, and updated the ADR Consequences and Revisit triggers.

## Commands
    git add docs/adr/0001-permission-aware-policy-pilot.md docs/production-readiness-plan.md docs/05-from-prototype-to-production/record-the-architecture-decision.md
    git commit -m "05-from-prototype-to-production: add ADR 0001 and citation cache tabletop"
    git push
    git tag module-05
    git push origin module-05

## Results
- [ADR 0001: Permission-aware policy pilot](../adr/0001-permission-aware-policy-pilot.md)
- [Tabletop: citation cache leak](../production-readiness-plan.md#tabletop-citation-cache-leak)
- Decision: Proposed, approval pending. Tabletop outcome: no-go.

## Observations
A reader in a year will most likely ask: "Now that hosted transfer may be approved and volume has grown, why are we still running our own pgvector instead of managed search?" The Revisit triggers exist to answer that.