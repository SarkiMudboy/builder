# z-axis homepage — Independent Design Review

**Date:** 2026-11-28
**Reviewed:** `Homepage / Desktop 1440` (`14:2`) and `Homepage / Mobile 390` (`17:1468`), inspected as rendered in Figma (full page plus section close-ups)
**Status:** Findings only. No changes made. Awaiting approval.

---

## 1. Scorecard

| # | Criterion | Score /5 | One-line verdict |
|---|---|---|---|
| 1 | Visual appeal & originality | 3 | The viewer and engine sections are distinctive. The rest leans on a familiar "serif + mono + lime on dark" template. |
| 2 | Art direction | 3.5 | "Paper → depth" is a strong idea, but it only arrives in section 2. The hero doesn't deliver the promise. |
| 3 | Typography & hierarchy | 3 | A good type system, applied too uniformly. The same opening pattern repeats 5 times, and the mono uppercase is overused. |
| 4 | Layout & composition | 3 | Good grid discipline, but repetitive section openings, dead zones and one feature-row cliché |
| 5 | Spacing & alignment | 3.5 | Mostly precise (rails now fixed). Three element collisions, and uniform 128px padding makes the page long. |
| 6 | Imagery | 3.5 | Relevant, original and scientifically grounded. The engine is over-repeated, the glyph panels are low-fidelity, and the hero figure is undersized. |
| 7 | Component consistency | 4 | Strong component system. Minor tag-style inconsistency. |
| 8 | PRD adherence | 4.5 | All §6.1 requirements are present, prototype status is clear, and the copy is honest |
| 9 | Desktop & mobile usability | 3.5 | A clear primary action. The desktop form is tall and text-heavy; on mobile the form sits below the first screen and the chip row ends abruptly. |
| 10 | Overall professional quality | 3.5 | Credible and coherent, but not yet "art-directed". A few tells make it read as generated. |

---

## 2. Compared with the approved references

| Reference | What we took well | Where we fall short |
|---|---|---|
| **Arrakis** | Serif + sans + mono system; bracket numbering; dashed→solid; corner ticks | Arrakis has one **unforgettable moment** (the ASCII field that re-forms). Our version is small, static and noisy (How-it-works panels 02–03), and the hero has no equivalent moment. |
| **Griffin** | Hairline architecture; accordion + display card; flat cards | Griffin's restraint comes from **few, large moves per section**. We stack eyebrow, H2, lead and component in every section, so the page reads as a list of blocks. |
| **Rerun** | Viewer anatomy; monochrome UI; colour only in the science | The viewer preview is our strongest section and the most faithful to the reference. |

---

## 3. What makes it look generic, template-like or AI-generated

1. **One section opening repeated five times:** mono eyebrow, then a two-line Newsreader H2 at 56px, then a grey lead paragraph, all left-aligned, with empty space to the right in "Concepts" and "Limits". This is the clearest template tell.
2. **The four-column "principles" row** (index, bold title, three lines of grey text, ×4) is the canonical SaaS feature-grid, even without icons.
3. **The centred closing call to action:** serif question, subline, two buttons, and a decorative swoosh. Every template ends this way.
4. **Letter-spaced mono uppercase everywhere:** nav, eyebrows, captions, tags, chips, buttons, legend, data. Used this widely, it stops signalling "technical" and starts reading as a style preset.
5. **Graph-paper texture behind the hero headline:** a stock "technical" backdrop. It ends in a hard horizontal edge and a hard vertical edge beside the form, which reads as an artefact.
6. **"FIG. 0x —" captions on everything,** including the eyebrow. Applied to non-figures, the conceit feels affected rather than editorial.

**Not generic (keep):**
- the engine story told across the page
- the honest, specific copy
- the viewer preview with lettered callouts
- the field render computed from real physics
- the "Interpreted as…" and "not sure" specimens

---

## 4. Specific weaknesses (with evidence)

