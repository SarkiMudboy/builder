# z-axis — Homepage Design Review Notes

**Date:** 2026-11-28
**Figma file:** https://www.figma.com/design/ps8sDxMrzS3CSv0PftAZUy/z-axis-%E2%80%94-Website-Design
**Status:** Implemented in Figma. Ready for review.

## 1. Deliverables in Figma

| Page | Frame / asset | Node |
|---|---|---|
| Overview & Design System | Overview (cover) | `21:2` |
| | Design System / Colour (swatches bound to variables) | `21:29` |
| | Design System / Typography (19 text styles) | `21:172` |
| | Design System / Spacing & radius | `21:272` |
| Components | 24 icons, Tag, Corner Ticks, Letter Marker, Button, Segment, Segmented Control, Text Field, Example Chip, Notice, Dropzone, Stage Row, Composer, Status Panel, Logo/Wordmark, Header, Footer, Accordion Item, Concept Card, Principle, Legend Item, Step Block, 9 illustrations | see `figma-build-state.json` |
| Homepage | **Homepage / Desktop 1440** | `14:2` |
| | **Homepage / Mobile 390** | `17:1468` |
| | Homepage / Mobile 390 / Menu open | `20:2747` |
| | Homepage / States / Composer (8 states) | `20:2790` |
| | Homepage / States / Status panel (5 states) | `20:3932` |
| | Homepage / Motion / How it works 01–04 | `20:4825`, `20:4862`, `20:4895`, `20:4932` |

**Foundations:**
- 32 colour variables and 14 dimension variables, each with explicit scopes and WEB code syntax.
- 19 text styles (Newsreader, Geist, Geist Mono).
- Component fills, strokes, spacing and radii are bound to variables.

## 2. QA performed (on the actual Figma output)

- Full-frame and per-section screenshots of desktop and mobile, plus close-ups of the hero, viewer, form states, illustrations, menu and motion frames.
- Structural audit of both homepage frames:

| Check | Result |
|---|---|
| Sections present | All 6 sections plus header and footer |
| Font families | Only Newsreader, Geist and Geist Mono |
| Image fills | 0. Everything is native vector or text, with no flattened screenshots. |
| Leftover placeholder text | None |
| Component instances | 113 on desktop, 108 on mobile |

**Defects found and fixed during QA:**
1. The hero section collapsed to 160px after its layout direction changed (sizing mode flip). Set it to hug content and rebuilt the background grid at the correct height.
2. The hero figure caption was clipped by the column. Moved it under the drawing.
3. In "How it works", panel 03 clipped its fourth check chip.
4. Accordion titles overflowed their row. They now wrap.
5. The field-render charge labels collided with the concept card. Moved the charges and labels.
6. Viewer marker C overlapped the stage dots.
7. The mobile "not sure" specimen hid its second button. The actions now stack vertically.
8. The motion keyframes clipped their step text. Keyframe 03's mid-grey background was also replaced with a readable mid-tone.
9. Dark-surface component variants were invisible on the canvas. Gave the component sets a neutral documentation backdrop.
10. The loading button showed both a spinner and an arrow.

### Revision 1 (2026-11-28): engine detail pass, from the user's 2-stroke reference image

The drawing style and core geometry are unchanged. Only details were added, in the two main components (`6:118`, `6:458`), so every instance updated automatically.

- **Spark plug:** terminal, ribbed insulator, hex nut, threaded shank seated in the head (the head is split around it), and centre and ground electrodes.
- **Exhaust:** outlet pipe with flange.
- **Intake:** port, flange and reed valve, drawn **closed** because the crankcase is compressed during the power stroke.
- **Transfer and crankcase:** fresh charge shown in the transfer passage (cutaway).
- **Connecting rod:** big-end and small-end eyes.
- **Piston:** pin boss and a third ring line.
- **Crankshaft:** counterweight opposite the crank pin, main bearing, and a clockwise rotation arrow consistent with the piston descending at 60° after the piston's highest point.
- **Layering fix:** the cutaway's piston depth face no longer draws over the right cylinder wall.
- **Viewer labels:** the right-hand labels moved to x = 724 so the new exhaust pipe stays clear of them.

