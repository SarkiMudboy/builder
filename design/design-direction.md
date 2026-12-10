# z-axis — Design Direction

**Status:** ✅ Approved (2026-11-27)
**Scope:** Website homepage (PRD §6.1 Landing / input page)
**Figma destination (not yet touched):** `z-axis — Website Design` · fileKey `ps8sDxMrzS3CSv0PftAZUy`
**Date:** 2026-11-27

---

## 1. Product understanding

### 1.1 What z-axis is
An AI-assisted learning tool that turns a **textbook illustration, slide screenshot or typed STEM concept** into an **interactive 2D or 3D visualization** in the browser. The student can rotate, zoom, play, pause, select parts, reveal labels and step through stages.

What makes it different from "AI makes a picture":
- It **understands before it renders**. It identifies the concept, parts and relationships first.
- It **maps the input to reviewed templates** and trusted behaviours. It never runs AI-written code.
- It **discloses simplifications** and **refuses rather than fabricates** when it isn't confident.
- It deliberately covers **a few concepts done well**: two-stroke engine (3D), electric field around charges (2D), simple pendulum (2D), with a possible fourth (circuit or pulley).

### 1.2 Audience
| | Who | What they need from the homepage |
|---|---|---|
| Primary | Secondary-school, college and university students in physics, intro mechanics, and electricity and magnetism. They are stuck on a static diagram. | Understand the offer at once, start with their own material immediately, trust the output, and know what's supported. |
| Secondary | Teachers, tutors and lecturers demonstrating concepts | Confidence that it's accurate and honest. No dedicated workflow is needed (PRD §2.2). |

**Context:** many students arrive mid-homework with a photo or screenshot. They want to act, not read a marketing page. No account is required (PRD §17).

### 1.3 The homepage is the product's front door
PRD §6.1 defines the homepage as the **Landing / input page**. The input module (upload, text, context, renderer preference, Generate, examples) is **the primary content of the homepage**, not a link to another page. Everything else on the page supports that action by explaining, reassuring and setting expectations.

### 1.4 Homepage requirements extracted from the PRD
| # | Requirement | Source | Priority |
|---|---|---|---|
| H1 | Header with product name/logo and simple navigation. No account or community navigation. | §6.1.1 | Required |
| H2 | Introduction: turn STEM diagrams and concepts into interactive visualizations | §6.1.2, §14 | Required |
| H3 | Input mode: image upload **and** text prompt | §6.1.3, IN-01, IN-02 | P0 |
| H4 | Upload area: drag-and-drop, browse, image preview, remove/replace, accepted-format guidance | §6.1.4, §5.1, IN-05/06 | P0/P1 |
| H5 | Optional context/instruction field | §6.1.5, IN-03 | P0 |
| H6 | Renderer preference: Automatic / 2D / 3D | §6.1.6, IN-04, §5.4 | P0 |
| H7 | Generate action: validates input and prevents duplicate submission ("Generate visualization") | §6.1.7, §14 | P0 |
| H8 | Example prompts: a small set of supported concepts, **clearly marked as limited coverage** | §6.1.8 | Required |
| H9 | Communicate that this is a **prototype** with limited supported concepts | §14 | Required |
| H10 | Errors: unsupported format, file too large, corrupt image, no input (submission prevented) | §13, IN-07/08 | P0 |
| H11 | Tell users uploaded images are processed to generate visualizations and kept private | §15 | Required |
| H12 | Accessible labels, information not conveyed by colour alone, student-friendly language | §12.4 | Required |
| H13 | Responsive on desktop and tablet (PRD). Mobile at 390px is also required by CLAUDE.md. | §12.4 | Required |
| H14 | Generation status as a "page **or panel**" after Generate | §6.2 | Decision needed (see §10) |

**Not on the homepage:** the Visualization viewer (§6.3) is a separate view. The homepage may *depict* it as a product preview but does not implement it. Recent results (§6.4) are optional and excluded unless you request them.

---

## 2. Reference analysis

### 2.1 Arrakis (arrakis.tech)
*Analysed from the supplied screenshots and notes. A text fetch confirmed the section order but exposed no CSS.*

