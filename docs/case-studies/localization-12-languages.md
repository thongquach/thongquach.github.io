---
title: Localizing a whole product into 12 languages
description: How I led the frontend side of translating a merchant platform into 12 languages, with compile-time key checks, a shared glossary and almost no bugs.
---

# Localizing a whole product into 12 languages

<div class="tq-cs-meta" markdown>
- **Role** Frontend lead for the localization project (i18n, short for "internationalization": making an app work in many languages)
- **When** January to June 2026, with glossary work continuing to November 2026
- **Stack** React, TypeScript, react-i18next, JSON locale files, Claude Code rules and skills
- **Result** The whole product available in 12 languages, shipped with almost no bugs
</div>

<div class="tq-stats">
  <div class="tq-stat"><strong>12</strong><span>languages shipped</span></div>
  <div class="tq-stat"><strong>30</strong><span>modules translated, frontend and notifications</span></div>
  <div class="tq-stat"><strong>107</strong><span>merged pull requests across 9 repositories</span></div>
</div>

## The problem

Momos is an all-in-one engagement platform for restaurants. The product was built in English only, and we set out to offer it in 12 languages.

This was not one feature. It touched every part of the platform: the main web app, a second newer web app, backend notifications and login and invite emails. A mistake in a translation key could break a screen, and some mistakes could even crash a page.

Three risks worried me most:

- A typo in a translation key would only show up when a user saw it.
- Languages could drift apart, with some missing strings.
- AI-assisted migration could quietly change behavior while "just translating".

## What I did

### 1. Make invalid keys impossible

A translation key is the name of a string, such as `common.labels.save`. I split the locale files per module and made the translation function accept only known keys, checked when the code compiles. A typo became a build error, not a bug in production.

A second check requires every language to have exactly the same keys as English. When I added these checks, they immediately found a few invalid strings that already existed.

Later, the key type became too deep for TypeScript to handle. I replaced it with a small generated file built from the English locale files. The generator runs automatically before dev, build and type-check.

```mermaid
flowchart LR
    A["English locale files"] --> B["Generator script"]
    B --> C["Generated key-type file"]
    C --> D["t() accepts known keys only"]
    E["Other 11 languages"] --> F["Key parity check"]
    A --> F
    F -->|"mismatch"| G["Check fails"]
    E --> H["Shared glossary CSV"]
    H -->|"canonical terms"| E
```

### 2. Stop duplicate strings

AI tools kept creating new keys for words that already existed, so "All" appeared many times. For the newer web app I chose one flat key file with no module names, so reuse is the default. I added a duplicate check in CI and wrote the reuse rules into the repo guide and an AI skill.

### 3. Handle the migration traps

I wrote down the gotchas for the team. One example: an email-editor package declares its own global `t()` (the name of the translation function). If a developer forgot to get `t` from the hook, the code silently used the wrong one and could crash. Another: when AI converted files to TypeScript, it sometimes slipped in small behavior changes, such as new default values. So a pure-translation pull request was merged only after a line-by-line review, with nothing changed but the text.

### 4. One glossary for every codebase

Words like "Customer" and "Location" must read the same everywhere. I built one glossary file that four codebases reference (two frontends, the backend and mobile). A drift audit checks longer phrases that contain these terms. The AI email translator also reads the glossary.

### 5. Translate notifications on the backend

Backend notifications now send a message key plus structured data. An English snapshot is stored when the notification is written, for fallback and debugging. Renaming a key or a variable is dangerous, because stored notifications still use the old one.

I also added the pieces users see: an account-level language allowlist, the support widget and an in-app language picker. The picker shows each language as "Endonym (English name)", so someone who switches by accident can still find their way back.

## Results

| | Before | After |
| --- | --- | --- |
| Languages | English only | 12 |
| Unknown or mistyped keys | No automatic check | Caught when the code compiles |
| Keys out of sync between languages | No automatic check | Caught by a key parity check |
| Shared terms such as "Customer" | No shared reference | One glossary, four codebases |
| Notifications | English only | Translated for new notifications |

Leadership called it one of the largest projects in the company's history. It touched every part of the platform and shipped with almost no bugs.

## What I learned

- **Make mistakes impossible, not just discouraged.** Compile-time checks and a parity check catch renames and typos for free.
- **Plan for AI habits.** AI creates new things instead of reusing old ones. Structure (flat keys), CI checks and written rules worked better than asking nicely in a prompt.
- **Treat keys and variables as a public contract.** Stored data points at them, so renaming is a breaking change.
- **Write the rules down.** A guide, a glossary and AI skills let many engineers migrate their own modules the same way.

## Read more

- [i18n foundation: nested per-module locale files with compile-time key checks](../writing/i18n/fev1-i18n-foundation-and-typed-keys.md)
- [Why flat i18n keys: reuse and AI-created duplicates](../writing/i18n/flat-keys-and-duplicate-strings.md)
- [i18n migration pitfalls](../writing/i18n/i18n-migration-pitfalls.md)
- [Translating notifications: backend rules and custom templates](../writing/i18n/notifications-translation-and-customization.md)
- [All achievements at Momos](../achievements/momos.md)