### Hero (§01)
- **No signature moment above the fold.** The concept is "Off the page", but the hero shows only a small 2D line drawing (≈260px). Nothing hints at depth or interactivity until you scroll.
- **The form dominates (843px tall)** and carries six lines of small grey helper text: formats, helper, recommendation, privacy, examples header and coverage note. It reads as a dense form card, the most SaaS-like element on the page.
- **The graph-paper grid** competes with the H1 and ends in hard edges (bottom of the hero at ~y 912; x = 598 beside the form).
- The specimen caption and the drawing are crowded into the bottom-left. The left column has no clear focal point below the lead.

### How it works (§02)
- The strip concept is strong, but **panels 02–03 render as noise.** The glyph field is sparse and random, and panel 03 is very low-contrast.
- In panel 01, the CYLINDER, PISTON and CRANKSHAFT tags sit on top of the drawing lines.

### Viewer (§03): strongest section
- The teacher note floats bottom-right in low-contrast grey, disconnected from anything.
- The legend strip (6 × small text) is correct but visually weak under a very strong product frame.

### Concepts (§04)
- **Collision:** field lines run through the `FIG. 04 — ELECTRIC DIPOLE` caption and the "+q / −q" labels.
- The concept card covers the lower-right of the field, where most lines terminate, so the render looks cropped rather than composed.
- Empty right half above the split: the heading block occupies 6 columns, and the other 6 are blank for ~330px.

### Limits & privacy (§05)
- The four-column principles row (see §3.2).
- **Dead zone:** the left column under the caption is empty for ~300px beside the specimen.
- The specimen is a full status-panel instance: heavy, and it repeats chrome already shown in the hero.

### Closing CTA (§06)
- **Collision:** the brand-curve line passes straight through the body line "Bring it here and explore it from every angle."
- Generic centred composition (see §3.3).

### System-wide
- **Uniform rhythm:** 128px top and bottom on every section, plus 64px heading-to-content. The desktop page is about 7,000px for six sections.
- **The H2 is the same size everywhere,** so no section feels more important than another.
- **Tags:** collapsed accordion items use outline tags, expanded ones use lime fill, and the concept card uses lime. The renderer tag means the same thing everywhere but looks different.

### Mobile
- The first screen (≈844px) shows header, eyebrow, H1, lead and notice. The form's mode switch is the first form element and appears only at the very bottom edge.
- The example chip row is cut off hard at the right with no affordance to scroll.
- "How it works" step blocks have 48px gaps but no rule or numbering on the left margin, so the step sequence is weaker than on desktop.

---

## 5. Prioritised improvements

**Effort:** S = under 1 call, M = 1–2 calls, L = 3+ calls. All are *targeted edits to existing frames* unless noted.

### P1: Fix defects and the biggest generic tells (recommended first)

| # | Improvement | How | Frames | Effort |
|---|---|---|---|---|
| 1 | **Fix the three collisions** | Concepts: clip the field render so lines avoid the caption (move the caption onto a solid strip), and nudge the charge labels. CTA: reroute the brand curve below the text block, or remove it. How it works panel 01: move the tags off the drawing onto leader lines. | Desktop, mobile | S |
| 2 | **Give the hero its signature moment** | Replace the small specimen with a **"specimen plate"**: the textbook line drawing on the left dissolving through a narrow glyph band into the 3D engine render on the right. That is the product in one image, above the fold. **Remove the graph-paper texture** from behind the H1 and keep it only inside the plate. | Desktop hero, mobile hero (compact plate under the lead) | M |
| 3 | **Break the repeated section openings** | Turn the rails into a ruled margin with **section numbers** (`§01`–`§05`) in the left margin. Vary each opening: Viewer keeps its heading. **Concepts** moves its heading into the left column above the accordion (no dead right half). **Limits** becomes one large pull-statement across 10 columns. Varies the H2 sizes. | Desktop, mobile (numbers inline) | M |

### P2: Raise the art direction

