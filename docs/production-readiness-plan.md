# Production Readiness Plan — Halyard Freight Policy Pilot

Scope: the first release is the approved policy workflow only:
approved source → ingestion → retrieval → grounded answer → monitored user workflow.
CRM tools, ticket summarisation, MCP server and HTTP API are roadmap items and out of scope for this release.

Evidence labels: **Verified** (tested, evidence linked), **Not verified** (plan only), **Planned** (design agreed, not built).

## Prototype debt register

| Shortcut | Production risk | Replacement | Owner | Verification | Release status |
|---|---|---|---|---|---|
| User named by a typed request header | Anyone can pretend to be legal | Identity from verified company login (issuer, audience, expiry, group mapping) | Customer security (approval pending) | Forged-header negative test | Blocks pilot — Not verified |
| Missing rate limits | One caller floods the service and starves local inference | Per-user and global rate limits plus a concurrency cap at the gateway | Platform duty role | Load test showing throttling and a queued/429 response | Blocks pilot — Not verified |
| Mutable prompts | Instructions change without a version, so incidents cannot be reproduced or rolled back | Prompts versioned in the repo; prompt version logged with each request ID | Engineering owner | Change a prompt → new version ID appears in traces; rollback test | Blocks pilot — Not verified |
| Unbounded tool output | A tool returns huge text, blowing context, latency and cost | Max output size and truncation in every tool | Engineering owner | Oversized-output test returns a truncated, flagged result | Blocks pilot — Not verified |
| No retry limit | A failing ingestion job retries for ever and hides failure | Bounded retries (max 3, with backoff) then a dead-letter queue | Platform duty role | Fault-injection test lands the job in dead-letter after 3 attempts | Blocks pilot — Not verified |
| Shared administrator credential | One leaked login exposes every source; no audit trail | Per-service, least-privilege, read-only credentials in a secret store | Customer security | Credential audit; the service cannot write to sources | Blocks pilot — Not verified |
| Unredacted traces | Logs keep confidential and legal text | Redaction before trace storage; request IDs instead of raw questions | Engineering owner | Trace sample review with seeded confidential strings | Blocks pilot — Not verified |
| Citation cache keyed by query only (added after tabletop) | A cached citation is served to a user who may not see its source | Cache key includes principal groups and ACL/index/model/prompt version; permission re-checked at the chokepoint on read | Engineering owner | Negative ACL test run against warm cache after every model/prompt/index change | Blocks pilot — Not verified |

Synthetic-demo exception: the header shortcut may stay in the synthetic lab only, labelled "synthetic demo — not authentication". "Harden later" is acceptable only because Stage 2 cannot start until the Identity row is Verified.

## Readiness table

| Area | Evidence required | Status | Owner | If missing |
|---|---|---|---|---|
| Identity | Login token checks tested (issuer, audience, expiry, group mapping); missing identity or failed group lookup fails closed; see debt "User named by a typed request header" | Not verified | Customer security | No-go for pilot |
| ACLs at the chokepoint | Every route and tool calls `searchChunks(principal, query, options)`; permission filter in the same SQL WHERE clause; negative ACL tests pass | Not verified | Engineering owner | No-go for pilot |
| Cache and citation permissions | Raw document access, caches, citations and logs follow the same rules; see debt "Citation cache keyed by query only" | Not verified | Engineering owner | No-go for pilot |
| Prompt injection | Document text treated as data; tools read-only; injection test set passes; see debt "Unbounded tool output" | Not verified | Engineering owner | No-go for pilot |
| Source approval | Written source-owner approval for each indexed source; legal content excluded or ACL-restricted | Not verified | Source owner (ops policy lead) | No-go for shadow evaluation |
| Ingestion and replay | Idempotent ingestion (no duplicate facts after worker restart); bounded retries; dead-letter reviewed weekly; reconciliation report source vs store; see debt "No retry limit" | Not verified | Platform duty role | No-go for pilot |
| Deletion and revocation | Removed files and removed access reach index and caches within an agreed window; no old embedding still searchable | Not verified | Engineering owner | No-go for pilot |
| Freshness | Source-age signal with a staleness threshold and connector alert | Planned | Platform duty role | Pilot limited to manually refreshed sources |
| Eval gates | Thresholds as defined in [docs/eval-plan.md](eval-plan.md) — not restated here | Not verified | Engineering owner | No-go for any stage beyond 1 |
| Limits and degraded status | Request timeout, concurrency, input and output limits set; search-store outage shown as "degraded", never as an empty result; route to a person; see debt "Missing rate limits" | Not verified | Engineering owner | No-go for pilot |
| Observability and privacy | Dashboard with owner and response rule per signal; metrics separate from content; redaction; see debt "Unredacted traces" | Not verified | Platform duty role | No-go for pilot |
| Recovery | RTO/RPO proposed and approved; restore rehearsal with synthetic data, source replay and reconciliation report | Not verified (RTO/RPO proposal only) | Platform owner | No-go for production acceptance |
| Ownership | Named duty role, escalation route and incident owner; "the AI team" is not an owner | Not verified | Sponsor | No-go for pilot |

## Staged release

| Stage | Entry conditions | Exit evidence | Approver | Rollback |
|---|---|---|---|---|
| 1. Internal synthetic rehearsal | Synthetic data only; debt register reviewed | Golden set run recorded | Engineering owner | Switch the assistant off |
| 2. Approved-source shadow evaluation | Stage 1 exit; Identity, ACLs, Source approval, Cache and citation permissions rows Verified; redaction on | Eval results on real questions meet the thresholds in docs/eval-plan.md; zero ACL leaks; no answers shown to users | Engineering owner + source owner | Stop shadow traffic; purge shadow traces; restore last known model/prompt/index config |
| 3. Limited read-only pilot | Stage 2 exit; observability, limits, degraded status and ownership rows Verified; tools read-only | Pilot window with no confirmed leak; latency, error and cost within budget; dead-letter and reconciliation reports clean | Sponsor + customer security | Disable assistant and tools for the pilot group; restore known model, prompt and index config; invalidate caches; re-run negative ACL tests |
| 4. Broader release, only after acceptance | Stage 3 accepted in writing; restore rehearsal passed; RTO/RPO approved | Acceptance sign-off; operating handover accepted | Sponsor + platform owner | Revert to Stage 3 audience; same config rollback and cache invalidation; re-test before re-expanding |

## Tabletop: citation cache leak

Scenario: the assistant caches earlier citations for speed. A model upgrade improves average correctness, but afterwards a cached citation shows a legal filename to a user who may not see it.

- **Decision:** No-go. Better average correctness does not outweigh a confirmed legal leak.
- **Containment:** Immediately disable citation display and stop affected retrieval for the pilot group; preserve logs by request ID; escalate to legal and security.
- **Configuration rollback:** Restore the last known good model, prompt and index configuration (version IDs from traces), not just application code.
- **Cache invalidation:** Flush all citation and result caches; rebuild cache keys to include principal groups and ACL/model/prompt/index versions.
- **Incident owner:** Platform duty role leads; engineering owner fixes; customer security and legal informed.
- **Re-test required:** Full negative ACL suite against a warm cache, plus eval gates from docs/eval-plan.md, before re-enabling.

**Which row should have caught it?** No original row did: ACL tests ran against the database query, not against cached results after a configuration change. I added the debt row "Citation cache keyed by query only" and the readiness row "Cache and citation permissions". The ADR's Consequences and Revisit triggers are updated to match.