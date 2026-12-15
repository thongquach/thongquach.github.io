---
title: Migrating customer automations to a new workflow engine
description: How I moved customer automation rules from a legacy engine to a new visual workflow engine at Momos, with parity fixes, safe rollback and monitoring.
---

# Migrating customer automations to a new workflow engine

<div class="tq-cs-meta" markdown>
- **Role** Owned the migration, plus the workflow builder it moved customers onto
- **When** 2026-08 to 2026-12
- **Stack** NodeJS, React, a durable workflow engine, SQL, dbt data tests
- **Result** About 30 parity fixes, retry-safe run starts and the first merchant accounts live on the new engine
</div>

<div class="tq-stats">
  <div class="tq-stat"><strong>~30</strong><span>parity fixes so the new engine behaves like the old one</span></div>
  <div class="tq-stat"><strong>5</strong><span>per-account migrators: cases, reviews, surveys, messages, assignment rules</span></div>
  <div class="tq-stat"><strong>0 of 581</strong><span>runs duplicated or failed after run starts became retry-safe</span></div>
</div>

## The problem

At Momos, restaurant brands use automation rules to handle customer feedback. A rule might assign a complaint to a manager, send an automatic reply, or close a case. These rules run all day without anyone watching.

The old rule engine was being replaced by a new visual workflow builder (called Automation 3.0). Customers draw a flowchart, and a durable engine runs it. "Durable" means it can wait three days and still pick up where it stopped.

Moving live rules to a new engine is risky. The worst failure is quiet. If an old rule is switched off before the new engine covers it, nothing shows an error. The system just does less, and a customer finds out first.

## What I did

I treated it as a safety project first and a feature project second.

1. **Audit before building.** I started with audits of the old behaviour. They cut hundreds of suspected gaps down to the real ones. That kept the work focused.
2. **Fix parity gaps.** I made about 30 fixes so the new engine matched what the old one did.
3. **Migrate per account.** I wrote a migrator for each feedback type (cases, reviews, surveys, messages) and for assignment rules. I also added a convertibility report that says which rules can move, and a rollback plan.
4. **Run both engines side by side.** During the move, old and new engines ran at the same time. One trap: if both were enabled for the same form, they shared a duplicate-check key, so the new engine's reply silently did nothing. I made that a check to run every hour.
5. **Watch for silence, not just errors.** I mapped every step from "form submitted" to "case status changed" and marked where monitoring could see it. Only the first five of twelve steps were visible. I designed counts per engine and floors for the old engine, plus hourly data checks on the stored results.
6. **Freeze and hide the old engine.** After adversarial review rounds (reviews that try hard to break the change), I feature-froze the legacy engine and hid it for new accounts.

```mermaid
flowchart LR
    A["Audit old behaviour"] --> B["Parity fixes"]
    B --> C["Per-account migrators with report and rollback"]
    C --> D["Both engines run side by side"]
    D --> E{"Checks and review rounds pass?"}
    E -->|"yes"| F["Freeze legacy engine, hide for new accounts"]
    E -->|"no"| G["Roll back and fix the gap"]
    G --> B
```

*Rollout path: the legacy engine is frozen only after the checks and reviews pass.*

### How the monitoring worked

The key idea: logs show what a service said, while data tests show what is true. Many steps never wrote a log line, so the design tests the stored data instead. This part is a plan from my audit, not a list of shipped alerts.

- **Volume floors.** Count actions per engine (reply, assign, resolve), and alert if the old engine falls below a floor, because a drop could mean a rule was switched off too early.
- **First-fire notice.** A new engine path with no traffic yet has no useful threshold, so its first real run is the signal.
- **Hourly data tests.** Examples: more than one automatic reply to the same submission, both engines enabled on the same form, and runs alive longer than any legitimate wait.
- **A poller for the engine.** A silent engine looks like a healthy idle one, so I planned a small job that alerts on zero completed runs during business hours.

One detail I check carefully is time. A delay of up to 48 hours followed by a 36-hour reply timeout means a healthy run can live about 84 hours. An alert set at 37 hours would page constantly.

### Support tool

I also built a self-service tool so Support can check an account, switch it over and undo it. It has a dry run and one-click undo, and it sits behind a human review step.

### Going live

Before moving any merchant, I closed the last gaps and proved the new engine on real traffic.

- **Audit of 42 legacy behaviours.** For each one I recorded whether the new engine matches it or deliberately differs. After the parity release, a 48-hour production watch stayed green: 32 checks, no failed runs, no alerts.
- **One rulebook for every feedback type.** Every run now checks the same gates when it starts: was automation switched on before this ticket arrived, and is the ticket inside the age and notice windows the legacy engine used. A run that should not act ends as a designed skip, which raises no error alert.
- **Retry-safe run starts.** Each start carries one event id, so a retried message cannot start a second run. Across the first 581 runs there were no duplicates and no failures.
- **Scale test.** A brand with 6,659 workflows took 11 s per case, past the caller's 10 s limit, because each event wrote a 19.6 MB log line. After capping that line at about 16 KB, a brand with 2,159 workflows evaluated in under 100 ms. I set the per-brand limit from that measured range.
- **Catching bad rules before they moved.** The legacy editor had saved 27 assignment rules with an empty form list. The old engine read that as "match nothing", but the new one would have read it as "match everything" and assigned every case. I traced the cause to a slow-loading page and kept those rules out of the migration.
- **Waves.** First internal accounts, then merchant accounts in small waves on US production, each switched over through the Support tool with the legacy rules turned off.

## Results

| | Before | After |
| --- | --- | --- |
| Rule engine | Legacy rule engine | Visual workflows on a durable engine |
| Gaps vs old behaviour | Hundreds of suspected | About 30 real ones, each fixed |
| Visibility of the reply pipeline | 5 of 12 steps visible | An alert on every failed run, plus per-engine counts, volume floors and hourly data checks designed |
| Duplicate or failed runs | Retries could start a second run | 0 of the first 581 runs |
| Merchant accounts on the new engine | None | First waves live on US production |
| Switching an account | No migration path | Convertibility report, rollback plan, Support tool with dry run and undo |
| Legacy engine | Open to new features | Feature-frozen and hidden for new accounts |

## What I learned

- **Silent failure is the real risk in a migration.** Error alerts catch loud breakage. Volume floors catch "the system quietly does less".
- **Map the chain before writing monitors.** Drawing every step and marking what is visible showed that most of the risk sat in the blind spots.
- **Test the failure path before trusting it.** The audit found the engine's only failure hook pointed at a channel that did not exist, so every failure had been dropped. A handler is not coverage until you have seen it deliver.
- **The same input can mean opposite things in two engines.** An empty list meant "nothing" to one and "everything" to the other. Check what the data means, not just its shape.
- **Make every move reversible.** A report, a dry run and an undo made it safe to go one account at a time.

## Read more

- [Design patterns for a workflow engine built on a durable-execution runtime](../writing/architecture/durable-workflow-engine-design-patterns.md)
- [Running two generations of a classification pipeline in parallel](../writing/architecture/running-two-generations-of-a-pipeline-in-parallel.md)
- [Monitoring a multi-service workflow pipeline](../writing/architecture/monitoring-a-workflow-pipeline-end-to-end.md)
- [Filtering by rule instead of by list](../writing/architecture/filtering-by-rule-instead-of-by-list.md)
- [Momos achievements](../achievements/momos.md)
