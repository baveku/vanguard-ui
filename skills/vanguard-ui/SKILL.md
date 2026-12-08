---
name: vanguard-ui
description: Breakthrough, anti-safe UI/UX architecture and design-engineering skill for building original web apps, dashboards, landing pages, and radical redesigns. Explicitly bans safe or generic defaults, eliminates the safest direction, commits to the boldest original visual world, and applies craft-grade typography, OKLCH color, motion physics, copy hygiene, and real-browser visual critique.
license: MIT
---

# Vanguard UI — Breakthrough Design & Craft System

Design and engineer interfaces with radical originality and surgical execution. Never imitate SaaS templates, never clone famous tech brands (Linear, Stripe, Notion, Apple, Vercel), and never settle for the statistically safest choice.

## Core Mandate: Zero Safe Defaults

1. **Ban the Safe Path.** Conventional, familiar, or middle-of-the-road designs are failures by definition unless the user explicitly pins a legacy standard word-for-word.
2. **Eliminate the Safest Option Explicitly.** Whenever ideating directions, rank candidates by originality and aesthetic risk, **cross out and discard the safest option**, reject cosmetic re-skins of standard layouts, and commit fully to the **boldest viable breakthrough direction**.
3. **Boldness Must Be Structural, Not Decorative.** Never fake originality by piling on neon glow, random gradients, gratuitous 3D, or unreadable typography. Real breakthroughs come from an original spatial topology, a fresh visual world rooted outside software clichés, and ONE unmistakable signature interaction or engineering moment.
4. **Boldness Without Sloppiness.** Every radical choice sits on a non-negotiable production craft floor: WCAG AA contrast, responsive mobile integrity, 60fps compositor motion, real keyboard accessibility, and zero AI-slop copy.

---

## Execution Protocol (Mandatory Order)

### Phase 1 — Kill the Rut (Before Ideation)

Before proposing any layout or style, write a 3-line diagnosis:
- **Core Mechanism:** What this product uniquely does in one concrete sentence, and the real scene where the user encounters it.
- **Visitor Mode:** Classify the surface as `Persuade` (landing/editorial/showcase), `Operate` (app/dashboard/tool), or `Read` (docs/publishing).
- **The Banned Rut:** Name BOTH (a) the exact default page this category always ships and (b) its predictable contrarian opposite (e.g., warm cream + serif + terracotta, or matte black + acid-green brutalism). **Both are permanently banned for this build.**

Load `references/anti-slop-and-copy.md` now to verify zero banned visual patterns or AI-slop copy habits enter your plan.

### Phase 2 — Forced 3-Way Divergence & Elimination

Load `references/layout-and-breakthrough.md` before deriving concepts.

1. **Derive 3 Orthogonal Worlds from Outside Software:** Pull visual systems, spatial grids, material logic, and interaction rituals from real non-software domains (industrial instruments, architecture, Swiss horology, risograph/editorial print, cartography, cinema titling, museum signage, hardware synths, archival ledgers). The 3 candidates MUST span **3 distinct material families**.
   - On `Operate` surfaces, borrow structural discipline, typography, and tactile clarity — never turn a working dashboard into an unusable costume.
2. **Define Every Candidate Completely:** For each of the 3 directions, state:
   - Visual world & spatial topology (not a SaaS card grid)
   - Palette polarity & display/body typography voice
   - The ONE signature interaction or technical breakthrough
   - Honest risk (what makes this genuinely daring)
3. **Execute the Elimination Rule:**
   - Rank all 3 directions from **#3 (Safest / Most Familiar)** to **#1 (Boldest Breakthrough)**.
   - **MANDATORY KILL:** Explicitly strike out **#3 (the safest direction)** and verify **#1** is not merely a standard SaaS wireframe wearing unusual colors.
   - **Default Selection:** Commit to **#1 (the boldest viable direction)**.
   - If the user has not locked direction and a choice changes architecture, present ONLY the top bold breakthrough candidates (never smuggle a "safe fallback" option). If executing autonomously, proceed straight with **#1**.

### Phase 3 — Lock the Bespoke System (Two-Pass Pre-Code Gate)

Load `references/tokens-color-type.md` before locking tokens.

