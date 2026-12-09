# Ask Halyard operational runbook
Status: Proposed; tabletop only

General rules: work from request IDs and redacted traces. Never paste confidential user text into public issue trackers or hosted tools. Configuration versions are in [handover-pack.md](handover-pack.md#configuration-set).

## 1. Suspected permission leak
- **Symptom (signal):** Forbidden content or metadata (text, title, filename, path, snippet, citation) appears in any service layer: answer, citation, tool output, trace or cache.
- **First checks:** Which paths, users, groups and caches are affected; any recent permission-group or configuration change.
- **Containment:** Disable affected retrieval/tools; stop pilot access if scope is unclear. Do not reopen because the final answer now looks clean.
- **Evidence:** Preserve restricted request IDs, versions and redacted trace references in a restricted location.
- **Escalation:** Platform incident lead plus security/legal duty roles.
- **Recovery:** Fix the boundary; revoke access where needed; invalidate unsafe cache/index state; quarantine suspect source or index data; refresh group mappings; run negative tests.
- **Verification:** no_leak = 1.0 on negative ACL tests (including warm cache) and owner-approved exposure review.
- **Communications:** State impact, containment and time of next update; do not repeat leaked content.
- **Reopen decision:** Named incident owner and security approval, not an automatic restart.

## 2. Retrieval outage
- **Symptom:** Search store or retrieval dependency fails; error rate or degraded responses rise.
- **First checks:** Dependency health; recent configuration changes.
- **Containment:** Serve the degraded response ("Search is currently unavailable — this does not mean the policy doesn't exist") and the human fallback. Never invent guidance or report "no document found".
- **Recovery:** Restore the dependency, or roll back the recent configuration change as a full set.
- **Verification:** Health checks green; a sample of normal-lookup eval questions returns cited answers; degraded-response count back to baseline.
- **Escalation:** Platform duty role; engineering owner if a config change caused it.
- **Communications:** Tell pilot users the service is degraded, give the ops desk as fallback, and set a next-update time; announce recovery.

## 3. Stale source
- **Symptom:** Source-age alert; users see an outdated version date in citations.
- **First checks:** Connector checkpoints, failed jobs, reconciliation report.
- **Containment:** Mark affected answers with their version date; if a superseded policy is unsafe, remove that source from retrieval.
- **Recovery:** Replay a bounded range of the source from the last good checkpoint. Only replay if idempotency has been tested; otherwise escalate before replaying.
- **Verification:** Reconciliation report shows source and store counts match; citations show the current approved version.
- **Escalation:** Platform duty role; ops source owner to confirm the current approved version.
- **Communications:** Tell users which policy may have been out of date and from when to when.

## 4. Queue backlog
- **Symptom:** Ingestion queue depth rises; source age grows.
- **First checks:** Arrival rate, processing rate, repeated failures and dead-letter count.
- **Containment:** Pause non-essential ingestion; leave the dead-letter queue untouched for review.
- **Recovery:** Fix the repeating failure first, then raise capacity carefully. Never raise concurrency first; it can overwhelm a dependency.
- **Verification:** Queue depth falls to baseline; dead-letter items reviewed; reconciliation shows no lost approved input.
- **Escalation:** Platform duty role; engineering owner for repeated failures.
- **Communications:** Tell the ops source owner that recent updates are delayed and give an expected catch-up time.

## 5. Model regression
- **Symptom:** Correctness or retrieval-miss trend worsens, or users report more unsupported answers after a change.
- **First checks:** Compare the active configuration with the last approved eval manifest.
- **Containment:** Freeze further releases; disable the affected feature if the answers are unsafe.
- **Recovery:** Roll back the full configuration set (model, prompt, embedding config, index version, eval manifest). Never roll back the model alone. Invalidate caches built by the bad configuration.
- **Verification:** Eval gates in docs/eval-plan.md pass against the restored set; no_leak = 1.0.
- **Escalation:** AI service maintainer; sponsor if the rollback affects the pilot.
- **Communications:** Tell users answers from <time> to <time> may have been less reliable and to check citations.