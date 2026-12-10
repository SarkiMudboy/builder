## Design Inspiration

## Website 1
URL: https://www.arrakis.tech/

What I like:
- **Typography.** Three typefaces, each with a clear job:
  - Headlines: terraneSerif in Light (300), 48–56px, tight letter-spacing (about -3%), line-height about 1.0. Calm, editorial and premium.
  - Body: terraneSans in Light (300) at 18px, which keeps the page light and airy.
  - Labels: pxGrotesk (monospaced), uppercase, used for numbering and tags like [01] or "01 · SOURCE SYSTEMS". Gives a technical, data-readout feel.
  - Headlines reveal letter by letter, each letter fading from grey to solid.
- **ASCII animation** ("For a system that forges industrial AI winners"). A <canvas> particle field made of monospaced characters (#, 0, 1, +, dots) that drift and loop into a shape, set on a cream background. The section stays pinned while you scroll through three chapters, with a [01] [02] [03] progress bar.
- **"We build to expand what your operations can do."** A dark section with a soft, blurred orange glow. It shows three pillars, each with a [01]/[02]/[03] label, a short line of text and a small animated line-art icon (thin white strokes, very subtle):
  - Concentric circles that slowly pulse, like a radar or ripple.
  - A layered triangle whose highlighted band moves up and down between layers.
  - A hexagon that wobbles and rotates, then multiplies into a honeycomb grid before resolving back to one shape.
- **"The harness factory that makes your operations AI-executable."** The whole look of this section:
  - A rounded dark-navy panel set into the cream page, with a glowing blue horizon curve (like the edge of a planet) behind it and fine grain/noise on top.
  - A bento grid of six frosted-glass cards with dashed borders. Each card has a mono label ("01 · SOURCE SYSTEMS"), a small line-art illustration and a short headline.
  - On hover the border turns solid white and a one-line description appears below the headline.
  - The card illustrations are thin, subtle, slowly animated line drawings: wireframe UI panels, connector lines feeding a node, a stack of isometric dotted layers, overlapping orbit ellipses, a stack of cards, and a padlock.

What I want to borrow (for my static image → interactive 2D/3D animation product):
- **Font system.** A light serif for headlines, a light sans for body text, and a mono for bracketed labels and numbering, plus the letter-by-letter headline reveal.
- **ASCII animation, as the "transformation" moment.** A canvas where a static diagram (e.g. a cell, a heart, a circuit) breaks into ASCII characters and reassembles as a moving or rotating version of itself. Use it in the hero or in a pinned "how it works" scroll: [01] Scan → [02] Understand → [03] Animate.
- **Three-pillar section with animated line-art icons**, adapted to my product:
  - [01] "Any diagram, brought to life": ripple/scan circles, like a camera locking onto a page.
  - [02] "From 2D to 3D": layered planes stacking up into depth.
  - [03] "Learn by touching it": a shape that rotates and multiplies, showing interactivity.
- **Bento section in the harness-factory style** (dark rounded panel, horizon glow, frosted dashed-border cards, mono labels, hover reveal), used to explain the pipeline:
  - 01 · SCAN: snap a textbook page or upload an image (illustration: a wireframe page with a scan line).
  - 02 · RECOGNISE: AI identifies the parts and labels in the diagram (illustration: lines connecting labels to a node).
  - 03 · ANIMATE IN 2D: the diagram moves step by step (illustration: layered planes in motion).
  - 04 · BUILD IN 3D / AR: a rotatable model you can place in the room (illustration: orbiting ellipses around a form).
  - 05 · TEMPLATES: ready-made starting points by subject (illustration: a stack of cards).
  - 06 · COMMUNITY LIBRARY: share and remix models (illustration: a grid or nodes).
- **Illustration style:** thin white line art, monochrome, low contrast, slow subtle motion. My own drawings in this style, not copies of Arrakis's.

## Website 2
URL: https://www.griffin.com/

What I like:
- **Spacing.** Lots of room around everything, with a calm rhythm. Sections don't rely on padding or background colour changes to separate them. Full-width hairlines do that job, so every section breathes but stays clearly separate.
- **Faint divider lines.** 1px solid lines in a warm dark grey (#363533) on a near-black background (#0C0C0B). They run edge to edge between sections, down the middle of split layouts, and between list items. They work like a quiet architectural grid you feel more than see.
- **"Designed to help you build" section.**
  - Split layout. On the left, an accordion list of use cases (Payment platforms, Wealth and savings apps, Lending…) separated by hairlines. Inactive items sit in muted grey; the active one expands to show a short paragraph, three icon + feature lines and a small outlined "LEARN MORE" pill.
  - On the right, a full-bleed moody photo (dark clouds lit orange at sunset) with a product card floating on top. The card changes to match the selected item.
- **The display card.**
  - Near-black (#0C0C0B), 12px rounded corners, a thin 0.8px border (#363533), 24px padding, no shadow. Very flat and precise.
  - Header in a mono font, uppercase ("HOUSE DEPOSIT / CUSTOMER #2801"), with a small green status tag on the right ("SAVINGS").
  - One big headline number in mono, a thin progress bar with a cream fill, and small supporting stats beneath.
  - A 2×2 grid of mini label/value tiles, each with an even fainter border (white at 8% opacity) and 12px radius.
  - A "Recent activity" list in which green marks positive values.
  - Overall it feels like a real product screen: technical, premium and quiet.
- **Colour.** Near-black background, white headings, warm grey body text (#D4CFC6), cream buttons (#E6E1D9) with dark text, and a single small green accent. Warm, not cold, black.
- **Type** (for reference): Cambon Light serif for headlines (tight -2px tracking); Söhne for body text; Söhne Mono for labels, buttons and nav, uppercase with slight letter-spacing.

What I want to borrow (for my static image → interactive 2D/3D animation product):
- **Hairline layout system.** Full-width 1px warm-grey dividers between sections and list items, generous spacing, and no heavy backgrounds or shadows.
- **The "Designed to help you build" pattern**, adapted as a "Built for every subject" section:
  - Left: an accordion of subjects (Biology, Chemistry, Physics, Geography, Engineering) separated by hairlines. The active subject expands with a one-line description and three feature lines.
  - Right: an atmospheric background image with a floating card that changes to match the selected subject.
- **The display card, restyled as a "scan result" card.**
  - Header: "HUMAN HEART · BIOLOGY CH. 4" with a status tag ("3D READY" in the green accent).
  - The headline element is a small preview of the animated model, or a big mono stat like "14 parts detected".
  - Progress bar: "Generating 3D model… 72%".
  - 2×2 tiles: Labels found / Format (2D · 3D · AR) / Subject / Level.
  - "Recent activity" list: "Scanned page 112", "Added to library", "Remixed by 3 students".
- **Colour approach.** Warm near-black, warm greys, cream buttons, and one accent colour used sparingly for status.
- **Pill buttons** in mono uppercase: solid cream for the primary button, thin outline for the secondary.

## Website 3
URL: https://rerun.io/viewer

What I like:
- **The whole app shell.** A dark, focused, tool-like workspace. Near-black background, slightly lighter panels, very thin dividers, small neat sans-serif type. It feels like a professional creative tool (Figma, Blender, VS Code), not a website. It's built as one app (Rust/WebAssembly on a single canvas), so it feels fast and native.
- **Layout.**
  - Top bar: logo, back/forward arrows, a central command search ("Search commands or ask agent…  Ctrl+K"), and small icons on the right for notifications and toggling panels.
  - Left sidebar, "SOURCES": the list of loaded items with a + to add more and a short hint ("Click + to add a recording, or drag and drop a file"). The selected item is a bright blue pill.
  - Main area: a welcome page with a big, plain headline, a row of four short "how it works" columns (icon, title, two-line description, small "Read docs" button), then a grid of examples.
- **Preview cards (the example grid).**
  - Three columns of large cards with rounded corners and a thin border on a dark surface.
  - The top roughly two-thirds is a live-looking render of the 3D/2D content (robot arm, scanned room, MRI head, DNA helix, graphs). Previews sit on black, often on a faint perspective grid floor, so the content glows and pops.
  - Below: the title, a row of small tag chips with tiny icons (3D · Animation · Mesh · 2D · Object detection), then metadata (Source link, file size).
  - Clicking a card opens it straight into the viewer.
- **The viewer itself (after opening a card).**
  - Left panel: a tree of sources plus a "Blueprint" of the views on screen.
  - Centre: the 3D viewport (orbit/zoom, grid floor, colourful model) next to a description panel with a title and short explanatory text. Each panel header has small help, visibility and maximise icons.
  - Right panel, "SELECTION": properties of the selected thing as a clean key/value list.
  - Bottom: a timeline with play/step controls, playback speed, a time readout, and expandable "Streams" rows on a scrubbable track.
- **Colour.** Almost monochrome: black and dark greys, white and grey text, and one saturated blue accent for selection and active state. The only real colour comes from the 3D content itself.

What I want to borrow (for the functional part of my app, after users leave the landing page):
- **App shell.** Dark workspace with a top command bar ("Search or ask AI… ⌘K"), a collapsible left sidebar, thin dividers, and one blue accent for selection and active states.
- **Library / home screen as a card grid.**
  - Each card: a large dark preview showing the animated 2D diagram or 3D model on a black background with a faint grid floor, auto-rotating or looping on hover.
  - Below: title ("Human Heart"), tag chips (Biology · 3D · AR-ready · Animated), and small metadata (source textbook/page, created date, size).
  - Use the same card style for "My scans", "Templates" and "Community library".
- **Empty / welcome state.** A big plain headline plus four "how it works" columns: Scan a diagram → AI understands it → Explore in 2D/3D → Share or remix.
- **Model viewer screen.**
  - Centre: the interactive 3D/2D viewport with grid floor and orbit controls.
  - Side panel: a description/explanation of the diagram (what each part is and does).
  - Left: a parts tree (e.g. Heart → Atria, Ventricles, Valves); selecting a part highlights it in the model.
  - Right: a "Selection" panel with the selected part's details as a key/value list.
  - Bottom: a timeline with play/step/speed to scrub through the animation (e.g. one heartbeat, the stages of mitosis).
- **Restraint.** Keep the UI almost colourless so the models are the colourful thing on screen.
