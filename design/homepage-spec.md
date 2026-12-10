# z-axis — Homepage Specification (Design Blueprint)

**Status:** Proposed v2 — awaiting approval
**Depends on:** `design/design-direction.md` (✅ approved 2026-11-27). All tokens referenced here (`paper/*`, `depth/*`, `signal/*`, `viz/*`, type styles, spacing) are defined there.
**PRD basis:** §6.1 Landing / input page, plus §5, §6.2 (panel option), §9, §12.4, §13, §14, §15
**Figma destination (not yet touched):** `z-axis — Website Design` · fileKey `ps8sDxMrzS3CSv0PftAZUy`

---

## 0. Working assumptions

The direction was approved without explicit answers to the open questions. This spec adopts my earlier recommendations. **Any of these can be changed before Figma work starts.**

| # | Assumption | Effect on this spec |
|---|---|---|
| A1 | Accent is `signal/base` `#D4F53C`. Fonts are Newsreader / Geist / Geist Mono. | Used throughout |
| A2 | **Generation status is an in-place panel** that replaces the composer on the homepage (PRD §6.2 "page or panel") | §4.9 defines the panel states |
| A3 | **Two-stroke engine visuals are precise vector illustrations** built in Figma, standing in for real Three.js renders until they exist | §§4–7 |
| A4 | The upload limit is shown as **10 MB** (placeholder, PRD §18.4) | Composer copy |
| A5 | **Three concepts only.** No fourth (circuit or pulley). | Examples, concepts |
| A6 | Pendulum length and amplitude controls are shown, marked "if implemented" | Concepts §7 |
| A7 | No recent-results list on the homepage (PRD §6.4 optional) | — |

**Narrative device:** one artefact, a **two-stroke engine cross-section** (PRD Journey 1), travels through the page:
1. Printed figure in the hero.
2. Transformed in How it works.
3. Explored in the viewer preview.
4. Summarised in the concepts card.

The pendulum and electric field appear in the concepts section. This keeps the story coherent and keeps the asset count down.

---

## 1. Page map

| # | Section | Anchor | World | Pattern | Desktop height (approx.) | Mobile height (approx.) |
|---|---|---|---|---|---|---|
| G1 | Global navigation | — | Follows section | Sticky bar | 72 | 60 |
| 1 | Hero + Composer | `#start` | Paper | 5 / 7 split | 1,064 | 1,520 |
| 2 | How it works — "Off the page" | `#how-it-works` | Paper → Depth | 4-panel transformation strip | 1,150 | 1,900 |
| 3 | Inside the viewer | `#viewer` | Depth | Full-width product frame + legend | 1,450 | 1,700 |
| 4 | Supported concepts | `#concepts` | Depth | Accordion / stage + card | 1,220 | 1,450 |
| 5 | Clear about what it knows | `#limits` | Paper | 4-column hairline row + specimen | 950 | 1,350 |
| 6 | Closing call to action | — | Paper | Centred statement | 640 | 520 |
| G2 | Footer | — | Depth | Columns + bottom bar | 360 | 560 |

**Total:** ~6,900px on desktop and ~9,000px on mobile.

**Rhythm rules**
- No two adjacent sections share a layout pattern.
- The page changes world twice: **paper → depth** (end of §2) and **depth → paper** (start of §5). There are no other background bands.
- Every section boundary is a **full-bleed 1px hairline**: `paper/line` on paper and `depth/line` on depth. At a world switch, the hairline belongs to the incoming world.
- Faint **vertical rails** run through every section at the container edges: x = 72 and x = 1368 on desktop, 1px, in `paper/line` / `depth/line` at 60% opacity. There are no rails on mobile.

**Grid reference (desktop 1440):** 12 columns, 86px column, 24px gutter, 72px margins. Column *n* starts at x = 72 + (n−1)·110.
**Common spans:**

| Span | Width |
|---|---|
| 3 cols | 306 |
| 4 cols | 416 |
| 5 cols | 526 |
| 6 cols | 636 |
| 7 cols | 746 |
| 8 cols | 856 |
| 12 cols | 1,296 |

**Grid reference (mobile 390):** 4 columns, 80px column, 10px gutter, 20px margins, 350px container.

---

## 2. Global navigation (G1)

### Purpose
Identify the product, mark it as a prototype, give simple in-page navigation, and keep a route to the composer from anywhere.
**PRD:** §6.1.1 (no account or community navigation), §14 (prototype messaging).

### Content and copy
| Element | Copy |
|---|---|
| Wordmark | `z-axis` lowercase (`assets/icons/z-axis-logo-lowercase-black.svg` / `-white.svg`), linking to page top |
| Status tag | `PROTOTYPE` |
| Links | `How it works` → `#how-it-works` · `Concepts` → `#concepts` · `Limits & privacy` → `#limits` |
| Action | `TRY IT ↓` → `#start`, focusing the first composer control |
| Skip link (first focusable, visible on focus) | "Skip to the visualization form" |

### Visual hierarchy
1. Wordmark
2. `TRY IT` button
3. Links
4. Prototype tag

The bar should feel quiet. The hero H1 must stay the dominant element on first load.

### Layout and composition
A full-bleed bar with its content in the 1,296 container. The wordmark and tag sit left. The links and button are grouped right with 32px gaps, and there are 40px between the last link and the button. A 1px hairline runs along the bottom.

### Background and colour
- **On paper:** solid `paper/base`, `ink/primary` text, `paper/line` hairline.
- **On depth:** solid `depth/base`, `on-depth/primary` text, `depth/line` hairline.
- The bar swaps world when the section beneath its bottom edge changes (150ms colour cross-fade).
- No blur, translucency or shadow.

### Typography
- Links: `label/button` (Geist Mono Medium 13, uppercase, +4%).
- Tag: `label/m` (Geist Mono 12, uppercase, +6%) in a 1px `ink/muted` outline, `radius/xs`, 4/8px padding.

### Images and assets
Wordmark SVGs (supplied). Menu and close icons (to create).

### Buttons and CTAs
`TRY IT ↓`: **Secondary** button (1px ink outline, transparent fill), 40px visual height with a 44px hit area. On depth, the outline uses `on-depth/primary`.

### Interactions
- **Active section:** the link for the section in view gets a 2px underline (ink on paper, `signal/base` on depth).
- **Hover:** the link's underline grows from left to right over 200ms.
- `TRY IT` fades out (and is removed from tab order) while the composer is ≥50% in view.
- **Focus:** the standard focus ring (2px `signal/base` + 2px offset).

### Desktop (1440)
| Element | Size and position |
|---|---|
| Bar | Height 72 |
| Wordmark | Artwork trimmed to its paths, 24px tall (~93px wide), x = 72, vertically centred |
| Tag | 12px after the wordmark |
| `TRY IT` | Right edge at x = 1368 |
| Links | Right-aligned before the button |

