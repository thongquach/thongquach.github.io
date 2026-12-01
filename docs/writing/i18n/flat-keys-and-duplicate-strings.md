---
date: 2026-03-30
tags:
  - i18n
---

# Why flat i18n keys: i18next-cli, reuse, and AI-created duplicates

**Date:** 2026-03-30 to 2026-06-04

Single-level translation keys in one namespace make string reuse the default and stop AI-generated code from minting a new copy of "All" in every module.

## Decision

For the Merchant Portal (FEv2), use **one namespace and a flat JSON file**, with no module name in key names.

| | Flat keys (FEv2) | Module-nested keys (FEv1) |
| --- | --- | --- |
| Example | `"all": "All"` | `module.section.all` |
| Reuse | Default. One key serves every screen. | Needs deliberate effort. |
| Duplicates | Hard to create by accident. | Easy to create, so a CI check is needed. |
| Known downside | Possible performance cost from one large file. | Key sprawl. |

## Background

While adding i18n to FEv2, the team found [i18next-cli](https://github.com/i18next/i18next-cli), which automates replacing hard-coded strings with translation keys. It generates keys purely from the string content:

- `Welcome Back` becomes `welcomeBack`, with no prefix such as `auth.login.welcomeBack`.

Keeping a nested structure would need extra manual steps after every CLI run. A flat structure speeds up the migration and makes reuse straightforward.

Consequences of going flat:

- Common strings such as `Save` and `Welcome Back` do not live under any module.
- In rare cases a module prefix with a dot separator is still allowed, when it is genuinely needed.
- These rules should be written into the repo's i18n guide and the AI skill for the project.

## The real problem: AI does not reuse

The deeper rationale showed up after a few modules were migrated.

- **AI creates instead of reusing.** Even when the migration guide says to reuse existing keys and the prompt repeats it, generated code adds new keys that duplicate ones already in `common.json`.
- **Module names multiply duplicates.** The generic `"all": "All"` already existed, yet modules added `"moduleNameAll": "All"` and similar. Two migrated modules were enough to produce five copies of the same word.
- **Developers and AI are both lazy** about spotting common strings. A structure with no module prefix removes the place where a duplicate would hide.
- **It is not only an FEv2 problem.** FEv1 already had modules, and AI there also loves creating keys that exist. The cause is probably limited context: the model does not see the whole key file.

A teammate pointed out that with a dedicated skill, AI reuses much more. That is a useful complement, but it did not change the conclusion: flat plus a skill is safer than either alone.

## Rules that follow

1. **Reuse first.** Search existing keys before adding one. Prefer one key plus interpolation over near-duplicates.
2. **Put generic words in `common.json`.** Words like Phone, Send, Update and Date of Birth belong there, not in a feature file. When AI does not do this on its own, tell it explicitly and review the diff string by string.
3. **No module name in the key** for FEv2.
4. **Run a duplicate check in CI.** FEv1 does not accumulate duplicates because a script on CI scans for them. FEv2 gets the same script, plus the skill.
5. **If namespaces are added later,** every existing module must be moved to the new namespace in the same change. Mixing models is worse than either.

## Trade-offs to keep in mind

- A single large JSON file can cost performance. Measure before assuming it is negligible.
- Flat keys lose the free documentation that a path like `auth.login.title` gives. Good key names and comments carry that load instead.
- Multiple namespaces remain a valid option if the duplicate-check script and the skill are in place.

See also: [i18n foundation: nested per-module locale files](fev1-i18n-foundation-and-typed-keys.md) for the nested approach used in the older app.

Sources: Slack #frontend-devs (2026-03-30, follow-up 2026-04-02); Slack #platform-localization (2026-03-30, 2026-04-03, 2026-05-29 to 2026-06-04); Slack #vn-frontend (2026-04-06).