| Aspect | Observation |
|---|---|
| Art direction | Editorial-industrial. Warm cream pages alternate with deep dark panels, technical overlays (dotted paths, data readouts) sit on photography, and it feels very calm. |
| Typography | Light serif display with tight tracking, light sans body, bracketed mono labels (`[01]`, `01 · SOURCE SYSTEMS`). Headlines reveal letter by letter. |
| Colour | Cream `~#FBF9F5`, near-black, a warm orange glow, a navy panel with a blue horizon. |
| Layout | Centred container with faint vertical rails. The nav is a bracketed bar with corner ticks. A three-pillar row and a bento grid. |
| Signature moments | ASCII/character particle field pinned across a three-chapter scroll. Thin animated line-art icons. Dashed-border cards that turn solid on hover. |
| Worth taking | The **three-font system** (serif, sans, mono). **Mono bracket numbering.** The **character-field transformation moment.** **Line-art illustrations.** **Dashed → solid hover.** **Corner-tick framing.** |
| Leave behind | Soft orange/blue glows and frosted glass. CLAUDE.md asks us to avoid gradients and glows, and they read as generic. Also leave the photography-led hero, since we have no photography and the product is the image. |

### 2.2 Griffin (griffin.com)
*Analysed from the supplied screenshots and notes. A text fetch confirmed the structure.*

| Aspect | Observation |
|---|---|
| Art direction | Quiet, premium and precise. A warm near-black page (`#0C0C0B`) divided by full-bleed 1px warm-grey hairlines (`#363533`). |
| Typography | Cambon Light serif headlines, Söhne body, Söhne Mono uppercase for nav, buttons and labels. |
| Colour | Warm blacks, warm greys (`#D4CFC6`), cream buttons (`#E6E1D9`), one small green status accent. |
| Layout | Generous but disciplined. Split layouts with a hairline down the middle and accordion lists separated by hairlines. |
| Signature moments | **Accordion + floating product card** that changes with the selection. A **flat display card** (0.8px border, mono header, status tag, big mono figure, 2×2 tiles). A vertical stepper with an isometric stack. An ASCII band under the hero. |
| Worth taking | The **hairline architecture** in place of background-colour blocks. **Accordion + card** for supported concepts. **Display-card anatomy** for a "concept card". **Mono pill/compact buttons.** **One accent used for status only.** |
| Leave behind | Lifestyle photography, logo walls and testimonials (we have no customers, and inventing them would break PRD honesty). Mega-menus. |

### 2.3 Rerun (rerun.io/viewer)
*Could not be inspected live: it renders as a single WebAssembly canvas. Analysed from the supplied screenshots and notes.*

