---
date: 2024-09-17
tags:
  - Frontend
---

# SVGs and icons: size, naming, dedupe, and image vs component

**Date:** 2024-09-17 to 2026-02-24

How to keep icons small, named by meaning, and not duplicated, and when an SVG should be an image instead of a React component.

## Bundle size

### SVG as an image versus a React component (September 2024)

Research suggested that serving SVGs as images instead of components reduces bundle size and initial load time. Build-time impact was unproven. Proposal:

1. Run a quick proof of concept to measure real build-time and initial-load improvement.
2. If it helps, migrate the rest.
3. SVGs that need styling (color, stroke) stay React components.

Caveats: the public analysis that motivated this used an extreme example. In practice most of our SVGs are small (under about 10 tags). Detecting duplicate SVGs by hashing is limited: it only finds byte-identical files and misses ones that differ slightly but render the same image.

### Large and base64 SVGs (February 2026)

Large SVGs hurt twice: they increase the initial bundle (slower load) and they hurt runtime performance because they can contain thousands of paths. One example was about 1.3 MB, roughly the size of 100 JS libraries.

- Use small SVGs or small PNGs, including in designs.
- Do not use base64-encoded SVGs. They contain no `path`, `fill` or `circle`, just an unreadable encoded string; they are an image wrapped in an SVG, so use a real image file instead.
- If an SVG is large, export it optimized and use it as an image file.
- Developers are responsible for the assets they add: always check asset size and reuse existing images or SVGs where possible.

## Naming and dedupe (May and October 2025)

Icons are central to a design system and get messy quickly, which had already happened in both frontends. The fix needs designers and engineers to cooperate.

### For designers

- **Name by meaning, not by where it is used.** A `bell` icon can serve notifications and other cases, so call it `bell`, not `notification`. A one-off such as `user/brand` can keep a specific name if it is not used elsewhere.
- **Make the SVG recolorable:** color and stroke width must be easy to change.
- Keep **one page listing all icons**.
- **Reuse** instead of drawing near-duplicates (for example three variations of an arrow). If variations are truly needed, name them properly.

### For engineers

- Create or upload the SVG with the **same name as in Figma**. If the name does not make sense, raise it with the designers.
- **Check before adding.** In the older app, copy part of the SVG's content and search the codebase (searching by Figma name first, then a distinctive number from the SVG, finds duplicates). In the newer app this is harder, so follow the designers' naming strictly.
- When a designer renames an icon, tell the developers so they can update the code, and keep renames to a minimum.

### Why it matters

- Duplicated icons enlarge the bundle.
- New icons get added only to change color or stroke width.
- Developers cannot tell whether an icon already exists.
- Changing an icon everywhere (for example the location icon) is hard when many versions exist.

Sources: 2024-09-17, 2025-05-19 and 2026-02-24 in the internal frontend-devs Slack channel; 2025-10-01 in the internal engineering-general Slack channel.
