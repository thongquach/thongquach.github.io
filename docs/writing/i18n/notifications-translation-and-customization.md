---
date: 2026-05-06
tags:
  - i18n
---

# Translating notifications: backend rules, and the cost of fully custom templates

**Date:** 2026-05-06 to 2026-08-31

Two related notes: the rules to follow when translating backend notifications, and the trade-offs of letting users write their own notification and email content.

## Part 1: Backend notification i18n rules

Most backend notifications are now translated. The rules below are also documented in the backend codebase.

- **Metadata is snapshotted at write time.** Behavior is the same as before translation was added.
- **Renaming a key, or renaming, adding or removing a `{{var}}` in an existing template, is dangerous.** Stored notifications reference the old shape. Follow the in-code instructions for changing a template, or better, introduce a new key instead.
- **Only new notifications are translated.** Notifications already stored stay in English.
- **Two paths are intentionally untranslated:** ad hoc notifications (`sendAdhocNotification`) and per-channel workflow notifications (`workflow_notify_<channel>`).
- **Known gap:** the Twilio profile update notification is not translated and needs the owning team to look at it.

## Part 2: Controlled vs fully custom notifications

When the decision went toward making emails and notifications fully customizable by users, the flexibility is powerful, but it moves three things from our code to the user.

| Concern | Controlled (system-owned) notifications | Fully custom (user-owned) notifications |
| --- | --- | --- |
| i18n | Easy: we translate centrally | The user must handle it, or we build i18n handling into that flow |
| Rich content | Easy: elements like brand or ticket id can be clickable | The user must build it themselves |
| Breaking changes | Easy: remove or rename a field and handle it cleanly in code | Existing user templates break |

These are caveats, not objections. Both i18n and clickable links matter for in-app notifications as well as email, so the custom path needs a plan for them rather than leaving them to each user.

The two parts share a theme: the more of a notification that is free-form or persisted, the more carefully its variables and keys must be treated as a public contract.

---

Sources: 2026-05-06, Slack #engineering_general (backend rules); 2026-08-31, Slack #automation-3_0-migration (custom notification concerns).
