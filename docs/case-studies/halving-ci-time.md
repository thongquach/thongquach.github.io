---
title: Halving CI test time
description: How I cut frontend test time by about half at Momos, by measuring first and changing only CI and test setup, never the product.
---
# Halving CI test time

<div class="tq-cs-meta" markdown>
- **Role** Owner of frontend CI/CD at Momos, working across the two web frontends and the legacy backend
- **When** 2026-09-30 to 2026-10-29, and a third round in December 2026
- **Stack** Cypress, unit test suites (swc and ts-jest), test sharding, dependency caching, self-hosted runners, GitHub branch protection rules
- **Result** About 50% less test time, with no change to the product; when the test suites doubled, a third round won the time back
</div>

<div class="tq-stats">
  <div class="tq-stat"><strong>~50%</strong><span>less test time across the frontend repos</span></div>
  <div class="tq-stat"><strong>11–17 → ~5 min</strong><span>unit tests in the second web app</span></div>
  <div class="tq-stat"><strong>~11.5 → ~5.5 min</strong><span>backend Lambda test job</span></div>
  <div class="tq-stat"><strong>17 → ~7 min</strong><span>legacy frontend PR wait after round 3</span></div>
</div>

## The problem

CI (continuous integration) is the set of automatic checks that run on every code change before it can be merged. When those checks are slow, every engineer waits, and urgent hot-fix releases wait too.

At Momos I reviewed the checks in four codebases and changed them in three: two web frontends and the legacy backend. I wanted to cut the waiting without risking the product. So I made one rule: change only CI and test setup, never the app itself.

## What I did

### 1. Measure before changing anything

I used the CI provider's API to look at about 300 recent pull-request runs per repo. For each one I asked three questions:

- **Which job finishes last?** That job sets the total wait. Speeding up any other job changes nothing.
- **Where do the minutes go inside that job?** I read step timings from the job logs.
- **What happens after the checks go green?** In the frontend repos, waiting for a human review took as long as CI, or longer.

I then had every proposed change challenged by independent reviewers. About a third of my first ideas were refuted, which is a cheap way to avoid shipping a change that does nothing.

### 2. Remove waiting that did not need to exist

```mermaid
flowchart LR
    subgraph Before
        I1["install (gate)"] --> T1["tests"]
        I1 --> L1["lint"]
        I1 --> B1["build"]
    end
    subgraph After
        C["each job restores the shared cache"] --> T2["tests"]
        C --> L2["lint"]
        C --> B2["build"]
    end
```

An "install" job ran first, and every other job waited for it. Each job could restore the same dependency cache itself, so I removed the gate. The slowest job now sets the wall time.

### 3. Split and shorten the long test jobs

- **Second web app:** I split the unit tests into 2 parallel shards. I also imported a date library by subpath instead of loading all its locales. That one import change made the suite about 25% faster.
- **Legacy frontend:** I made the Cypress browser tests compile less. Tests went from 15-20 min to 7-8 min.
- **Backend:** the two test suites now run in parallel instead of one after the other. Format and lint check only the changed files on pull requests, and still check everything on the main branch.
- **Backend Lambda job:** it reuses the cached build instead of rebuilding. If the cache is missing, it falls back to a full install.
- **Flaky test:** I fixed a permissions test that kept forcing reruns of a job of about 12 minutes.

### 4. Make the gates match the new jobs

Faster CI only helps if merges are actually blocked by it. On one repo the main branch had stayed red on unit tests for seven pushes in a row and nothing stopped the merges. I had lint, unit tests and type-check made required checks. When tests are sharded, I require the single combined "Unit tests" job, so the rule does not break when the shard count changes.

### 5. Round 3: when the gains wore off

Two months later CI was as slow as before. None of my changes had been undone. The test suites had simply doubled: the backend went from 728 to 1,451 test files, the second web app from 313 to 631, and the new backend from 272 to 663. More jobs per run also meant longer queues for the shared runners. And on the legacy frontend, the Cypress browser tests were still the last job to finish in every run, so the October work there never showed.

So I measured all four repos again and made a third round of changes:

- **Legacy frontend:** I replaced the Cypress browser tests with Jest. They were component tests, so they did not need a browser, and they now take about 3 minutes instead of 16. Switching surfaced 11 test files added since October that had never run in any CI job; I fixed them without changing what they assert.
- **Second web app and new backend:** I split the tests into more parallel shards. I also found that the shard setting was part of the build cache key, so each shard rebuilt everything. Fixing that cut the slowest shard from about 9 to 6 minutes.
- **Everywhere:** a new push to a PR now cancels the outdated run, and I removed jobs that only printed "skip" or repeated work done elsewhere. This frees the shared runners rather than shortening one PR.

An adversarial reviewer tried to break every change before its PR opened, and I dropped one change whose test run showed no gain.

Sharding is not free: the two sharded repos now use more runner minutes per PR, in exchange for a shorter wait. And the biggest delay was never CI. A merged change still waits 2 to 4 days for the weekly release.

## Results

| Area | Before | After |
| --- | --- | --- |
| Legacy frontend, browser (Cypress) tests | 15-20 min | 7-8 min |
| Legacy frontend, PR wait | ~13.5 min | ~9.5 min |
| Second web app, unit tests | 11-18 min | ~5 min per shard |
| Second web app, PR checks (round 2) | ~13 min | ~8 min |
| Backend, build and lint | 10-14 min | ~4.5 min |
| Backend, Lambda test job | ~11.5 min | ~5.5 min |
| Round 3, legacy frontend PR wait | ~17 min | ~7 min (early figure) |
| Round 3, second web app PR wait | ~13 min | ~9 min |
| Round 3, legacy backend PR wait | ~16 min | ~13 min |
| Round 3, new backend PR wait | ~8 min | ~6 min |

Across the frontend repos, test time fell by about half: browser tests from 15 to 8 minutes, and unit tests from 11-17 to about 5 minutes. The backend build and lint time applies when the type-check result comes from cache. Round 3 figures compare the week before the changes with PRs that ran on the new setup; the legacy frontend's is from only 7 runs.

## What I learned

- **Fix the longest job first.** Optimizing anything else does not change the wait.
- **A step that "takes 8 to 25 minutes" may be a machine problem, not a test problem.** The same suite ran about 3 times slower on some runners, so I check the machine before tuning the tests.
- **Test the effect of every setting.** One cache option was silently ignored because the installed tool was too old to read it. I now check that the cache is really written.
- **A speed-up decays as the code grows.** Measure again a few months later, not just once after the change.
- **Treat required-check names as an interface.** If a job is renamed, merges can get stuck waiting for a check that never reports.

## Read more

- [Speeding up CI across four repos: two rounds, timings and risks](../writing/ci-and-tooling/speeding-up-ci.md)
- [Native toolchain for CI speed: TypeScript 7, oxlint, oxfmt, Vitest 5, Vite+](../writing/ci-and-tooling/native-toolchain-typescript-7-oxc-vitest-5.md)