| # | Improvement | How | Frames | Effort |
|---|---|---|---|---|
| 4 | **Replace the 4-column principles row with an annotated specimen** | Show three real UI fragments the student will meet: the "Illustrative model" notice, the "not sure" message and the privacy line. Use the principles as lettered callouts on leader lines (the same language as the viewer section). Removes the feature-grid cliché and the dead zone. | Desktop §05, mobile §05 | M |
| 5 | **Make the closing CTA functional and specific** | Left-aligned: the question H2 on the left, and on the right a **compact dropzone** (drop or browse) plus three example chips. It's a real starting point, not a slogan with two buttons. Drop the decorative curve. | Desktop §06, mobile §06 | M |
| 6 | **Calm the mono uppercase** | Header nav links become Geist 14 sentence case; eyebrows become `§02  How it works` (mono number + sans label); "FIG." is kept only on actual figures. Mono stays for captions, tags, buttons, data and callouts. | Global (text styles + header component) | S–M |
| 7 | **Tighten the vertical rhythm** | Section padding drops from 128 to 96 where the heading is compact, and heading-to-content from 64 to 48. Target: about 600–800px shorter, with no loss of air. | Desktop | S |
| 8 | **Slim the hero form** | Merge the helper and format lines into the dropzone. Move the coverage note next to the examples header. Reduce the dropzone height from 232 to 184. Target: form height around 720. | Composer component (all states inherit) | S |

### P3: Polish

| # | Improvement | How | Effort |
|---|---|---|---|
| 9 | **Higher-fidelity glyph panels** (How it works 02–03) | Denser, regular sampling. Panel 02 shows a clear left-to-right dissolve; panel 03 shows the settled grid at higher contrast. | S |
| 10 | **One renderer-tag style** | Lime fill = renderer (2D/3D) everywhere; outline = status (PROTOTYPE). | S |
| 11 | **Mobile refinements** | Shorter hero lead so the mode switch sits within the first screen. Right-edge peek and fade on the chip row. A numbered rail on the "How it works" steps. | S–M |
| 12 | **Viewer section detail** | Move the teacher note under the lead, and strengthen the legend: larger text, callout letter aligned to the frame. | S |

---

## 6. What I would not change
- The colour system, including the revised green/grey gases, and the paper→depth switch.
- The viewer preview, the 3D engine and the computed field render.
- The copy's honesty and specificity, the prototype messaging and PRD coverage.

## 6a. Implemented for comparison: P1-2 (2026-11-28)

**Page:** `Homepage — P1-2 Hero study` (`52:38137`). It holds copies of the desktop (`52:38138`) and mobile (`52:38527`) homepages plus a notes frame (`53:21373`). **The originals on the Homepage page are untouched.**

**What changed in the copies:**
- **Hero figure:** replaced by a three-zone **specimen plate**. Desktop plate `53:14382` (526 × 250); mobile plate `53:16693` (350 × 176). The zones show the same engine three ways:
  - **01 As printed:** the line drawing on graph paper
  - **02 Read:** the engine silhouette sampled into glyphs over 10 flat steps from paper to dark
  - **03 Interactive · 3D:** the 3D render on the grid floor
- **Hero background:** the graph-paper texture behind the headline is removed.
- **Caption:** "FIG. 01 — ONE DIAGRAM, OFF THE PAGE".

**Iteration:** the first attempt clipped a single engine into halves around the glyph band, which hid the piston and read as fragments. It was replaced by three complete engines, one per zone.

**Trade-off:** on mobile, the plate sits between the lead and the form, pushing the form about 170px lower. The alternative is to put the plate after the form.

## 6b. Implemented for comparison: P2-4 and P2-5 (2026-11-28)

These changes are on the same study page and the same copies. The originals are untouched.

**P2-4: Limits & privacy**