| Aspect | Observation |
|---|---|
| Art direction | A professional tool, not a website. Near-black, thin dividers, small neat sans type. |
| Layout | Top command bar. Left source and blueprint tree. Central 3D viewport on a perspective grid floor. Right "Selection" key/value panel. Bottom timeline with play, step, speed and time readout. |
| Content presentation | Example cards with a large dark render on top and a title, tag chips and metadata below. |
| Colour | Monochrome UI with one saturated blue for selection. **The content is the only colour.** |
| Worth taking | **Viewer anatomy** for our homepage product preview (and later the real viewer, §6.3). The **grid-floor render style.** **Monochrome UI so the science carries the colour.** **Key/value selection panel.** **Timeline playback bar.** |
| Leave behind | Developer density (streams, recording IDs), the command palette ("Ask AI ⌘K" isn't in the PRD) and the source tree. |

### 2.4 Synthesis: which characteristics fit z-axis
| Characteristic | From | Fit | Why |
|---|---|---|---|
| Light serif + sans + mono type system | Arrakis, Griffin | ✅ Strong | Serif = textbook and academic credibility. Mono = measurement and data readout. Sans = clear instruction. |
| Hairline architecture, no heavy backgrounds | Griffin | ✅ Strong | Reads like graph paper and technical drawing, which is native to STEM. |
| Monochrome UI, colour only in the science | Rerun | ✅ Strong | Scientific colour (charge polarity, gas flow) must not compete with UI colour. |
| Viewer anatomy as the product preview | Rerun | ✅ Strong | Shows exactly what students get (PRD §6.3) without inventing anything. |
| Character-field transformation | Arrakis | ✅ Once | The one "magic" moment: a flat diagram dissolves and re-forms with depth. Used once only. |
| Accordion + live display card | Griffin | ✅ Adapted | For **supported concepts** (not subjects). It doubles as an honest scope statement. |
| Line-art illustration | Arrakis | ✅ Adapted | Our own drawings, in a textbook line style, of *our* concepts (pendulum, field lines, piston). No abstract icons. |
| Dashed → solid hover | Arrakis | ✅ | Metaphor: a sketch becomes solid. |
| Glows, frosted glass, horizon gradients | Arrakis | ❌ | Conflicts with CLAUDE.md §3 and reads as AI-generic. |
| Logo walls, testimonials, customer stories | Griffin | ❌ | None exist. Inventing them violates PRD honesty principles. |
| AR, community library, sharing/remixing, camera scanning, subject templates (biology, chemistry, geography) | Inspiration notes | ❌ **Out of scope** | PRD §4.2 excludes AR, community and publishing, and live camera scanning. PRD §2.1 limits subjects to physics, intro engineering and mechanics, and E&M. Adapted versions are described in the spec. |

---

## 3. Brand personality and concept

### 3.1 Personality
**Precise · curious · candid · calm.**
The voice of a good lab demonstrator: it shows you how the thing actually works, tells you what's been simplified, and doesn't oversell.

| We are | We are not |
|---|---|
| A precise instrument | A flashy AI toy |
| Editorial, like a well-set textbook | A generic SaaS template |
| Honest about limits | "Works for anything!" |
| Quietly delightful at the moment of transformation | Animated everywhere |

### 3.2 Core concept: "Off the page"
The name says it. A textbook diagram lives on **x and y**, and z-axis adds the **z**: depth, motion, interaction.

The homepage dramatises this as a journey **from paper to depth**:
- **Paper** (light, `#F5F5F3`, faint graph-paper grid) is where the student's material lives. This is the hero and input.
- **Depth** (dark, `#101010`, perspective grid floor) is where the model lives. These are the showcase sections.
- **The transition** between them is the single transformation moment: the line drawing dissolves into characters and reassembles with depth.

Supporting motifs, used sparingly:
- **Drafting registration marks** (corner ticks) framing the composer and figures, like a figure plate in a textbook.
- **Mono figure captions** (`FIG. 01 — SIMPLE PENDULUM`), echoing textbook figure numbering.
- **The brand mark's single continuous stroke.** The Z is one curved line, and the same stroke weight and curve character inform our line-art illustrations. The mark itself is never used as a decoration.
- A small **x/y/z axis gizmo** appears only where it means something: the viewer preview and the transformation moment.

---

## 4. Colour

The UI is monochrome and warm-neutral. **One signal colour** marks what is live, selected or interactive. Scientific colour belongs to the visualizations only.

### 4.1 Paper (light surfaces)
| Token | HEX | Use |
|---|---|---|
| `paper/base` | `#F5F5F3` | Page background (matches brand light app icon) |
| `paper/raised` | `#FFFFFF` | Composer and input surfaces |
| `paper/sunken` | `#ECEBE7` | Dropzone fill, segmented-control track |
| `paper/grid` | `#E6E4DF` | Graph-paper grid (decorative, very faint) |
| `paper/line` | `#DAD8D2` | Hairlines and dividers |
| `paper/line-strong` | `#BDBAB2` | Input borders, dashed dropzone border |
| `ink/primary` | `#111111` | Headlines, primary text, primary button fill (brand ink) |
| `ink/secondary` | `#4A4944` | Body text |
| `ink/muted` | `#6F6D66` | Captions and helper text (≥ 4.5:1 on paper/base) |

### 4.2 Depth (dark surfaces)
| Token | HEX | Use |
|---|---|---|
| `depth/base` | `#101010` | Dark section background (brand dark) |
| `depth/raised` | `#181817` | Panels and cards |
| `depth/overlay` | `#212120` | Tiles inside cards, hover fills |
| `depth/line` | `#2C2B29` | Hairlines |
| `depth/line-strong` | `#43413D` | Card borders, dashed borders |
| `on-depth/primary` | `#F5F5F3` | Headlines, primary text |
| `on-depth/secondary` | `#BDBAB3` | Body |
| `on-depth/muted` | `#85827B` | Captions and labels (≥ 4.5:1 on depth/base) |

### 4.3 Signal (the single accent)
| Token | HEX | Use |
|---|---|---|
| `signal/base` | `#D4F53C` | Selection outline, active state, "live" status dot, progress, focus ring |
| `signal/ink` | `#111111` | Text and icons **on** a signal fill |

**Rules:**
- On paper, signal is **only a fill with ink content** or a small marker with an ink outline. It is never text, because the contrast is too low.
- On depth, signal may be a stroke, a text label or a fill.
- It is never decoration. It always means *active, selected, interactive or ready*.

**Why lime and not blue/green:** blue and red are reserved by scientific convention (charge polarity, intake versus exhaust). Lime cannot be mistaken for a physical quantity, stays legible on black, and gives z-axis its own signature, distinct from Rerun's blue and Griffin's green.

### 4.4 Feedback
| Token | HEX | Use |
|---|---|---|
| `feedback/error` | `#D93A3F` (paper) / `#FF6A6A` (depth) | Upload or validation errors. Always paired with an icon and text. |
| `feedback/warning` | `#B87512` (paper) / `#F2B544` (depth) | Simplification and limitation notices |

### 4.5 Visualization palette (content only, never UI chrome)
| Token | HEX | Meaning |
|---|---|---|
| `viz/charge-positive` | `#E5484D` | Positive charge (always also marked "+") |
| `viz/charge-negative` | `#3E7BFA` | Negative charge (always also marked "−") |
| `viz/field-line` | `#F5F5F3` at 70% | Field lines and vectors on depth |
| `viz/intake` | `#A3AE8A` | Fresh charge and intake flow (grey-green). *Revised 2026-11-28; was `#5CC8FF`.* |
| `viz/combustion` | `#6E8A1A` | Combustion and power stroke (deep olive). *Revised 2026-11-28; was `#FF8A3D`.* |
| `viz/combustion-core` | `#A3BE2A` | Flame core inside the burning charge. *Added 2026-11-28.* |
| `viz/exhaust` | `#5C5A55` | Exhaust gases (dark neutral grey). *Revised 2026-11-28; was `#9A958C`.* |

> **2026-11-28 revision (user-approved):** the gas colours now use the scheme's darker greens and greys, so the engine model doesn't compete with the UI. The bright `signal/base` lime stays reserved for selection and active states. Gases render at 50–62% opacity over the cutaway.
| `viz/metal` | `#B9B6AE` | Neutral mechanical parts (clay-render feel) |
| `viz/grid-floor` | `#2A2A28` | Perspective grid floor in 3D previews |

---

## 5. Typography

### 5.1 Families (all free on Google Fonts, so they should be available in Figma)
| Role | Family | Why |
|---|---|---|
| Display | **Newsreader** (Light 300, Regular 400) | A light editorial serif with optical sizes and a textbook lineage. It fills the Cambon/terraneSerif role with a sourceable font. |
| Text / UI | **Geist** (Regular 400, Medium 500) | A neutral modern grotesk whose proportions match the z-axis wordmark (geometric, open apertures). Highly legible at small sizes. |
| Labels / data | **Geist Mono** (Regular 400, Medium 500) | Matching mono for labels, figure numbers, readouts and compact buttons. It shares metrics with Geist. |

> ⚠️ The z-axis wordmark is supplied as outlined paths, so its source typeface is unknown. Geist is a recommendation, not a confirmed brand font. Font availability will be verified in the Figma file before Stage 4. If a font is unavailable I will stop and ask rather than substitute.

**Deviation from references:** Arrakis sets body text in Light 300. We use **Regular 400** for body, because students read explanations at length and a Light grotesk at 16–18px reduces legibility on lower-quality screens.

### 5.2 Type scale
| Style | Family / weight | Desktop size / line / tracking | Mobile size / line |
|---|---|---|---|
| `display/xl` (hero H1) | Newsreader Light | 80 / 80 / −3% | 44 / 46 |
| `display/l` (section H2) | Newsreader Light | 56 / 60 / −2.5% | 34 / 38 |
| `display/m` (sub-head, accordion active) | Newsreader Light | 36 / 42 / −1.5% | 26 / 32 |
| `heading/s` (card titles) | Geist Medium | 20 / 28 / −0.5% | 18 / 26 |
| `body/l` (lead paragraphs) | Geist Regular | 18 / 28 / 0 | 17 / 26 |
| `body/m` (default) | Geist Regular | 16 / 24 / 0 | 16 / 24 |
| `body/s` (helper, captions) | Geist Regular | 14 / 20 / 0 | 14 / 20 |
| `label/m` (eyebrows, figure numbers) | Geist Mono Regular, UPPERCASE | 12 / 16 / +6% | 12 / 16 |
| `label/button` | Geist Mono Medium, UPPERCASE | 13 / 16 / +4% | 13 / 16 |
| `data/l` (big readouts in cards) | Geist Mono Regular | 40 / 44 / −2% | 32 / 36 |
| `data/m` (key/value values) | Geist Mono Regular | 14 / 20 / 0 | 14 / 20 |

Rules:
- Serif only for display sizes (≥ 26px). It is never used for UI text.
- Mono only for short labels, numbers and buttons. It is never used for paragraphs.
- Maximum line length for body text: 64ch.
- Minimum text size: 12px (mono labels). Body text never goes below 14px.

---

## 6. Layout principles

### 6.1 Grid
| | Desktop (1440) | Tablet (834, reference) | Mobile (390) |
|---|---|---|---|
| Columns | 12 | 8 | 4 |
| Outer margin | 72 | 40 | 20 |
| Gutter | 24 | 20 | 10 |
| Container | 1296 | 754 | 350 |

### 6.2 Principles
1. **Hairline architecture.** Sections are separated by **full-bleed 1px hairlines** (`paper/line` or `depth/line`), not by coloured bands. Faint **vertical rails** run through the whole page **one gutter (24px) outside the container edges** (x = 48 and x = 1391 at 1440px), like a ruled page margin. Text never sits on a rail. *(Revised 2026-11-28.)*
2. **Two worlds, one switch.** Paper sections hold input and reading; depth sections hold the models. The page switches world once (paper → depth) and returns once (depth → paper) for the closing call to action.
3. **Asymmetric splits, not centred stacks.** The default composition is a 5/7 or 6/6 split with a hairline divider. Centred text is reserved for the transformation moment.
4. **Every section looks different.** No two adjacent sections share a layout pattern (see the section matrix in `homepage-spec.md`).
5. **Content leads, decoration follows.** Every visual element depicts the product or the science. No abstract blobs and no generic icons.

### 6.3 Spacing system (4pt base)
`4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 · 96 · 128 · 160`

| Context | Desktop | Mobile |
|---|---|---|
| Section vertical padding | 128 | 72 |
| Heading → body | 24 | 16 |
| Body → actions | 32 | 24 |
| Between components in a group | 16 | 12 |
| Card internal padding | 24 | 20 |
| Composer internal padding | 32 | 20 |

### 6.4 Radius and borders
| Token | Value | Use |
|---|---|---|
| `radius/xs` | 2px | Buttons, inputs, chips, segmented controls |
| `radius/s` | 6px | Cards and panels |
| `radius/m` | 10px | Composer shell, viewer preview frame |
| Hairline | 1px | Section dividers, list separators |
| Card border | 1px solid `depth/line-strong`. Dashed (4/4) for "not yet active". | |

No drop shadows. Elevation comes from surface tone and borders only.

---

## 7. Imagery and illustration

### 7.1 Three image types (all depicting the product's real concepts)
| Type | Style | Where |
|---|---|---|
| **A. "Textbook figure" line drawings** | Black 1.25–1.5px strokes on paper, mono labels with leader lines, figure numbers. **Drawn originally**, never copied from real textbooks (PRD §15). | Hero specimen, transformation start state, composer preview example |
| **B. Interactive 2D renders** | Vector field lines and pendulum on `depth/base`, using the visualization palette, with signal used for the selected element. | Concepts section, transformation end state |
| **C. 3D renders** | A neutral clay or metal material on a dark perspective grid floor, soft single-key lighting, no environment, slight rim light. In the style of Rerun's previews. | Viewer preview (two-stroke engine) |

### 7.2 Rules
- No stock photography, people, classrooms or AI-art backgrounds.
- No generic icons. Where an icon is functional (upload, play, remove), use a single consistent 1.5px line set at 16/20px.
- Crops are deliberate: the 3D model is never cut through its centre of interest, and labels are never cropped (this also mirrors PRD IN-09).
- Every illustration must be **scientifically correct**: pendulum geometry, field-line direction (out of +, into −), and two-stroke port timing. These need review (PRD §9).

---

## 8. Components (homepage set)

| Component | Variants | Notes |
|---|---|---|
| **Header** | Desktop / Mobile (closed, menu open) × On paper / On depth | Lowercase wordmark, `PROTOTYPE` tag, three anchor links, "Try it" button |
| **Button** | Primary (ink fill) · Secondary (outline) · Ghost (text + arrow) · On-depth inversions × Default / Hover / Focus / Disabled / Loading | Mono uppercase labels. 44px min height (48 for the primary Generate). `radius/xs`. |
| **Segmented control** | 2 options (input mode) · 3 options (renderer) × selected index | Selected = ink fill on paper. Each option has a text label (no icon-only options). |
| **Dropzone** | Empty / Drag-over / Selected (preview) / Error / Disabled | Dashed `paper/line-strong` border becomes solid ink on drag-over |
| **Text area / field** | Empty / Focus / Filled / Error / Disabled | Visible label, helper text and character hint |
| **Example chip** | Default / Hover / Selected | Mono label, renderer tag (2D/3D) |
| **Composer** | Image mode / Text mode × states (see spec) | Composite of the above |
| **Concept card** (display card) | Engine / Field / Pendulum | Griffin-style flat card restyled for science |
| **Accordion item** | Collapsed / Expanded | Hairline separated |
| **Step marker** | Inactive / Active / Complete | `[01]` mono with a progress line. Reused by the status panel later. |
| **Notice** | Prototype / Simplification / Error / Privacy | Icon + text. Never colour alone. |
| **Footer** | Desktop / Mobile | |

---

## 9. Interaction and motion

Principle: **motion explains, it doesn't decorate.** Everything respects `prefers-reduced-motion` with static equivalents.

| Moment | Behaviour | Duration / easing |
|---|---|---|
| Section headings | Letter-by-letter reveal, grey → ink (from Arrakis). Not used on the hero H1, which must be readable at once. | 600ms total, `cubic-bezier(.2,.7,.2,1)` |
| **Transformation (signature)** | Pinned scroll across 4 chapters. A figure-A line drawing dissolves into mono characters, which re-form into a figure-B/C render with depth. The `[01]–[04]` progress bar tracks the chapter. | Scroll-linked |
| Line drawings | Slow, subtle loops (pendulum swings, field lines flow). Pause off-screen. | 4–8s loops |
| Cards | Dashed border becomes solid on hover/focus, and a one-line detail is revealed | 200ms |
| Accordion → concept card | The card cross-fades and the render swaps | 300ms |
| Dropzone | Border becomes solid and the fill tints on drag-over. The preview fades in once the file is accepted. | 150ms |
| Generate | Button enters a loading state ("Starting…") and disables immediately (no duplicate submit, PRD §6.1.7) | — |
| Example chip | Fills the composer, switches to text mode, sets the renderer, and moves focus to Generate | — |

---

## 10. Responsive principles

- **Mobile is recomposed, not shrunk.** The composer comes directly after a shorter hero intro. Drag-and-drop is de-emphasised in favour of a large "Choose an image" button (touch devices rarely drag files).
- The **header** collapses to wordmark + `PROTOTYPE` + a menu button. The menu is a full-height sheet with the three links.
- The **transformation** becomes stacked chapters with static keyframes and no pinning.
- The **viewer preview** crops to the viewport plus a bottom-sheet learning panel. Desktop callouts become a numbered list underneath.
- In **concepts**, the accordion expands inline with the card under the active item.
- **Touch targets** are at least 44×44px, segmented controls are full width, and font sizes follow the mobile column in §5.2.
- PRD §12.4 targets desktop and tablet. The 390px layout follows CLAUDE.md §7. A tablet frame will be designed only if the 834px layout needs a distinct treatment, which I expect for the hero split only.

---

## 11. Accessibility baseline
- Text contrast is ≥ 4.5:1 (body) and ≥ 3:1 (large display text and UI boundaries).
- **Never colour alone:** charges carry "+/−", errors carry an icon and text, and the selected state carries an outline, not just a fill change.
- Focus ring: 2px `signal/base` with a 2px ink (paper) or depth (dark) offset, visible on all controls.
- Every control has a visible text label. The renderer options are words, not icons.
- Live regions for upload errors and Generate state changes.
- Decorative graph grids and rails are `aria-hidden`.

---

## 12. Open questions and decisions needed
See also `homepage-spec.md §9`.
1. **Approve the signal colour** (`#D4F53C` lime). The alternative is a warm vermilion `#FF5B1F`, which risks colliding with combustion and positive charge.
2. **Approve the font stack** (Newsreader / Geist / Geist Mono), or supply the brand typeface used for the wordmark.
3. **Generation status:** should it appear as an **in-place panel on the homepage** (my recommendation: it replaces the composer and keeps context) or as a separate page? This decides whether a status-state frame belongs in the homepage design.
4. **Engine imagery:** no renders exist yet (PRD open decision §18.2). Should I (a) build a vector line-art/wireframe engine in Figma, (b) generate a clearly labelled placeholder render, or (c) wait for real renders?
