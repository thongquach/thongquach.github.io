---
date: 2024-10-03
tags:
  - Frontend
  - React
---

# Component structure: split giant files, call APIs where used, refactor opportunistically

**Date:** 2024-10-03 to 2025-05-23

Keep components small, keep data fetching next to where the data is used, and improve old code whenever you are already in it.

## Stop having thousands of lines in one file

A very large React component is a bad practice in most cases:

- **Complexity:** many states and effects become hard to follow.
- **Maintainability:** changes become error-prone and introduce bugs.
- **Performance:** many state updates and effects cause unnecessary re-renders, because logic in part A of the component re-renders parts B, C, D and so on.
- **Conflicts:** many developers editing one huge file collide constantly.

Break new code into new components. A simple example: rename `CreateRuleDrawer.tsx` to `CreateRuleDrawer/index.tsx` and put the new code in a sibling file `CustomSurveyQuestions.tsx`. It is a quick change that noticeably improves the codebase.

## Call APIs where they are used

Large components plus prop drilling were prominent in the Care and Analytics modules: components of hundreds or thousands of lines, and APIs called three to five layers above the component that uses them. A new Analytics tab was built the other way, and the result was readable components of about 50 lines with no prop drilling.

Recommendations:

- Break components down: better memory use and readability. Large components were also a suspected contributor to a front-end memory leak.
- Call APIs as close as possible to where the data is used: less prop drilling.
- Use the shared `useQuery` wrapper: it caches, so the same hook can be called in several components without duplicate API calls.

## Write functions that are actually reusable

A function that needs a new `if/else` branch for every new tab is not reusable. Design from the interface: adding a tab should only change the parameters, not the function body.

Number formatting is a related example. `Intl.NumberFormat` is the right tool, but you must decide where the locale comes from: the browser, or an explicit user setting. This is usually decided together with translation and date/time formatting.

## Refactor opportunistically: the Settings page example

While restructuring a Settings page (a straightforward task), the following was done at the same time:

- Converted `index.js` to `index.tsx`. This uncovered hidden errors that JavaScript could not highlight.
- Split the index into smaller components (`SectionHeader`, `SettingCard`) and rendered repeated cards with `map`. Readability and separation of concerns improved significantly.

When a task already touches a file, take the chance to add types, split it up and shorten it. Apply the same small-file approach to both new and old code.

Sources: internal Slack, front-end dev channel (2024-10-03, 2024-10-29, 2025-01-16) and general engineering channel (2025-05-23).
