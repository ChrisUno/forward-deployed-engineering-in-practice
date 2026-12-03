# 0001: Permission-aware policy pilot
Status: Proposed; approval pending

## Context
Approved ops guidance must be retrievable without legal disclosure.
Production identity and operating ownership remain release blockers.
Constraints: (1) permission boundary — legal content must never reach unauthorised users; (2) the ruling on hosted transfer in HF-INT-01 Q5 — confidential source text may not leave the approved environment without egress, retention and contract review; (3) local-first inference with limited throughput; (4) no named operating owner yet.

## Options
**A. PostgreSQL/pgvector (local)**
- Advantage: the permission filter sits in the same SQL WHERE clause as the search, giving one chokepoint (`searchChunks`) that meets the permission boundary constraint.
- Drawback: we operate it ourselves, so backup, restore rehearsal and scaling fall on an owner who is not yet named (ownership constraint).

**B. External managed search service**
- Advantage: provider handles scaling and availability, easing the local throughput constraint.
- Drawback: indexing sends confidential text off-site, which conflicts with the hosted-transfer ruling in HF-INT-01 Q5 until contract and retention review completes; permission filtering also becomes a second system to keep in sync.

**C. Non-generative source search (no model writing answers)**
- Advantage: no generated text means no hallucination or prompt-injection path, and it needs little local inference capacity.
- Drawback: it does not meet the need for grounded answers to ops questions, and still needs the same ACL chokepoint, so the permission work is not avoided.

## Decision
Recommend the local PostgreSQL-first slice (A) for the lab and pilot, with C kept as the degraded fallback.
Production promotion requires identity and source-owner approval.
Not yet covered: production identity, hosted inference, CRM/ticket tools, MCP server and HTTP API.

## Consequences
- Easier: one permission chokepoint simplifies review but needs query tests.
- Easier: data stays local, avoiding the hosted-transfer review for now.
- Harder: local inference constrains throughput; no availability claim is implied.
- Harder: we own backup, restore and index rebuilds.
- Harder (from tabletop): caches are a second path to content; cache keys must include principal groups and ACL/model/prompt/index versions, and every cache read re-checks permission at the chokepoint.

## Verification
Negative ACL tests (including against a warm cache after each model/prompt/index change), approved-source evals against docs/eval-plan.md thresholds, and a restore rehearsal with reconciliation.

## Revisit triggers
- p95 latency exceeds the pilot latency budget for 5 consecutive working days.
- Index size or ingestion queue depth exceeds what local PostgreSQL handles within the agreed freshness window.
- HF-INT-01 Q5 hosted-transfer review is approved, making option B viable.
- Any confirmed permission leak through cache, citation or a route that bypasses `searchChunks`.
- Eval results show hybrid search or reranking beats dense search by the margin set in docs/eval-plan.md.
- Model upgrade or monthly token cost exceeds the sponsor's budget.