# Q1 
| Source authority | Who is the named owner who approves the current version of each ops SOP beyond the pilot handling SOP? | Ops lead (Tom Reyes) |Proposed: 2 Dec 2026 | Owner list per document family, signed off by the ops lead | Which sources may be indexed after the pilot | Index only the one SOP Tom confirms |
# Q2 
| Source freshness | How are superseded SOP versions marked or retired, and how will we know when an approved version changes? | Ops lead, with source owners | Proposed:4 Dec 2026 | Written versioning rule and a change-notification route | Re-indexing approach; whether retired versions are excluded or labelled | Treat all non-confirmed versions as unapproved; manual re-check before each demo |
# Q3 
| User identity | Which identity provider and groups define sales, ops, legal and finance users, and who maintains them? | Customer security | Proposed:4 Dec 2026 | Group-to-role mapping and test accounts for each role | How permission filtering and leak tests are written | No permission tests possible, so no access beyond synthetic lab users |
# Q4 
| Financial risk | Who approves rate cards and contract terms, and what is the cost when a quoted rate is wrong? | Sales/ops coordinator (Priya Nair), escalated to the commercial owner (to be named) |Proposed: 9 Dec 2026 | Named rate-card owner; example incident or cost estimate | Whether rate-card lookup (ACME-0042) moves into a later slice | Rate cards stay out of scope |
# Q5 
| Retention | Where may prompts, retrieved snippets and traces be stored, for how long, and may any processing be hosted? | Legal lead (Lena Vogel) | Proposed:11 Dec 2026 | Approved data-flow diagram and retention policy | Model hosting (local vs hosted); logging design | Local-first only; minimal logging with no stored prompt content |
# Q6 
| Operational ownership | Will the platform team operate Ask Halyard after handover, and when can they rehearse the runbook? | Platform team lead (to be named), via sponsor | Proposed:16 Dec 2026 | Written agreement plus a scheduled runbook rehearsal | Whether a production release is planned at all | Pilot remains a supervised trial; no production handover |
# Q7 
| Baseline measurement | Which matched tasks will we time for one week, who reviews correctness, and how do we avoid monitoring individuals? | Ops lead and sales/ops coordinator | Proposed:2 Dec 2026 (start); 9 Dec 2026 (results) | Task definitions, timing rule, correctness reviewer, anonymised results | Whether any time-saving claim can be made | No savings claim; report correctness only 
# Q8 
| Pilot acceptance | What correctness rate, permission-leak result and refusal behaviour would the sponsor and legal accept for the pilot? | Sponsor (accountable); Legal lead for boundary tests |Proposed: 11 Dec 2026 | Agreed acceptance criteria in writing, including zero permission leaks | Go/no-go for pilot users | Pilot cannot go to users; demo on synthetic data only 

## Scope request response

> **Sponsor request:** "Can Ask Halyard make shipment changes too, because the tool already knows the shipment?"

### 1. Acknowledging the value

This is a fair request. Ask Halyard will read shipment records, so staff may well
want it to act on what it finds. If a confirmed policy answer could lead straight
to the right update, that might save time and stop people re-keying the same
details. Priya's examples show that lookups often end with someone else taking
action, so the request points to a real step in the workflow and is worth
assessing properly.

### 2. Restating the read-only boundary and why it exists

The pilot stays read-only. Tom was explicit: "No. Read-only initially.
Escalation to a person is part of the workflow, not a failure to hide."
(HF-INT-01 Q9). The brief also places shipment changes, autonomous external
messages and automated compensation decisions outside the initial concept
(HF-BRIEF-01).

The boundary exists because reading and changing are different risks:

- **Consequences:** A wrong answer can be corrected before anyone acts on it. A
  wrong shipment change affects the customer and the operation straight away,
  and can carry financial impact.
- **Approvals:** The CRM access in scope is read-only (HF-BRIEF-01). Write access
  would need approval from customer security, and the charter gives security the
  decision rights on access.
- **Accountability:** No one has agreed who owns a bad update, how it is reversed,
  or what audit trail is needed.
- **Evidence:** The pilot hasn't yet shown that answers are correct and that
  permission filtering holds. Adding write actions before then would put the
  harder problem on top of an unproven one.

Until the pilot is complete, the assistant will refer users to the person
responsible for making the change. As Tom said, that hand-off is part of the
workflow.

### 3. Offering a separate discovery item

Rather than adding shipment changes to the current scope, I'll log them as their
own discovery item. That way they are assessed on their own evidence and approved
by the right people:

| # | Question | Owner (role) | Proposed date | Evidence needed | Decision affected | If unanswered |
|---|---|---|---|---|---|---|
| DQ-09 | Is there a validated need for assisted shipment updates, and who would approve write access and own errors? | Sponsor (accountable), with ops lead and customer security | After pilot review (proposed Jan 2027) | Observed examples of update tasks and their frequency; security approval for write access; agreed owner for errors, rollback and audit | Whether a separate write-capable workstream is scoped | Stays out of scope; the assistant refers users to a person |

This keeps the current pilot on schedule and gives your request a clear path. If
the evidence supports it, shipment changes can be scoped as a later workstream
with their own tests and sign-off.

*Dates are proposed planning assumptions, not agreed commitments.*