# Production Polish, Hygiene Floor & Real-Browser Visual QA

Distilled from Vercel `web-interface-guidelines`, Impeccable (`polish`, `audit`, `critique`), and Taste Skill browser verification gates. Load in Phase 5 before declaring any UI complete.

---

## 1. Real-Browser Visual QA Protocol (Non-Negotiable)

Never judge a UI solely by reading JSX or CSS. Always inspect actual rendered pixels.

1. **Capture Mandatory Viewports:**
   - Desktop: **`1440×900`** (above-the-fold hero + full-page scroll).
   - Mobile: **`390×844`** (verify zero horizontal overflow: `document.documentElement.scrollWidth <= window.innerWidth`).
   - Interactive States: Open navigation menu, active tab/toggle, modal/drawer, form error state, and empty/loading states.
2. **Console & Network Cleanliness:** Zero uncaught runtime errors, zero failed font/image loads (`404`), zero broken SVG paths, zero React hydration mismatches.
3. **Adversarial Art Director Critique (Minimum 2 Passes):**
   Inspect your own screenshots coldly and answer each question with visible evidence:
   - **Originality Check:** If the brand name is blurred out, does ANY section revert to a generic template or one of the 5 AI-slop clusters? If yes, rebuild that section boldly.
   - **Squint Test:** Blur your vision — do primary focus, secondary support, and action CTA separate immediately in order?
   - **Optical Balance:** Check uneven padding, cramped mobile headlines, clipped buttons, awkward widow words, misaligned icon/text baselines, and contrast on images or tinted surfaces.
   - **Chanel Removal Pass:** Identify one accessory, border, badge, or shadow per section that adds noise without meaning, and cut it.

---

## 2. Production UI Hygiene Checklist (Vercel + Impeccable Floor)

Triage and fix defects in strict priority order: **(1) Broken tasks / console errors → (2) Missing states → (3) Responsive / hierarchy / contrast → (4) Micro-craft & accessibility → (5) Code cleanup.**

### Accessibility & Semantics
- Use semantic HTML (`<button>` for actions, `<a href>` / `<Link>` for navigation, `<label>`, `<table>`) — never `<div onClick>` or `<span onClick>`.
- Every icon-only button requires `aria-label`; decorative icons require `aria-hidden="true"`.
- Every `<img>` needs explicit `width` and `height` (zero CLS) plus meaningful `alt` (or `alt=""` if purely decorative).
- Logical heading hierarchy (`<h1>`–`<h6>`), skip link for main content, `scroll-margin-top` on anchor headings.
- Async toasts and live validation use `aria-live="polite"`.
- Interactive elements expose crisp `:focus-visible` rings (never bare `outline: none` without replacement); sticky headers/overlays must never cover focused elements.

### Forms & Destructive Flows
- Correct `type` (`email`, `tel`, `url`, `number`), `inputmode`, `autocomplete`, and meaningful `name`.
- Never block paste (`onPaste` + `preventDefault`).
- `spellCheck={false}` on emails, codes, handles, API keys.
- Clickable labels (`htmlFor` or wrapped control) with zero dead zones on checkboxes/radios.
- Inline field errors immediately adjacent to inputs; focus first invalid input on submit; submit button shows loading state (`"Saving…"`) without flickering disabled states prematurely.
- Destructive actions require explicit confirmation or undo window — never silent irreversible deletion.

### Content Extremes, Layout & Touch
- Flex children holding text require `min-w-0` so `truncate` / `line-clamp-*` / `break-words` actually work.
- Handle short, average, very long, and empty strings/arrays gracefully — never render broken empty grids.
- Above-the-fold hero images use `fetchpriority="high"`; below-fold media uses `loading="lazy"`.
- Touch & safe areas: `touch-action: manipulation`, intentional `-webkit-tap-highlight-color`, `overscroll-behavior: contain` inside modals/drawers/scroll panes, and `env(safe-area-inset-*)` on full-bleed mobile chrome.
- Never disable zoom (`user-scalable=no` or `maximum-scale=1` is banned).
- Format dates, numbers, and currency with `Intl.DateTimeFormat` / `Intl.NumberFormat`; guard server/client date formatting against hydration mismatches; wrap brand names and code tokens in `translate="no"` where helpful.
- Sync filter, tab, and pagination state to URL query params when deep-linking helps users.

---

## 3. Required Review Output Format (When Auditing or Upgrading UI)

When reporting refinements or auditing existing UI code, present concrete changes in a crisp markdown table — never verbose prose lists:

| Before | After | Why |
| :--- | :--- | :--- |
| `transition: all 300ms ease-in` | `transition: transform 180ms var(--ease-out)` | Avoid `all` and sluggish `ease-in`; explicit GPU property |
| 3 identical white cards with grey shadow | Asymmetric split layout grouped by proximity | Eliminates SaaS card-kit slop and sharpens reading order |
| `<div>` click handler without focus state | `<button>` with `:focus-visible` and `:active` scale | Restores keyboard access and tactile press response |