| | Change |
|---|---|
| Desktop | The four-column row and the specimen row are replaced by **"Annotated specimen"**: a 540-wide board in the centre (the rail-to-rail grid's columns 4–9) holding four real fragments. Callouts A–D (letter marker + Principle component) sit in the side columns, with 72px leader lines and dots at the board edge. |
| Fragments | A: viewer limitations notice (on dark). B: the "not sure" message with Add context / Supported topics. C: the viewer Source Block, "Interpreted as… (template v1)". D: the form's privacy line. |
| Copy | All principle copy is unchanged. |
| Mobile | Stacked principle → fragment pairs, separated by hairlines. |

**P2-5: Closing CTA**

| | Change |
|---|---|
| Removed | The centred slogan, the two buttons and the decorative curve (which also fixes the curve-through-text collision). |
| Desktop | Heading and lead on the left. On the right: the Dropzone (Empty) at 636 × 196, the three example chips and the privacy line. The copy says the file hands off to the form at the top. |
| Mobile | The touch Dropzone, a scrolling chip row and the privacy line. |

**Section heights:** desktop Limits grew from 1110 to 1258 and the CTA shrank from 609 to 585. Mobile Limits went from 1620 to 1709 and the CTA from 403 to 703.

## 6c. Implemented for comparison: P2-6 (2026-11-28)

These changes are on the same study page and the same copies. The originals are untouched. **No fonts or text styles were changed.** Only how the existing styles are used.

| Change | Detail |
|---|---|
| Header nav links | Mono caps → `ui/label` (Geist Medium 14, sentence case). These are instance overrides on the copies; the Header component is unchanged. |
| Mobile "MENU" | Becomes "Menu". |
| Footer column headings | "PRODUCT" and "ABOUT" become "Product" and "About" (`ui/label`, `on-depth/primary`). |
| Section labels | Numbered: §01 From the page to the model, §02 How it works, §03 The viewer, §04 Supported concepts, §05 Limits & privacy, §06 Start with your own. Each has a Geist Mono 12 number in muted and a Geist Medium 14 label in secondary. |
| "FIG." | Used only on real figures. "FIG. 00 — STEM DIAGRAM → …" (not a figure) is replaced by §01. |

**Mono caps kept for:** figure captions, tags, buttons, data readouts, callout labels and step indices. That's 121 such text layers on the desktop copy and 95 on mobile.

**If adopted on the site:** make it a component-level change to Header and Footer, and add a `label/section` text style, rather than per-instance overrides.

## 6d. Adopted into the main homepage (2026-11-28)

Applied to `Homepage / Desktop 1440` (`14:2`), `Homepage / Mobile 390` (`17:1468`) and `Status — Ready` (`49:33178`):
- **P1-2, partially:** the graph-paper texture behind the hero is removed. **The specimen plate was not adopted.** The user felt the hero was too noisy, so the original small cross-section figure (FIG. 01) stays.
- **P2-4: adopted.** The Annotated specimen replaces Principles + Specimen row on desktop and on Ready. On mobile, the stacked principle → fragment pairs replace the old principles and specimen.
- **P2-5: not adopted.** The user prefers the original centred CTA, so it is unchanged, including its brand curve. P1-1's curve/text collision therefore remains open.
- **P2-6: adopted.**
  - Section labels §01–§05 are applied to each frame. The original CTA has no label, so there is no §06.
  - At component level, the Header nav links (desktop, both surfaces) are now `ui/label`, "MENU" is now "Menu", and the Footer headings read "Product" and "About" (`ui/label`, `on-depth/primary`). This flows to every instance.
  - No `label/section` text style was created: the label mixes a mono number with a sans label, so it can't be a single style. The labels are cloned text nodes with range styling.

The study page `52:38137` is kept for reference.

## 7. Decisions needed
- **P1-2 (hero specimen plate)** changes an approved element (the hero figure), so it needs your explicit OK.
- **P2-4 and P2-5** restructure two sections. They need approval as a direction; I would keep all existing content.
- **P2-6** adjusts the approved type usage (not the fonts), so it needs a quick OK.
