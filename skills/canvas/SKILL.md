---
name: canvas
description: >-
  Stage full-fidelity, code-cloned UI in /canvas through a two-phase loop:
  rapid source-accurate visual iteration first, then post-confirmation hardening,
  craft polish, and cross-app standardization. Use when mocking a page or
  component change, building an unratified UI view, or hitting a 3-Tier Surface
  Gate trigger (adding a control bar above a section body, changing a control's
  responsive shape/size, or composing UI with no /styleguide precedent).
---

# `/canvas` — Full-Fidelity UI Staging & Post-Confirmation Hardening

Run this two-phase sequence whenever staging a new screen, modifying site chrome, or hitting a **3-Tier Surface Gate** trigger (`docs/design/patterns.md`). Complete each step's **Done when** criterion before advancing.

> **Dev-Only Gate:** Gate `/canvas` and `/styleguide` out of public production deployments via the project's production gate (e.g., `VERCEL_ENV === "production"` returning `notFound()`).

---

## Phase 1 — Rapid Full-Fidelity Exploration (Pre-Confirmation)

*Goal: put a visually exact, pixel-accurate surface in front of the owner fast. Visual fidelity is mandatory in Phase 1; exhaustive edge states, brief tables, and heavy static sweeps happen in Phase 2.*

### Step 1 — Read Real Source Code First

Treat live route source code as ground truth before opening the browser:
- For multi-surface IA or navigation reorganizations, confirm the project's Phase 0 IA sign-off (e.g., `product-ia-discovery`) is complete first.
- Load the project's design, voice, and glossary cards when present (`docs/design/CHEATSHEET.md`, `DESIGN.md`, `docs/brand/VOICE-CARD.md`, `GLOSSARY.md`).
- Follow the matching branch:
  - **Existing page change (Clone-First Law):** Read the live route's `page.tsx`, child view components, and `*.module.css` in full (direct source inspection replaces pre-edit baseline screenshots).
  - **Net-new page or component (Styleguide-First Law):** Read `/styleguide` (`src/app/styleguide/page.tsx` when present), `src/components/ui/`, `src/styles/tokens.css`, `src/styles/controls.css`, and the closest approved Model Screen before authoring markup or CSS.
- Use `search_web` only when exploring an unfamiliar layout or interaction pattern.

**Done when:** Every modified production route file/stylesheet (existing page) or relevant `/styleguide` primitive, token file, and Model Screen (net-new) has been read in full.

### Step 2 — Stage at 100% Production Visual Fidelity (`src/app/canvas/`)

Create the interactive preview at `src/app/canvas/preview/<slug>/page.tsx` (`robots: { index: false, follow: false }` plus the production `notFound()` guard) and link it from `src/app/canvas/page.tsx`.

1. **Existing page cloning (Next.js App Router safe):**
   - Import the project's real primary layout shell, header, footer, and navigation components, real client/presentational child components, and the route's real stylesheets.
   - When layout markup lives inline inside a server-only page entry (`async` Server Component `page.tsx` that performs DB/auth I/O), copy the untouched host markup and imported stylesheet class names verbatim with realistic fixture props, editing only the intentional delta and building all new or changed UI with shared primitives (`src/components/ui/`) and the project's image component (e.g., `next/image`).
2. **Net-new composition:** Compose strictly from existing shared primitives (`src/components/ui/`, shared entity cards), semantic tokens (`src/styles/tokens.css`), the project's icon library (e.g., Phosphor, Lucide), real site chrome, the project's image component (e.g., `next/image`) with real project/seeded imagery, and domain-accurate copy.
3. **Overlay & variant isolation:** Position drawers, sheets, and popovers with `position: fixed` or `position: absolute` and `--z-overlay` so opening/closing causes `0px` reflow on underlying page content. Expose optional structural comparisons via `?variant=` query params, keeping any preview switcher discreet and outside the page chrome budget.
4. **Keep Phase 1 fast:** Defer brief documentation (`docs/design/briefs/<slug>.md`), exhaustive 5-state edge fixtures, design-law hardening (`npm run check:design`), tests, and production builds until Phase 2.

**Done when:** `/canvas/preview/<slug>` renders the complete host page at full production visual fidelity using real imported chrome, production components/primitives, route CSS or semantic tokens, real imagery, and domain copy.

### Step 3 — Fast Check & Owner Visual Confirmation

1. Run `npm run check` (typecheck + lint/format).
2. Open `/canvas/preview/<slug>` in `chrome-devtools-mcp` at `390px` and `1280px` to confirm clean layout, loaded images, and `scrollWidth <= innerWidth`. Resolve obvious visual breaks before presenting.
3. Present the exact `/canvas/preview/<slug>` URL(s) (plus `?variant=` links) and open product/UX choices.
4. **Stop and iterate rapidly with the owner until they explicitly confirm the visuals.** Advance to Phase 2 only after explicit visual confirmation.

**Done when:** `npm run check` exits `0`; `390px` and `1280px` views show zero broken layout, all images loaded, and zero horizontal overflow (`scrollWidth <= innerWidth`); owner confirms the visual direction.

---

## Step 4 — Phase 2: Post-Confirmation Hardening, Craft Polish & Standardization

Only after the owner explicitly confirms the visuals, read [`BRIEF-AND-RUBRIC.md`](BRIEF-AND-RUBRIC.md) and complete Phase 2: production-grade component hardening (`npm run check`, `npm run check:design` when present, `modern-web-guidance`, all 5 states, accessibility), proactive craft polish, cross-app standardization sweep (proposing a follow-up ticket when other routes render older/divergent variants), and final brief lock.

**Done when:** `npm run check` passes (`npm run check:design` also exits `0` when present), all 7 rubric axes in [`BRIEF-AND-RUBRIC.md`](BRIEF-AND-RUBRIC.md) pass with recorded measurements, craft polish and the cross-app standardization sweep are complete, and `docs/design/briefs/<slug>.md` is locked with zero placeholder cells.

---

## Graduation Reference (When Production Ships)

1. Move pure presentational components verbatim into `src/components/`, delete all graduated files under `src/app/canvas/**` (including unused CSS rules), and move `docs/design/briefs/<slug>.md` to `docs/archive/briefs/<slug>.md` in the same PR.
2. Promote **only Reusable Primitives (`2+` screen consumers)** to `/styleguide` by co-importing the exact shared component from `src/components/` inside `<Specimen>` / `<StateCell>` (matching production styling with real component code).
3. Keep full-page feature screens exclusively on their shipped production routes as canonical **Model Screens** (verified by visual regression and E2E journeys).
