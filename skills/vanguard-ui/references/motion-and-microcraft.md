# Motion Physics & Component Micro-Craft

Distilled from Emil Kowalski's `emil-design-eng` and Impeccable (`animate`, `craft-floor`). Use this file in Phase 4 to make every button, popover, transition, and gesture feel physically inevitable.

---

## 1. The Animation Decision Gate

Before writing any animation code, pass all four gates in order:

### Gate 1 — Should It Animate At All?
| Interaction Frequency | Verdict |
| :--- | :--- |
| **100+ times/day** (keyboard shortcuts, command palette toggle, rapid nav) | **Zero animation. Instant.** |
| **Tens of times/day** (list row hover, tab highlight) | Subtle or removed (`≤150ms`) |
| **Occasional** (modals, drawers, dropdowns, toasts) | Crisp, purposeful motion |
| **Rare / First-time** (hero signature moment, onboarding, completion) | Expressive authored choreography |

Never animate keyboard-initiated actions — animation makes repeated power-user flows feel sluggish.

### Gate 2 — Clear Purpose
Every motion must serve **spatial continuity** (same-direction enter/exit), **state change confirmation**, **tactile feedback**, or **one authored brand moment**. Delete generic scroll-triggered fade-up-on-every-section boilerplate.

### Gate 3 — Custom Easing Curves (Never Built-In `ease-in`)
Built-in CSS curves feel weak. Define strong custom tokens:

```css
:root {
  /* Instant-response entrances & exits */
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);
  /* On-screen movement / morphing */
  --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
  /* Sheet / drawer settle */
  --ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);
}
```
- **NEVER use `ease-in` on UI elements.** Starting slow delays response at the exact millisecond the user watches closely.
- **Enter / Exit:** `--ease-out` (fast start, decisive settle).
- **On-screen morph / reposition:** `--ease-in-out`.
- **Hover / color swap:** `ease` (`120–160ms`).

### Gate 4 — Speed & Asymmetric Timing
| Element | Duration |
| :--- | :--- |
| Button press feedback | `100–160ms` |
| Tooltips / micro-popovers | `125–180ms` |
| Dropdowns / selects | `150–240ms` |
| Modals / drawers / toasts | `200–450ms` |

- **UI ceiling:** Keep functional UI animations **under `300ms`** (modals, sheets, and toasts are the only documented exceptions).
- **Exit faster than enter** (e.g., enter `220ms`, exit `150ms`).
- **Deliberate press, snappy release:** E.g., hold-to-delete fills over `1.5–2s linear` and snaps back on release in `200ms var(--ease-out)`.

---

## 2. Tactile Component Micro-Craft

Unseen details compound into unmistakable quality:

- **Responsive Press Feedback:** Every pressable button/control gets subtle tactile compression:
  ```css
  .btn { transition: transform 150ms var(--ease-out), background-color 150ms ease; }
  .btn:active { transform: scale(0.97); }
  ```
- **Never Animate From `scale(0)`:** Nothing materializes from zero size in reality. Start entrances at `transform: scale(0.95); opacity: 0;`.
- **Origin-Aware Popovers:** Menus and popovers scale from their trigger anchor (`transform-origin` pointing to trigger). **Exception:** Viewport-centered modals keep `transform-origin: center`.
- **Instant Subsequent Tooltips:** Delay the *first* tooltip (`~400ms`) to prevent accidental noise, then open adjacent tooltips instantly (`transition-duration: 0ms`) while a tooltip group is already active.
- **Prefer CSS Transitions Over Keyframes for Dynamic UI:** Transitions interrupt and retarget smoothly mid-flight when users click rapidly; keyframes harshly restart from zero.
- **Use Subtle Blur (`2px`) to Bridge Awkward Crossfades:** Adding `filter: blur(2px)` briefly during text/icon state swaps melts overlapping frames into one smooth morph. Keep blur strictly `≤ 20px` (heavy blur stalls Safari).
- **`clip-path: inset()` Mastery:** Use `clip-path: inset(top right bottom left)` for GPU-smooth wipe reveals, zero-seam color-inverting active tab bars, comparison sliders, and hold-to-confirm overlays.
- **Springs for Gestures & Alive Elements:** Use spring physics (`{ type: "spring", duration: 0.45, bounce: 0.15 }`) when interactions can be interrupted mid-motion or track pointer/drag velocity. Keep bounce subtle (`0.1–0.25`); skip bounce on serious data tools.
- **Gesture & Drag Physics:**
  - Support velocity-based swipe dismissal (`Math.abs(distance) / elapsedMs > 0.11`), not just fixed distance thresholds.
  - Apply rubber-band damping past natural boundaries instead of hard walls.
  - Capture pointer events on drag start, disable text selection while dragging, and ignore secondary multi-touch points mid-drag.
- **Restrained Stagger:** When a group enters once, stagger with short non-uniform delays (`30–60ms` steps, total `< 250ms`) and never block interactivity during playback.

---

## 3. GPU Performance & Accessibility Guards

- **Compositor-Only Rule:** Animate `transform`, `opacity`, and `clip-path` only. Never animate `width`, `height`, `top`, `left`, `padding`, or `margin`.
- **NEVER `transition: all`:** Always enumerate exact transitioned properties.
- **Avoid Mutating Inherited CSS Variables on Large Containers:** Updating `--drag-y` on a wrapper recalculates styles for every descendant. Write `element.style.transform` directly on the moving node during live drags.
- **Gate Hover States for Touch Devices:**
  ```css
  @media (hover: hover) and (pointer: fine) {
    .card-action:hover { transform: translateY(-2px); }
  }
  ```
- **Honor `prefers-reduced-motion`:** Replace spatial movement with gentle `150–200ms` opacity fades; stop ambient/decorative loops; preserve functional state feedback.
- **SVG Transforms:** Apply transforms on a `<g>` wrapper with `transform-box: fill-box; transform-origin: center;`.
