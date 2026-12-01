---
date: 2026-07-01
tags:
  - Architecture
  - Workflow engine
---

# Design patterns for a workflow engine built on a durable-execution runtime

**Date:** 2026-07

Lessons on passing data between nodes, suspending and resuming, and the failure modes that stay silent, from building a visual automation builder on top of an off-the-shelf durable workflow engine.

## Shape of the system

A merchant draws a flowchart. The backend stores it as a flat list of nodes, compiles it into the runtime's flow format when an event matches, and hands it to a durable-execution engine that handles waiting, branching and retries. Whenever a step must do real work it calls back into an existing service over HTTP. Four roles keep it simple:

| Role | Job |
| --- | --- |
| Builder UI | Where the flowchart is drawn |
| Orchestrator service | Stores workflows, matches events, compiles, tracks runs |
| Durable runtime | Timing, waiting, branching, retries |
| Existing backend | Performs the side effects |

The rule that holds it together: the runtime never touches the application database. Steps are thin proxies to an internal HTTP endpoint.

```mermaid
flowchart LR
    UI["Builder UI"] -->|"draws flowchart"| ORC["Orchestrator service"]
    EV["Event"] --> ORC
    ORC -->|"compile and start"| RT["Durable runtime"]
    RT -->|"HTTP call per step"| BE["Existing backend"]
    BE -->|"side effects"| DB[("Application database")]
    RT -. "never touches" .-> DB
```

*The four roles: the runtime only calls the existing backend over HTTP and never reaches the database.*

## Passing data between nodes

### Nodes act on a record, they do not hand each other anything

Three data sources reach a node: a snapshot taken at trigger time, the node's own settings fixed at publish time, and the outputs of earlier steps. The first two are fixed; only outputs grow during a run, and almost nothing reads them. Instead each node re-reads the record it acts on from the system of record when its turn comes. The arrows on the canvas carry order, not data.

This is a good default. A workflow can wait three days and still act on today's state, and there is no stale-copy problem. The cost: when a step needs a value an earlier step computed, there is no general mechanism.

### Pass a handle, not a payload

The one real wire between two nodes (assign a user, then notify whoever was just added) carries a single generated id. The first step stamps the rows it created with that id and returns it; the second uses it to look those rows up again. The data stays in the database; only a pointer crosses the node boundary. Keep that as the rule for any future node outputs.

### Reference forms: one works, the others fail silently

Runtimes evaluate step-input expressions as raw JavaScript or similar. In ours only one way to reference an earlier step resolved:

| Form | Outcome |
| --- | --- |
| Dot access on a valid identifier (`results.node_abc.field`) | Works at any upstream distance |
| Bracket access with the raw id (`results['abc-123'].field`) | Resolves to an empty object; the dependency resolver never wires it, no error |
| Dot access on a raw UUID | Syntax error (hyphens, leading digit) |
| "previous result" shortcut | Only the immediately preceding step |

So every step that must be addressable is relabelled to a valid identifier at compile time, and the compiler is the single place that knows both names. Steps that other code addresses by raw id (for resume) keep it, which makes their outputs unreadable downstream. Decide per step kind which name it needs and write that down.

### Verdicts cross a branch, values do not

A conditional that reads live state fetches it in an injected step, and the branch expression consumes the result. The branch knows the verdict; later steps cannot read the fetched value. Threading it through needs a compiler change plus a new named input on the target step, not a config option. If a design needs "the fetched value in an email body", plan for that from the start.

### Binding is by name with nothing checking it

The compiler's input key, the producing step's return field and the consuming step's parameter are three spellings of one name. Rename one and the argument arrives empty with no build error; the consumer may even report success having done nothing. Mitigations: a shared constant or schema, a contract test that deploys and asserts the inputs resolve, and consumers that fail loudly on a missing required input.

### Build a general data-passing layer in the right order

Where a layer for author-written references is half-built but has never run, resist building on top of it. A sensible order: (1) make the existing mechanism work and prove it by rebuilding the one hand-made wire on it; (2) pin each run to the definition it started with, so a reference cannot dangle when the workflow is edited mid-run; (3) one addressing scheme for the three sources; (4) a picker in the builder limited to nodes guaranteed to have run (most of the effort); (5) data nodes (fetch, synchronous webhook, script, which needs an isolation decision first). Keep re-reading the record as the default so migration is additive.

A spike that proves the idea can be small: fix the reference emit, add a fetch node and a webhook node, author one test workflow through the API on a test account, and check that live values arrive and that a wrong reference is rejected at save. No schema changes needed.

## Suspend and resume

### The asynchronous gap is a design problem, not a detail

When a step queues work that another job performs later (a reply goes into a queue and is sent minutes later), "I asked" and "it happened" are different moments. Two ways to model it:

- **Two steps:** the action, then an explicit "wait until done" step. It exposes the mechanism to every author, needs validation to stop people forgetting it, and silently stops protecting if another step is inserted between them.
- **One step that completes when the work completes:** the action's meaning is "this has happened". Nothing to forget, correct for every following step, and it matches what users already assume.

Prefer the second unless users genuinely need to continue without waiting; if they do, make it an option on the step.

### Confirmation must identify what it confirms

A completion signal that says only "something finished for case X" will release every waiting step on that case. Carry the identity of the specific step that asked, and handle a missing identity conservatively: one waiter means continue, several means do nothing and log. A visible timeout failure beats a guess that proceeds on an unconfirmed state, which nobody sees.

### Two names for one step

If the store uses one id and the runtime needs another, the resume call must translate, and a test should assert the two differ so no one later "tidies" them into one. This is dangerous mostly because of how failure is handled.

## Failure modes that stay quiet

- **Fire-and-forget resume calls.** If a resume failure is caught and logged and the endpoint still answers OK, the symptom appears only when the wait times out, often a day or more later. Alert on "skipped resume" log lines, and verify downstream state rather than whether the run looks green.
- **Signed resume endpoints.** If the runtime requires a signed URL for resume, an unsigned call can 404 and be treated as "not found, skip".
- **No push completion.** If the runtime does not notify you when a job finishes, a poller is the only thing writing terminal status; if it stops, every run looks stuck as running. Treat that cron as a critical dependency and monitor it. See [Monitoring a multi-service workflow pipeline](monitoring-a-workflow-pipeline-end-to-end.md).
- **Compile at trigger time.** "Enabled" is not "working": a workflow that cannot compile looks healthy in a list and fails on the first real event. Compile on save or add a dry-run check.
- **Config frozen at deploy.** Static values are baked into the deployed flow, so editing a node needs a recompile and redeploy.
- **Placeholder fields.** Trigger-time fields that cannot be derived from the event but are present with a constant value make conditions on them vacuously true. Remove them or fail loudly; point authors to a live-fetch equivalent.
- **Failure alerting only in production.** If the error handler is attached only in prod, a clean staging soak proves the flow ran, not that a failure would page anyone.
- **Starved gates.** If another system races you to do the same action first, your marker is never stamped and no resume is published, so the gate waits until timeout. Test on an account with no competing rule.
- **Two switches with opposite failure directions.** A gate that fails open on one side and closed on the other makes "off" not a safe resting state, and different JSON shapes make editing one in the other's format silently disable it.
- **Sizing the timeout.** A wait for an asynchronous dependency should outlast that dependency's full retry schedule, and should end in a failure a human can see, leaving the record open rather than half-processed.

## Deduplication and claims

Claim the run row before calling the runtime, with partial unique indexes (one per event, one active run per workflow and record). Duplicate event publishes then collapse at insert time and the losing claimant never starts a job.

Sources: Claude artifact (2026-07)
