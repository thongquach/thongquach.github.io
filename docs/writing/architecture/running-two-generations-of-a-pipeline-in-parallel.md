---
date: 2026-11-01
tags:
  - Architecture
  - Migrations
  - Workflow engine
---

# Running two generations of a classification pipeline in parallel

**Date:** 2026-11

What it looks like when a v2 pipeline ships beside the v1 one, and the traps that come from the display switch, the naming and the orchestration being separate things.

## The shape

Feedback (reviews, surveys, cases, chats) is tagged by two generations at once. Generation one runs in the legacy backend with phrase tagging, incident detection and a verdict per case. Generation two runs in the new backend with a scheduled workflow over every enrolled brand. Both hand the actual classifying to the data team's functions. Turning the new generation on for an account changes what people see, not what runs.

| | V1 | V2 |
| --- | --- | --- |
| Produces | Phrases tagged by category, incidents, a case verdict | One leaf item per tag, with severity |
| Taxonomy | Copied from an industry template per brand | Grown by the AI, edited by merchants |
| Trigger | Inline at import and submit, catch-up batch jobs, step functions | One loop on a fixed interval over all enrolled brands |
| Screens | Older analytics tabs | Inbox when the switch is on, tag automations, chat |

```mermaid
flowchart TD
    FB["Feedback: reviews, surveys, cases, chats"] --> G1["Generation one: legacy backend"]
    FB --> G2["Generation two: new backend, scheduled loop"]
    G1 --> DT["Data team classifier functions"]
    G2 --> DT
    SW{"Per-account display switch"} -->|"chooses what screens read"| SCR["Screens"]
    G1 -.-> SCR
    G2 -.-> SCR
```

*Both generations always run; the display switch only changes which output screens read.*

## Lessons

1. **The display switch is not the pipeline switch.** A per-account setting chooses which generation a screen reads. No write path reads it. So "V2 on" does not turn V1 off, and V2 accounts keep paying for V1 work.
2. **Several surfaces, several independent switches.** Inbox, management screen, analytics tabs, home summary, chat and automations each pick a generation by a different setting. Draw the table of "who reads what, chosen by what" before changing any one.
3. **Names lie.** A "v2" in a V1 name (a table, a flag, an analytics folder) referred to a 2023 model, not the new generation. Name generations by what they are, not by a counter.
4. **One-way dependencies hide.** Cases reached V2 only after V1's case classifier called them feedback and wrote a row. When a staging table was empty, no case ever reached V2 and the error was swallowed.
5. **Async results come back through the database.** A step function invoked a lambda with a short client timeout and moved on; the lambda wrote its result to a status table, and a separate five-minute job ingested it. The status row is the only completion signal, so monitor that, not the invoke.
6. **"Classified" can mean "we looked".** A row with an extraction record and no mapping means nothing fit; refused rows were also marked and never retried. A SUCCESS batch is not proof every row was tagged.
7. **A hand-started scheduler is silent when it dies.** One workflow started by hand, with no supervisor and no schedule object, stopped on three failed reads of its enrolment row and stayed stopped for weeks. A code constant naming a different scheduler id than the one running means restarting under the code's id starts a second scheduler.
8. **Flag rows read differently.** For one flag a missing row enrols nobody; for others a disabled row means everybody. Write the semantics next to each flag.
9. **Unset env falls back unevenly.** An unset function name falling back to the dev pipeline writes to a staging database; another falling back to production. Fail closed on unset configuration.
10. **Time windows shape automations.** Tag-based automations measuring from submission time, not tagging time, mean a backlog drain never fires them.
11. **Idle deployed copies pile up.** Check invocation metrics for deployed-but-unused older copies before touching any of them.

Sources: Claude artifact (2026-11).
