# Expansion Recommendation
Status: Proposed; assumes no new access approvals; first pilot results not yet available.

## Original user problem
Ops staff struggle to find the current approved policy quickly and safely (see discovery canvas). Current blockers: production identity, source-owner approval, platform ownership, restore rehearsal.

## Candidate comparison
| Candidate slice | User value | Evidence readiness | Permission complexity | Operating cost | Reversibility | Verdict |
|---|---|---|---|---|---|---|
| More approved ops policies | Same users, more questions answered | Needs an owner list per policy | Same ops boundary | Low | Easy: remove sources | Recommend, after owners are named |
| Account-specific rate-card lookup | High for sales/ops quoting | Low: needs exact-match (lexical) evals; meaning-based search may miss codes | High: per-account visibility and commercial confidentiality | Medium | Medium: remove index, purge caches | Not now; run lexical-search experiment first |
| Read-only CRM tools | Medium: account context in answers | Low: no CRM data inventory or approval | High: customer data, new tool boundary, new access approval needed | Medium–high | Medium: disable tool | Not now; needs new discovery and access approval |
| Ticket summarisation | Medium: saves reading time | Low: no scrubbed data or untuned baseline; fine-tuning needs frozen held-out sets | High: ticket text holds personal and customer data | High if fine-tuned | Medium | Not now; separate timeboxed experiment, prompting first |

Changing shipments is out of scope: it is a separate high-risk write workflow that needs authorisation, audit and human control.

## Recommended next slice: more approved ops policies
- **Hypothesis:** Adding 3–5 more approved ops policies, with the same users and boundary, raises the share of pilot questions answered with a correct citation without increasing leaks or unsupported answers.
- **Source owner:** Ops source owner (one named owner per added policy).
- **Timebox:** 4 weeks after the first pilot is accepted.
- **Acceptance gates:** The same thresholds as [docs/eval-plan.md](eval-plan.md), not restated or relaxed, with new golden questions per added policy. no_leak = 1.0. Freshness and reconciliation reports clean.
- **Stop rule:** Stop if any gate fails twice, any legal leak occurs, a policy has no named owner, or the first pilot did not improve matched-task outcomes. Investigate before scaling.
- **Link to blockers:** This slice adds no new access approvals, but it cannot start until identity, source approval and platform ownership from the handover pack are accepted.