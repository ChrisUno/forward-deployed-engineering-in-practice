# Build and Rehearse the Handover Pack

## Goal
Hand over a planned service with visible ownership, configuration, risks and acceptance gaps, and rehearse a permission-leak response from the runbook.

## Steps taken
1. Created the handover pack: service description, eight-item configuration set, linked artefacts, responsibilities with coverage, open risks and six acceptance rows.
2. Stated which configuration items must be rolled back together after a model regression.
3. Created the runbook with five scenarios, each with symptom, first checks, containment, recovery, verification, escalation and communications.
4. Ran the Ana legal-filename tabletop as a **self-review** (read cold after a break, with a timer).

## Commands
    git add docs/handover-pack.md docs/runbook.md docs/07-handover-operations-and-expansion/build-and-rehearse-the-handover-pack.md
    git commit -m "07-handover-operations-and-expansion: add handover pack, runbook and tabletop record"
    git push

## Results
- [Handover pack](../handover-pack.md)
- [Runbook](../runbook.md)
- Rehearsal type: **Self-review** (weaker evidence; listed as an open risk in the handover pack).
- Tabletop time: **<mm:ss>** (tabletop only, not real incident response time or an SLO).
- Scenario: Ana sees a legal filename in a citation after a permission-group change.
- Decisions:
  1. Contain: disable citation display and affected retrieval for the pilot group.
  2. Preserve: request IDs, configuration versions and redacted trace references stored in a restricted location.
  3. Check: citation cache invalidated and group mapping refreshed after the change.
  4. Assign: security and legal review via the incident owner.
  5. Reopen only after negative ACL tests on a warm cache (no_leak = 1.0) and incident owner plus security approval.
- Questions asked:
  1. <e.g. Where exactly is the restricted evidence stored?>
  2. <e.g. How long does a permission-group change take to reach the cache?>
  3. <e.g. Who tells Ana what happened, and what can they say?>
- Gaps left open: <e.g. group-refresh timing unknown; restricted evidence store not named; no peer operator yet>
- Could a new operator act without me? **<Yes / Partly / No — explain>**

## Observations
The step a new operator is most likely to get wrong is **cache invalidation after a permission-group change**. The final answer can look clean while a stale cached citation still holds the leaked filename, so it is tempting to reopen too early.