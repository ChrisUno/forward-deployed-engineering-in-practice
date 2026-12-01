# Goal
What the exercise set out to build or prove, in one or two sentences.

# Steps taken
1. What you did, in order, linking to the files you created or changed.

# Commands
~~~bash
# the commands you ran, copied from your terminal
~~~

## Results
/Users/chris.crawford/Documents/forward-deployed-engineering-in-practice/docs/discovery-question-log.md

Scope change - scope moved from a read only app to write too.
Sponsor request:** "Can Ask Halyard make shipment changes too, because the tool already knows the shipment?


# Observations
name the open question that would stop the pilot if it were answered badly;
"Which identity provider and groups define sales, ops, legal and finance users, and who maintains them?"

Why it's this one

A permission leak is the hardest stop condition in both sources. Lena names "any permission leak" as a reason to stop a release (HF-INT-01), and your charter sets zero permission leaks as an evidence gate.

Permission filtering and leak tests depend on this answer. If the groups don't exist, are unreliable, or can't separate sales from legal, you can't prove the leak gate holds, so the pilot can't go to real users.

No workaround keeps the pilot alive. The only fallback is synthetic lab users, which means a demo, not a pilot.