### Mobile (390)
- **Bar:** height 60, with the wordmark (20px tall) and tag on the left. On the right is a `MENU` button: mono label plus a 20px icon, 44×44 hit area.
- **Menu sheet (open state, its own frame):**
  - Full-screen, in the current world's background, with the close button in the same position.
  - The three links are set in `display/m` serif (26/32), each 64px tall and separated by hairlines.
  - A `TRY IT` primary button, full width, is pinned 24px above the bottom safe area.
  - Footer note in `body/s`: "z-axis is a prototype with limited concept coverage."

---

## 3. Section 1 — Hero + Composer (`#start`)

### Purpose
The working core of the homepage. It states the offer in one glance and lets a student start immediately with their own image or a typed concept.
**PRD:** §6.1.2 Introduction · §6.1.3 Input mode · §6.1.4 Upload area · §6.1.5 Optional context · §6.1.6 Renderer preference · §6.1.7 Generate action · §6.1.8 Example prompts · §5.1–5.4 · §13 input errors · §14 copy · §15 privacy · IN-01 to IN-09.

### Content and copy

**Left column: introduction**
| Element | Copy |
|---|---|
| Eyebrow | `FIG. 00 — STEM DIAGRAM → INTERACTIVE MODEL` |
| H1 | **Turn STEM diagrams into interactive experiences.** *(PRD §14 verbatim)* |
| Lead | Upload a textbook illustration or enter a concept. Explore how it works through interactive 2D and 3D visualizations. *(PRD §14 verbatim)* |
| Prototype notice (info icon) | z-axis is an early prototype and supports a small set of physics and mechanics concepts. |
| Specimen figure caption | `FIG. 01 — TWO-STROKE ENGINE, CROSS-SECTION` |

**Right column: composer** (from top to bottom)
| # | Element | Copy |
|---|---|---|
| a | Input-mode segmented control (label visually hidden: "How do you want to start?") | `Upload an image` · `Describe a concept`. Default: Upload an image. |
| b1 | Dropzone (image mode) | Upload icon. **"Drop a textbook image here, or browse your device."** ("browse your device" is the underlined action). Helper: "You can also describe a topic without uploading an image." Format line: `JPG · PNG · WEBP — UP TO 10 MB` *(PRD §14, split for scanability)* |
| b2 | Concept field (text mode; replaces b1) | Label "Concept or question". Placeholder "e.g. Show how a simple pendulum moves". Hint "Keep it to one concept." |
| c | Context field | Label "Add an instruction" + `(optional)` in muted. Placeholder in image mode: "e.g. Focus on how the piston moves". In text mode: "e.g. Create a 2D version". |
| d | Renderer preference | Label "Show it as". Options `Automatic` · `2D` · `3D` (default Automatic). Helper for Automatic: "We'll recommend 2D or 3D for this concept." For 2D/3D: "If [2D/3D] doesn't suit this concept, we'll explain why." |
| e | Primary button | `GENERATE VISUALIZATION →` |
| f | Privacy line (lock icon) | Your image is only used to build your visualization and is never made public. |
| — | Hairline | — |
| g | Examples header | Left `TRY A SUPPORTED EXAMPLE`, right `3 CONCEPTS AVAILABLE` |
| g | Example chips | `Two-stroke engine` + tag `3D` · `Electric field around charges` + tag `2D` · `Simple pendulum` + tag `2D` |
| h | Coverage note | Coverage is limited while z-axis is a prototype. **See what's supported ↓** (link → `#concepts`) |

**Example prompts inserted by chips (text mode):**
| Chip | Prompt | Renderer set |
|---|---|---|
| Engine | "Show how a two-stroke engine works." | 3D |
| Field | "Show the electric field around a positive and a negative charge." | 2D |
| Pendulum | "Show how a simple pendulum moves." *(PRD §5.2)* | 2D |

### Visual hierarchy
1. H1
2. Composer, with the Generate button as its focal point
3. Lead
4. Dropzone
5. Examples
6. Specimen figure
7. Notice and privacy lines

The H1 and the composer must read as one statement and its action: "Turn diagrams into…" → "here's where you do it".

### Layout and composition
- An asymmetric 5 / 7 split separated by a vertical 1px `paper/line` hairline in the gutter (x = 610).
- The top of the composer aligns with the eyebrow's top. Its bottom aligns with the bottom of the specimen figure, so both columns end on one line.