### Study: 3D engine model v1 (2026-11-28, not applied to the site)

- **Frame:** `Study / Engine 3D — v1 (review)` (`26:12324`) on the Homepage page.
- **Render component:** `Illustration/Engine 3D — study v1` (`26:12323`).

**How it was built:** a procedural model rendered inside Figma.
- **Geometry:** cylinders, extruded profiles, and a back-half cutaway of the cylinder and crankcase.
- **Camera:** orthographic, yaw −28°, pitch 20°.
- **Shading:** Lambert plus Blinn-Phong facet shading, sorted back to front by layer.
- **Kinematics:** the same as the site drawings (bore 118, stroke 80, rod 130, crank at 60° after the piston's highest point).

**Panels:**
- A: in-product view (dark, grid floor, piston selected, labels).
- B: studio grey, matching the reference renders.
- C: wireframe.
- D1–D3: piston, connecting rod and crankshaft on their own.

The studio backdrop uses a gradient to match the references. This is acceptable for a study, but it departs from the "no decorative gradients" rule, so decide before applying it to the site.

**Open questions are listed in the frame:**
- cutaway or closed engine
- default look
- camera angle
- gas volumes
- where to apply it

### Study v2 (2026-11-28): replaces v1

- **Frame:** `Study / Engine 3D — v2 (review)` (`28:12467`).
- **Render component:** `Illustration/Engine 3D — study v2` (`28:12466`).
- **Kept as approved:** the half cutaway and the camera angle.

**Spark plug fix (accuracy):** the plug is now complete. Its threaded shank passes through a hole in the cut head, and the insulator tip, centre electrode and L-shaped ground electrode protrude into the combustion chamber. Panel D0 shows a close-up of the chamber.

**Added:**
- the transfer passage in the cylinder wall, from the crankcase to the transfer port
- a closed reed valve at the intake mouth

**Gases at 60° after the piston's highest point, shown on the cut plane:**

| Location | Gas | Colour |
|---|---|---|
| Combustion chamber | Burning, expanding charge. No spark is drawn, because ignition happens just before the highest point. | `viz/combustion` |
| Crankcase, transfer passage, intake | Fresh charge, compressed; reed valve shut | `viz/intake` |
| Exhaust pipe | Residue from the previous cycle; port still covered | `viz/exhaust` |

A key sits under panel A.

**Still open:**
- mechanical review of the port heights, timing and spark-plug reach
- where to apply the model on the site

### Revision 2 (2026-11-28): 3D engine applied to the site

The study v2 render replaced **all 5** instances of the old `Illustration/Engine Model` (`6:458`). The render is now the component `Illustration/Engine 3D` (`28:12466`).

| Placement | Instance |
|---|---|
| Desktop "How it works" panel 04 | `30:12723` |
| Desktop viewer canvas | `30:14831` |
| Mobile "How it works" panel 04 | `30:16939` |
| Mobile viewer canvas | `30:19047` |
| Motion keyframe 04 | `30:21155` |

**Viewer canvases rebuilt to fit the new model:**
- **Part labels:** placed from the new model's real part positions. Desktop has 10: spark plug, cylinder (cut away), piston, transfer passage, intake and reed valve, counterweight, combustion chamber, exhaust port, connecting rod and main journal. Mobile has only the piston label.
- **Piston selection outline:** redrawn in signal green around the new piston.
- **Callout markers:** A and B repositioned.
- **Camera controls (desktop):** now a horizontal row, so they no longer collide with the labels.

**Unchanged:**
- The 2D cross-section drawing (`6:118`), which is the "textbook figure".
- The old `Engine Model` main component remains on the Components page but is no longer used anywhere.

### Prototype links (2026-11-28)

All links use a 300ms dissolve transition.

| From | To |
|---|---|
| Status panel **Ready** state: `OPEN VISUALIZATION` (states board `20:3932`) | Viewer desktop, piston selected (`43:20944`) |
| Desktop and tablet viewer frames: `← NEW VISUALIZATION` | Homepage desktop (`14:2`) |
| Mobile viewer frames: back icon, plus the button in the 3D-not-supported frame | Homepage mobile (`17:1468`) |

- **New flow:** "Generate → Viewer → back", starting at `20:3932`. *Superseded by the update below.*

**Update: Ready screen added.**
- **New frame:** `Homepage / Desktop 1440 / Status — Ready` (`49:33178`). It is a copy of the desktop homepage with the input form replaced in place by the status panel's Ready state (PRD §6.2 "panel").
- **New links:**
  - Homepage `GENERATE VISUALIZATION` → Ready screen
  - Ready `OPEN VISUALIZATION` → viewer `43:20944`
  - Ready `← BACK TO INPUT` → homepage `14:2`
- **Flow:** "Homepage → Generate → Ready → Viewer", now starting at `14:2`. It replaces the earlier board-based flow.
- **Component fix:** in the Status Panel component, "Back to input" now leads with "←" in all states, matching the other back actions.
- **Existing flow:** "Flow 2" starts at `46:28528`. It was already on the page and was left untouched.

### Viewer page (2026-11-28): implemented

The viewer is built in Section **Viewer** (`43:20943`) on the Homepage page, per `design/viewer-spec.md` (approved).

| Frame | Node |
|---|---|
| Desktop 3D Engine — part selected | `43:20944` |
| Desktop 3D Engine — labels off, nothing selected | `43:23541` |
| Desktop 2D Electric field — charge selected, renderer notice | `43:25987` |
| Desktop 2D Pendulum — adjust | `43:26311` |
| Desktop States board (5 canvas states) | `45:26159` |
| Tablet 3D Engine (1024 × 768) | `45:26263` |
| Mobile 3D Engine — Stage tab | `46:28528` |
| Mobile 3D Engine — Part tab | `46:30825` |
| Mobile 2D Pendulum — adjust | `46:33095` |
| Mobile WebGL unavailable | `46:33284` |

**New components (Components page):**

| Component | Node |
|---|---|
| Toggle | `40:1289` |
| Slider | `40:1323` |
| Part List Item | `40:1334` |
| Stage Track | `40:1415` |
| Camera Controls | `40:1499` |
| Renderer Notice | `40:1500` |
| Bottom Sheet Tabs | `40:1534` |
| Source Block | `41:1430` |
| Canvas State | `41:1512` |
| App Bar | `41:1560` |
| Playback Bar | `41:1655` |

**QA:**
- Every frame was checked in screenshots.
- Audit result: Geist and Geist Mono only, 0 image fills, no placeholder text, 260 instances.

**Fixed during QA:**
- The field charge labels were clipped at the canvas edges. The uppercase style was also turning "q" into "Q", so the labels now read "Positive charge" and "Negative charge".
- The pendulum learning panel overflowed. Spacing is tightened and the third key/value row is removed.
- Back actions ("New visualization", "Previous") now lead with "←", in the components, the viewer frames and the homepage viewer previews.
- The tablet canvas was fixed at its desktop width, which clipped the learning panel. Canvases now fill the space.
- The mobile pendulum was drawn too small, and its camera controls covered the Equilibrium label. The drawing is enlarged and the controls moved to the top-left.

**Deviations from the viewer spec:**

| Area | Deviation | Reason |
|---|---|---|
| Frame 2 | Shows stage 2 (paused), not stage 1 | The 3D model is posed at 60° after the piston's highest point, which is stage 2. Showing stage 1 would contradict the geometry. |
| Mobile pendulum frame | Omits the stage explanation text so the Adjust controls fit | The text stays in the Stage tab on the desktop frame. |
| Tablet | Shows 5 key labels, not 10 | Canvas width |
| Field frame | Only the two charges are labelled | Field lines and arrows are listed in the parts panel, because pointing a leader at "a field line" would be imprecise. |

### Scope decisions (2026-11-28): pages beyond the homepage

| Item | Decision |
|---|---|
| Visualization viewer (PRD §6.3) | **Build.** Spec in `design/viewer-spec.md`, awaiting approval. |
| Generation status | **Panel only.** It stays in place on the homepage; no standalone page. |
| Recent results (PRD §6.4) | **Skipped.** |
| Footer links (Privacy & uploads, Terms) | **Kept as they are.** No pages built. |

### Revision 4 (2026-11-28): breathing room between text and vertical rails

**Problem:** the desktop section rails sat at x = 72 and x = 1367, exactly on the content edge. In sections 01–05, every left-aligned text block overlapped the left rail by 0.5px, and right-aligned blocks touched the right rail. The user flagged nodes `14:809` and `16:1520`.

**Fix:** all 12 rails moved 24px outward into the page margin, to **x = 48 and x = 1391** (one gutter width). The text positions and the 12-column grid are unchanged. The audit now shows a minimum clearance of 23.5px on both sides in every section. Mobile has no rails.

**Updates `design-direction.md §6.2`:** rails now sit one gutter outside the container edge, not on it.

### Revision 3 (2026-11-28): engine gas colours applied to the site

**Tokens updated:**

| Token | New value | Previously |
|---|---|---|
| `viz/combustion` | `#6E8A1A` | `#FF8A3D` |
| `viz/intake` | `#A3AE8A` | `#5CC8FF` |
| `viz/exhaust` | `#5C5A55` | `#9A958C` |
| `viz/combustion-core` (new) | `#A3BE2A` | — |

**Components:**
- `Illustration/Engine 3D` (`28:12466`): gas fills are now **bound to these tokens**, at opacities of 62%, 50%, 50% and 60%.
- All 8 instances were synced: the 5 on the site and 3 in the study. Instance fill overrides had pinned the opacity at 100%; they are now cleared to match the main component.
- The legacy `Illustration/Engine Model` (`6:458`, unused) is rebound to the same tokens and marked LEGACY.

**Also updated:**
- The Design System colour board shows the new hex values and the `combustion-core` swatch.
- The study frame's gas key is bound to the tokens.

**Removed:** the temporary colour-study duplicate (`35:20943`).

### Colour study (2026-11-28): superseded by Revision 3 above

- **Component:** `Illustration/Engine 3D — colour study` (`35:20943`). It is a duplicate of the site component `28:12466`, so the site is unchanged.
- **Where it's used:** the study frame `28:12467` (panels A, B and D0) has been swapped to it.

**Gas colours, using the scheme's darker greens and greys:**

| Gas | Colour | Opacity |
|---|---|---|
| Burning charge | `#6E8A1A` | 62% |
| Flame core | `#A3BE2A` | 50% |
| Fresh charge | `#A3AE8A` | 50% |
| Exhaust residue | `#5C5A55` | 60% |

Bright signal lime `#D4F53C` stays reserved for selection. The metal keeps its warm neutral greys.

**To apply after approval:** swap the 5 site instances (`30:12723`, `30:14831`, `30:16939`, `30:19047`, `30:21155`) to `35:20943`. Alternatively, copy the gas colours into `28:12466`.

**Token note:** these greens aren't in the token set yet. If approved, add them as `viz/combustion` and `viz/intake` overrides, or as new `viz/*` variables.

## 3. Deviations from the approved specification

| # | Deviation | Reason |
|---|---|---|
| D1 | 3 Figma pages instead of 4: Overview is merged with Design System | Figma Starter-plan page limit at the time of setup |
| D2 | Supported concepts: **Electric field** is expanded by default instead of the first item (engine) | The engine already carries sections 1–3. Showing the field render adds visual and subject variety. Easy to switch, since it's an instance variant. |
| D3 | Mobile concepts: the inline stage and card sit **after** the expanded item's button, not between its description and features | Component instances can't take inserted children. The reading order stays coherent. |
| D4 | Desktop "How it works": the strip-to-steps gap is 64 (spec: 32) | Kept on the section's single spacing token for consistency. Visually balanced. |
| D5 | Principle [03] says "tested templates" | Per spec note: avoid "reviewed" until someone owns scientific review |
| D6 | Engine card relation reads "1 turn = 2 strokes" | Clearer reading order. The meaning is unchanged. |
| D7 | The header is placed statically at the top of each frame | Sticky behaviour and world-switching are documented on the Header component, not simulated. |
| D8 | Mobile "not sure" specimen is a detached Status Panel instance | Needed to stack its actions at 350px wide |
| D9 | A tablet frame is not designed | Per spec: mobile stacking covers it. Add it if engineering needs one. |

## 4. Outstanding items needing your attention

1. **Mechanical review of the engine illustrations.** Both the cross-section and the cutaway are illustrative placeholders for real Three.js renders. They are drawn 60° after the piston's highest point, in the power stroke with the ports closed. A visually convincing but mechanically wrong engine is unacceptable (PRD §9.1).
2. **Placeholder facts.**
   - Concept-card counts (engine: 9 parts and 4 stages; field: 3 arrangements) await template definitions.
   - The pendulum's length and amplitude controls are shown, pending confirmation they are implemented.
3. **Upload limit.** "10 MB" is a placeholder (PRD §18.4).
4. **Footer destinations.** "Privacy & uploads" and "Terms" have no pages. Remove "Terms" if none will exist.
5. **Retention period and review owner** (PRD §18.5, §18.6). These may change the privacy and principle copy.
6. **Real visualization renders** should replace the vector placeholders before launch.
7. **Optional.** "Open this example" from the viewer preview needs a pre-generated example, so it is excluded.

## 5. Notes for engineering

- Motion behaviour lives in `design-direction.md §9` and the four Motion keyframe frames: the pinned scroll, the flat background change across steps 03→04, and the letter reveal.
- Respect `prefers-reduced-motion`: the static strip is the fallback.
- The viewer preview is a **non-interactive depiction**. Render it as an image or an `aria-hidden` mock with a text alternative (spec §5).

## Hover states (2026-11-28)

Hover states were added for developer handoff.

**Component variants added (Components page):**
- **Button:** `State=Hover` for every Style × Surface × Size (12 variants).
- **Segment:** a new `State` property (Default/Hover); hover applies to unselected options only.
- **Example Chip:** `State=Hover`.
- **Text Field:** `State=Hover` for Single and Multi.
- **Dropzone:** `State=Hover`.
- **Accordion Item:** `State=Collapsed hover`.
- **Part List Item:** already had Hover; it is now wired too.

**Prototype:** each Default variant has *While hovering → Change to Hover* (Smart animate, 150ms ease-out).

**Spec board:** `Homepage / States / Hover` (`73:38162`) on the Homepage page shows every Default → Hover pair, with token changes and these shared rules:
- Hover only on `(hover: hover) and (pointer: fine)`.
- Transitions are 150ms ease-out.
- No shadows or scaling, and no layout shift.
- Disabled, Selected and Expanded states don't react to hover.
- Focus uses a separate 2px signal ring.

**Key decisions:**
- **Primary buttons:** go to the `signal/base` fill with `signal/ink` content, on both surfaces. This is the only use of signal for hover.
- **Ghost buttons:** underline, and the arrow nudges 4px.
- **Dropzone:** stays dashed on hover (border darkens to `ink/muted`) and turns solid only on drag-over.

### Follow-up: text links and focus ring (2026-11-28)

**New `Text Link` component (`76:1573`):** Type (Nav, Footer, Inline) × Surface (Paper, Depth) × State (Default, Hover, Focus).
- **Nav and footer links:** hover adds a 1px underline at a 3px offset with skip-ink, the same as the ghost button. Footer links also brighten from on-depth/secondary to on-depth/primary.
- **Inline links:** always underlined (1px, `ink/muted` or `on-depth/muted`), so they never rely on colour alone. On hover the underline becomes 2px and changes to `ink/primary` or `on-depth/primary`.
- The in-sentence ranges in Dropzone, Composer and Source Block were restyled to match.
- The links in the Header (desktop) and Footer (desktop and mobile) components are now Text Link instances, so their hovers work in the prototype.
- The label is an ordinary text override, not a TEXT component property. A shared property forced the same underline onto every variant.

**Focus ring (designer-confirmed; refines the developer's proposal):**
- The ring has three layers: a 2px gap, a 1px `ink/primary` line, then a 2px `signal/base` ring.
- CSS: `box-shadow: 0 0 0 2px var(--surface), 0 0 0 3px var(--ink), 0 0 0 5px var(--signal)`, applied on `:focus-visible` only.
- It is used on all elements, not just a primary button that is both hovered and focused. A lime ring alone fails contrast on paper (about 1.1:1).
- Button variants added: `State=Focus` and `State=Hover + focus` (24 in total).
- The board `73:38162` now shows the link rows and the focus-ring section.
