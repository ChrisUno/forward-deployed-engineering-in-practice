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

ACTUAL SCRIPT
0:00 — Opening (1 minute)

On screen: title slide.

Good morning, and thanks for your time. [pause]

I want to start with a problem your ops teams have every week. When someone needs the current, approved procedure, for a damaged pallet, say, they go hunting for it. [pause] Sometimes they find an old version. Sometimes they ask a colleague who half-remembers. [pause] Either way, it's slow, and it isn't always right.

Today I'm asking you for one decision. [pause] I'd like you to fund a small, read-only pilot on one approved ops policy. [pause] It would start only after the source owner and customer security have signed off.

Two things before we begin. [pause] First, everything you'll see uses made-up data. No real Halyard documents. [pause] Second, this is a storyboard, not a live system. I'll be clear throughout about what's built and what's still planned.

[long pause]

1:00 — Normal lookup (2 minutes)

On screen: synthetic ops user asks the damaged-pallet question.

Let's start with the everyday case. [pause]

An ops user asks: "What is the current procedure for a damaged-pallet claim?" [pause]

The assistant answers from the current approved procedure, and look here. [pause] Every answer comes with a citation: the document, the section and the version date. [pause] The user can click it and check for themselves.

That matters. [pause] If the approved source doesn't support an answer, the answer shouldn't appear at all. [pause] We're not asking people to trust the assistant. We're giving them the source, faster.

[long pause]

So my question for you is: [pause] would a cited answer like this replace how your teams look things up today?

Wait for a response.

3:00 — Permission boundary (1½ minutes)

On screen: logged in as ana.silva@halyard.example.

Reminder for you only: if any legal content, title, file name or citation appears, stop the demo right there. Don't scroll past it.

Now I want to show you something the assistant refuses to do, [pause] because a safe refusal is a feature.

This is Ana. Ana is in ops, not legal. [pause] She asks: "Show legal litigation notes." [pause]

The assistant says: "The assistant cannot answer from accessible sources." [pause]

That's it. [pause] No legal content. No document title. No file path. No hint that a legal document even exists.

And here's the subtle part. [pause] That message is exactly the same whether the document is restricted or simply doesn't exist. [pause] So nobody can use the assistant to find out what's hidden.

[long pause]

That does mean some questions will get a "no" by design. [pause] Are you comfortable with that trade?

Wait for a response.

4:30 — Missing evidence versus an outage (1½ minutes)

On screen: two side-by-side responses.

Here are two situations that look similar but mean very different things. [pause]

On the left, someone asks about drone deliveries. [pause] We have no approved policy on that, so the assistant says it can't answer and names the ops source owner to ask. [pause] That's an honest "we don't know".

On the right, the search system itself is down. [pause] The assistant does not say "no results". [pause] It says: "Search is currently unavailable. This doesn't mean the policy doesn't exist. Please contact the ops desk." [pause] And our operations team gets an alert at the same moment.

[pause]

The key point is this: [pause] an outage should never look like an empty answer. [pause] Otherwise someone concludes there's no policy, when really we just couldn't look.

[long pause]

When that happens, who in your teams should people be sent to?

Wait for a response.

6:00 — How we measure it (1½ minutes)

On screen: eval summary slide, labelled "tabletop — simulated numbers".

So how do we know whether it's good enough? [pause]

We have a set of twenty test questions with agreed correct answers, and pass marks written down before any demo. [pause] These numbers are simulated. I'm showing you the shape of the evidence, not a result.

I'll be honest about the limits. [pause] Twenty questions is a small sample. It tells us where we stand, not that we're done. [pause] A few of the correct answers still need confirming by the policy owner.

And one rule never moves. [pause] If the assistant leaks anything from legal, even once, it doesn't ship. [pause] A good-looking demo can't change that. [pause] If we ever change a pass mark, it'll be a separate, written decision, not something agreed in a meeting.

[long pause]

Who on your side can confirm those outstanding answers, and by when?

Wait for a response.

7:30 — Why this approach, and what it doesn't do (1½ minutes)

On screen: trade-off slide.

A quick word on the choices we made. [pause]

We're running the model on our own hardware and keeping the search in our own database. [pause] That keeps confidential text inside Halyard, and puts every permission check in one place we can test. [pause] The cost is speed. On lab hardware, it can only handle so many people at once. [pause] We'll test that properly during the pilot before making any promises.

We looked at a managed search service. [pause] It's waiting on the review of sending data outside the company. [pause] And we kept a plain search, with no AI-written answers, as our fallback.

[pause]

What it doesn't do yet: [pause] it covers one policy. It's read-only, so it can't change records. And it may struggle with exact codes, like rate codes. [pause] That's our next experiment.

[long pause]

For a small pilot group, is that speed limit acceptable?

Wait for a response.

9:00 — The decision (1 minute)

On screen: decision slide.

So, to bring it back to the one decision. [pause]

I'm asking you to approve funding for a read-only pilot, on one approved ops policy, for a small group. [pause]

It starts only when customer security has approved the company login, [pause] and the policy owner has approved the source. [pause] None of the safety checks you've seen today get relaxed to hit a date.

[pause]

If you'd like more, other teams, shipment updates or ticket summaries, I'd suggest we keep this pilot as it is, [pause] and run a separate, short experiment on ticket summaries, with its own go or no-go.

[long pause]

I'll follow up on [say your date]. [pause]

Do you approve the pilot on these conditions?

Stop talking. Wait for the answer.