# Design Tokens, OKLCH Color, Typography & Browser Surfaces

Distilled from Impeccable (`colorize`, `typeset`, `craft-floor`) and Anthropic `frontend-design`. Use this file in Phase 3 to lock a bespoke, mathematically coherent visual system before coding.

---

## 1. OKLCH Color System Architecture

Design semantic roles — never a random bag of swatches. Prefer `oklch(L C H)` for new web palettes because perceptual lightness and chroma stay predictable across hues.

### Required Semantic Roles
- **Surfaces:** `--bg-canvas` (ground), `--bg-surface` (primary container), `--bg-elevated` (floating layers/popovers), `--bg-inverted` (high-contrast focal band when earned).
- **Ink:** `--ink-primary`, `--ink-secondary`, `--ink-muted`, `--ink-on-accent`.
- **Signal & Interaction:** `--accent-primary` (reserved strictly for primary action or focal narrative — never wasted on decoration), `--focus-ring`, `--selection-bg`.
- **Structure & Status:** `--border-subtle`, `--border-strong`, plus domain-appropriate `success`, `warning`, `error`, `info`.

### Color Craft Rules
- **Total Commitment Over Timid Sprinkles:** Let your dominant color or surface temperature truly own large regions or a clear structural role instead of scattering tiny pale accents everywhere.
- **Attenuate Chroma at Extremes:** Near very high lightness (`L > 0.92`) or deep darkness (`L < 0.20`), reduce OKLCH chroma (`C`) so tints feel refined rather than muddy or neon.
- **Never Put Generic Gray Text on Colored Surfaces:** Derive secondary ink on colored surfaces by adjusting lightness/opacity from that surface's hue or the foreground ink — never raw `#888888`.
- **Compose Dark Mode Explicitly:** Never mechanically invert a light theme. In dark surfaces, communicate elevation through subtle lightness steps and crisp `1px` top/outer highlights rather than heavy black drop shadows.
- **Prefer Explicit Colors Over Stacked Alphas:** Chained translucent overlays create unpredictable contrast across backgrounds.
- **Non-Negotiable Contrast Floor (WCAG AA):**
  - Body & placeholder text: **≥ 4.5:1**
  - Large display text (`≥ 24px` or `≥ 18.6px bold`): **≥ 3:1**
  - Controls, icons, borders carrying state, focus rings: **≥ 3:1**
  - Never communicate state by color alone — pair with shape, label, weight, or icon.

---

## 2. Bespoke Typography Mastery

Typography carries 70% of an interface's voice. Treat display type as active visual architecture, not a neutral container.

### Pairing & Voice
- **Ban Unexamined Defaults:** Do not default to plain `Inter`, `Roboto`, `Open Sans`, `Poppins`, or system sans for display voice unless the brief specifically requires system neutrality.
- **One Family or Two Distinct Voices:** One versatile family with wide weight/width range often beats a clumsy pair. If using two families, make their roles unmistakably distinct (e.g., expressive grotesque/condensed/serif display + hyper-legible sans or crisp technical mono strictly for data/code).
- **Load Real Fonts Properly:** Preconnect font hosts, load only used weights, use `font-display: swap`, and provide metric-matched fallbacks (`size-adjust`) to eliminate layout jump.

### Scale, Measure & Optical Discipline
- **Decisive Scale Steps:** Adjacent roles (display, section title, lead, body, metadata) must separate cleanly via combined size, weight, letter-spacing, and color — never subtle `1px` steps.
- **Display Tightening:** Large display headlines (`2.5rem–6rem`) need negative tracking (floor `-0.04em`) and tight leading (`0.95–1.12`).
- **Reading Comfort:** Web body floor `1rem` (`16px`), line measure strictly **`45–75ch`**, line-height `1.45–1.65` (slightly looser for wider measures and serif faces).
- **Dark-Surface 3-Axis Compensation:** Light text on dark backgrounds halates visually. Compensate across all three axes: slightly more `line-height`, slight positive tracking (`+0.01em` to `+0.02em`), and avoid ultra-thin weights (`< 400`).
- **Line Wrapping & Widows:**
  - `text-wrap: balance` on headings and short centered blocks.
  - `text-wrap: pretty` on body paragraphs.
  - Never hard-break headings with `<br>` unless verified across mobile (`390px`) and desktop (`1440px`).
- **Optical Vertical Centering:** When centering button/badge text with modern CSS (`text-box: trim-both cap alphabetic`), apply it to an inner `display: block` `<span>` rather than the `inline-flex` button itself, and verify optically with mixed-case labels.
- **Tabular Numerals:** Always set `font-variant-numeric: tabular-nums` on prices, metrics, timestamps, counters, and tables so columns align and live updates never jitter.
- **Typographic Punctuation:** Use true ellipsis `…`, curly quotes `“` `”`, and non-breaking spaces (`10&nbsp;MB`, `⌘&nbsp;K`).

---

## 3. Browser Surface Theming (The Unmistakable Craft Signal)

Models almost always ship unstyled browser chrome that immediately betrays a generated page. Explicitly theme every surface from your token palette:

```css
:root {
  color-scheme: light; /* or dark — matches actual theme */
}

::selection {
  background: var(--selection-bg);
  color: var(--ink-on-accent);
}

input, textarea {
  caret-color: var(--accent-primary);
}

:focus-visible {
  outline: 2px solid var(--focus-ring);
  outline-offset: 2px;
}

a {
  text-underline-offset: 0.2em;
  text-decoration-thickness: from-font;
}
```

Also set `<meta name="theme-color">` to match `--bg-canvas`, style custom scrollbars subtly where appropriate, and explicitly set `background-color` and `color` on native `<select>` elements for dark-mode Windows compatibility.
