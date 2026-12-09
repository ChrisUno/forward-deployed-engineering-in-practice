# Ask Halyard handover pack
Status: Planned service, tabletop evidence only

## Service description
- **Users:** Halyard ops staff in the pilot group (synthetic principals in the lab).
- **Supported workflow:** Ask a question about the approved ops policy → grounded answer with a citation from approved, permission-checked sources.
- **Excluded actions:** No writes of any kind (no shipment, CRM or ticket changes); no legal advice; no answers from unapproved sources.
- **Source coverage:** One approved ops policy (see docs/limitations-statement.md).
- **Trust boundaries:** Identity from verified company login (Not verified); every search goes through `searchChunks(principal, query, options)` with the permission filter in the same SQL query; document text is data, never instructions; no confidential text leaves the approved environment (HF-INT-01 Q5).
- **Doors to the service:** The HTTP API and MCP server (planned) are two doors to the same permission boundary and follow the same rules.
- **Deployment assumptions:** Local PostgreSQL/pgvector and local inference (ADR 0001); lab capacity only.

## Configuration set
| Item | Identifier or version | Recorded where |
|---|---|---|
| Application commit | Planned | Git tag on release (not yet created) |
| Prompt version | Planned | Not yet created (versioned prompt file in repo) |
| Model identifier | Planned | Not yet created (release manifest) |
| Embedding configuration | Planned | Not yet created (release manifest) |
| Source snapshot | Planned | Not yet created (approved-version list from ops source owner) |
| Index version | Planned | Not yet created (release manifest) |
| Permission mapping | Planned | Not yet created (group-to-ACL mapping reviewed by security) |
| Eval manifest | Planned | docs/eval-plan.md defines the set; run manifest not yet created |

**Roll back together after a model regression:** model identifier, prompt version, embedding configuration, index version and eval manifest. The prompt is tuned for a specific model. The index is only valid for the embedding configuration that built it. The eval manifest is the only proof that this exact combination passed, so rolling back the model alone gives an untested set.

**Secrets:** Stored in the platform secret store (planned). Rotation by customer security and the platform duty role only. No secret values appear in this repository.

## Linked artefacts
- [Engagement charter](engagement-charter.md)
- [Discovery canvas](discovery-canvas.md)
- [Data inventory](data-inventory.md)
- [Decomposition memo](decomposition-memo.md)
- [Eval plan](eval-plan.md)
- [Production readiness plan](production-readiness-plan.md)
- [ADR 0001](adr/0001-permission-aware-policy-pilot.md)
- [Demo script](demo-script.md)
- [Limitations statement](limitations-statement.md)
- [Runbook](runbook.md)

## Responsibilities and coverage
All rows are proposals awaiting acceptance.

| Responsibility | Proposed owner | Backup role | Coverage hours | Escalation channel | Response expectation | Handover evidence | Status |
|---|---|---|---|---|---|---|---|
| Business acceptance | Sponsor | Ops manager | Business hours | Pilot steering meeting / email | Decision within 5 working days | Signed scope and success review | Approval pending |
| Service operation | Platform duty role | Platform secondary on-call | Business hours (pilot) | Platform on-call channel | Acknowledge within 30 min in hours | Runbook rehearsal and escalation acknowledgement | Approval pending |
| Source authority | Ops source owner | Ops policy deputy | Business hours | Ops policy mailbox | Stale/incorrect source reviewed within 2 working days | Approved-version list and review cadence | Approval pending |
| Access policy | Security / legal duty roles | Deputy security lead | Business hours; security on-call for leaks | Security incident channel | Suspected leak acknowledged within 1 hour | Negative tests and revocation process reviewed | Approval pending |
| Model/prompt release | AI service maintainer | Engineering owner | Business hours | Engineering channel | No release without frozen eval results | Frozen eval results and rollback rehearsal | Approval pending |
| Cost and capacity | Platform + sponsor | Finance contact | Monthly review | Steering meeting | Budget breach reviewed within 5 working days | Budget, load review and alert response agreed | Approval pending |

Operational ownership is a **release blocker** until the platform team agrees to operate the service, even if every technical test passes.

**Training (planned):** alert receivers and content approvers learn to recognise an unsupported answer, report a bad citation and escalate a sensitive-data incident. After a permission refusal, users are never told to "try a different prompt".

## Open risks
| Risk | Severity | Owner | Due | Mitigation now | If overdue |
|---|---|---|---|---|---|
| Production identity not verified | High | Customer security | <date> | Synthetic principals only, labelled | Pilot cannot start |
| Platform has not agreed to operate the service | High | Platform owner | <date> | Engineering owner covers lab only | Release blocked |
| Restore rehearsal not done | High | Platform owner | <date> | RTO/RPO are proposals only | No production acceptance |
| Cache/citation permission checks untested after config change | High | Engineering owner | <date> | Cache keyed by principal + versions (planned) | Pilot cannot start |
| Unresolved gold answers in eval set | Medium | Ops source owner | <date> | Cases excluded from gate and listed | Stage 2 shadow eval delayed |
| Source-owner approval pending | High | Ops source owner | <date> | No real sources indexed | Stage 2 cannot start |
| Runbook rehearsal was self-review only | Medium | Platform duty role | <date> | Listed as open dependency | Operations ownership stays pending |

## Acceptance
| Decision | Accountable role | Evidence required | Status | Next action |
|---|---|---|---|---|
| Business workflow accepted | Sponsor | Signed scope and success review | Approval pending | Present decision note; book sign-off |
| Source authority accepted | Ops source owner | Approved-version list and review cadence | Approval pending | Request approved-version list |
| Security boundary reviewed | Security / legal | Negative ACL tests, cache tests and revocation process | Approval pending | Run tests; schedule review |
| Operations ownership acknowledged | Platform duty role | Runbook rehearsal by a peer operator; escalation acknowledgement | Approval pending | Schedule peer rehearsal |
| Recovery rehearsed | Platform owner | Restore rehearsal with synthetic data, replay and reconciliation report | Not verified | Book rehearsal |
| Known limitations understood | Sponsor + ops source owner | Limitations statement reviewed and acknowledged | Approval pending | Walk through limitations statement |

No row is accepted. A pending signature stays pending.