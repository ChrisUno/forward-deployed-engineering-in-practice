# Forward Deployed Engineering in Practice — Halyard Freight portfolio

A document-only delivery portfolio for a fictional AI engagement, "Ask Halyard": a read-only, permission-aware assistant that answers ops policy questions from approved sources. All data is synthetic, nothing is deployed, and all evidence is storyboard or tabletop unless stated.

## Prerequisites
- Git
- A Markdown viewer (GitHub renders all tables and Mermaid diagrams)
- Optional: [gitleaks](https://github.com/gitleaks/gitleaks) for the secrets check

## How to use this repository from a fresh clone
    git clone https://github.com/ChrisUno/forward-deployed-engineering-in-practice.git
    cd forward-deployed-engineering-in-practice

Then open this README on GitHub and follow the index below. Read the engagement documents in order, then each module's evidence folder.

## Checks
    # every module tag is on GitHub (expect module-01 to module-07)
    git ls-remote --tags origin 'module-*'

    # every evidence file has the five headings (prints nothing on success)
    for f in docs/[0-9][0-9]-*/*.md; do
      for h in "## Goal" "## Steps taken" "## Commands" "## Results" "## Observations"; do
        grep -q "^$h" "$f" || echo "$f is missing: $h"
      done
    done

    # no secrets anywhere in the history
    gitleaks git .

## Engagement documents (read in this order)
1. [Engagement charter](docs/engagement-charter.md)
2. [Role boundaries](docs/role-boundaries.md)
3. [Discovery canvas](docs/discovery-canvas.md)
4. [Discovery unknowns](docs/discovery-unknowns.md)
5. [Data inventory](docs/data-inventory.md)
6. [Decomposition memo](docs/decomposition-memo.md)
7. [Eval plan (20 golden questions)](docs/eval-plan.md)
8. [Production readiness plan](docs/production-readiness-plan.md)
9. [ADR 0001: Permission-aware policy pilot](docs/adr/0001-permission-aware-policy-pilot.md)
10. [Demo script](docs/demo-script.md)
11. [Limitations statement](docs/limitations-statement.md)
12. [Handover pack](docs/handover-pack.md)
13. [Runbook](docs/runbook.md)
14. [Expansion recommendation](docs/expansion-recommendation.md)

## Module evidence index
| Module | Evidence folder | Tag |
|---|---|---|
| 01 The Forward Deployed Engineer Role | [docs/01-the-forward-deployed-engineer-role](docs/01-the-forward-deployed-engineer-role/) | [module-01](../../tree/module-01) |
| 02 Discovery for AI Engagements | [docs/02-discovery-for-ai-engagements](docs/02-discovery-for-ai-engagements/) | [module-02](../../tree/module-02) |
| 03 Data and Feasibility Assessment | [docs/03-data-and-feasibility-assessment](docs/03-data-and-feasibility-assessment/) | [module-03](../../tree/module-03) |
| 04 Defining Success with Evals | [docs/04-defining-success-with-evals](docs/04-defining-success-with-evals/) | [module-04](../../tree/module-04) |
| 05 From Prototype to Production | [docs/05-from-prototype-to-production](docs/05-from-prototype-to-production/) | [module-05](../../tree/module-05) |
| 06 Demos, Trade-offs and Expectations | [docs/06-demos-trade-offs-and-expectations](docs/06-demos-trade-offs-and-expectations/) | [module-06](../../tree/module-06) |
| 07 Handover, Operations and Expansion | [docs/07-handover-operations-and-expansion](docs/07-handover-operations-and-expansion/) | [module-07](../../tree/module-07) |