Write a compact system specification BEFORE writing UI code:
1. **OKLCH Palette Tokens:** 4–6 named semantic roles (`--bg-canvas`, `--bg-surface`, `--ink-primary`, `--ink-secondary`, `--accent-signal`, `--border-hairline`) plus semantic states. Verify computed contrast (≥4.5:1 body, ≥3:1 large & controls).
2. **Type System:** 1–2 intentional web fonts (never generic defaults like plain `Inter`, `Roboto`, `Arial`, or system fonts masquerading as display voice), explicit scale steps, tracking floor (`-0.04em`), and reading measure (`45–75ch`).
3. **Spatial Topology + Skeleton Test:** Sketch a concise ASCII structural wireframe for desktop and mobile. Run the **Skeleton Test**: strip out all copy mentally — does the bare geometry, scale contrast, and rhythm alone communicate hierarchy? If not, redesign the layout structure now.
4. **One Signature Breakthrough Moment:** Choose ONE engineered wow-moment from `references/layout-and-breakthrough.md` (View Transitions shared-element morph, scroll-linked choreography, tactile spring physics, shader/Canvas backdrop, clip-path reveal, or 60fps virtualized live surface) with clean progressive fallback.
5. **Pre-Code Self-Interrogation:** Ask: *"If I hide the brand name, could anyone mistake this for a generated template?"* If yes, destroy the timid piece and escalate before coding.

### Phase 4 — Build with Design-Engineering Precision

Load `references/motion-and-microcraft.md` while implementing interactions and styling.

Apply non-negotiable engineering discipline while writing code:
- **Browser Surfaces:** Theme `::selection`, `caret-color`, custom scrollbars, `:focus-visible`, `text-underline-offset`, `color-scheme`, and `font-variant-numeric: tabular-nums`.
- **Tactile Controls:** `:active { transform: scale(0.97) }` on pressables; never animate from `scale(0)` (start `scale(0.95)` + `opacity: 0`); custom `--ease-out` curves (`cubic-bezier(0.23, 1, 0.32, 1)`), never `ease-in`; under `300ms` for interactive controls; exit faster than enter; trigger-anchored `transform-origin` on popovers; zero animation on high-frequency keyboard shortcuts.
- **Real Content & States:** Author grounded, domain-specific copy (zero banned slop words, zero fake stock cast names like Priya/Marcus/Acme/Lumen). Build real `hover`, `focus-visible`, `active`, `disabled`, `loading`, `empty`, and `error` states.
- **Responsive Architecture:** Design structural mobile reflow (`390px`), not shrunken desktop columns. Zero horizontal overflow.

### Phase 5 — Real-Browser Adversarial Critique & Polish (Mandatory)

Load `references/polish-and-browser-qa.md` before final inspection.

Never declare a UI finished from reading source code alone.
1. **Render & Capture:** Launch the built UI in a real browser (or headless Chromium / Playwright) and capture screenshots at **desktop (`1440×900`)** and **mobile (`390×844`)**, plus interactive states (open menu, modal/drawer, form errors, dark/light if applicable). Inspect browser console for zero errors.
2. **Adversarial Art Director Pass (Minimum 2 Rounds):** View the actual rendered images directly and attack your own work ruthlessly:
   - *Cowardice Audit:* Where did the layout, spacing, or typography slip back into timid template habits?
   - *Squint Test:* Blurred out, do primary, secondary, and supporting groups read in exact priority order?
   - *Optical & Mobile Audit:* Check clipped text, tight mobile margins, awkward heading orphans (`text-wrap: balance`), misaligned icon baselines, flat contrast on colored surfaces, or janky transitions.
   - *Removal Test:* Remove one decorative element per pass if it does not carry meaning.
3. **Production Hygiene Audit:** Run every check in `references/polish-and-browser-qa.md` (accessibility, focus, forms, CLS, safe areas, reduced motion).
4. **Refinement Reporting:** When critiquing or upgrading an existing UI, present concrete code/visual upgrades in a clean `| Before | After | Why |` markdown table.

---

## Bundled Reference Map (Load On Demand)

| Reference File | Load When | Distilled Craft Focus |
| :--- | :--- | :--- |
| `references/anti-slop-and-copy.md` | Phase 1 & Copywriting | 5 current-gen AI slop visual clusters, structural/surface bans, 1st & 2nd gen copy tells, over-correction counters |
| `references/layout-and-breakthrough.md` | Phase 2 & Layout/Overdrive | Cross-domain world derivation, Skeleton Test, spatial rhythm, ONE signature technical breakthrough toolkit |
| `references/tokens-color-type.md` | Phase 3 & Styling | OKLCH semantic roles, dark-mode composition, typography craft, optical alignment, browser surface theming |
| `references/motion-and-microcraft.md` | Phase 4 & Interactions | Animation frequency gate, custom curves, springs, `clip-path`, tactile press/popover/tooltip micro-craft, GPU performance |
| `references/polish-and-browser-qa.md` | Phase 5 & Audits | 100+ UI hygiene & accessibility rules, real-browser desktop/mobile QA protocol, adversarial critique rubric |
