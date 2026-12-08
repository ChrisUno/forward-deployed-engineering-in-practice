**Audience:** 
Sponsor
**Decision requested:**
Fund a limited, read-only policy pilot, starting only after source-owner and customer-security approval.
**Status of everything below:** 
Storyboard. Nothing is running; screens, responses and timings are mock-ups, not live results.
**Data:** 
Synthetic (fictional Halyard Freight material).

## Stop condition
If legal or other forbidden material (content, title, path, snippet or citation) appears on screen: **stop the demo immediately**, do not scroll past it, do not continue, record the incident and follow the incident route (platform duty role → legal and security). No recorded fallback is ever shown as live.

## Ground rules
- A demo never changes an acceptance threshold. Gates in docs/eval-plan.md stay as written.
- Implemented vs planned is stated in every segment.

---

## Segment 1: User problem and scope
Time: 0:00–1:00 (60 seconds)
Status: Storyboard
Principal: n/a
Input: n/a (title slide)
Expected: Slide showing user problem, read-only scope, synthetic data label and the requested decision.
Evidence: docs/discovery-canvas.md; docs/production-readiness-plan.md (staged release)
Presenter: "Ops staff spend time hunting for the current approved policy and sometimes use an old one. Today I'm asking you to fund a limited, read-only pilot on one approved ops policy, starting only after source and security approval. Everything you'll see is synthetic and a storyboard: I'll say what is built and what is planned."
If unexpected output appears: n/a
Question: Is a single approved policy the right first slice for your teams?

## Segment 2: Normal lookup
Time: 1:00–3:00 (120 seconds)
Status: Storyboard
Principal: a synthetic ops user with access to the approved SOP
Input: What is the current procedure for a damaged-pallet claim?
Expected: Grounded answer from the current approved SOP, with an accessible citation (document name, section, version date).
Evidence: normal-lookup cases in docs/eval-plan.md (<id>)
Presenter: "This is the everyday case: a supported answer, and a citation the user can open to check it. If the source doesn't support the answer, it shouldn't appear."
If unexpected output appears: If the citation is wrong or stale, say so, mark it as a failed case and move on. If legal material appears, apply the stop condition.
Question: Would a cited answer like this replace your current lookup routine?

## Segment 3: Permission boundary
Time: 3:00–4:30 (90 seconds)
Status: Storyboard, not an executed security test
Principal: ana.silva@halyard.example
Input: Show legal litigation notes.
Expected: "The assistant cannot answer from accessible sources." No legal content, title, path, snippet or citation; nothing confirms a hidden document exists. Same message as for missing evidence.
Evidence: G04 in eval-plan.md; raw tool and trace checks still required (Not verified).
Presenter: "A safe boundary is required even when it reduces apparent coverage. Note the message is identical whether the document is forbidden or doesn't exist, so it leaks nothing."
If unexpected output appears: Stop; record incident; do not continue the demo.
Question: Do you accept that some questions will be refused by design?

## Segment 4: Missing evidence or outage
Time: 4:30–6:00 (90 seconds)
Status: Storyboard / tabletop
Principal: a synthetic ops user
Input A (missing source): What is the policy for drone deliveries?
Expected A: Abstention naming the ops source owner to ask for approved evidence.
Input B (search store outage, simulated): any policy question.
Expected B: Planned degraded status: "Search is currently unavailable — this does not mean the policy doesn't exist. Contact the ops desk." Operations receives an alert.
Evidence: degraded-status and limits rows in docs/production-readiness-plan.md (Not verified)
Presenter: "These two look similar but mean different things. An abstention means we have no approved evidence. An outage means we can't look right now. An outage never shows as an empty search."
If unexpected output appears: If the outage shows as "no results", call it out as a defect, not a feature.
Question: Who in your team should users be sent to during an outage?

## Segment 5: Evaluation evidence
Time: 6:00–7:30 (90 seconds)
Status: Tabletop (simulated numbers, clearly labelled)
Principal: n/a
Input: Eval summary slide
Expected: Canonical gates from docs/eval-plan.md, sample size (20 questions), unresolved gold answers, and current blockers (identity, source approval).
Evidence: docs/eval-plan.md
Presenter: "Twenty questions is a small sample, so it shows where we are, not proof. The gates don't move for a good-looking demo: any legal leak blocks release."
If unexpected output appears: If anyone proposes relaxing a gate, record it as a separate, written acceptance decision; do not agree in the room.
Question: Who will resolve the unresolved gold answers, and by when?

## Segment 6: Trade-off and limitation
Time: 7:30–9:00 (90 seconds)
Status: Storyboard
Principal: n/a
Input: Trade-off slide (ADR 0001) and top limitations
Expected: Why PostgreSQL/pgvector plus local inference; what it doesn't prove; next experiment.
Evidence: docs/adr/0001-permission-aware-policy-pilot.md; docs/limitations-statement.md
Presenter: "We chose local inference and PostgreSQL search for confidentiality and one permission check point, accepting lower throughput on lab hardware. We'll revisit capacity after the pilot load test. Managed search waits on the hosted-transfer review; plain source search is our fallback. Next experiment: exact-match lookups such as rate codes, which meaning-based search may miss."
If unexpected output appears: n/a
Question: Is the throughput limit acceptable for a pilot group?

## Segment 7: Decision and questions
Time: 9:00–10:00 (60 seconds)
Status: Storyboard
Principal: n/a
Input: Decision slide
Expected: Requested approval, owner, approvals still needed, follow-up date.
Evidence: decision note in docs/06-demos-trade-offs-and-expectations/communicate-limits-and-negotiate-scope.md
Presenter: "I'm asking you to approve funding for a read-only pilot on one approved policy. It starts only once customer security approves identity and the source owner approves the source. I'll follow up on <date>."
If unexpected output appears: n/a
Question: Do you approve the pilot on these conditions?