---
date: 2026-08-01
tags:
  - Incidents
  - Migrations
---

# Incident lesson: a schema migration deadlocked against live traffic, and the first fix missed

**Date:** 2026-08

A deploy-time migration creating a table with two foreign keys lost a lock-ordering race against a continuous ingestion job. Postgres killed the migration, and the first fix changed a statement that had never run.

## Summary

| | |
| --- | --- |
| Impact | One migration in a five-file deploy batch failed; later migrations were blocked until a rerun. |
| Root cause | `CREATE TABLE` with foreign keys to two hot tables takes locks on both; a concurrent insert took the same two locks in the opposite order. |
| Resolution | A rerun succeeded about 17 minutes later, because no conflicting insert was in flight. |
| Real status | The race was never removed. It only lost its coin flip. |

## Mechanism

Creating a table with a foreign key locks the referenced table. An insert into a table that references the same two tables locks them too, in its own order. Two transactions, two tables, opposite order is a deadlock. Postgres detects the cycle after `deadlock_timeout` (1 s by default), aborts one transaction, and logs it as an error even with lock-wait logging off. Here it chose the migration.

The Postgres log names relations by OID, which makes the diagnosis conclusive: resolve each OID with `SELECT relname FROM pg_class WHERE oid = ...` and you can read off who held what.

```mermaid
sequenceDiagram
    participant M as Migration
    participant A as Hot table A
    participant B as Hot table B
    participant I as Ingestion insert
    M->>A: lock (foreign key)
    I->>B: lock
    M->>B: wait for lock
    I->>A: wait for lock
    Note over M,I: cycle detected after deadlock_timeout
    A-->>M: Postgres aborts the migration
```

*Opposite lock order between the migration and a concurrent insert produces the deadlock.*

## What went wrong in the diagnosis

Three plausible theories were all wrong, and all had been built on a misleading comment:

- **"The `DROP TABLE` at the end blocked it."** The file ran as one statement; the deadlock occurred on a lock requested at the top. The DROP was never reached, yet the fix removed it and the PR description recorded the wrong reason.
- **"A statement timeout crash-loop."** The runner sets one, but the log showed one deadlock and no timeout.
- **"The batch is atomic, so a failure rolls back the rest."** A header comment said so. The ledger showed earlier migrations committed. The wrapper held only an advisory lock; migrations ran on separate autocommit connections. Later files were blocked only because the runner rethrows.

## Lessons

- **Read the evidence before the code.** The database log and the migration ledger settle questions that code reading only speculates about.
- **A fix that changes code which never executed is not a fix.** Confirm the changed statement was on the failing path.
- **Do not trust comments that describe guarantees.** Verify atomicity against the ledger.
- **Lock ordering, not duration, causes deadlocks.** `lock_timeout` does not help; Postgres already detects the cycle.
- **Migrations that add foreign keys to hot tables race with live traffic.** Options: run during a quiet window, retry on `40P01` (deadlock detected), take the referenced-table locks in a known order at the start, or add the constraint `NOT VALID` and validate separately.
- **Transient errors need retry, not redesign.** A single deadlock is expected and retryable; rerunning is the correct response, but record that the race still exists.
- **Check every environment.** Another region had not yet run the batch, so the same race remained open there.
- **Turn on enough logging.** `log_lock_waits` was off, so ordinary waits left no trace; only the deadlock was recoverable.

Sources: Claude artifact (2026-08).
