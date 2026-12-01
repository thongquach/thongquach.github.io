---
date: 2026-01-20
tags:
  - i18n
---

# i18n foundation: nested per-module locale files with compile-time key checks

**Date:** 2026-01-20 to 2026-03-16

How we set up translations in a large React web app so that an invalid key can never reach the translation function, and how that approach evolved when TypeScript hit its recursion limit.

## TL;DR

- Locale files moved from one flat structure to **nested JSON, split per module**.
- The translation function `t()` only accepts **known keys**, checked at compile time.
- Every non-English locale must have **exactly the same keys as English**, enforced by a check.
- Later, TypeScript's type recursion limit forced a change: keys are now checked through a **generated key-type file** instead of a recursive type.

## Foundation (January 2026)

### What changed

| Change | Why |
| --- | --- |
| Flat language files became a nested structure | Better readability and maintainability. |
| Each language is split into several files, one per module | Smaller files, clearer ownership, easier migration module by module. |
| Invalid keys are rejected in TypeScript files | `t()` can never receive an unknown key. |
| All locales must have the same keys as English | Keeps translations structurally in sync. |

### Compile-time key safety

TypeScript declaration merging (module augmentation) is used to tell the i18n library exactly which keys exist. As a result:

- A typo or unknown key in a `.ts`/`.tsx` file is a compile error, with editor auto-complete as a bonus.
- Adding the check immediately surfaced a few invalid strings that were already being passed to `t()`.
- The guarantee covers TypeScript code only. Keys used inside the separate email editor package are not covered.

### Key parity across languages

A check verifies that every translation file has the same key paths as the English one. When it was introduced, it also exposed keys that existed in other languages but not in English, and those were removed.

### Nested keys vs fully dotted keys

A reviewer suggested the flat dotted form (for example `offer.pages.welcome.title: "ABC"`). The nested form was kept:

- The dotted form is the old way and is harder to read and maintain.
- It relies on developers placing related keys next to each other by hand. Nesting makes grouping structural.

### Rollout plan

The foundation change was meant as the base for migrating the rest of the app. The first migration (a large inbox module) was done with AI assistance, with the aim of publishing a guideline and prompt afterwards so other engineers can migrate by module or screen. Because migration carries regression risk, it is a cross-team effort that needs testing per release.

## Evolution (March 2026): hitting TypeScript's recursion limit

### Problem

The key-safety approach worked well:

- Renaming a key makes TypeScript error everywhere it is used.
- A typo or invalid key is an error, with auto-complete.

But translation files grew to three nested levels. The helper type that flattens a nested object into dotted keys (a "normalize" type) has to recurse through every level, and TypeScript reached its recursion limit.

### Options compared

| Option | Pros | Cons |
| --- | --- | --- |
| Upgrade TypeScript and the i18n library to use the library's newer selector API (no flattening type needed) | No generated artefacts | Tried, and it failed with our setup. |
| **Generate a key-type file** from the English locale files | Works with the current setup, no breaking change | The script must run whenever keys change. |

### Decision

Generate the key-type file. It was the most pragmatic option. To avoid forgetting the step, the generator runs automatically before dev, build and type-check commands. This supersedes the original declaration-merging check wherever the two conflict: the generated file is now the source of the known-key types.

The approach is a candidate for the sibling web app and the mobile app as well.

```mermaid
flowchart LR
    A["English locale files"] --> B["Generator script"]
    B --> C["Generated key-type file"]
    C --> D["t() accepts known keys only"]
    E["dev / build / type-check"] -->|"runs first"| B
```

*The generated key-type file replaces the recursive type; the generator runs before dev, build and type-check.*

## Takeaways

1. Make invalid keys impossible, not merely discouraged. Compile-time checks catch renames and typos for free.
2. Keep structure identical across languages and let a check enforce it.
3. Clever recursive types have a ceiling. When deeply nested data hits it, a small code-generation step is often simpler than fighting the compiler.

See also: [Why flat i18n keys](flat-keys-and-duplicate-strings.md) for the different choice made in the newer app, and [i18n migration pitfalls](i18n-migration-pitfalls.md).

Sources: Slack #frontend-devs, 2026-01-20 (foundation, with follow-ups to 2026-01-22) and 2026-03-16 (generated key types).
