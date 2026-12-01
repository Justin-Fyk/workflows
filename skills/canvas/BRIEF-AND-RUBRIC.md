# `/canvas` Phase 2 — Post-Confirmation Hardening, Craft Polish & Brief Template

> Loaded in **Phase 2** only after explicit owner visual confirmation. Execute Steps 4–6 below, then lock `docs/design/briefs/<slug>.md` using the template at the bottom.

---

## Phase 2 Execution Steps (After Visual Confirmation)

### Step 4 — Production-Grade Component Hardening

1. **Modern platform check:** Run `modern-web-guidance` for any net-new interactive primitive (dialogs, popovers, drawers, responsive tables, custom selects/forms, scroll/animations) so Baseline HTML/CSS/DOM APIs are used.
2. **Modular production-ready code:** Extract staged UI into clean, strictly typed pure presentational components separated from preview fixtures and harnesses so graduation moves files into `src/components/` verbatim.
3. **All 5 states & accessibility:** Implement **Empty**, **Loading**, **Populated**, **Actionable / Permission-locked**, and **Error / Long-text overflow** states, full keyboard navigation (`Tab`, `Enter`/`Space`, `Escape`, arrows, focus return), WCAG 2.2 AA contrast, and `>=44px` mobile hit targets.
4. **Mechanical & live verification:** Run `npm run check` and (when present in `package.json`) `npm run check:design` until exit `0`. Inspect `390px` and `1280px` views and interactive states in `chrome-devtools-mcp`, scoring all 7 rubric axes below with concrete measurements (zero console/hydration errors, `scrollWidth <= innerWidth`, `0px` overlay reflow, loaded `next/image` assets).

**Done when:** `npm run check` (and `npm run check:design` when present) exit `0` and all 7 rubric axes record `PASS` with factual measurements.

### Step 5 — Proactive Craft Polish & Cross-App Standardization Sweep

1. **UX & Craft Pass:** Audit the confirmed surface as a Staff UX/Frontend Engineer for overlooked craft wins (long-string truncation/wrapping, `tabular-nums`, micro-copy precision, `360px`–`430px` responsive behavior, focus/hover/disabled states, empty/loading ergonomics). Apply clear in-scope improvements directly and flag any visual trade-offs for the owner.
2. **Cross-App Standardization Sweep:** Search the codebase for every other route or surface rendering the same component or an older/divergent variant of what was fixed or upgraded. List every affected route/file and **explicitly ask the owner whether to open a dedicated follow-up ticket** to standardize them across the app—keep the current scope focused on the requested surface unless the owner asks to fold one in.

**Done when:** Craft improvements are applied or noted, and the cross-app standardization table (listing every matching route/file and a ticket proposal, or `"None found"` after searching) is complete.

### Step 6 — Lock Brief & Final Sign-Off

1. Copy the template below into `docs/design/briefs/<slug>.md` with zero placeholder cells.
2. Present the brief path, craft polish summary, and cross-app standardization ticket proposal to the owner. Wait for final sign-off before running `to-spec`, `to-tickets`, or production route wiring.

**Done when:** `docs/design/briefs/<slug>.md` is saved with zero placeholder cells and handed to the owner alongside any follow-up standardization ticket proposal.

---

## Brief Template: `docs/design/briefs/<slug>.md`

