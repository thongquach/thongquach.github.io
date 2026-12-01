---
date: 2026-09-30
tags:
  - CI and tooling
  - Performance
  - Testing
---

# Speeding up CI across four repos: two rounds, timings and risks

**Date:** 2026-09-30 to 2026-10-29

Slow CI slows development and hot-fix releases. Two rounds of changes, each reviewed by two independent AI reviewers with all checks green, cut PR wait times across the web frontends and the legacy backend.

## Round 1 (October 2026)

| Repo | Change | Before | After | Risk |
| --- | --- | --- | --- | --- |
| FEv1 | Jobs no longer wait for `install`; lighter Cypress compile | Cypress tests 15-20 min; job 17-22 min; PR wait ~13.5 min | Tests 7-8 min; job ~9.5 min; PR wait ~9.5 min | None for the app; only CI and test config |
| FEv2 | Merchant Portal unit tests run in 2 shards; date library imported by subpath | Test step 11-18 min; job 11-13.5 min | ~5 min per shard; job 8.5-9 min. The import change alone made the suite ~25% faster | Low; only imports change, tests, type-check and prod builds pass |
| BEv1 | The swc and ts-jest suites run in parallel, more caching | PR wait median -1.5 to -2 min; p90 24 -> 17 min | ts-jest now runs alongside swc (~7 min) instead of after it | None for the app; the same tests run as on master |
| BEv1 | Format and lint check only changed files, falling back to the whole repo when a config could affect every file | Build and Lint 10-14 min | ~4.5 min where `tsc` comes from cache; frees ~7 CPU-minutes per PR on shared runners | Low; master pushes still check everything, and a broken file was shown to fail |

## Round 2: four small PRs

These change only CI and tests, nothing in the product.

| Repo | Change | Effect | Risk |
| --- | --- | --- | --- |
| FEv2 | A heavy test group runs in its own job | PR checks ~8 min instead of 13 | Very low; CI config only |
| FEv2 | Tests stop loading a large date library they do not need | Each test shard roughly 2x faster | Low; test config only. A future library upgrade could silently undo the speed-up, though tests would still pass |
| BEv1 | Fixed a flaky permissions test that forced reruns of the ~12 min test job | Fewer reruns; the test now uses smaller sample data | Low; tests only |
| BEv1 | The Lambda test job reuses the cached build instead of rebuilding | ~11.5 -> ~5.5 min | Low to medium; CI only, falls back to a full install if the cache is missing |

![Bar chart of round 2 CI times before and after: FEv2 PR checks 13 to about 8 minutes, BEv1 Lambda test job about 11.5 to about 5.5 minutes](../assets/speeding-up-ci-round2-times.svg)

*Round 2 timings from the table above, in minutes.*

## Follow-up: branch protection must match the new jobs

Faster CI is only useful if merges are actually gated by it.

- **Make lint required on FEv2's main branch** with a ruleset. The required check names must match exactly what CI reports (including any emoji in the job names), or every PR stays stuck on "Expected - Waiting for status to be reported".
- **Make unit tests and type-check required too.** Main had stayed red on unit tests for seven consecutive pushes and nothing blocked the merges.
- **When tests are sharded, require the aggregate job** ("Unit tests") instead of the individual shard checks, so the ruleset does not depend on the shard count. Update the ruleset through the GitHub API and verify with the branch rules endpoint.

## How to find the slow part first

Measure before changing anything. A review of four repos used the CI provider's API over roughly the last 300 pull-request runs per repo and looked at three things:

- **Critical path.** The wall time from the first job queued to the last job finished, median and p90, successful runs only. The long pole is the job that finishes last; speeding up any other job changes nothing until it becomes the longest.
- **Where the minutes go inside the long pole.** Per-step timings from job logs (logs expire after about two weeks, so capture them early).
- **What happens after green.** The wait for a human review after the last green run was as long as, or longer than, CI itself in the frontend repos. CI cuts pay off mostly at p90 and in the re-push loop: one repo's slowest PRs pushed 8 times, each running the full pipeline.

Every proposed change was then attacked by independent reviewers against the workflow files and tool documentation. Roughly a third of the first-pass ideas were refuted (see below), which is the cheapest way to avoid shipping a no-op.

