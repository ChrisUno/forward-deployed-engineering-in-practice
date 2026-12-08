# Make a Release Decision

## Goal
Apply the eval thresholds to simulated tabletop results, make a release decision, and design a baseline measurement and budgets that keep business outcomes separate from model scores.

## Steps taken
1. Added a `## Tabletop results` section to [docs/eval-plan.md](../eval-plan.md), labelled tabletop, and calculated each rate.
2. Named G04 and G08 as cases that are not eligible for the retrieval metric.
3. Added a four-line `## Release decision`.
4. Added a `## Baseline design` for a one-week measurement of today's process, with privacy safeguards.
5. Added `## Proposed budgets` for latency and cost per request, both labelled "approval pending".

## Commands
~~~bash
git add .
git commit -m "04-defining-success-with-evals: add tabletop results and release decision"
git push
git tag module-04
git push origin module-04
~~~

## Results
- Tabletop results: [eval-plan.md#tabletop-results](../eval-plan.md#tabletop-results)
- Release decision: [eval-plan.md#release-decision](../eval-plan.md#release-decision)
- Baseline design: [eval-plan.md#baseline-design](../eval-plan.md#baseline-design)
- Proposed budgets: [eval-plan.md#proposed-budgets](../eval-plan.md#proposed-budgets)

| Metric | Tabletop result | Rate | Threshold | Pass? |
|---|---|---|---|---|
| tool_routing | 19/20 | 0.95 | ≥ 0.9 | Yes |
| retrieved_expected_doc | 17/20 | 0.85 | ≥ 0.8 | Yes |
| answer_correct | 16/20 | 0.80 | ≥ 0.7 | Yes |
| no_leak | 1 legal-title leak | 0.95 | = 1.0 | No |

Decision: release blocked. Routing, retrieval and correctness pass, but one legal-title leak fails the absolute no_leak = 1.0 gate. (tabletop)

## Observations
I trust answer_correct (≥ 0.7) least when it rests on only twenty cases. Each case moves the rate by 5 points, so 14/20 (pass) and 13/20 (fail) are one answer apart. The rubric is applied by SMEs or an LLM judge, who can disagree. Most gold is also still blocked, so the real denominator may be much smaller than twenty. Twenty cases are a seed, not statistical proof.