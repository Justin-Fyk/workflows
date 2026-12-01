---
name: design-system
description: Define, document, audit, or improve a project's visual design system on request — tokens, typography, color, spacing, components, states, and accessibility. Run only when the user explicitly asks for design-system work; not for routine CSS/UI edits.
---

# Design System

Codify or evaluate a project's visual design system. Three modes; the request determines which one runs.

## Modes

1. **Research** — analyze competitor or reference designs and accessibility baselines. Output: research report.
2. **Audit** — evaluate an existing product (and its `/styleguide` catalog) for consistency, drift, accessibility, and quality. Output: audit report.
3. **Define** — produce or update the project's design specification (`DESIGN.md` / `docs/design/`). Output: the specification.

Detailed workflows for each mode live in [REFERENCE.md](REFERENCE.md); output templates in [EXAMPLES.md](EXAMPLES.md).

## Core Principles

- **Tokens over values** — semantic tokens (`tokens.css`), never raw hex or pixel values in components.
- **Hard cases first** — specify error, empty, loading, actionable/permission-locked, and narrow-viewport (`390px`) states.
- **Actionable audits** — every identified issue gets a path to fix.
- **Accessibility baseline** — WCAG 2.2 AA: 4.5:1 text contrast, keyboard operability, visible focus, targets at least 24px (44px on touch).

## The 3-Surface Design Architecture (Separate Primitives from Feature Screens)

Keep design tokens, `DESIGN.md`, `/canvas`, and `/styleguide` **inside the project repository** so TypeScript imports and design-law checks verify them atomically, isolating visual surfaces into three clear roles:

1. **`/canvas` (Full-Fidelity Staging Workbench — Dev Only):**
   - Used via the `canvas` skill across two phases: **Phase 1** rapidly clones existing production route code/CSS or composes `/styleguide` primitives inside real site chrome at `390px` and `1280px` (`npm run check` only) until owner visual confirmation; **Phase 2** hardens components (`npm run check:design` when present), applies craft polish, sweeps the codebase for cross-app standardization opportunities, and locks the brief.
   - **Deleted immediately** once the production feature ships.
2. **`/styleguide` (Lean Atomic Primitive Catalog — Dev Only):**
   - Holds **Foundations** (Colors, Typography, Spacing, Radii, Elevation) + **Reusable UI Primitives** (`src/components/ui/*`, `controls.css`, `FloatingSaveBar`) + **Shared Domain Cards** reused across **2+ screens**.
   - **Primitives-only boundary:** Page-level feature views (e.g., Dashboard, Inbox, Discovery page, Profile page) stay on their production routes rather than inside `/styleguide`, keeping `<StateCell>` specimens free of viewport distortion and maintenance bloat.
   - **100% Real Imports:** Every `/styleguide` specimen imports the live shared component directly from `src/components/` rather than duplicating markup or overriding layout inside `src/app/styleguide/` (enforced by `check:design` when present).
3. **Live Model Screens (Shipped Production Routes):**
   - Once a feature screen ships on its real route, **that production route** (backed by deterministic seeded fixtures, `test:visual` baselines at `390px` & `1280px`, and `npm run verify` journeys) is the canonical reference for page composition and is listed in `DESIGN.md`'s Model Screens table.

> **Production Environment Gate:** Gate `/canvas` and `/styleguide` out of public production deployments (e.g., returning `notFound()` when `VERCEL_ENV === "production"`) so internal catalogs stay strictly dev-only.

## Integration

If the project has a brand-voice or tone-of-voice document (`docs/design/content.md`, `GLOSSARY.md`), align the visual direction with it: the design system and the voice express one character.