```markdown
# Design Brief: <Feature / Surface Name>

- **Status**: Hardened — Awaiting Final Sign-Off | Owner Signed Off (`YYYY-MM-DD`) | Graduated to Production (PR #<N>)
- **Mode**: Existing Page Clone | Net-New Surface
- **Source Route(s) / Model Screen**: `<e.g. src/app/<route>/page.tsx or Model Screen>`
- **Canvas Preview URLs**: `/canvas/preview/<slug>` (`390px` & `1280px`)
- **Related Issues**: #<issue>

## 1. User Flow & 5-State Matrix

- **Target User & Job-to-be-Done**: <Actor, trigger, and intended outcome>
- **Entry Point → Action → Exit Point**: <Opening route/control → primary interaction → landing state>

| State | Trigger / Condition | Visible UI & Copy |
|---|---|---|
| **Empty** | Zero items | <Heading, helper copy, primary CTA> |
| **Loading** | Initial fetch / transition | <Skeleton or inline pending cue matching final geometry> |
| **Populated** | Standard active items | <Row/card anatomy, primary & secondary metadata> |
| **Actionable / Locked** | Pending decision or permission gate | <Inline controls or lock notice copy> |
| **Error / Overflow** | Failure or 120+ char text / 99+ count | <Inline `.field-error` / `.form-notice` and truncation/wrapping behavior> |

## 2. Verified Component, Token & Graduation Inventory

| UI Element | Verified Import / Source File (`src/...`) | Graduation Target (`Reuse` / `Promote Primitive to /styleguide` / `Production Route Only`) |
|---|---|---|
| Host shell & chrome | `<Primary site chrome, header, footer, and navigation components from @/components/layout/...>` | Reuse |
| Shared primitives | `<e.g. Button, IconButton, Dialog, FilterChips from @/components/ui/...>` | Reuse |
| Cloned route view / CSS | `<e.g. @/app/<route>/<route>.module.css + cloned route markup>` | Reuse / Production Route Only |
| `<Net-new candidate primitive (2+ screens)>` | `<Staged component file + semantic tokens consumed: --color-*, --spacing-*, --z-overlay>` | **Promote Primitive to `/styleguide`**: move to `src/components/ui/` + co-import in `/styleguide` |
| `<Net-new screen / route layout>` | `<Composed from verified primitives + route CSS module>` | **Production Route Only**: ship on its production route, keeping `/styleguide` primitive-only |

### External References & `modern-web-guidance` Notes

- **External references:** `<Product surface — Borrow X / Reject Y, or N/A — existing pattern>`
- **Modern web platform (`modern-web-guidance`):** `<APIs used — e.g. popover="hint", CSS Anchor Positioning, @container, or N/A — existing primitives only>`

## 3. 7-Point Production Fidelity & Ergonomics Rubric (`390px` & `1280px`)

Record `PASS` with concrete measurements/evidence (e.g. `scrollWidth 390px`, `reflowDeltaPx 0`, `0 console errors`).

| # | Axis | Pass Criteria | 390px Verdict & Evidence | 1280px Verdict & Evidence |
|---|---|---|---|---|
| 1 | **Left-axis scan alignment** | Avatars, titles, body lines, and inline actions align on clean vertical left axes with minimal raggedness. | PASS (`<evidence>`) | PASS (`<evidence>`) |
| 2 | **Right-edge axis alignment** | Timestamps, badges, numeric stats (`tabular-nums`), and trailing actions share a clean vertical right axis. | PASS (`<evidence>`) | PASS (`<evidence>`) |
| 3 | **Proportional sizing & typography** | Semantic `--text-*` and `--font-weight-*` tokens only; WCAG 2.2 AA contrast; `>=44px` mobile interactive targets. | PASS (`<evidence>`) | PASS (`<evidence>`) |
| 4 | **Chrome budget & redundancy** | `390px` stacks `<=2` header/control bars; every count badge, action control, and subtitle adds distinct signal. | PASS (`<evidence>`) | PASS (`<evidence>`) |
| 5 | **Overlay reflow isolation** | Opening/closing drawers, sheets, or popovers (`position: fixed`/`absolute`, `--z-overlay`) leaves underlying width unchanged (`0px` delta). | PASS (`<evidence>`) | PASS (`<evidence>`) |
| 6 | **100% System & Route fidelity** | Cloned production components/CSS or `/styleguide` primitives, real chrome, the project's image component with real media, semantic tokens only. | PASS (`<evidence>`) | PASS (`<evidence>`) |
| 7 | **Production component & code craft** | Modular pure components separated from fixtures, strict TS, keyboard + focus return, `check` (and `check:design` when present) exit `0`, 0 console errors. | PASS (`<evidence>`) | PASS (`<evidence>`) |

## 4. Proactive Craft Polish & Cross-App Standardization Sweep

### Craft Polish Applied / Flagged

- `<Applied improvement or flagged UX trade-off>`

### Cross-App Standardization Sweep

| Affected Route / Component | Current Divergence / Older Variant | Recommended Follow-Up Ticket Action |
|---|---|---|
| `<e.g. src/app/<other-route>/page.tsx — <ComponentName>>` | `<Uses older row markup instead of upgraded shared component>` | `<Open follow-up ticket to align with updated component>` |
```
