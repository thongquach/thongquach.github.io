---
date: 2024-10-01
tags:
  - Frontend
  - Testing
---

# Small hygiene rules: select tests by data attributes, stop shipping debug logs

**Date:** 2024-10-01 to 2026-02-02

Two small habits that keep a frontend codebase maintainable.

## Select elements in tests by data attributes

Many tests were finding elements by ID or class name. That is fragile: the tests break whenever the implementation or styling changes, even when behavior does not.

- Prefer dedicated data attributes (for example `data-testid`) as the test hook.
- Adding the attributes can be done gradually, as part of other migrations such as the TypeScript migration, rather than as a separate sweep.

```tsx
// Fragile
container.querySelector('.btn-primary.submit');
// Stable
screen.getByTestId('submit-button');
```

## Do not bloat the frontend with debug logs

Leftover debug logging had accumulated for a long time. The problem is not the noise itself but what it hides: critical logs go unnoticed, which can let severe bugs through.

- Add logs deliberately and remove temporary ones before merging.
- Keep logs that have lasting diagnostic value, and make sure they are easy to see.

---

Sources: 2024-10-01 and 2026-02-02, posted in Slack #frontend-devs.
