# Layout, Visual World Derivation & Breakthrough Toolkit

Distilled from Impeccable (`new-work-world`, `layout`, `bolder`, `overdrive`). Use this file to invent genuinely original spatial architectures and engineer ONE unmistakable technical wow-moment.

---

## 1. Cross-Domain Visual World Derivation

Great UI does not copy another website. It translates the structural logic of a non-software world into digital craft.

### How to Derive 3 Orthogonal Candidates
1. **Anchor in the Audience's Real World:** Ask two questions:
   - *What would this product look like as a precision physical object?*
   - *What did this domain's artifacts, signage, publications, or rituals look like before the web?*
2. **Enforce 3 Distinct Material Families:** Your 3 candidates MUST come from 3 completely different families (never 3 variations of minimal dark tech). Examples of orthogonal families:
   - *Tactile Print & Editorial:* Swiss standards manual, risograph zine, architectural monograph, archival index card drawer, museum wall placard.
   - *Precision Instrument & Industrial:* Avionics HUD, mechanical dive watch dial, Braun/Rams industrial hardware, modular synth patchbay, oscilloscope graticule, surveying map.
   - *Spatial & Architectural:* Concrete gallery plinth, Japanese woodblock grid, transit wayfinding signage, botanical specimen plate, theatrical stage lighting.
3. **Mode Calibration (Avoid Costumes):**
   - **`Persuade` (Landing / Brand / Showcase):** Full expressive commitment. Asymmetric topology, dramatic scale shifts, full-bleed color fields, and bold editorial pacing are encouraged.
   - **`Operate` (App / Dashboard / Workflow):** Translate *discipline* (color commitment, crisp grid geometry, typographic clarity, tactile feedback) — never build an unusable gimmick or literal hardware skeuomorphism that slows daily tasks.
   - **`Read` (Docs / Knowledge / Publishing):** Prioritize scanability, generous breathing room, crisp hierarchy, and structural landmarks.

### The Anti-Safety Elimination Test
Before selecting a direction, evaluate all 3 candidates on:
1. **Novelty:** Does the *structural topology* break away from standard navbar + centered hero + 3-column grid?
2. **Conviction:** Would swapping the brand name break the design because it belongs uniquely to this product?
3. **Viability:** Can it ship cleanly across desktop (`1440px`) and mobile (`390px`) within performance budgets?

**Strike out the safest candidate immediately.** If #1 and #2 only differ in color palette while sharing the same layout skeleton, discard both and invent a genuinely different layout topology.

---

## 2. Spatial Architecture & The Skeleton Test

Layout encodes product priority through reading order, grouping, and interval contrast — not decorative containers.

### Structural Principles
- **The Skeleton Test:** Mentally delete every word of copy from your planned layout. Does the bare arrangement of mass, negative space, scale shifts, and structural lines STILL declare what leads, what supports, and where the user acts? If boldness disappears without words, you only scaled font sizes — redesign the structure.
- **Proximity Before Boxes:** Group related items tightly and separate unrelated groups generously before drawing a single border or card background.
- **Rhythmic Interval Contrast:** Never repeat the exact same padding/margin everywhere (equal spacing flattens hierarchy). Use a `4px` base scale and contrast tight intra-group gaps (`8–12px`) with dramatic inter-section breathing room (`64–128px`).
- **One Peak Per Scroll:** Alternate pacing — a high-density interactive anchor followed by expansive negative space creates visual tension and keeps attention alive.
- **Structural Responsiveness:** Mobile (`390px`) is not a squished desktop grid. Reorder, collapse secondary chrome, convert side-by-side splits into crisp vertical rhythm, and preserve full touch targets (`≥44×44px`).
- **Optical Alignment:** Verify alignment with human eyes on screenshots, not just CSS math. Icons, angled shapes, and display headlines often need `1–3px` optical nudges.

---

## 3. The Signature Breakthrough Toolkit (Pick ONE)

Ambitious interfaces earn memory through **one authored technical moment** that serves the product — never five competing gimmicks.

### Choose by Surface Job
- **Marketing / Editorial / Showcase:** Scroll-driven spatial reveal, interactive live product sculpture, generative WebGL/Canvas texture reacting smoothly to pointer inertia, or cinematic View Transition between views.
- **Functional Apps / Dashboards:** Shared-element View Transitions (row morphing smoothly into detail view, trigger button morphing into dialog), instant optimistic updates with crisp spring feedback, 60fps virtualized tables handling 50k+ rows without flicker, or direct-manipulation canvas/scrubbers.
- **Data-Dense Surfaces:** GPU-rendered charts/maps (Canvas 2D / WebGL / `OffscreenCanvas`), smooth animated state morphs, and zero-jank filter transitions.

### High-Leverage Browser Capabilities
| Capability | Best Use | Guardrail / Fallback |
| :--- | :--- | :--- |
| **View Transitions API** | Shared-element morphing across views/states (`document.startViewTransition`) | Feature-detect; instant state swap fallback |
| **Scroll-Driven Animations** | CSS-only `animation-timeline: scroll()` / `view()` parallax, progress, reveals | Wrap in `@supports (animation-timeline: scroll())`; clean static layout fallback |
| **`@starting-style` & `@property`** | Zero-JS entry animations from `display: none`; smooth typed gradient/color interpolation | Standard visible default if unsupported |
| **Spring Physics & WAAPI** | Interruptible gestures, drag-with-momentum, magnetic/tactile micro-physics | Honor `prefers-reduced-motion`; fall back to crisp opacity fade |
| **Canvas 2D / WebGL / SVG Filters** | Organic shader light, grain/turbulence displacement, interactive data fields | Lazy-init near viewport; pause when off-screen via `IntersectionObserver`; WebGL2 → CSS static fallback |
| **Virtualization & Web Workers** | 60fps large tables/lists, off-main-thread filtering/rendering | Keep DOM lean; never block input thread |

### Discipline Rules
- **60fps Floor:** If an effect drops below 50fps on mid-range hardware, simplify or cut it.
- **The Removal Test:** Turn the signature moment off — does the product genuinely lose clarity or magic? If nobody notices, cut it.
- **Never Mask Weak Fundamentals:** Fix hierarchy, spacing, and typography BEFORE spending effort on shaders or motion.
