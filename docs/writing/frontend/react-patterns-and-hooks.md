---
date: 2024-09-12
tags:
  - Frontend
  - React
---

# React patterns: exhaustive deps, no wrapper hooks, styled-components outside render, typed Redux hooks

**Date:** 2024-09-12 to 2025-03-24

Four short lessons from day-to-day React work.

## 1. Respect `react-hooks/exhaustive-deps`

It is tempting to believe you can safely leave variables, functions or state out of a `useEffect` dependency array. That is wrong, and it caused a full day of debugging effects that misbehaved because of it.

- Do not disable `react-hooks/exhaustive-deps` unless you state a clear reason in a comment next to the `// eslint-disable-next-line`.
- Limit the use of `useEffect`. When you feel you must disable the rule, you may not need the effect at all. See the React docs on "You Might Not Need an Effect".
- Dan Abramov's explanation of why the rule exists is worth reading.
- If you truly have no alternative, the workaround often makes code hard to follow, so treat it as a last resort.

## 2. Avoid wrapper hooks and enable-flag patterns around `useAxios`

A custom wrapper (`useData`) around `useAxios` was unnecessary once its mistakes were fixed:

- `loading` is already returned by `useAxios`; do not set it by hand. That also removes the `async`/`await` inside the effect and the disable-comment.
- Do not use an `enable` flag to trigger a request. The library already exposes `fetchData`, so call it directly, with no `useEffect`.
- The flag pattern has a second pitfall: to re-trigger a request you must set it to `false` and then `true` again.

```tsx
// Instead of: useEffect(() => { if (enable) load(); }, [enable])
const { data, loading, fetchData } = useAxios(config);
// Trigger explicitly when needed
<Button onClick={fetchData} loading={loading} />
```

## 3. Declare styled-components outside components

Styled-components generate class names. Declaring one inside a component or render function creates a new class on every render, which causes:

- Slower rendering from unnecessary re-renders and repeated style injection.
- Growing memory use as new instances are created.
- Style inconsistencies from conflicting or redundant rules.

```tsx
// Good: module scope
const Title = styled.h2`margin: 0;`;

function Card() {
  return <Title>Hello</Title>;
}
```

A heavily used shared text component had this problem and flooded the console with warnings, which hid genuinely important errors. It was logged as tech debt.

## 4. Typed Redux hooks, and the `use` prefix

- **Avoid `any`** to get the benefit of TypeScript. Adding types to Redux through the `connect` HOC is awkward, so many places ended up with `any`. Prefer the `useDispatch` and `useSelector` hooks, as Redux recommends.
- **Reserve the `use` prefix for real hooks.** A function named `useX` that uses no state, effects or other hooks (for example an analytics helper) is not a hook. Naming it that way is misleading, and the linter will then assume it is a hook and forbid calling it outside components. Name plain helpers without `use`.

---

Sources: 2024-09-12, 2024-11-27 (with a 2024-12-03 follow-up), 2024-12-03 and 2025-03-24, posted in Slack #frontend-devs.
