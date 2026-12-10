# z-axis — Visualization Viewer Specification

**Status:** ✅ Approved (2026-11-28), including assumptions A1–A5
**Depends on:** `design/design-direction.md` (approved), `design/homepage-spec.md` (approved, implemented)
**PRD basis:** §6.3 Visualization viewer page · §1.1 · §2.3 · §5.4 · §8 Journeys 3, 4, 5 · §9.1–9.3 · RE-01 to RE-12 · AI-09 · §10.5 · §12.4 · §13 · §14
**Figma destination:** file `ps8sDxMrzS3CSv0PftAZUy`, new frames on the **Homepage** page (Starter-era 3-page layout kept), grouped in a Figma Section named `Viewer`.
**Date:** 2026-11-28

---

## 0. Decisions carried in

| # | Decision | Source |
|---|---|---|
| D1 | Build the viewer page | User, 2026-11-28 |
| D2 | Generation status stays an **in-place panel on the homepage**; no standalone status page. On success, `OPEN VISUALIZATION` navigates to this viewer. | User |
| D3 | No recent-results view | User |
| D4 | Footer links (Privacy & uploads, Terms) stay as they are; no pages built | User |
| D5 | The viewer reuses the approved visual direction: the **depth** world, hairlines, Geist / Geist Mono UI, signal lime for selection only, and `viz/*` tokens (incl. the revised green/grey gases) for content | design-direction.md |
| D6 | 3D content uses the approved `Illustration/Engine 3D` component; 2D content reuses `Illustration/Electric Field` and `Illustration/Pendulum` | Existing components |

### Assumptions (change any before Figma work starts)
| # | Assumption |
|---|---|
| A1 | The viewer is an **app view**, not a scrolling marketing page: a fixed-viewport shell. Desktop frames are 1440 × 900. |
| A2 | Pendulum **length and amplitude controls are shown** (PRD §9.3 says "if implemented"). The **charge-arrangement selector** is shown for the field (PRD §9.2). |
| A3 | A **parts list** is included as the text alternative to clicking in the scene (PRD §12.4: "users are not wholly dependent on manipulating the scene"). It is not a new feature: it lists the objects the spec already defines. |
| A4 | No sharing, saving, export, accounts or library (PRD §4.2). |
| A5 | Tablet: **one landscape frame (1024 × 768)**, because PRD §12.4 explicitly targets tablet and the three-panel layout needs a distinct treatment there. |

---

## 1. Purpose

Present the generated visualization as a **working model the student controls**:
- rotate, zoom and pan it (3D)
- play, pause, reset and change speed
- step through learning stages
- select parts and read what they do
- show or hide labels
- always see what has been simplified.

The viewer must also stay honest about the AI's interpretation (AI-09) and fail gracefully (RE-11, §13).

---

