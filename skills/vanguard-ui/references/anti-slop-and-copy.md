# Anti-Slop Visual & Copy Reference

Distilled from current-generation empirical audits (Anthropic `frontend-design`, Impeccable `craft-floor`, and Taste Skill `copy-tells`). Use this file to kill generic AI habits before they reach code.

---

## 1. The 5 Current-Gen AI Slop Visual Clusters (BANNED as Defaults)

Never spend open design freedom on any of these five statistically over-represented clusters:

1. **The "Claude Default":** Warm cream background (`#F4F1EA`–`#FAF7F2`) + high-contrast serif headline + terracotta/clay accent (`#D97757`) + forest-green dark band.
2. **The Faux-Hacker Dark Mode:** Near-black `#0B0B0B` / `#111111` background + single neon acid-green, cyan, or electric purple glow accent.
3. **The Un-earned Broadsheet:** Hairline `1px` rules everywhere, `border-radius: 0`, and fake newspaper multi-column grids disconnected from the product's actual world.
4. **The SaaS Card Kit:** Content chopped into 3 identical rounded cards (`icon + heading + 2 lines`), identical border-radius on every tier, soft grey `rgba(0,0,0,0.1)` shadows, and purple-blue gradient washes.
5. **Template Chrome:** Tracked-out ALL-CAPS eyebrow/kicker above every heading; metadata joined with middots (`A · B · C`); labels styled as `WORD — fragment`; decorative `→` appended to every button or link; monospace used as "tech costume" for ordinary UI labels; accenting a single italic or colored word inside every headline.

---

## 2. Structural & Surface Refusal List

Reject these lazy reflexes immediately and rewrite the component structurally:

### Banned Scaffolds
- **Kickers / Eyebrows above headings:** Hard ban. Delete the tiny uppercase label and let the heading carry its own weight.
- **Identical 3-card feature grids:** Cards are the laziest container. Use proximity, asymmetric editorial bands, interactive live demos, annotated diagrams, or structural splits instead. **Nested cards are always wrong.**
- **The Hero-Metric Strip:** Row of 3–4 huge numbers (`99.9%`, `3x`, `10k+`) over one-word labels under the hero. Embed real proof inside the argument where it belongs.
- **Fake Section Numbering (`01 / 02 / 03`):** Only number sections when strict chronological or procedural order carries information.
- **Unnecessary Modals:** Never interrupt the user with a modal when an inline panel, drawer, or direct manipulation works better.

### Banned Surface Habits
- **Gradient text** on headlines. Create emphasis with scale, weight, width, spacing, or composition.
- **Decorative glassmorphism / backdrop blur** without an actual overlapping translucent layer that benefits from seeing movement beneath.
- **One-sided accent stripes** (`border-left: 3px solid ...`) on rounded cards. Use a full border, subtle surface shift, or clean typographic hierarchy.
- **Hard-offset block shadows (`4px 4px 0`)** outside a genuinely committed brutalist/print world.
- **Emoji or raw Unicode glyphs standing in for icons.** Use a single coherent SVG icon set with consistent stroke weight and optical sizing.
- **Fake sparklines, progress rings, or blurred placeholder boxes** pretending to be product proof. Build real interactive or crisp schematic product representations.
- **Geometric CSS cutouts (`clip-path` circle/polygon)** crudely masking organic photographic subjects.

---

## 3. Copy Anti-Slop Manual

Words are design material, not filler. Bad copy makes even brilliant typography feel synthetic.

### Hard-Banned Buzzwords (Replace with Concrete Facts)
- **Hype fluff:** *elevate, unlock, unleash, empower, harness, supercharge, turbocharge, seamless, effortless, cutting-edge, revolutionary, transformative, holistic, next-level, next-generation, world-class, best-in-class, game-changer, state-of-the-art, bespoke, synergy, leverage, reimagine, robust, unparalleled, delve, tapestry, paradigm, realm, embark, beacon, meticulous, intricate*.
- **Virtue-signaling adjectives about the brand:** *honest, calm, quiet, thoughtful, intentional, carefully crafted, steady, dependable, actually, genuinely, truly, simply*. Prove the trait with a concrete fact or design choice; never announce it.
- **Dead metaphors:** *landscape, ecosystem, journey, in the X space, hub, where X meets Y, in the heart of*.
- **Stock SaaS openers:** *"In today's fast-paced world"*, *"Unlock the power of"*, *"Say goodbye to"*, *"Whether you're A or B"*, *"Trusted by teams worldwide"*, *"All in one place"*, *"In just a few clicks"*, *"It's not just X, it's Y"*, *"Not only X, but also Y"*.

### Banned Synthetic Patterns
- **Default AI Cast Names:** Never invent *Priya, Marcus, Elena, Elara, Maya, Nora, Amara, Sarah J., Acme, Lumen, Nimbus, Apex, Zenith, Vertex, Kestrel, Halcyon, Northwind*. Use brief-provided names or culturally grounded realistic names.
- **Invented Unsourced Metrics:** Never fabricate *"38% faster"*, *"10,000+ teams"*, *"99.98% satisfaction"*, or fake quotes/testimonials unless supplied in the brief.
- **Over-Used Rhetorical Shapes:**
  - Cap `"X. Y."` two-fragment headlines at 1 per page.
  - Eliminate `"Not X, but Y"` and its disguise swaps (`"rather than"`, `"instead of"`, `"without the"`). State the positive claim directly.
  - Eliminate `-ing` riders tacked onto sentences (`", ensuring a smooth workflow"`).
  - Eliminate self-referential process talk (`"Below, you'll find"`, `"This section shows"`).
  - Never use identical paragraph lengths across every block; let copy length follow information density.

### Positive Interface Writing Rules
- **User's Mental Model:** Name controls after user intent (`"Pause alerts"`, not `"Toggle webhook state"`).
- **Specific Active Verbs:** Buttons state exact outcomes (`"Publish release"`, `"Save API key"`, never generic `"Submit"` or `"Continue"`).
- **Vocabulary Cohesion:** If the button says `"Publish"`, the confirmation toast says `"Published"`.
- **Direct Errors & Empty States:** Never apologize vaguely (`"Oops! Something went wrong"`). State what failed and the exact recovery step. Empty screens invite the immediate first action.
- **Watch Over-Correction:** Banning em dashes should not produce comma splices; banning hype should not produce dull, robotic fragments. End sections on concrete information, not cute quips.
