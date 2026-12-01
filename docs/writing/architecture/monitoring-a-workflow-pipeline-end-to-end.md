---
date: 2026-08-02
tags:
  - Architecture
  - Monitoring
  - Workflow engine
---

# Monitoring a multi-service workflow pipeline: map every hop, then pick the right mechanism

**Date:** 2026-08-02 to 2026-08-06

A method for deciding what to monitor in a pipeline that crosses several services (ticket event, rule match, workflow engine, action, reply), and for watching a migration from an old automation engine (V1) to a new one (V2) without a customer noticing first.

This is the public, generalised version of an internal audit done in August 2026. Production volumes, schema details, endpoint inventories and open gaps were left out; the method and the lessons stay.

## Headline: we were blind for most of the hops

The audit walked the pipeline hop by hop: form submission, event published, event received by the new backend, whitelist check, workflow match, compile and deploy, engine job started, action step calls the legacy backend, scheduler row written, reply dispatched, run resumed, ticket status changed.

Observability could see the first five hops. Almost everything after "a workflow matched" emitted nothing searchable. The hop where the reply actually goes out was logged only in the cloud provider's own log service and was never forwarded to the observability platform.

**Lesson:** before writing any monitor, draw the chain and mark, per hop, where (if anywhere) it is visible. The gaps are usually where the real risk is.

```mermaid
flowchart LR
    subgraph SEEN["Visible in observability"]
        H1["Form submission"] --> H2["Event published"] --> H3["Event received by new backend"] --> H4["Whitelist check"] --> H5["Workflow match"]
    end
    subgraph BLIND["Blind spots"]
        H6["Compile and deploy"] --> H7["Engine job started"] --> H8["Action calls legacy backend"] --> H9["Scheduler row written"] --> H10["Reply dispatched"] --> H11["Run resumed"] --> H12["Ticket status changed"]
    end
    H5 --> H6
```

*Observability saw the first five hops; almost everything after a workflow matched emitted nothing searchable.*

## Five things that make a log platform lie

1. **A forwarder can flatten the `service` tag.** When everything arrives through one log forwarder, nearly every event carries the same service name. Filter on the log-group attribute instead.
2. **`console.*` output is not parsed by level.** A `console.warn` can land as `info`, so a warn/error monitor never fires. Match the literal message instead. A bare "status is error" monitor is usually useless too: baseline noise runs to thousands a day.
3. **Self-hosted community editions often lack alerting.** The workflow engine's open-source edition had no built-in critical alerts or workspace error handler, so every signal from it needed a poller we had to build.
4. **The warehouse lags.** A warehouse that is around two hours behind is fine for baselines, funnels and migration progress, never for real-time alerting. Queries against the operational database itself do not have that lag.
5. **A code path that has never run in production cannot have a meaningful threshold.** For a leg of the new engine that had zero traffic, the right "monitor" was a first-fire notification, not an error-rate alert. Every V2 monitor also had to filter by feedback type, or traffic from the one type already live would trigger it constantly.

## Audit what exists before adding more

- **Enumerate monitors, then grep their query bodies.** The monitor list's free-text search does not match query text and under-reports. Out of several hundred monitors, none covered the automation chain.
- **Check that dashboards actually work.** The only dashboard touching the new backend filtered on a field that did not exist there, so its widgets were silently empty.
- **Test the failure hook end to end.** The engine's single native failure hook pointed at a chat channel that did not exist (an underscore where every sibling channel used a hyphen). Every production flow failure since launch had been dropped. Do not count a failure handler as coverage until you have seen it deliver.
- **Look for alerting substrates you already have.** The analytics (dbt) project already ran hourly against the operational database with alerting wired up, and the new backend already had a custom-metric pipeline driven by existing crons. Both were reusable.

## Pick the mechanism by what it can see

| Mechanism | Use it for | Do not use it for |
| --- | --- | --- |
| Log monitor | Something a service said | Hops that never log, or unparsed `console.*` lines |
| Log-to-metric alert | Rates and trends on lines that exist | Flat thresholds on a daily-cycle signal. Hourly intake varied by more than 1,000x, so a flat floor would false-fire on almost half the hours |
| Cloud metric alarm | Function errors, duration, dead-letter queue depth | Metrics that are structurally zero (see below) |
| Hourly data test (dbt) | Invariants about persisted state: duplicates, orphans, stuck rows, impossible enum values, both engines active on the same item | Sub-hour latency, or in-flight state that never lands in a table |
| Custom metric from a 5-minute cron | Per-engine throughput that you can graph and run anomaly detection on | Row-level detail |

**The key asymmetry: log monitors see what was said; data tests see what is true.** When most of the blindness comes from missing log lines, tests against persisted state route around the gap instead of waiting for new instrumentation.

### Metrics that are always zero

The reply-dispatch state machine used a distributed map that tolerates 100% item failure, and each item caught task errors into a pass state. Item failures became successes, so the "executions failed" metric was always zero. Alarm on function errors and duration instead. When the audit looked, maximum function duration was sitting right at the timeout, while the average was a few seconds.