## 2. Layout: the app shell (desktop 1440 × 900)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ APP BAR (56)  z-axis · ← New visualization │ Title · tags │ Labels ◉ · Help │
├────────────┬───────────────────────────────────────────────┬─────────────────┤
│ PARTS      │                                               │ LEARNING PANEL  │
│ (240)      │                CANVAS (fill)                  │ (360)           │
│            │   labels · selection · camera controls        │ Stage n of 4    │
│ list of    │   limitations notice · renderer notice        │ title · text    │
│ objects    │                                               │ ‹ Prev  Next ›  │
│            │                                               │ ─────────────── │
│ ────────── │                                               │ SELECTED PART   │
│ SOURCE     │                                               │ name · text     │
│ thumbnail  │                                               │ key/values      │
│ interpreted│                                               │ ─────────────── │
│ as …       │                                               │ ADJUST (2D)     │
├────────────┴───────────────────────────────────────────────┴─────────────────┤
│ PLAYBACK BAR (64)  ▶/❚❚ · ↺ · 1× ▾ │ 1 ─── 2 ━━━ 3 ─── 4  stage track          │
└──────────────────────────────────────────────────────────────────────────────┘
```

| Region | Size | Surface | Notes |
|---|---|---|---|
| App bar | full width × 56 | `depth/base`, bottom hairline `depth/line` | Not the marketing header. A compact app bar. |
| Parts column | 240 wide | `depth/raised`, right hairline | Collapsible to a 48px icon rail (state frame) |
| Canvas | fill (840 × 780 at 1440) | `depth/canvas` (#0B0B0B) + grid floor (3D) / blueprint dot grid (2D) | The only colourful thing on screen |
| Learning panel | 360 wide | `depth/raised`, left hairline | Scrolls internally if needed |
| Playback bar | full width × 64 | `depth/raised`, top hairline | Hidden when the spec defines no animation (RE-04 "where defined") |

**Grid:** 8px base. Panel padding 24. Hairlines 1px. Radius `radius/xs` for controls and `radius/s` for floating canvas overlays. **No section rails** in the app (they belong to the marketing page).

---

## 3. Regions in detail

### 3.1 App bar
| Element | Content | Notes |
|---|---|---|
| Wordmark | `z-axis` (Paper colour) | Links home |
| Back action | `← NEW VISUALIZATION` (ghost button) | Returns to the homepage composer, keeping the previous input (PRD §6.3.1, Journey 5) |
| Title | e.g. **Two-stroke engine** (`ui/title`) | From the spec `title` |
| Concept tag | `MECHANICS` · `ELECTROMAGNETISM` (Tag, outline depth) | Identified concept (§6.3.1) |
| Renderer indicator | `3D` / `2D` (Tag, signal) | §6.3.1 |
| Prototype tag | `PROTOTYPE` (outline) | §14 |
| Right side | `LABELS` toggle (eye + switch) · `?` keyboard-shortcuts button | RE-08 |

### 3.2 Canvas
- **3D:**
  - Engine model (`Illustration/Engine 3D`) on the grid floor, with the x/y/z gizmo at bottom-left.
  - Camera controls overlay at bottom-left: `ROTATE · ZOOM · PAN · RESET VIEW` (RE-03, §6.3.4).
  - Camera controls work independently of animation (Journey 3).
- **2D:**
  - Field or pendulum render on `depth/canvas` with a faint 24px dot grid.
  - Camera controls reduced to `ZOOM · PAN · RESET VIEW`, with no rotate (2D).
- **Labels:** mono `label/m` on 1px leaders to the parts (RE-08). In the "Labels off" state, only the selected part's label remains.
- **Selection:** the selected part gets a 2px `signal/base` outline plus a highlighted label (RE-05, RE-06). Hover gets a 1px `on-depth/secondary` outline.
- **Limitations notice:** always visible at bottom-right (warning tone, icon + text), e.g. *"Illustrative model. Simplified gas flow and timing. Not a full physical simulation."* (§6.3.8, §14). It is not dismissible.
- **Renderer notice** (conditional, top-centre): shown when the requested renderer differed (§5.4), e.g. *"You asked for 3D. This concept is shown in 2D because field lines read more clearly in a plane."* It has a dismiss ×.

### 3.3 Parts column (text alternative, A3)
- Header: `PARTS` + count (e.g. `9`).
- List items: a mono index `01`, the part name and a visibility eye (optional; only for parts the spec marks toggleable). The selected item shows a signal left bar and the `on-depth/primary` text colour.
- Selecting a list item = selecting it in the scene (and vice versa).
- **Source block (bottom, AI-09):**
  - `SOURCE` label, the uploaded thumbnail (or the quoted text prompt) and the instruction.
  - Interpretation line: *"Interpreted as: Two-stroke engine (template v1)"*.
  - Help link: *"Not what you meant? Start again with more context."*
  - This shows the interpretation as an interpretation, never as verified fact.

### 3.4 Learning panel (§6.3.7)
1. **Stage header:** `STAGE 2 OF 4` + 4 step dots (current = signal).
2. **Stage title** (`heading/s`) + 2–4 sentence explanation (`body/s`, plain language, §12.4).
3. `← PREVIOUS` (secondary) · `NEXT →` (primary depth). Stage changes update both the explanation and the scene state (RE-10, Journey 3).
4. Hairline.
5. **Selected part** (RE-07):
   - `SELECTED` label in signal, name, explanation, key/values (`TYPE`, `MOTION`, `CONNECTED TO`).
   - **Empty state:** *"Select a part in the model or the parts list to see what it does."*
6. Hairline.
7. **Adjust** (2D only, A2):
   - pendulum: `LENGTH` slider 0.25–2.00 m · `AMPLITUDE` slider 2°–15°, plus a live readout `PERIOD ≈ 2.01 s`
   - field: `ARRANGEMENT` segmented control: `Single` · `Dipole` · `Like charges`
   - footnote: *"Small-angle approximation"* / *"Point charges in a plane"*.
8. **Assumptions** (collapsed by default, `ASSUMPTIONS ▾`): the spec's `assumptions` and `limitations` lists (PRD §10.1).

### 3.5 Playback bar (§6.3.3, RE-04, RE-09, RE-10)
- Controls: `▶ / ❚❚` (primary icon button) · `↺ RESET` · speed `0.5× · 1× · 2×` dropdown.
- **Stage track:** 4 labelled segments. The current segment is signal, completed ones `on-depth/secondary`, upcoming ones `depth/line-strong`. A playhead sits on the current segment, and clicking a segment jumps to that stage.
- Right side: a time readout in mono (e.g. `0:01.4 / 0:04.0`).
- Keyboard: `Space` play/pause · `R` reset · `←/→` stage · `L` labels · `0` reset view. These are listed in the `?` popover.

---

## 4. Content per concept (scientific copy needs review)

### 4.1 Two-stroke engine (3D)
| Stage | Title | Explanation (draft) |
|---|---|---|
| 1 | Upstroke: compression and intake | The piston rises, compressing the fuel–air mixture above it. Below, the crankcase pressure drops and fresh mixture is drawn in through the reed valve. |
| 2 | Ignition and power stroke | The spark plug ignites the compressed mixture just before the top. The expanding gas pushes the piston down, turning the crankshaft through the connecting rod. |
| 3 | Exhaust | As the piston descends it uncovers the exhaust port, and the burnt gas starts to leave the cylinder. |
| 4 | Transfer (scavenging) | The piston then uncovers the transfer port. Fresh mixture compressed in the crankcase flows up into the cylinder, pushing out the remaining exhaust. |

**Parts (9):** Spark plug · Cylinder · Piston · Connecting rod · Crankshaft · Crankcase · Transfer port · Exhaust port · Reed valve.
**Selected example:** Piston: *"Slides up and down inside the cylinder. As it moves, it opens and closes the ports, so it also does the job of a valve."*
**Limitation:** *"Illustrative model. Simplified gas flow and timing. Not a full physical simulation."*

### 4.2 Electric field (2D)
| Stage | Title | Explanation (draft) |
|---|---|---|
| 1 | A single charge | Field lines point straight out from a positive charge, in every direction. |
| 2 | Add an opposite charge | Lines now start on the positive charge and end on the negative one. |
| 3 | Direction | The arrows show which way a small positive test charge would be pushed. |
| 4 | Strength | Where lines crowd together the field is stronger; where they spread out it is weaker. |

**Objects:** +q · −q · Field lines · Direction arrows.
**Adjust:** Arrangement (Single / Dipole / Like charges).
**Limitation:** *"Point charges in a vacuum, shown in a 2D plane. Line density is illustrative."*

### 4.3 Simple pendulum (2D)
| Stage | Title | Explanation (draft) |
|---|---|---|
| 1 | At rest | The bob hangs straight down: the equilibrium position. |
| 2 | Pulled aside | Moving the bob through a small angle θ gives it potential energy. |
| 3 | The swing | Released, it swaps potential and kinetic energy, moving fastest at the bottom. |
| 4 | The period | One full swing takes T ≈ 2π√(L/g). Length changes the period; for small angles, amplitude barely does. |

**Objects:** Pivot · Arm · Bob · Equilibrium line · Amplitude.
**Adjust:** Length 1.00 m · Amplitude 10° → Period ≈ 2.01 s.
**Limitation:** *"Ideal pendulum: no friction or air resistance, small-angle approximation."*

---

## 5. States (frames)

| State | Region affected | Content | PRD |
|---|---|---|---|
| **Loading scene** | Canvas | Skeleton: grid floor + a pulsing `PREPARING THE INTERACTIVE SCENE` mono label + a thin progress line. Panels show skeleton text bars. | §6.3.2 |
| **Rendering error** | Canvas | Error icon. *"This visualization couldn't be displayed."* Detail: *"Something in the model couldn't be drawn. We've recorded the problem."* Actions: `TRY AGAIN` · `← NEW VISUALIZATION`. | RE-11, §12.2 |
| **WebGL unavailable** | Canvas | *"3D isn't available in this browser."* Detail: *"Your browser couldn't start 3D graphics. You can view a 2D version of this concept instead."* Actions: `VIEW IN 2D` (only if the template supports 2D) · `← NEW VISUALIZATION`. | §13 |
| **Missing 3D asset** | Canvas | *"Part of this model is missing."* Detail: *"A 3D file needed for this visualization didn't load. We've recorded the problem."* Actions: `TRY AGAIN` · `← NEW VISUALIZATION`. | §13 |
| **Unsupported version** | Canvas | *"This visualization was made with a newer format."* Action: `← NEW VISUALIZATION`. | §10.5 |
| **Renderer substitution** | Canvas top | Renderer notice (§3.2) | §5.4 |
| **Labels off** | Canvas | Only the selected part keeps its label | RE-08 |
| **Nothing selected** | Learning panel | Empty selected-part prompt | RE-07 |
| **Parts collapsed** | Parts column | 48px rail with a list icon | — |

Errors never show internals or stack traces (§12.3). Each one offers a way back (§12.2 "recoverable").

---

## 6. Mobile (390 × 844)

The mobile viewer is recomposed around the canvas:

```
┌───────────────────────────┐
│ ←  Two-stroke engine  3D ◉│  app bar 52 (back, title, renderer, labels)
├───────────────────────────┤
│                           │
│        CANVAS (≈ 360)     │  camera controls as a bottom icon row
│   limitations notice ▾    │  notice collapses to an ⚠ chip that expands
├───────────────────────────┤
│ ❚❚ ↺ 1×  ━━ 2 POWER ━━    │  playback 56 (compact stage track)
├───────────────────────────┤
│ ▔▔▔  bottom sheet         │  tabs: STAGE · PART · PARTS
│ Stage 2 of 4 …            │  half-height by default; drag to full
│ ‹ Prev        Next ›      │
└───────────────────────────┘
```

**Frames:**
- 3D engine, sheet on the **Stage** tab
- 3D engine, sheet on the **Part** tab with the piston selected
- 2D pendulum, sheet on the **Stage** tab with the Adjust controls
- WebGL-unavailable error

**Touch:** one-finger rotate, pinch zoom, two-finger pan, tap to select. Shown as a one-time hint chip: *"Drag to rotate · pinch to zoom · tap a part"*.

## 7. Tablet (1024 × 768, landscape: one frame, A5)

- The parts column collapses to the icon rail.
- The learning panel stays (320 wide).
- The playback bar is unchanged.
- Portrait follows the mobile pattern; no separate frame.

---

## 8. New components (added to the Components page)

| Component | Variants |
|---|---|
| App Bar | Desktop / Mobile |
| Part List Item | Default / Hover / Selected |
| Stage Track | Steps=4 × Current=1–4 |
| Playback Bar | Desktop / Mobile × Playing / Paused |
| Camera Controls | 3D / 2D × Horizontal / Vertical |
| Toggle | On / Off |
| Slider | Default / Focus (label, value, min/max) |
| Canvas State | Loading / Render error / WebGL unavailable / Missing asset / Unsupported version |
| Renderer Notice | Default |
| Bottom Sheet Tabs | Stage / Part / Parts |
| Source Block | Image / Text |

Reused as-is: Button, Tag, Notice, Segmented Control, Letter-free canvas labels, Engine 3D, Electric Field, Pendulum, Grid Floor, Axis Gizmo, Icons (orbit, zoom, pan, reset-view, play, pause, reset, eye, chevron, arrows).

---

## 9. Frame list (Figma)

| # | Frame | Size |
|---|---|---|
| 1 | Viewer / Desktop / 3D Engine — Part selected (piston, stage 2, playing) | 1440 × 900 |
| 2 | Viewer / Desktop / 3D Engine — Labels off, nothing selected (stage 1, paused) | 1440 × 900 |
| 3 | Viewer / Desktop / 2D Electric field — Dipole, + charge selected, renderer notice | 1440 × 900 |
| 4 | Viewer / Desktop / 2D Pendulum — Adjust controls, bob selected | 1440 × 900 |
| 5 | Viewer / Desktop / States — Loading · Render error · WebGL unavailable · Missing asset · Unsupported version (canvas-only crops) | board |
| 6 | Viewer / Tablet / 3D Engine | 1024 × 768 |
| 7 | Viewer / Mobile / 3D Engine — Stage tab | 390 × 844 |
| 8 | Viewer / Mobile / 3D Engine — Part tab (piston) | 390 × 844 |
| 9 | Viewer / Mobile / 2D Pendulum — Adjust | 390 × 844 |
| 10 | Viewer / Mobile / WebGL unavailable | 390 × 844 |

Plus a prototype link on the homepage status panel's `OPEN VISUALIZATION` → frame 1 (optional; noted, not required).

---

## 10. PRD compliance (viewer)

| PRD | Covered by |
|---|---|
| §6.3.1 Header: title, concept, renderer, back | App bar |
| §6.3.2 Canvas + loading/error states | Canvas, §5 states |
| §6.3.3 / RE-04 / RE-09 / RE-10 Play, pause, reset, speed, stages | Playback bar |
| §6.3.4 / RE-03 Orbit, zoom, pan, reset view | Camera controls (3D) |
| §6.3.5 / RE-05–07 Select, highlight, name + explanation | Canvas selection, parts list, selected-part block |
| §6.3.6 / RE-08 Show/hide labels | App bar toggle, Labels-off state |
| §6.3.7 Learning panel | Learning panel |
| §6.3.8 / §14 Limitations notice | Canvas notice + Assumptions |
| §5.4 Renderer limitation explained | Renderer notice |
| §9.1–9.3 Concept specifics | §4 content, Adjust controls |
| AI-09 Interpretation not presented as fact | Source block "Interpreted as…" |
| §10.5 Unsupported schema version | Unsupported-version state |
| §12.4 Readable labels, not colour-only, text alternative | Parts list, labels, notices with icons, keyboard |
| §13 WebGL unavailable, missing asset, render error | §5 states |
| §4.2 Out of scope (share, accounts, AR) | Absent |

---

## 11. Open items
1. Scientific review of the stage copy (§4), especially engine port timing and the field-strength wording.
2. Confirm that the pendulum adjust controls and the field arrangements are implemented (A2).
3. Confirm the tablet frame (A5), or drop it.
4. Template version text ("template v1") depends on the template registry naming (TP-02).
