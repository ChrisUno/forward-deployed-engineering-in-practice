# Communicate Limits and Negotiate Scope

## Goal
State the pilot's limits in an actionable form and answer the sponsor's expanded-scope request without weakening permission or eval gates.

## Steps taken
1. Wrote a limitations statement with ten rows covering source coverage, freshness, formats, identity, capacity, read-only tools, abstention and human review.
2. Wrote a response to the sponsor's expanded-pilot challenge with three options and a recommendation.
3. Wrote a one-page decision note.
4. Checked docs/decomposition-memo.md: the recommendation (start with the narrow policy workflow) is unchanged, so no update was needed.

## Commands
    git add docs/limitations-statement.md docs/06-demos-trade-offs-and-expectations/communicate-limits-and-negotiate-scope.md
    git commit -m "06-demos-trade-offs-and-expectations: add limitations statement, scope response and decision note"
    git push
    git tag module-06
    git push origin module-06

## Results
- [Limitations statement](../limitations-statement.md)

### Scope response to the sponsor

> "Can we include every team, shipment updates and ticket-model training in the same pilot date?"

Thank you — all three would add real value, and it's good to see appetite to go further. Each one needs its own evidence and approval, though. Every team means more sources, source owners and permission groups. Shipment updates means a new live data source and probably write access. Ticket-model training needs curated data, privacy controls, a held-out evaluation and a rollback plan. None of that work exists yet, so adding them to the current date would mean starting without evidence.

Three options. **In all three, the permission gates (no legal leak, identity verified) and the eval gates in docs/eval-plan.md stay exactly as written.**

1. **Keep the date and narrow the scope.** Pilot the one approved ops policy, read-only, with a small group. Other teams and shipment updates go on the roadmap after pilot acceptance.
2. **Expand the scope and re-estimate after discovery.** Run discovery for the extra teams and shipment updates (sources, owners, permissions, evals), then give a new date. The current date would move.
3. **Run a separate timeboxed experiment.** Keep the pilot date and scope. In parallel, run a fixed-length feasibility experiment on ticket summarisation (prompting first, then retrieval; fine-tuning only if the evidence supports it), with its own go/no-go.

**Recommendation: Option 1, plus Option 3 for ticket summarisation.** It keeps the date you need and gives users value on the safest slice. It also answers the ticket-model question with evidence rather than a promise. Each extra team or shipment source can then join through its own approval and eval gate.

### Decision note

**Requested approval**
Fund a limited, read-only pilot on one approved ops policy, starting only after source-owner and customer-security approval. Also approve a timeboxed ticket-summarisation feasibility experiment, kept separate from the pilot.

**Evidence shown**
Demo storyboard (normal lookup, legal boundary, abstention vs degraded), eval plan with 20 questions and canonical gates, ADR 0001, production readiness plan, limitations statement. All storyboard or tabletop; nothing executed live.

**What it proves**
That the design, release gates and limits are defined and reviewable, and that safe refusal and degraded behaviour are specified.

**What it does not prove**
That the permission filter, identity checks, redaction or recovery work in practice. It doesn't show production latency or capacity, other teams' sources, shipment data, or that ticket summarisation is feasible.

**Unresolved blockers**
Production identity (company login) not verified; source-owner approval pending; restore rehearsal not done; unresolved gold answers in the eval set; named operating owner not confirmed.

**Owners**
Sponsor — funding and scope decision. Customer security — identity approval. Ops source owner — source approval and gold answers. Engineering owner — evals and permission tests. Platform duty role — operations and recovery. Legal lead — legal boundary review.

**Next review date**
<date, e.g. two weeks from the demo>