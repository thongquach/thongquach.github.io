---
date: 2024-09-11
tags:
  - Architecture
  - Migrations
  - React
  - Decisions
---

# Decision: adopting zustand alongside redux

**Date:** 2024-09-11 to 2024-09-16

A decision record for introducing zustand as the state management library for new modules in codebases that already use redux.

- **Status:** Agreed (September 2024). First use: the new two-factor authentication feature in the mobile app.
- **Scope:** Coexistence, not replacement.

## Context

The web and mobile codebases use redux. Years of working with the redux ecosystem exposed recurring pain points:

- **Boilerplate:** a lot of code for simple changes.
- **TypeScript:** correct typing is hard, and our own code loses types. For example, the type of a region is unknown, and dispatching an action does not reveal its payload. Removing a payload field produces no TypeScript error.
- **Maintainability:** a monolithic store makes it hard to know the side effects of changing state.
- **Flow control:** redux-observable and redux-saga codebases are hard to follow, debug and keep decoupled.

## Options considered

1. Stay with redux (including Redux Toolkit).
2. Add zustand for new modules, alongside redux.
3. Another library (the team was asked for suggestions).

A similar library (react-sweet-state) had worked well in a previous project alongside redux. Its limits were a smaller ecosystem and some complication when mixed with redux, so it was used only for new modules. Zustand is similar but more widely used.

## Case for zustand

- No provider wrapping the app, no action types.
- Defining state and actions is simpler.
- Usage is explicit: you import the store hook, so you know exactly where state is used.
- TypeScript is inferred automatically.
- Async actions work directly, with no thunk middleware.
- State can be used outside React components.
- A persist middleware replaces redux-persist.
- No monolith: create as many small stores as needed.
- Adding it is safe and non-breaking, so no regression testing is required for existing code.

### Redux Toolkit

Modern Redux (`createSlice`) looks closer to zustand, but `configureStore`, providers and similar boilerplate remain, and the global store remains. Bad patterns are easy to fall into. One we hit: `connect` lost the types.

## Concerns and answers

| Concern | Answer |
| --- | --- |
| Migration effort | Not required. Migrate module by module over time, if ever. |
| Performance | No quantitative comparison found, but no reports of regressions when moving from redux. Many small stores allow less coupling. |
| Bundle size | Both are tiny compared with an icon library or a single image. |
| Build time | Negligible. Adding it to earlier projects did not change build time by even 5 s. |
| TypeScript support | The issue is not that redux lacks TS support but that correct redux TS is hard to write, as our codebase shows. With zustand a wrong payload is a compile error. |
| Ecosystem | Redux has a larger community, but zustand is catching up. |
| Two libraries in one codebase | The main remaining concern, accepted given the coexistence plan below. |

## Decision

- Use zustand for **new modules**, starting with the mobile two-factor authentication feature.
- Keep existing redux modules as they are.
- Midterm vision: redux modules and zustand modules side by side, migrating module by module only when there is enough motivation and familiarity. We may never migrate everything, and that is acceptable.

See also: [React patterns](../frontend/react-patterns-and-hooks.md) on typed Redux hooks.

Sources: Slack #frontend-devs, 2024-09-11 to 2024-09-16 (proposal and discussion thread).
