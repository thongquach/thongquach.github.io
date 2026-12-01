---
date: 2026-10-15
tags:
  - CI and tooling
  - Performance
  - Migrations
  - Decisions
---

# Native toolchain for CI speed: TypeScript 7, oxlint, oxfmt, Vitest 5, Vite+

**Date:** 2026-10-15

One of the new tools removes real CI minutes, TypeScript 7. The rest are only worth adopting where a repo already fits them, and the Node version floor decides most of it.

## Verdict by tool

| Tool | Worth doing when | Not when |
| --- | --- | --- |
| TypeScript 7 (native `tsc`) | Type-check is on the critical path | The code depends on the compiler API, or emits production JS through options TS 7 removed |
| oxlint / oxfmt | Node 20.19+ or 22.12+ is available | You cannot afford a one-time reformat commit (oxfmt follows Prettier 3 style) |
| Vitest 5 | Node 22.12+ and suite time is import-bound | Browser mode on React 17 |
| Cypress 13.17 | You are stuck on CRA and React 17 and need the last compatible line | You can move to a newer React; Cypress 14 dropped CRA, React 16 and 17 |
| Vite+ (`vp`) | A new project, or you want one config for tools you already run | Speed alone: its task cache is local, and a remote cache only works for public repos today |

## TypeScript 7

- Native compiler, GA July 2026, shipped as the `typescript` package. Vendor-reported speedups are 7x to 17x; on one mid-size frontend it type-checked in 6.8 s against 49 s for 4.9.5 on the same machine.
- It removes `target: es5`, `downlevelIteration`, `baseUrl`, `moduleResolution: node`, AMD/UMD/System modules and `outFile`. `strict` defaults to true.
- There is no programmatic API in 7.0. Tools that import `typescript` (ts-jest, typescript-eslint and similar) need TS 6 installed under an npm alias.
- Practical pattern: keep the existing `tsconfig.json` for the bundler and test runner, add a separate type-check-only config (`moduleResolution: bundler`, `paths` instead of `baseUrl`), and run both for a few PRs to compare diagnostics. Expect a few hundred diagnostics, mostly one repeated pattern.
- Backends that emit production JS need emit-parity checks first. Removed `moduleResolution: node` can block them outright.
- Speedups on CI depend on the pod's core count; fewer cores means `--checkers` has less to parallelize.

## oxlint and oxfmt

- Both need Node `^20.19 || >=22.12`. A Node 16 repo can run them in a separate Node 22 job or as standalone binaries.
- Measured on one backend: oxlint about 0.5 s against 192 s for ESLint, oxfmt about 0.6 s against 262 s for Prettier 2.6. Rule sets and output differ, so counts are not comparable.
- oxfmt is beta and tracks Prettier 3 output, so moving from Prettier 2 reformats a few hundred files once. Land that alone and list its SHA in `.git-blame-ignore-revs`. Default `printWidth` is 100, not 80.
- Type-aware linting (tsgolint) needs TypeScript 7 and does not support `baseUrl`.
- The saving is mostly runner CPU. Wall time only moves if lint is the longest job.

## Vitest 5 and import cost

Run `vitest doctor` first. Options, in order of risk:

| Option | Effect | Risk |
| --- | --- | --- |
| Persisted fs module cache | Transform results reused across runs | Cache key ignores plugin options; a clean install wipes it unless the path is cached |
| `--shard` | Splits files across jobs | Each shard repeats setup; pays only when tests dominate |
| `isolate: false` per project | Large win for pure node tests | Shared globals leak; global use broke hundreds of tests in one suite |
| `pool: vmThreads/vmForks` | Fastest in benchmarks | Memory leaks, cross-realm `instanceof` failures |
| `--changed` | Fast first pass | Config or setup changes rerun everything; not a safe merge gate |

Vitest browser mode is not a drop-in for a Cypress component suite on React 17: its React binding supports 18 and 19 only.

## Cypress on an older React/CRA stack

- `--parallel` needs a paid cloud service; free splitting is possible with a plugin or hand-sliced `--spec` lists.
- Cypress 13.17 is the last line that keeps CRA and React 17. `experimentalSingleTabRunMode` (component tests) and just-in-time compile (13.14+) target per-spec and compile overhead. Neither was confirmed on webpack 4.
- Persist the loader cache (`node_modules/.cache/babel-loader`), not a webpack 5 filesystem cache the installed bundler ignores.

## Node version floors

| Tool | Node |
| --- | --- |
| TypeScript 7 | npm says 16.20+, but the wrapper failed on 16.20.2; works on 18 and 22 |
| oxlint, oxfmt | 20.19+ or 22.12+ |
| Vitest 5 | 22.12+ |
| Vite+ 1.x | 22.18+ or 24.11+ |
| Turbo 2 | no declared floor; ran on Node 16 |

Upgrading an old Node service from 16 to 22 touches OpenSSL 3 (legacy algorithms), DNS result order, the Happy Eyeballs default, native addon ABIs and every runtime surface (Dockerfiles, Lambda images, CI). Stage it 16, 18, 20, 22, test in a feature environment, and check DNS and database connect timing.

## Vite+

Vite+ 1.0 (September 2026, MIT) bundles Vite, Vitest, Rolldown, oxlint, oxfmt, a task runner and a Node manager behind `vp`. It is a developer-experience consolidation, not a CI speed-up: the task cache is per machine, and `vp check` needs TypeScript 7 and skips type-checking silently when a tsconfig uses `baseUrl`. Revisit when a released remote cache works for private repos.

## Caveats

- Local timings were run on a loaded 11-core laptop. Ratios hold; absolute seconds do not transfer to CI pods.
- Vendor benchmark numbers (TypeScript, oxlint, Vitest) were not independently reproduced.
- Decorator behavior under TS 7 was not confirmed.

See also: [Speeding up CI](speeding-up-ci.md) for how to find the critical path before choosing tools.

Sources: Claude artifact (2026-10); vendor release notes and npm metadata queried 2026-10-15.
