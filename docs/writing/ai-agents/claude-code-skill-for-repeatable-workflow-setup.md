---
date: 2026-10-27
tags:
  - AI agents
---

# Encoding a repeatable process as a Claude Code skill (building automations from a mapping sheet)

**Date:** 2026-10-27

A team turned a one-off escalation process into a Claude Code skill so anyone on the pod can repeat it, and the first run immediately surfaced the blockers a hand-built workflow would have hidden.

## The skill

A skill, `create-automation-workflow`, was added to the back-end repo. It writes down the process used for a recent customer escalation. To use it, open Claude Code in the repo and ask it to build or change a workflow with that skill. Automation-related docs were added to the repos at the same time, so other teammates can pick the work up.

## Guardrails built into the process

- **Build from the source of truth.** Workflows are generated from the customer's mapping sheet, not clicked together by hand.
- **Start disabled.** Every new workflow is created switched off.
- **Independent checks before go-live.** Verify both the saved data and the builder screen, separately.
- **Human sign-off.** Switching a workflow on needs a person's OK.
- **Reversible.** It can be switched back off.

```mermaid
flowchart LR
    A["Mapping sheet"] --> B["Skill builds workflow"]
    B --> C["Created disabled"]
    C --> D["Check saved data"]
    C --> E["Check builder screen"]
    D --> F{"Human sign-off"}
    E --> F
    F -- "approved" --> G["Enabled"]
    G -- "reversible" --> C
```

*The guardrail path from spreadsheet to a live workflow.*

## What the first run found

Running the skill over the first customer ticket produced blockers before anything was built:

- **A role in the sheet did not exist.** The sheet's Level 1 action sends to roles (for example field or franchise business partners) that the customer's account does not have, so the action could not be built as written.
- **Taxonomy mismatch.** The sheet used about 100 categories from the customer's previous ticketing tool; the platform only receives about 75 flat tags. Two independent mappers plus an LLM judge matched them: about a quarter exact, under half likely, a quarter weak, and a handful with no tag at all.
- **Most Level 4 cases cannot be routed by tag.** Replaying a month of real cases through a draft routing per level showed:
  - 69% of Level 4 cases cannot be told apart; a single tag can cover four sheet rows with different actions.
  - 19% go to a first-party delivery matrix that is not defined.
  - Only a small remainder maps to a single sheet action.
- **Levels 1-3 overlap existing automation.** They are almost all "send to the restaurant", which could be built today, but they overlap an SLA ladder that already emails those cases after 24 hours.
- **Data oddity.** One Level 1 case carried every tag.

## Takeaways

- Replaying real historical data through a draft routing is the fastest way to find out whether a spreadsheet spec is actually implementable.
- Using independent mappers plus a judge gives a confidence grade (exact / likely / weak / none) instead of a false sense of a clean mapping.
- Defaulting to "disabled, verified twice, human enables" makes it safe to let an agent do the build.

Sources: posted 2026-10-27 in an internal Slack channel (automation / data enrichment pod), with thread replies the same day.
