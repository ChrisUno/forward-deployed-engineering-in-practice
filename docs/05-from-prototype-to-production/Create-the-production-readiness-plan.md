# Create the Production Readiness Plan

## Goal
Make prototype shortcuts and release blockers visible, with evidence, owners and go/no-go consequences, never treating planned controls as verified.

## Steps taken
1. Built a prototype debt register from the starter and added further shortcuts, each with replacement, owner and verification.
2. Wrote a readiness table covering identity, ACLs, injection, source approval, ingestion/replay, freshness, eval gates, observability/privacy, recovery and ownership.
3. Linked the eval gates row to docs/eval-plan.md instead of restating thresholds, and referred to debt shortcuts by name.
4. Completed the four-stage release table with entry conditions, exit evidence, approvers and rollbacks covering model, prompt, index and cache.

## Commands
    git add docs/production-readiness-plan.md docs/05-from-prototype-to-production/create-the-production-readiness-plan.md
    git commit -m "05-from-prototype-to-production: add production readiness plan"
    git push

## Results
- [Production readiness plan](../production-readiness-plan.md)
- Debt register: 8 shortcuts, all blocking the pilot, all Not verified.
- Readiness table: 13 rows; none Verified yet.
- Staged release: 4 stages with approvers and rollbacks.

## Observations
The most expensive "not verified" row is **Recovery**. It needs an approved RTO/RPO, a real restore from backup, source replay and a reconciliation report showing no approved input was lost. That involves the platform owner, a separate environment and time. A backup existing proves nothing until a restore is rehearsed.