### Background and colour
- **Section:** `paper/base`.
- **Graph-paper grid:** a 24px grid in `paper/grid`, 1px, **masked to the left column only**, stepping from 100% to 0% opacity over the last 3 rows. Use discrete steps, not a gradient glow. The composer sits on clean paper for focus.
- **Composer:** `paper/raised` (#FFFFFF), 1px `paper/line-strong` border, `radius/m`.
- **Drafting corner ticks:** 12px L-shaped, 1px `ink/primary`, sitting 8px outside each corner.
- **Signal:** appears only on focus rings and the selected segment's indicator dot. Generate uses ink.

### Typography
| Element | Style |
|---|---|
| Eyebrow | `label/m`, `ink/muted` |
| H1 | `display/xl` Newsreader Light 80/80 −3%, `ink/primary` |
| Lead | `body/l` 18/28, `ink/secondary`, max-width 480 |
| Notice | `body/s`, `ink/muted` |
| Field labels | Geist Medium 14/20, `ink/primary` |
| Placeholder | `body/m`, `ink/muted` |
| Helpers | `body/s`, `ink/muted` |
| Segmented options | Geist Medium 14/20 (sentence case, for readability) |
| Composer mono text (format line, example header, chip tags) | `label/m` |
| Chip names | Geist Regular 14 |
| Button | `label/button` |

### Images and assets
- **Engine cross-section line drawing (Type A):** an original textbook-style figure.
  - **Parts:** cylinder, piston, connecting rod, crankshaft, crankcase, spark plug, intake, transfer and exhaust ports.
  - **Style:** 1.25px ink strokes, hatched section fills (45°, 4px spacing), and 4–5 mono leader-line labels (`PISTON`, `CYLINDER`, `CONNECTING ROD`, `CRANKSHAFT`, `EXHAUST PORT`).
  - **Size:** 526×248, placed in the left column. ⚠️ *Create*
- **Icons (20px, 1.5px stroke):** upload, info, lock, image, close, alert, arrow-right, arrow-down, spinner. ⚠️ *Create or source*
- **Selected-state thumbnail:** the same engine drawing, rendered as an upload with a slight off-white paper tone and no labels cropped. ⚠️ *Create (derived)*

### Buttons and CTAs
| Button | Type | Size | Behaviour |
|---|---|---|---|
| `GENERATE VISUALIZATION →` | **Primary:** ink fill, `paper/base` label | Full composer width, 52px tall, `radius/xs` | Validates, then submits |
| `REPLACE` / `REMOVE` (Selected state) | **Ghost:** mono label + icon | 36px visual, 44px hit area | — |
| `browse your device` | Inline text button, underlined | — | Opens the file picker |
| Example chips | **Chip:** 1px `paper/line-strong`, `radius/xs`, 36px tall, 12px horizontal padding, `ink/primary` text, tag in `ink/muted` mono | — | See interactions |
| `See what's supported ↓` | Inline link | — | Scrolls to `#concepts` |

### Interactions
- **Mode switch:** cross-fades b1 ↔ b2 (150ms). Field values are kept per mode. Context placeholder copy follows the mode.
- **Dropzone:** see the state table below. Supports click, keyboard (Enter/Space opens the picker), drag-and-drop and, optionally, paste.
- **Validation runs client-side on file select:** type by content (server-confirmed), size and dimensions.
- **Generate:**
  - Validates first. If nothing has been entered, it shows an inline error and moves focus.
  - Otherwise it enters **Submitting** immediately: disabled, spinner, `STARTING…`. This prevents duplicate submits (PRD §6.1.7).
  - Then the **Status panel** (§3.9) replaces the composer contents in place.
- **Example chips:**
  - Switch to text mode, fill the prompt, set the renderer, and move focus to Generate.
  - They **never auto-submit**.
  - A filled chip shows a selected state (ink border + check) until the field is edited.
- **Renderer control:** arrow keys move the selection, and the helper text updates through a polite live region.

### 3.8 Composer states (each one is a component variant and a state frame)
| State | Visual change | Copy |
|---|---|---|
| Image · Empty | Dashed 1px `paper/line-strong` (4/4) dropzone, `paper/sunken` fill | Default copy |
| Image · Drag-over | Solid 1.5px ink border, fill darkens one step, icon nudges up 4px | "Release to upload" |
| Image · Uploading | Thin ink progress line across the dropzone top, file name shown | "Uploading engine-diagram.png…" |
| Image · Selected | Preview thumbnail (object-fit **contain**, max 200px tall, never cropped), file name, `1.2 MB · 1600×1200`, `REPLACE` / `REMOVE` | — |
| Image · Error: type | `feedback/error` border + alert icon + message; selection cleared | "This file type isn't supported. Upload a JPG, PNG or WebP image." |
| Image · Error: size | Same as above | "This image is larger than 10 MB. Try a smaller file or a screenshot of just the diagram." |
| Image · Error: corrupt | Same as above | "We couldn't read this image. It may be damaged. Try saving or exporting it again." |
| Text · Empty / Focus / Filled | Standard field states | — |
| No input on Generate | Inline error above the button; focus moves to the dropzone or concept field | "Add an image or describe a concept to continue." |
| Submitting | Button disabled + spinner + `STARTING…`; inputs read-only at 60% | — |
| Example selected | Chip selected; concept field filled; renderer set | — |

### 3.9 Status panel (in place of the composer: PRD §6.2, §13, Journey 5)
The panel keeps the composer's outer frame and corner ticks; the contents swap. The left column is unchanged.

| Element | Content |
|---|---|
| Header | `VISUALIZATION REQUEST` label. Input summary: a thumbnail plus file name, or the quoted prompt; renderer preference shown as a tag. |
| Stage tracker | Vertical list of **6 stages** (PRD §6.2), each with a `[01]`–`[06]` mono index, a label, and a state of pending (muted), active (ink + spinner + signal dot) or done (check). |
| Status line | Human-readable status of the current stage, e.g. "Identifying the parts and how they connect…" |
| Actions | `BACK TO INPUT` (ghost). Leaving the page does not cancel the job. |
| Footnote | "You can refresh this page. Your request will keep its place." *(Shown only if JOB-08 recovery is implemented.)* |

**Stage labels:** these merge PRD §6.2's six stages with the §14 student-facing copy.

| # | Label |
|---|---|
| 01 | Upload received *(text input: "Request received")* |
| 02 | Understanding your input |
| 03 | Planning the visualization |
| 04 | Building the model |
| 05 | Checking the result |
| 06 | Preparing the interactive scene |

| Panel state | Copy and actions |
|---|---|
| In progress | As above |
| Taking longer than usual | Notice: "This is taking longer than usual. We're still working on it." Same actions. *(PRD §13)* |
| Ready (only after the backend confirms) | Stage 06 done → `OPEN VISUALIZATION →` (primary). Auto-opens after 1s unless the user has moved focus. |
| Unsupported or ambiguous | "We couldn't confidently create a visualization for this input yet. Try adding more context or choosing a supported topic." *(PRD §14 verbatim)* → `ADD CONTEXT` (returns to the composer with its values kept and focus in the context field) · `SEE SUPPORTED TOPICS` (scrolls to `#concepts`) |
| Failed (provider or validation) | "Something went wrong while building this visualization. You can try again. Your input is still here." → `TRY AGAIN` (controlled retry, JOB-07) · `BACK TO INPUT` |

### Desktop (1440)
| Element | Position and size |
|---|---|
| Section | y 0–1064 (the header overlays 0–72). Content top y = 136; bottom padding 96. |
| Left column (cols 1–5, x 72, w 526) | Eyebrow y 136 · H1 y 168 (4 lines, ~320 tall) · lead y 520 · notice y 636 · specimen figure y 721–969 |
| Composer (cols 6–12, x 622, w 746, ~833 tall) | y 136–969. Padding 32. |
| Composer internal stack | segmented 44 → 24 → dropzone 232 → 20 → context field 76 → 20 → renderer group 100 → 24 → Generate 52 → 12 → privacy line 20 → 24 → hairline → 24 → examples header 16 → 12 → chips 36 (one row) → 12 → coverage note 20 |

### Mobile (390)
**Order:** eyebrow → H1 → lead → notice → composer. **The specimen figure is hidden**; it appears in §2.

| Element | Size |
|---|---|
| Section | Content top 92; side margins 20 |
| H1 | 44/46 (4 lines) |
| Lead | 17/26 |
| Composer | 350 wide, padding 20; corner ticks kept (8px) |
| Segmented control | Full width, 2 × 155 |
| Dropzone | 168 tall. Primary-style `CHOOSE AN IMAGE` button (full width, 48) with the helper beneath. Drag copy is hidden on touch devices; the format line stays. |
| Renderer control | Full width, 3 × 103 |
| Generate | Full width, 52 |
| Example chips | One horizontally scrolling row (snap, 8px gap, right-edge fade done by masking, not a gradient overlay), coverage note beneath |
| Status panel | Replaces the composer; the page scrolls it to the top of the viewport |

**Accessibility**
- The dropzone is a single labelled button: "Upload an image: drop a file or browse".
- Errors are linked with `aria-describedby` and announced assertively.
- Status updates are announced politely, one per stage change.
- Every interactive element is at least 44px.

---

## 4. Section 2 — How it works: "Off the page" (`#how-it-works`)

### Purpose
Explain, in student language, what happens between upload and model, and build trust through its "understand first" approach. It also carries the page's signature transformation moment and hands the page from paper to depth.
**PRD:** §1.3 principles 1–3 · §3.2 · AI-01/03/04 · VG-01/03/04 · TP-08 · VA-01 · RE-12 · §6.2 stage vocabulary.

### Content and copy
| Element | Copy |
|---|---|
| Eyebrow | `HOW IT WORKS` |
| H2 | **It reads the diagram before it draws anything.** |
| Intro (right) | Your diagram goes through four steps before it becomes a model you can explore. Different drawings of the same idea lead to the same tested model. |

| Step | Mono label | Title | Text | Panel visual |
|---|---|---|---|---|
| 01 | `[01] UNDERSTAND` | Reads what's on the page | Finds the concept, its parts, their labels and how they connect. If it isn't sure, it tells you. | The engine line drawing with the parts outlined, and mono tags on leader lines (`PISTON 0.94`, …). Confidence numbers are **not** shown, to avoid presenting model certainty as fact (AI-09). Use plain tags instead. |
| 02 | `[02] PLAN` | Chooses how to show it | Decides whether 2D or 3D explains it better, and matches it to a model built for that concept. | Left half: the drawing. Right half: the drawing dissolving into mono characters (`# 0 + · /`). A readout chip `RENDERER: 3D · TEMPLATE: TWO-STROKE ENGINE`. |
| 03 | `[03] CHECK` | Checks it before you see it | Every model is validated before it reaches your screen. Nothing unverified gets rendered. | The character field settles into an even grid in `on-depth/muted`. Checklist readout: `PARTS ✓  MOTION ✓  LABELS ✓  LIMITS ✓`. |
| 04 | `[04] EXPLORE` | Hands you the model | Turn it, play it, select a part and step through each stage at your own pace. | The engine model in 3/4 view on a perspective grid floor, with the piston selected (signal outline) and an x/y/z gizmo bottom-left. |

### Visual hierarchy
1. The transformation strip, as one continuous image read left to right
2. H2
3. Step titles
4. Step text
5. Mono labels

### Layout and composition
- **Heading row:** H2 on cols 1–7, intro on cols 9–12, aligned to the H2's last baseline.
- **Below:** a **4-panel strip** across the full 1,296 container, each panel 324 wide and separated by 1px hairlines. The panels read as a single figure plate with drafting corner ticks at the strip's four outer corners.
- **Under each panel:** its step text block.
- **Progress line:** a 1px line runs above the labels across the full width, with 4 ticks, filled in ink up to the panel being described. In the static design all four steps are shown, so it is fully filled.

### Background and colour
- **Section:** `paper/base`.
- **The strip itself crosses worlds** (this is the hand-off):

| Panel | Background | Content colour |
|---|---|---|
| 01 | `paper/raised` | Ink strokes |
| 02 | `paper/raised` | Ink strokes and ink characters |
| 03 | `depth/raised` | `on-depth/muted` characters, `on-depth/primary` checklist |
| 04 | `depth/base` | Grid floor `viz/grid-floor`; model in `viz/metal` with `viz/intake` and `viz/combustion` gas accents; signal selection |

- The section's bottom hairline is `depth/line`, and §3 begins on depth.

### Typography
| Element | Style |
|---|---|
| Eyebrow | `label/m` `ink/muted` |
| H2 | `display/l` Newsreader Light 56/60 |
| Intro | `body/l` `ink/secondary` |
| Step labels | `label/m`, ink |
| Step titles | `heading/s` Geist Medium 20/28 |
| Step text | `body/m` `ink/secondary`, max 3 lines at 306 wide |
| In-panel readouts | `label/m`, on chips with a 1px border and `radius/xs` |

### Images and assets
| Asset | Status |
|---|---|
| Engine line drawing (shared with hero), with an "outlined parts" variant | ⚠️ Create |
| Character-field rendering of the drawing: a monospaced glyph grid sampled from the drawing's strokes. Generated programmatically in Figma as text or vector, ~6px glyph pitch. | ⚠️ Create |
| Engine model, 3/4 cutaway view (Type C, vector), also used in §3 and §4 | ⚠️ Create |
| Perspective grid floor | ⚠️ Create |
| x/y/z gizmo: 3 short 1px axes with mono `X Y Z` labels. Monochrome, no axis colours, to keep `viz/*` reserved. | ⚠️ Create |

### Buttons and CTAs
None. This section is explanatory and leads straight into §3.

### Interactions (built site)
- **Desktop, motion allowed:** the section pins for ~4 viewport heights.
  - A single large stage (1,296×560) shows one step at a time and morphs through 01→04. The text block and the progress line advance with scroll.
  - The section background interpolates from `paper/base` to `depth/base` across steps 03→04. This is a flat colour change linked to scroll, not a gradient.
- **Reduced motion, tablet and mobile:** the static 4-panel strip exactly as designed.
- **Figma:** the page frame shows the static strip. Four frames, `Motion / How it works / 01–04`, document the pinned keyframes for engineering.
- Panel loops when in view: step 01 tags fade in sequentially; step 04 slowly rotates ±15° (in Figma, a static pose).

### Desktop (1440)
| Element | Position and size |
|---|---|
| Top padding | 128 |
| Heading row | ~140 |
| Gap | 64 |
| Strip | 1,296×480 at x 72 |
| Gap | 32 |
| Progress line + labels | 24 |
| Gap | 16 |
| Step text blocks | 4 × (300 wide, 24px right padding), ~120 tall |
| Bottom padding | 128 |

### Mobile (390)
- **Heading:** eyebrow, H2 (34/38), intro (`body/m`).
- **Four stacked step blocks**, 48px apart, each with:
  - a figure panel (350×236, with corner ticks on the panel)
  - a 16px gap
  - a `[0n]` label + 16px progress segment
  - a title (`heading/s` 18/26)
  - the text
- **Background:** blocks 01–02 sit on `paper/base`. From block 03 the **section background switches to `depth/base`**: a full-bleed change starting 48px above block 03, with text colours inverted. This is the mobile version of the world switch.
- No pinning.

**Accessibility:** the strip is one figure with `figcaption` text: "Four steps: the diagram is read, planned, checked, then turned into an interactive 3D model." The character-field panels are `aria-hidden`.

---

## 5. Section 3 — Inside the viewer (`#viewer`)

### Purpose
Show exactly what a student gets: a working model they control, not a video. It previews the real viewer (PRD §6.3) faithfully without designing that page in full.
**PRD:** §1.1 · §2.3 · §6.3 items 1–8 (depicted) · RE-03/04/05/06/07/08/09/10 · §9.1 · §14 (simplification note) · §2.2 (teacher mention).

### Content and copy
| Element | Copy |
|---|---|
| Eyebrow | `THE VIEWER` |
| H2 | **Turn it, pause it, ask what each part does.** |
| Lead | Every visualization is a working model, not a recording. Explore at your own pace, with a plain-language explanation for each stage. |
| Teacher note (right column) | Useful in class too. Teachers and tutors can open any example to demonstrate a concept. |

**Product frame contents** (the two-stroke engine; scientific copy must be reviewed):

| Region | Content |
|---|---|
| Top bar | `← BACK` · title **Two-stroke engine** · tags `MECHANICS` `3D` · right side: toggle `LABELS` (on) |
| Canvas | Engine model, 3/4 view, on the grid floor. Piston **selected** (2px signal outline). Leader-line labels: Spark plug, Cylinder, Piston, Connecting rod, Crankshaft, Exhaust port, Transfer port. |
| Camera cluster (bottom-left of canvas) | Vertical icon buttons with mono labels: `ROTATE` `ZOOM` `PAN` `RESET VIEW` |
| Limitations notice (bottom-right of canvas) | ⚠ **Illustrative model.** Simplified gas flow and timing. Not a full physical simulation. |
| Right panel: Stage | `STAGE 2 OF 4` + 4 step dots. Title **Ignition and power stroke.** Text: "The spark plug ignites the compressed fuel–air mixture. The expanding gas pushes the piston down, which turns the crankshaft through the connecting rod." Buttons `← PREVIOUS` `NEXT →`. |
| Right panel: Selected part | `SELECTED` · **Piston** · "Slides up and down inside the cylinder. As it moves, it opens and closes the ports, so it also does the job of a valve." Key/values: `TYPE` Moving part · `MOTION` Up and down (reciprocating) · `CONNECTED TO` Connecting rod |
| Playback bar | Pause (playing state) · Reset · Speed `1×` ▾ · stage track with 4 labelled segments (`1 UPSTROKE` `2 POWER` `3 EXHAUST` `4 TRANSFER`) and the playhead in segment 2 |

**Stage set** (used throughout; requires mechanical review):
1. Upstroke: compression and intake
2. Ignition and power stroke
3. Exhaust
4. Transfer (scavenging)

**Legend** (6 callouts, with matching letter markers on the frame):

| Marker | Label | Text |
|---|---|---|
| A | `ORBIT · ZOOM · PAN` | Drag to turn the model. Scroll to zoom in. |
| B | `SELECT A PART` | Click any part to highlight it and read what it does. |
| C | `STEP THROUGH STAGES` | Move through the cycle one stage at a time. |
| D | `PLAY · PAUSE · SPEED` | Watch it run, freeze it, or slow it down. |
| E | `LABELS` | Show or hide part names. |
| F | `WHAT'S SIMPLIFIED` | Every model notes what it leaves out. |

### Visual hierarchy
1. The engine model in the canvas
2. H2
3. The right panel's stage title
4. Letter markers and legend
5. UI chrome, kept deliberately quiet so the model is the only colourful thing (the Rerun principle)

### Layout and composition
- **Heading row:** eyebrow + H2 + lead on cols 1–6; teacher note on cols 9–12, bottom-aligned.
- **Product frame:** the full 1,296 container.
- **Legend:** a 6-column strip under the frame (each item 2 grid columns, 196 wide), separated by vertical hairlines.
- **Letter markers:** 20px circles with a `signal/base` fill and an ink letter, placed on the frame at the relevant UI region, each with a short 1px signal leader line.

### Background and colour
| Element | Colour |
|---|---|
| Section | `depth/base` |
| Frame | `depth/raised`, 1px `depth/line-strong`, `radius/m` |
| Canvas | `#0B0B0B` (one step darker than base, so the model pops) |
| Panels and bars | `depth/raised` with `depth/line` dividers |
| Selection and active elements | `signal/base` (piston outline, active stage dot, playhead, letter markers) |
| Limitations notice | `depth/overlay` background with a `feedback/warning` (depth) icon. Text in `on-depth/secondary`. |
| Model | `viz/*` palette only |

### Typography
| Element | Style |
|---|---|
| Section eyebrow | `label/m` `on-depth/muted` |
| H2 | `display/l` `on-depth/primary` |
| Lead | `body/l` `on-depth/secondary` |
| In-frame title | Geist Medium 16 |
| Tags and buttons | `label/m` / `label/button` |
| Stage title | `heading/s` 20/28 |
| Stage and part text | `body/s` 14/20 (UI density) |
| Key/value keys | `label/m` muted |
| Key/value values | `data/m` |
| Canvas labels | `label/m` on 1px leader lines |
| Legend labels | `label/m` `on-depth/primary` |
| Legend text | `body/s` `on-depth/secondary` |

### Images and assets
| Asset | Status |
|---|---|
| Engine model, 3/4 cutaway with tonal shading (Type C vector) | ⚠️ Create. Placeholder for a real Three.js render; must be mechanically reviewed. |
| Grid floor | ⚠️ Create (shared) |
| Viewer UI icons: play, pause, reset, rotate, zoom, pan, reset-view, eye (labels), chevrons, arrows, alert | ⚠️ Create or source |

### Buttons and CTAs
- **No real section CTA.** Everything in the frame is a **non-interactive depiction** and must not look clickable in the built page. It is rendered as an image or `aria-hidden` mock with a text alternative.
- **Optional, if engineering can provide one:** a ghost `OPEN THIS EXAMPLE →` under the legend that opens the real engine example. ⚠️ This depends on a pre-generated example; it is excluded unless you confirm.

### Interactions (built site)
- Hovering or focusing a legend item highlights its letter marker and the related frame region (signal outline, 150ms).
- When ≥40% in view, the canvas plays a slow loop of the engine cycle and the stage indicator advances in sync. It pauses off-screen and is a still image under reduced motion.

### Desktop (1440)
| Element | Size |
|---|---|
| Top padding | 128 |
| Heading row | ~200 |
| Gap | 64 |
| Frame | 1,296×744 |
| Gap | 40 |
| Legend | ~112 |
| Bottom padding | 128 |

**Frame internals:**
| Region | Size |
|---|---|
| Top bar | 56 |
| Body | 624: canvas 920 wide + right panel 376 (24 padding) |
| Playback bar | 64, full width |
| Model | ~520×470, centred in the canvas, with a 1:1 crop margin of ≥48px on every side (never cut through) |

### Mobile (390)
- **Heading block:** eyebrow, H2 (34/38), lead, teacher note.
- **Frame (350 wide):**
  - top bar 48 (title + `3D` tag; back arrow only)
  - canvas 350×300 (model re-cropped centred; camera cluster becomes a horizontal 4-icon row at the canvas bottom)
  - limitations notice as a full-width strip under the canvas
  - playback bar 56
  - learning panel as a **bottom-sheet** depiction 350×~330, with a drag handle and stage + selected part stacked
- **Letter markers** stay on the frame.
- **Legend:** a vertical list A–F (marker, label, text), with a hairline between items.

**Accessibility:** the frame image has a text description: "Example viewer: a 3D two-stroke engine with the piston selected, stage 2 of 4 'Ignition and power stroke' and playback controls." The legend is real text.

---

## 6. Section 4 — Supported concepts (`#concepts`)

### Purpose
Make the limited coverage explicit and appealing, show what each supported concept includes, and offer one-click starting points.
**PRD:** §6.1.8 · §9 · §9.1–9.3 · §14 (prototype) · TP-08 · §1.3 principle 6 (disclose simplifications) · AI-09.

### Content and copy
| Element | Copy |
|---|---|
| Eyebrow | `SUPPORTED CONCEPTS` |
| H2 | **A few concepts, done properly.** |
| Lead | While z-axis is a prototype, it covers a small set of physics and mechanics topics. We'd rather explain a few things well than many things badly. |

**Accordion items:** the first is expanded by default.

**1. Two-stroke engine** `3D`
- **Description:** See how the piston, connecting rod and crankshaft move together through one full cycle.
- **Features:**
  - Synchronised piston and crankshaft
  - Intake, transfer and exhaust ports
  - Gas flow through each stage
- **Action:** `TRY THIS EXAMPLE →`

**2. Electric field around charges** `2D`
- **Description:** Place charges and see the field lines they create, with the direction shown along every line.
- **Features:**
  - Positive and negative charges
  - Field lines with direction arrows
  - A choice of charge arrangements
- **Action:** `TRY THIS EXAMPLE →`

**3. Simple pendulum** `2D`
- **Description:** Watch a pendulum swing. Change its length and amplitude to see what changes.*
- **Features:**
  - Pivot, arm and bob, labelled
  - Equilibrium and amplitude marked
  - Adjustable length and amplitude*
- **Action:** `TRY THIS EXAMPLE →`

\*Shown pending confirmation (A6). If adjustment isn't implemented, the copy becomes "Watch a pendulum swing and see how its amplitude and period are marked." and the feature becomes "Play, pause and reset the swing".

**Concept card** (changes with the active item):

| Card part | Engine | Electric field | Pendulum |
|---|---|---|---|
| Header | `TWO-STROKE ENGINE` / `MECHANICS` | `ELECTRIC FIELD` / `ELECTROMAGNETISM` | `SIMPLE PENDULUM` / `MECHANICS` |
| Tag | `3D` | `2D` | `2D` |
| Key relation (`data/l`) | `2 strokes / 1 turn` + caption "One power stroke every crankshaft revolution" | `E = kq / r²` + caption "Field strength around a point charge" | `T ≈ 2π√(L/g)` + caption "Period of an ideal pendulum (small angles)" |
| Tiles (2×2) | `PARTS` 9 · `STAGES` 4 · `CONTROLS` Orbit, play, speed · `RENDERER` 3D | `CHARGES` +1, −1 · `VIEW` Field lines · `ARRANGEMENTS` 3 · `RENDERER` 2D | `LENGTH` 1.00 m · `AMPLITUDE` 10° · `PERIOD` ≈ 2.01 s · `RENDERER` 2D |
| Assumption line (warning icon) | Simplified gas flow. Not to scale. | Point charges in a vacuum, shown in a 2D plane. | Ideal pendulum: no friction or air resistance, small angles. |

- **Note under the accordion:** "Your own diagrams of these concepts work too. A different drawing of a pendulum maps to the same model."
- **Values:** part, stage and arrangement counts are **placeholders** until the templates are defined. The pendulum period is correct for L = 1.00 m, g = 9.81 m/s².

### Visual hierarchy
1. The active concept's render, which fills the stage
2. H2
3. Active accordion title
4. Concept card relation
5. Inactive titles
6. Tiles
7. Assumption line

### Layout and composition
- **Heading block:** cols 1–6.
- **Below it, a 5 / 7 split with a vertical hairline:**
  - **Left (cols 1–5):** the accordion. Items are separated by full-width hairlines, with a 2px signal line on the active item's left edge.
  - **Right (cols 6–12):** the **stage**, a 746×640 panel filled edge to edge by the active concept's render. The **concept card** (360 wide) floats inside the stage at the bottom-right, inset 32px.
  - This replaces Griffin's photograph with the science itself.

### Background and colour
| Element | Colour |
|---|---|
| Section | `depth/base` |
| Stage | `depth/raised`, `radius/s`, 1px `depth/line-strong` |
| Engine render | `viz/*` |
| Field render | `viz/charge-positive` / `-negative` charges marked **+ / −**; `viz/field-line` lines with arrowheads |
| Pendulum render | `on-depth/primary` strokes; signal amplitude arc |
| Card | `depth/base`, 1px `depth/line-strong`, `radius/s`, 24px padding, no shadow |
| Tiles | 1px `#FFFFFF` at 8% opacity, `radius/s` |
| Tag | Signal fill with ink text: `2D` / `3D` mean "ready" |

### Typography
| Element | Style |
|---|---|
| Accordion titles | `display/m` Newsreader Light 36/42. Inactive: `on-depth/muted`. Active: `on-depth/primary`. |
| Renderer tag next to the title | `label/m` |
| Description | `body/m` |
| Feature lines | `body/s` with a 12px ink-dash bullet (no icons) |
| Card header | `label/m` (name primary, subject muted) |
| Relation | `data/l` Geist Mono 40/44 |
| Caption | `body/s` muted |
| Tile keys | `label/m` muted |
| Tile values | `data/m` |
| Assumption | `body/s` `on-depth/secondary` |

### Images and assets
| Asset | Status |
|---|---|
| Engine render (shared) | ⚠️ Create |
| **Electric-field render:** a dipole (+1, −1) with field lines computed by numerical integration in the Figma plugin, so they are physically correct (lines leave + and end on −), plus arrowheads | ⚠️ Create |
| **Pendulum render:** pivot, arm, bob, dashed equilibrium line, amplitude arc with `θ` label, faint ghost positions at ±θ | ⚠️ Create |

### Buttons and CTAs
- `TRY THIS EXAMPLE →`: **Secondary on depth** (1px `on-depth/primary` outline). It scrolls to `#start`, switches the composer to text mode, fills the matching example prompt and renderer, and moves focus to Generate (no auto-submit).
- In the Figma design, it appears in the expanded item only.

### Interactions
- **Accordion:** single-open. Click or Enter expands. The body animates its height over 250ms; the stage render and card cross-fade over 300ms.
- Collapsed titles brighten to `on-depth/secondary` on hover.
- Optional: auto-advance every 8s until the user interacts (off under reduced motion). **Recommended off**, because it fights reading.

### Desktop (1440)
| Element | Size |
|---|---|
| Top padding | 128 |
| Heading block | ~200 |
| Gap | 64 |
| Split | 640 tall: accordion items collapsed 80 each, expanded ~320 |
| Note under the accordion | 24px below it |
| Bottom padding | 128 |

### Mobile (390)
- **Heading block** as above at mobile sizes.
- **Accordion:** titles at 26/32. In the expanded item, under its description, the **stage appears inline** at 350×260 with the card **below** it, overlapping the stage by 40px. Card padding 20; tiles stay 2×2.
- Feature lines and the button (full width) follow the card.

**Accessibility:**
- The accordion uses button headers with `aria-expanded` and `aria-controls`.
- Charges are identified by symbol and colour.
- The renders have alt text, e.g. "Field lines run from the positive charge on the left to the negative charge on the right."

---

## 7. Section 5 — Clear about what it knows (`#limits`)

### Purpose
Earn trust from students and teachers by stating the product's honesty and privacy principles, and by showing the real "not sure" message.
**PRD:** §1.3 principles 1, 2, 6 · AI-08/09 · VG-11/12 · RE-12 · §8 Journey 5 · §13 · §14 (unsupported message) · §15 privacy.

### Content and copy
| Element | Copy |
|---|---|
| Eyebrow | `LIMITS & PRIVACY` |
| H2 | **Clear about what it knows, and what it doesn't.** |

| # | Title | Text |
|---|---|---|
| [01] | Simplifications are labelled | Every model says what it leaves out. An ideal pendulum has no friction, and the viewer tells you so. |
| [02] | It won't guess | If it can't confidently identify a concept, it says so instead of inventing a visualization. |
| [03] | Built from tested parts | Models are assembled from reviewed templates and behaviours. No AI-written code runs in your browser. |
| [04] | Your uploads stay private | Images are processed only to build your visualization. They're never made public or used for anything else. |

**Specimen block**
- **Left:** caption `FIG. 05 — WHAT YOU'LL SEE WHEN WE'RE NOT SURE` and the text "It's the same message you'd get in the app. No made-up diagrams."
- **Right:** the **Status panel · Unsupported** variant (from §3.9), shown as a specimen. It quotes "We couldn't confidently create a visualization for this input yet. Try adding more context or choosing a supported topic." with `ADD CONTEXT` and `SEE SUPPORTED TOPICS` buttons, which are non-interactive here.

⚠️ Principle [03] says "reviewed templates". Keep "reviewed" only once someone owns scientific review (PRD §18.6); otherwise change it to "tested templates".

### Visual hierarchy
1. H2
2. Principle titles
3. The specimen
4. Principle text
5. Labels

### Layout and composition
- **Heading:** cols 1–7.
- **Principles row:** 4 equal columns across 12 cols (each 3 cols, 306 wide), separated by full-height vertical hairlines with 24px internal padding. These are **not cards**: no boxes, just ruled columns.
- **Specimen row:** the caption on cols 1–4 (top-aligned) and the specimen on cols 6–12 with drafting corner ticks. This deliberately offsets the left-heavy heading.

### Background and colour
- **World switch back to paper:** the section is `paper/base`, with a `paper/line` hairline at the top. The vertical rails resume.
- **Specimen panel:** `paper/raised` with a 1px `paper/line-strong` border.
- **Notice icon:** `feedback/warning` (paper), paired with text.
- **Signal:** not used in this section (nothing here is interactive).

### Typography
| Element | Style |
|---|---|
| Eyebrow | `label/m` |
| H2 | `display/l` |
| Principle labels | `label/m` `ink/muted` |
| Principle titles | `heading/s` |
| Principle text | `body/m` `ink/secondary` |
| Caption | `label/m` + `body/s` |
| Specimen | Uses the composer and status-panel styles |

### Images and assets
Components only. ✅ The alert icon comes from the shared icon set.

### Buttons and CTAs
None live. The specimen's buttons are depictions (`aria-hidden`, not focusable).

### Interactions
The H2 uses the letter-by-letter reveal (grey → ink, 600ms) on first entry. Principles fade up with a 60ms stagger. Both are disabled under reduced motion.

### Desktop (1440)
| Element | Size |
|---|---|
| Top padding | 128 |
| H2 | 2 lines, ~140 |
| Gap | 64 |
| Principles row | ~180 |
| Gap | 80 |
| Specimen row | specimen 746×~240 |
| Bottom padding | 128 |

### Mobile (390)
- Eyebrow, H2 (34/38).
- Principles as a stacked list: each has a label, title and text, with 24px padding and hairlines between them.
- Caption, then the specimen at full width (padding 20; buttons stacked full width).

---

## 8. Section 6 — Closing call to action

### Purpose
A final, specific invitation that returns the user to the composer.
**PRD:** §6.1 (the primary action is input) · §14 tone.

### Content and copy
| Element | Copy |
|---|---|
| H2 | **Got a diagram that won't make sense?** |
| Body | Bring it here and explore it from every angle. |
| Primary button | `UPLOAD A DIAGRAM ↑` |
| Secondary button | `TRY AN EXAMPLE ↑` |

### Visual hierarchy
1. H2
2. Primary button
3. Body
4. Secondary button
5. Background curve

### Layout and composition
- Centred on the 12-column container: H2 max 8 cols (856), body, then the buttons side by side with a 16px gap.
- **Behind the text:** the z-axis mark's single curve (from `z-axis-mark-black.svg`), drawn at large scale (~1,100 wide) as a **1px** `paper/line-strong` stroke, passing behind the text like a field line. It is the only illustrative use of the mark.
- The curve is **kept only if it reads as intentional in the design review**; otherwise remove it.

### Background and colour
`paper/base`, ink text, and the curve in `paper/line-strong`. No signal colour.

### Typography
- H2: `display/l` centred.
- Body: `body/l` `ink/secondary`.
- Buttons: `label/button`.

### Images and assets
The brand mark path (supplied ✅), converted to a 1px stroke.

### Buttons and CTAs
| Button | Type | Behaviour |
|---|---|---|
| `UPLOAD A DIAGRAM ↑` | Primary (ink), 52px | Scrolls to `#start`, sets image mode, focuses the dropzone |
| `TRY AN EXAMPLE ↑` | Secondary, 52px | Scrolls to `#start` and focuses the first example chip |

### Interactions
The H2 uses the letter reveal. The curve draws itself once (stroke-dashoffset, 1.2s) on entry; it is static under reduced motion.

### Desktop (1440)
Padding 160 top and bottom, H2 2 lines (~120), gap 24, body, gap 40, buttons. Height ~640.

### Mobile (390)
Left-aligned (no centring), H2 34/38, buttons stacked full width (52 each, 12px gap). The curve is scaled to ~600 wide and cropped by the viewport. Height ~520.

---

## 9. Global footer (G2)

### Purpose
Utility navigation, product description and a persistent statement of prototype status.
**PRD:** §14 (prototype messaging) · §15 (privacy). No account, community or social elements (§4.2).

### Content and copy
- **Brand block:**
  - white lowercase wordmark
  - "Turn STEM diagrams into interactive 2D and 3D visualizations."
  - `PROTOTYPE` tag
- **Column "Product":** How it works · Supported concepts · The viewer (in-page anchors)
- **Column "About":**
  - Limits & privacy (anchor → `#limits`)
  - Privacy & uploads (page link ⚠️ destination needed)
  - Terms (page link ⚠️ destination needed; remove if none)
- **Bottom bar:** `© 2026 z-axis` · `PROTOTYPE — LIMITED CONCEPT COVERAGE` · `BACK TO TOP ↑`

### Visual hierarchy
1. Wordmark
2. Column links
3. Description
4. Bottom bar

### Layout and composition
- **Desktop:** brand block on cols 1–4; Product on cols 7–8; About on cols 9–10; cols 11–12 empty (breathing room).
- **Bottom bar:** full container, separated by a full-bleed hairline.

### Background and colour
`depth/base` with `depth/line` hairlines. Text in `on-depth/secondary`, links in `on-depth/primary` on hover. The tag is outlined in `on-depth/muted`.

### Typography
| Element | Style |
|---|---|
| Column headings | `label/m` `on-depth/muted` |
| Links | `body/s` 14/20 (Geist, sentence case, easier to scan than mono) |
| Description | `body/s` |
| Bottom bar | `label/m` |

### Images and assets
White lowercase wordmark (supplied ✅).

### Buttons and CTAs
Text links only. `BACK TO TOP ↑` is a ghost text button.

### Interactions
Links underline on hover. `BACK TO TOP` scrolls smoothly (instant under reduced motion).

### Desktop (1440)
Padding top 96. Brand block and columns aligned to the top. Gap 96 before the bottom bar (64 tall). Height ~360.

### Mobile (390)
Stacked: brand block, then Product, then About (each group separated by a hairline, 24px padding), then the bottom bar as 3 stacked lines. Height ~560.

---

## 10. PRD compliance matrix (homepage scope)

| PRD requirement | Where it is satisfied | Status |
|---|---|---|
| §6.1.1 Header: name/logo, simple nav, no account/community | G1 | ✅ |
| §6.1.2 Introduction | §3 H1 + lead (§14 copy verbatim); §4 | ✅ |
| §6.1.3 Input mode: image and text | §3 composer (a), b1/b2 | ✅ |
| §6.1.4 Upload: drag-drop, browse, preview, remove/replace, format guidance | §3 b1 + states table | ✅ |
| §6.1.5 Optional context | §3 (c) | ✅ |
| §6.1.6 Renderer preference | §3 (d) | ✅ |
| §6.1.7 Generate validates and prevents duplicates | §3 (e), "No input", "Submitting" | ✅ |
| §6.1.8 Example prompts, coverage marked limited | §3 (g, h); §6 | ✅ |
| §5.1 JPG/PNG/WebP, browse + drag-drop, labels not cropped | §3 format line, Selected state (contain) | ✅ |
| §5.2 Text-only input | §3 b2 | ✅ |
| §5.3 Optional instruction examples | §3 (c) placeholders | ✅ |
| §5.4 Unsuitable renderer is explained | §3 (d) helper copy | ✅ (full behaviour lives in the viewer) |
| §6.2 Status: stage, tracker, failure + retry, return to input; no premature completion | §3.9 Status panel | ✅ (A2) |
| §13 Unsupported format, size, corrupt, no input, ambiguous/unsupported, provider failure, long-running, refresh | §3.8, §3.9 | ✅ |
| §14 Prototype messaging + unsupported message + simplification note | G1 tag, §3 notice, §5 notice, §6 lead, §7 specimen, G2 bar | ✅ |
| §15 Uploads processed for generation only; not public | §3 (f), §7 [04] | ✅ (retention period not stated) |
| §12.4 Accessible labels, no colour-only meaning, plain language, text alternatives | Accessibility notes per section | ✅ |
| §12.4 Responsive (desktop, tablet) + CLAUDE.md mobile | Desktop and mobile per section; tablet follows the mobile stacking for §3 and 2 columns elsewhere | ✅ |
| §2.2 Teachers can demonstrate (no workflows) | §5 teacher note | ✅ |
| §1.3 Principles visible (understand first, templates, interactive, disclose simplifications) | §4, §5, §7 | ✅ |
| §17 No account needed to open the site | No sign-in anywhere | ✅ |
| §4.2 Out-of-scope items absent (AR, community, profiles, payments, camera scanning) | Verified throughout | ✅ |
| §6.3 Viewer | Depicted only (§5). Designing it is out of homepage scope. | — |
| §6.4 Recent results | Excluded (A7) | — |

---

## 11. Assets register

### 11.1 To create in Figma (by me, Stage 4)
| # | Asset | Used in | Notes and risks |
|---|---|---|---|
| C1 | Engine cross-section line drawing (+ "outlined parts" variant + upload-thumbnail variant) | §3, §4 | Original drawing. Port positions must be plausible for a piston-ported two-stroke. **Needs mechanical review.** |
| C2 | Engine 3/4 cutaway model (vector, tonal) | §4, §5, §6 | Placeholder for a Three.js render. The highest-effort asset. **Needs mechanical review.** |
| C3 | Character-field version of C1 | §4 | Generated by script |
| C4 | Perspective grid floor | §4, §5 | — |
| C5 | Electric dipole field render | §6 | Lines computed numerically. **Physically correct by construction; still to be reviewed.** |
| C6 | Simple pendulum render | §6 | Geometry and labels per PRD §9.3 |
| C7 | x/y/z gizmo | §4 | Monochrome |
| C8 | Drafting corner ticks, letter markers, progress line | Several | Components |
| C9 | Large brand-curve stroke | §8 | Derived from the supplied mark |
| C10 | UI icon set (~22 icons, 20px grid, 1.5px stroke) | All | See the list in §11.2 |

### 11.2 To source (external, free)
| # | Asset | Source | Notes |
|---|---|---|---|
| S1 | Newsreader (300, 400) | Google Fonts | Check availability in the Figma file before building |
| S2 | Geist (400, 500), Geist Mono (400, 500) | Google Fonts / Vercel (OFL) | Same check |
| S3 | *Optional alternative to C10:* Lucide icons (ISC licence), re-stroked to 1.5px | lucide.dev | Faster and consistent. **Recommended**, unless you prefer fully custom icons. |

**Icons needed:** upload, image, type, lock, info, alert-triangle, x-circle, x, check, arrow-right/left/up/down, chevron-down, play, pause, rotate-ccw (reset), orbit/rotate-3d, zoom-in, move (pan), scan (reset view), eye/eye-off, menu, loader.

### 11.3 To be provided by the product team (not blocking the homepage design)
| # | Item | Why it matters |
|---|---|---|
| P1 | Real Three.js renders of the engine (and the field and pendulum, once built) | Replace C2, C5 and C6 for launch |
| P2 | Upload size and dimension limits (PRD §18.4) | Format line and size-error copy (currently 10 MB) |
| P3 | Retention period (PRD §18.5) | Could strengthen the privacy copy |
| P4 | Scientific review owner (PRD §18.6) | Whether copy may say "reviewed" |
| P5 | Template facts: part counts, stage names, arrangement count, pendulum adjustability | Concept-card tiles and §6 copy |
| P6 | Footer destinations (Privacy & uploads, Terms) | Footer links |
| P7 | Renderer override policy (PRD §18.7) | Exact wording of the renderer helper |
| P8 | Whether a pre-generated example can open directly from the homepage | Enables `OPEN THIS EXAMPLE` in §5 |
| P9 | Optional social share image | Not required |

---

## 12. Figma deliverables (Stage 4, after approval)

File `ps8sDxMrzS3CSv0PftAZUy`. Existing contents will be inspected first; nothing unrelated will be changed.

| Page | Frames and contents |
|---|---|
| Overview | Cover, summary, frame index |
| Design System | Colour variables (Paper, Depth, Signal, Feedback, Viz), text styles, spacing and radius variables, layout grids (1440/12, 390/4) |
| Components | Header (desktop/mobile × paper/depth, menu open) · Button (primary/secondary/ghost × paper/depth × states) · Segmented control · Dropzone (states) · Text field (states) · Example chip · Composer (image/text) · Status panel (in progress / long / ready / unsupported / failed) · Accordion item · Concept card (×3) · Step block · Notice · Letter marker · Corner ticks · Footer · Icons |
| Homepage | `Homepage / Desktop 1440` · `Homepage / Mobile 390` · `Homepage / Mobile 390 / Menu open` · `Homepage / States / Composer — *` (desktop) · `Homepage / States / Status — *` (desktop) · `Homepage / Motion / How it works 01–04` |
