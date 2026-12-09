# Recommend Evidence-led Expansion

## Goal
Prioritise the next slice on evidence, and confirm the whole portfolio agrees on scope, owners, thresholds and pending approvals.

## Steps taken
1. Compared four candidate slices on user value, evidence readiness, permission complexity, operating cost and reversibility, assuming no new access approvals.
2. Recommended one slice with hypothesis, owner, timebox, gates and stop rule.
3. Added a README index linking all fourteen documents and every module folder and tag.
4. Cloned the repo into an empty directory and read all fourteen documents in order, checking the first slice, owners, four thresholds and pending approvals.
5. Fixed each contradiction in the document that was wrong.

## Commands
    git clone https://github.com/<your-user>/forward-deployed-engineering-in-practice.git fde-review
    git add README.md docs/expansion-recommendation.md docs/07-handover-operations-and-expansion/recommend-evidence-led-expansion.md <any fixed docs>
    git commit -m "07-handover-operations-and-expansion: add expansion recommendation, README index and consistency fixes"
    git push

## Results
- [Expansion recommendation](../expansion-recommendation.md)
- Recommended slice: more approved ops policies.
- Contradictions found and resolved:

| # | Contradiction | Documents | Resolution |
|---|---|---|---|
| 1 | <e.g. owner of source approval named differently> | <files> | <which doc was fixed and how> |
| 2 | <e.g. eval threshold restated with a weaker value> | <files> | <replaced with link to eval-plan.md> |
| 3 | <e.g. a doc said identity was "verified"> | <files> | <changed to Not verified / Approval pending> |

## Observations
I would withdraw the recommendation if the first pilot showed no improvement in matched-task outcomes (finding the correct current policy faster or more reliably than today). I'd also withdraw it if any legal leak occurred, because more sources would only scale an unproven or unsafe service.