### Error-rate alarms beat error-count alarms

A plain "errors above zero" alarm on the dispatch function would have fired many times an hour against its normal baseline. An error *rate* over a few consecutive windows, set well above the measured baseline, is quiet until something actually changes.

## Migration safety: the failure that throws no error

A migration's likeliest way to hurt a customer is silent: **an old rule is switched off before the new engine covers it, and nothing errors. The system just does less.**

So the most valuable monitors were volume floors, not error alerts:

- **Count actions per engine** (auto-respond, auto-assign, auto-resolve), tagged by engine and region, as one metric with tags rather than one metric per combination. A single monitor grouped by engine and region then covers everything, and a new feedback type needs no new metric.
- **Alert on a floor for the old engine**, set at roughly half the observed daily minimum and evaluated over a daily window, because the signal follows the day.
- **Notify on the new engine's first fire.** A zero baseline turns that into a positive signal.
- **Track migration progress as a graph, not a spreadsheet.** Emit "enabled rules" per engine. Check the denominator too: the respond rules everyone was tracking were roughly 1% of the assignment rules, which had not been counted at all.

### Telling the engines apart

Per-engine counting needs a marker on every row each engine writes. Two traps showed up:

- **The marker had inconsistent casing across tables** (`V2` in one, `v2` in another). A case-sensitive query returns zero forever and reads exactly like "the new engine never ran". Normalise with `lower()` in every counter.
- **Some tables carry no marker at all.** The reply table could not say which engine sent a reply. Count duplicates from the reply table, and attribute them by joining back to a table that does carry the marker.

### Safety checks worth running hourly

- End-to-end funnel (submission, scheduled action, reply sent) against its measured settled-day floor.
- More than one automatic reply on the same submission.
- Any failed scheduler row, where the true baseline is zero.
- Overdue backlog in the scheduler.
- Old and new engine both enabled for the same form. They shared a dedupe key, so the new engine's reply silently did nothing and its step hung until timeout.
- Workflow nodes whose action type is not a real enum value. A migration script wrote raw SQL past API validation, so typos would compile into a missing script.
- Workflows with no scoping criteria. API validation blocked this, but the raw-SQL migration path did not, and an empty filter means "match everything in the brand".
- Runs alive longer than any legitimate wait. **Add the waits up:** a time delay of up to 48 hours followed by a 36-hour reply timeout means a healthy run can sit for about 84 hours. A 37-hour threshold would page on every long-delay rule.

The limit of the hourly route: a duplicate reply has already been sent by the time a data test sees it. Data tests catch classes of breakage and gate the migration. Latency-sensitive failures still need real-time alarms.

## The engine needs a poller

Nothing from the self-hosted engine reached the observability platform. The plan was in two steps:

1. A canary that needs no credentials: the version endpoint should return 200, and two consecutive failures alert.
2. A small cron that polls and emits metrics: instance health and active-worker count, failed top-level flows, failed action steps, suspended jobs nearing their timeout, and completed jobs per hour. **A silent engine looks exactly like a healthy idle one**, so alert on zero completions during business hours.

Polling for suspended jobs nearing their timeout was the only early warning for a whole class of silent failures. Those failures look like healthy waiting jobs until the timeout fires.

## Readings that lie

1. **Queue-count endpoints under-report.** They exclude running, suspended and future-scheduled jobs (every sleep, wait and retry backoff), so a workspace full of in-flight flows can report zero. Poll jobs, not the queue.
2. **A suspended step can show up on the next step.** "Step N succeeded, step N+1 waiting" may really mean parked after step N.
3. **Run status lags** when a sync cron is the only thing that writes it. If the cron breaks, runs read "running" forever.
4. **Event waits with no timeout never fail.** They never fire the failure hook and never change the run status. Only an age query finds them.
5. **Check the warehouse watermark** before trusting any warehouse number.

## Order of work

Order by value per hour of effort, not by severity:

1. Fix what is broken regardless of monitoring, such as a failure hook that discards failures. Monitoring a chain that drops its own errors is wasted effort.
2. Land per-engine counters. That alone answers "is the old engine still working, is the new one working", per action and region.
3. Wire the cheap monitors that run on infrastructure you already have and have a measured or true-zero baseline. They need no soak period.
4. Add the hourly safety tests as the ramp starts; they arm themselves as new-engine traffic appears.
5. Build the engine poller last. It is the most valuable piece and the most work, and the only one that needs new infrastructure.

## Method

Read-only access throughout: the observability platform through its MCP server, the cloud CLI in two regions, the warehouse for old-engine baselines, and a code read across the backend repositories and the analytics project. Anything that could not be validated against live data was marked as such, so it would be smoke-tested before becoming an alert.

Sources: 2026-08-06 (measurements taken 2026-08-02 to 2026-08-05), internal Notion.