```mermaid
flowchart LR
    subgraph Before
        I1["install (gate)"] --> T1[tests]
        I1 --> L1[lint]
        I1 --> B1[build]
    end
    subgraph After
        C["cache restored per job"] --> T2[tests]
        C --> L2[lint]
        C --> B2[build]
    end
```

*Dropping the serial install gate: each job restores the shared dependency cache itself, and the slowest job sets the wall time.*

## Findings worth generalizing

- **Runner variance can dwarf test time.** The same end-to-end suite ran about 3x slower on some pods, and the same cache tarball extracted 3x slower on some pods. A step that "takes 8 to 25 minutes" is a capacity problem, not a test problem. Add a 2-second diagnostic step (CPU count, cgroup limits, throttling counters, disk) to long jobs before tuning anything.
- **A serial `install` job is often a tax.** If every downstream job already restores the same dependency cache, a gate job adds a scheduling hop and an image pull for nothing. Keep one job that saves the cache on the default branch.
- **Superseded runs waste 6 to 15% of runner minutes** when there is no `concurrency` group. Cancel only pull-request runs; default-branch and release runs seed caches and must finish.
- **A `push` trigger on every branch duplicates the PR run.** Restrict it to the default and release branches.
- **Post-merge jobs that always fail are expensive noise.** One workflow slept 20 minutes, then failed on every merge for two weeks. Disable broken workflows until fixed.
- **A cache setting for the wrong tool version silently does nothing.** A `cache: { type: 'filesystem' }` block was ignored because the installed bundler was one major version too old to read it. Check that the cache directory is actually written. The loader-level cache (for example babel-loader's) was the one that mattered.
- **Import cost, not test code, dominates large unit suites.** One suite spent about 5x more cumulative time importing modules than its wall time. Replacing a single barrel import (a date library's locale barrel) with subpath imports made it about 25% faster. Turning off test isolation globally was faster still but broke hundreds of tests; use it per project for pure node tests only.
- **Sharding has a floor.** Each shard repeats setup and pod scheduling. Shard only when tests dominate the job, and not a compile-heavy suite whose compile every shard repeats.
- **Lint and format only changed files on PRs** frees runner capacity, but the median wait barely moves if the type-check or build finishes last. Say which of the two you are buying.
- **Snapshots of incremental compiler state** (restored from object storage) can shorten cold builds across jobs. Verify that restored incremental output matches a clean build byte for byte, and fail closed to a cold build.
- **Check that your required checks actually gate merges.** One repo only required lint, so a PR with red type-check or red unit tests could merge. Faster CI is only useful if it is the gate.

## Ideas that were checked and set aside

- Sharding a compile-heavy browser test job: every shard re-runs the full compile and pays its own pod start, for a small gain at higher runner cost.
- A paid parallelization service whose record key was never actually configured.
- Splitting a build into its own job when that job is not on the critical path.
- A remote build cache when all jobs start at the same moment, so none can read what another writes. Letting PR runs save the cache under the existing key gives the re-push benefit without a server.
- Adopting a new all-in-one toolchain purely for CI speed when the repo already runs its parts. See [native-toolchain-typescript-7-oxc-vitest-5.md](native-toolchain-typescript-7-oxc-vitest-5.md).
- Adding a frozen-lockfile flag as a speed item: resolution was already skipped. Do it for hygiene only.

## Lessons

- Measure the critical path first; optimize only the long pole.
- Remove unnecessary job dependencies before optimizing tests: `install` gating unrelated jobs cost minutes on every PR.
- Shard long test suites, and add an aggregate check so protection rules stay stable.
- Check only what changed on PRs, but keep the full check on the default branch.
- Cache builds across jobs and keep a safe fallback when the cache misses.
- Fix flaky tests: each rerun of a 12-minute job costs more than the fix.
- Cancel superseded runs, and do not run the same checks on both `push` and `pull_request`.
- Treat required-check names as an interface. Renaming a job silently blocks merges.
- Validate every cache and tuning option by observing its effect; unsupported options fail silently.

Sources: Slack #engineering_general (2026-10-21 and 2026-10-29), plus branch-protection requests dated 2026-09-30, 2026-10-21 and 2026-10-22; Claude artifact (2026-10).
