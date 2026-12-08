# Limitations Statement — Halyard Freight Policy Pilot

Status: all limitations apply to the planned pilot; controls are Not verified unless stated.

| Limitation | User impact | Mitigation | Owner | Removed when |
|---|---|---|---|---|
| Covers one approved ops policy only | Other questions get "cannot answer" | Abstention message names the owner to ask | Ops source owner | More sources are approved and pass evals |
| Sources refreshed on a fixed interval, not instantly | A just-updated policy may show the previous version until the next refresh | Citation shows version date; source-age alert to operations | Platform duty role | Event-driven refresh is built and freshness checks pass |
| Supported formats limited to text-based documents (no scanned images, spreadsheets or embedded tables) | Content in unsupported formats can't be found | Ingestion report lists skipped files; source owner converts them | Ops source owner | Extraction for those formats passes evals |
| Not legal advice; legal material excluded | Legal questions are refused | Same abstention message; user is directed to the legal team | Legal lead | Never — out of scope by design |
| Read-only: the assistant cannot update records, tickets or shipments | Users still make changes in their own systems | Answers cite the procedure; actions stay with people | Engineering owner | Write tools pass separate permission and eval gates and are approved |
| Production identity not yet in place (company login unverified) | No real users until it's ready; pilot cannot start | Synthetic principals in the lab only, clearly labelled | Customer security | Login-token checks and forged-header test pass |
| Lab capacity: local inference has limited throughput | Slow answers or queueing at busy times; pilot group must stay small | Rate limits, concurrency cap, honest "busy" status | Platform duty role | Pilot load test meets the latency budget |
| Expected abstention: the assistant says "cannot answer" when evidence is missing or restricted | Some answerable-looking questions are refused | Message explains next step and owner; abstention rate tracked | Engineering owner | Coverage expands and abstention rate meets the eval-plan target |
| Human review required for consequential decisions | Users must check the cited source before acting on claims, safety or compliance matters | Citations on every answer; guidance in the pilot onboarding | Ops source owner | Never fully removed; reviewed after pilot acceptance |
| Exact-code lookups (e.g. rate codes) may be missed by meaning-based search | Searching for a code may return nothing useful | Users told to use the existing code lookup; dedicated eval cases planned | Engineering owner | Hybrid/lexical search experiment passes the code eval cases |