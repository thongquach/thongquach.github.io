---
date: 2026-01-22
tags:
  - i18n
  - Migrations
---

# i18n migration pitfalls: t() without hooks, TS-only key checks, AI behaviour drift, global t() collisions

**Date:** 2026-01-22 to 2026-03-17

Four gotchas from migrating a large React codebase (partly JavaScript, partly TypeScript) to react-i18next.

## 1. A global `t()` declared by a third-party editor (January to February 2026)

An email-editor package we depend on declares a function `t()` as a global. That is wrong: `t` is not a real global and cannot be referenced from anywhere legitimate. It is also dangerous because the i18n translation function is named `t` too.

**Failure mode:** a developer writes `t('...')` but forgets to obtain it from `useTranslation`. Instead of a clear error, the code resolves to the package's global declaration, and the result can be a runtime crash.

Without strict TypeScript everywhere and an extensive i18n migration over the coming months, this is very hard to detect. Options discussed:

- Make the i18n `t()` itself global (considered, to remove the ambiguity).
- Remove the global `t()` declaration from the editor's core package (the cleaner fix; open question was how).

```mermaid
flowchart TD
    A["Developer writes t('...')"] --> B{"t obtained from useTranslation?"}
    B -->|"yes"| C["i18n translation function"]
    B -->|"no"| D["Editor package's global t()"]
    D --> E["Possible runtime crash, no clear error"]
```

*Forgetting the hook silently resolves `t` to the editor package's global declaration.*

## 2. Using `t` directly versus a hook (March 2026)

Question: if the page only needs to pick up a language change after a reload, we do not need reactivity, and we can stop passing `t()` through every util function.

| | Use `t` directly | `useTrans()` hook |
| --- | --- | --- |
| Boilerplate | None; no need to call the hook and pass `t` into helpers | Hook in each component, `t` passed as a parameter to utils |
| Language change | Needs a page refresh (no subscription) | Re-renders immediately |

The proposal was to accept the refresh requirement in exchange for much less boilerplate and no `t` threaded through everything.

## 3. Key checks only cover TypeScript, and AI adds subtle behavior changes (March 2026)

- **Invalid-key checking only works in TS files.** The codebase is not fully TypeScript, so renaming a translation key requires a manual or AI-assisted search across the JavaScript files too.
- **AI-assisted TS migration adds behavior changes.** When migrating files to TypeScript, AI tends to make subtle changes such as adding default values. These can be breaking or behavior-changing. Either test them or restrict the migration to the typing change.

A pure-translation PR (no implementation changes) was merged on three conditions: reviewed line by line, translation-only, and merged to the main branch only so it ships in the next weekly release.

See also: [i18n foundation: nested per-module locale files](fev1-i18n-foundation-and-typed-keys.md).

Sources: 2026-01-22 (with follow-ups 2026-02-09 and 2026-02-10), 2026-03-05 (follow-up 2026-03-06) and 2026-03-17, posted in the internal frontend-devs Slack channel.
