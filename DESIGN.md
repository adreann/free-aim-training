---
name: Free Aim Training
description: A browser aim-training warm-up dressed as a tactical shooter's play menu at golden hour.
colors:
  night: "#15100c"
  panel: "#201a15"
  panel-raised: "#2a221b"
  panel-glass: "rgba(30, 23, 18, 0.74)"
  plaster: "#f3e9da"
  sand: "#b8a58c"
  dust: "#8a7a66"
  amber: "#f2a23a"
  amber-hot: "#ffb757"
  amber-ink: "#1d1206"
  olive: "#a3b06f"
  rust: "#e0694a"
  rust-text: "#f39a80"
  target-ember: "#ff8a3d"
  line: "rgba(240, 214, 170, 0.13)"
  line-strong: "rgba(240, 214, 170, 0.26)"
typography:
  display:
    fontFamily: "Saira Condensed, Bahnschrift Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(64px, 8vw, 116px)"
    fontWeight: 800
    lineHeight: 0.82
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Saira Condensed, Bahnschrift Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(48px, 6vw, 84px)"
    fontWeight: 800
    lineHeight: 0.9
  title:
    fontFamily: "Saira Condensed, Bahnschrift Condensed, Arial Narrow, sans-serif"
    fontSize: "22px"
    fontWeight: 700
  numeral:
    fontFamily: "Saira Condensed, Bahnschrift Condensed, Arial Narrow, sans-serif"
    fontSize: "40px"
    fontWeight: 800
    lineHeight: 1
    fontFeature: "tnum"
  button:
    fontFamily: "Saira Condensed, Bahnschrift Condensed, Arial Narrow, sans-serif"
    fontSize: "17px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.04em"
  body:
    fontFamily: "Saira, Segoe UI, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "Saira, Segoe UI, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 400
rounded:
  none: "0px"
spacing:
  hairline: "2px"
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  gutter: "clamp(16px, 3vw, 40px)"
components:
  button-play:
    backgroundColor: "{colors.amber}"
    textColor: "{colors.amber-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: "20px 30px"
  button-play-hover:
    backgroundColor: "{colors.amber-hot}"
  button-primary:
    backgroundColor: "{colors.amber}"
    textColor: "{colors.amber-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: "12px 22px"
  button-primary-hover:
    backgroundColor: "{colors.amber-hot}"
  button-secondary:
    backgroundColor: "{colors.plaster}"
    textColor: "{colors.amber-ink}"
    typography: "{typography.button}"
    padding: "12px 22px"
  button-ghost:
    backgroundColor: "{colors.panel-raised}"
    textColor: "{colors.plaster}"
    typography: "{typography.button}"
    padding: "12px 22px"
  button-danger:
    textColor: "{colors.rust-text}"
    typography: "{typography.button}"
    padding: "12px 22px"
  pill-segment:
    textColor: "{colors.sand}"
    padding: "8px 14px"
  pill-segment-active:
    backgroundColor: "{colors.plaster}"
    textColor: "{colors.amber-ink}"
  pill-track:
    backgroundColor: "{colors.night}"
    padding: "3px"
  drill-row:
    textColor: "{colors.plaster}"
    padding: "9px 10px"
  drill-row-active:
    textColor: "{colors.amber}"
  panel:
    backgroundColor: "{colors.panel-glass}"
    textColor: "{colors.plaster}"
    padding: "22px 24px"
  modal-card:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.plaster}"
    padding: "30px 32px"
  text-input:
    backgroundColor: "{colors.night}"
    textColor: "{colors.plaster}"
    rounded: "{rounded.none}"
    padding: "10px 14px"
    width: "210px"
  nav-tab:
    textColor: "{colors.sand}"
    typography: "{typography.button}"
    height: "64px"
    padding: "0 16px"
  nav-tab-active:
    textColor: "{colors.plaster}"
---

# Design System: Free Aim Training

## Overview

**Creative North Star: "The Golden-Hour Play Menu"**

The app is a tactical shooter's play menu caught at golden hour: dark warm graphite panels float, slightly glassy, over a blurred sunlit desert of sandstone walls, an arch and a tower, and a low sun haze. The player picks a drill, checks their rank and best, sets length and difficulty, and presses one big amber Play. It reads as the lobby you sit in before a match, calm and ready, not the neon-on-near-black esports dashboard it refuses to be.

The world is genre vernacular only. Chamfered corners, condensed caps, stacked rank chevrons and a dominant Play button are the shared language of tactical-shooter menus; nothing here copies Counter-Strike 2's UI, logos, typefaces or map art, and nothing ever should. The desert backdrop is an original, hand-drawn SVG silhouette, blurred on purpose so it is atmosphere rather than a place.

Density is moderate and purposeful: one big selected-drill stage on the left, a narrow column of drill rows and the player's record on the right. Warmth is the binding brand constraint (warm ambient colours, pinned by the user); every neutral leans toward brown, and every light leans toward sun.

**Key Characteristics:**
- Warm graphite glass panels over a blurred golden-hour desert backdrop.
- Chamfered (clipped) corners everywhere; no border radius in the interface.
- Saira Condensed for names, numbers, tabs and buttons; Saira for prose.
- Amber means "your selection, your action, your peak"; olive means good; rust means miss.
- Uppercase is a privilege of the menu's commands and names, never of prose.

## Colors

A warm low-sun palette: brown-black graphite, plaster and sand neutrals, one hot amber, and two earthy status colours.

### Primary
- **Golden Hour Amber** (`amber`): the selected drill row (icon well, name, chevron mark), the Play and primary buttons, the active tab underline, focus outlines, the checked toggle, the countdown number, the combo banner, the S grade and the score chart series. Its hover state is **Sun Flare** (`amber-hot`). Text on amber is always **Burnt Ink** (`amber-ink`).

### Secondary
- **Dry Olive** (`olive`): good results and the accuracy series in Stats; the filled pips of the Tonight block.

### Tertiary
- **Rust** (`rust`): misses, the urgent timer and danger. On dark panels danger text uses the lighter **Rust Text** (`rust-text`) for contrast (Exit in the HUD, the reset row, the danger button).
- **Target Ember** (`target-ember`): the default target colour on the game and preview canvases, hit particles and the reaction drill's "Click now" state. It belongs to the arena, not the menu chrome; players may swap it for one of the Settings swatches.

### Neutral
- **Night** (`night`): the page base, the game arena, recessed wells (pill tracks, drill icon wells, inputs, preview canvas, toggle track).
- **Graphite** (`panel`): opaque surfaces: the HUD bar and modal cards.
- **Raised Graphite** (`panel-raised`): raised controls such as icon buttons, the rank badge, ghost buttons, HUD buttons and the neutral grade pill.
- **Graphite Glass** (`panel-glass`): the lobby stage, drill column, Stats and Settings panels, always with a 16px backdrop blur so the sun bleeds through.
- **Plaster** (`plaster`): primary text and the secondary (inverse) button.
- **Sand** (`sand`): secondary text, labels and inactive tabs; passes AA on the panels.
- **Dust** (`dust`): placeholder text and tick marks only, never body text.
- **Hairline** (`line`) and **Strong Hairline** (`line-strong`): dividers between rows and sections, input and toggle strokes, table header rules.

### Named Rules
**The Amber Is Earned Rule.** Amber marks only what the player has chosen, the action they are about to take, focus, or a peak result (S grade, the score series). It is never decoration, never a background fill for a panel, never body text.

**The Warm Neutral Rule.** No neutral in the system is a cool or pure grey. Darks are brown-black, lights are plaster; a new neutral must sit on the same warm hue.

**The Arena Belongs to the Player Rule.** Target and crosshair colours on the canvas are player settings (target defaults to Target Ember, crosshair to a bright green); the menu palette does not constrain them, and they do not leak into the chrome.

## Typography

**Display Font:** Saira Condensed (with Bahnschrift Condensed, Arial Narrow)
**Body Font:** Saira (with Segoe UI, system-ui)

**Character:** A tall, squared condensed face gives the menu its tactical voice in drill names, scores and commands; its wide sibling Saira keeps descriptions and labels calm and readable. Same family, two widths, one voice.

### Hierarchy
- **Display** (800, clamp(64px, 8vw, 116px), 0.82, uppercase): the selected drill's name on the lobby stage only. Wipes in left to right (0.4s) when the selection changes.
- **Headline** (800, clamp(48px, 6vw, 84px), 0.9, sentence case): page titles in Stats and Settings. Modal titles use the same voice at 46px; the results score at clamp(88px, 14vw, 132px); the countdown at clamp(160px, 28vw, 300px).
- **Title** (700, 22px): panel headings. Drill-column heading 28px/800; Tonight heading 18px/700.
- **Numeral** (800, 40px, tabular figures): KPI values; the same face carries personal bests (44px on the stage, 20px in drill rows), the record (28px), result stats (32px) and the HUD (26px values, 44px timer). Every number on screen is condensed and tabular.
- **Button** (700, 17px, 0.04em, uppercase): buttons and tabs (tabs at 17px/0.05em). Play is 26px/0.05em.
- **Body** (400, 15px, 1.5): descriptions and settings copy; stage description 16px held to 46ch.
- **Label** (400, 13px, Sand): field labels, KPI labels, record terms, captions. Sentence case.

### Named Rules
**The Command Caps Rule.** Uppercase is reserved for the brand wordmark, tabs, buttons (including HUD buttons and the combo banner), drill names, the stage name and the rank name. Headings, labels, captions and prose stay in sentence case.

**The Tabular Rule.** Every score, time, percentage and count is set in Saira Condensed with tabular figures so values never jitter while they update.

## Layout

The lobby is a two-column play menu inside a 1360px max container with a fluid gutter (clamp(16px, 3vw, 40px)): a flexible selected-drill stage and a fixed 360px drill column (300px under 1100px), separated by a 16px gap. The stage stacks head (name, description, best), a live preview canvas that fills remaining height, and a bottom bar with Length and Difficulty pills and the Play button pushed to the bottom right. The column stacks drill rows (2px apart), then Tonight, then the record grid. The page fills the viewport below a 64px sticky header.

Stats and Settings use stacked glass panels with 16px gaps: a five-up KPI strip (three-up under 1100px, two-up on phones), two-up chart and settings grids that collapse to one column under 1100px, a three-up personal-best grid.

Responsive behavior: under 860px the drill column moves above the stage and becomes a horizontal, snap-scrolling strip of compact drill chips; Tonight and the record hide. Under 720px the header wraps with tabs on their own full-width row, the sound and profile chips hide (they live in Settings), Play spans full width, and setting rows stack. The game overlay is a full-viewport arena under a HUD bar; on phones a landscape prompt covers it.

Spacing is a loose 4px rhythm: 2px between stacked rows, 8 and 12px inside controls, 16px between panels, 22 to 28px panel padding.

## Elevation & Depth

Depth comes from glass and light, not cast shadows. Panels are translucent graphite with a 16px backdrop blur (saturate 1.1) over the blurred desert, and each carries a single 1px inset sun-catch along its top edge, as if lit by the low sun behind. The Play button has its own brighter top highlight. Opaque Graphite is used where content must not compete with the backdrop: the HUD and modals. Modals sit on an 84% night scrim. There are no drop shadows anywhere.

### Shadow Vocabulary
- **Sun-catch edge** (`box-shadow: inset 0 1px 0 rgba(255, 196, 120, 0.28)`): top edge of every glass panel (stage, drill column, panels, KPI strip, empty state).
- **Play highlight** (`box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.45)`): top edge of the Play button only.

### Named Rules
**The Lit From Behind Rule.** Surfaces are lifted by blur and a top-edge sun-catch, never by an outer shadow. A new surface either joins the glass family or is opaque Graphite.

## Shapes

The shape language is the chamfer: rectangles with the top-left and bottom-right corners clipped at 45 degrees, applied with a clip-path polygon. Panels clip at 12px, controls at 7px, small chips and pills at 5px, modals at 16px, the results grade badge at 14px; the Play button uses the panel-size 12px cut. Nothing in the interface has a border radius. Smaller marks echo the geometry: Tonight pips are parallelograms, the HUD mode dot is a right-pointing wedge, the rank emblem is stacked chevrons under a diamond. Because clip-path cuts outlines, focus rings on chamfered controls are inset (outline-offset -4px).

### Named Rules
**The Two Corners Rule.** Every interface container and control is chamfered top-left and bottom-right; the other two corners stay square. No rounded corners, no all-four-corner cuts.

## Components

### Buttons
Tactile and decisive: condensed caps, chamfered, flat fills.
- **Shape:** chamfered at 7px (12px on Play).
- **Play:** amber fill, Burnt Ink text, 26px caps, minimum 260px wide, bottom right of the stage; the single largest control on any screen. Its label names the drill ("Play Gridshot").
- **Primary:** amber fill, Burnt Ink text, 12px 22px padding. **Secondary:** Plaster fill. **Ghost:** Raised Graphite. **Danger:** a 16% rust wash with Rust Text. **Small:** 9px 14px, 15px.
- **Hover / Focus / Active:** fills brighten (amber to Sun Flare, Plaster to white, Raised Graphite to #352b22) over 0.15s; press nudges down 1px; focus is a 2px amber outline, inset on chamfered shapes.

### Segmented pills
- **Style:** a Night track with 3px padding holding 5px-chamfered segments in condensed 15px Sand with tabular figures.
- **State:** hover lifts text to Plaster on a faint white wash; the active segment inverts to a Plaster fill with Burnt Ink text (amber is kept for Play).

### Drill rows (signature)
- A 40px chamfered icon well in Night, the drill name in 20px condensed caps, its skill in 13px Sand, the personal best right-aligned in condensed figures, and a small amber chevron mark.
- **Active:** a 14% amber wash, the icon well turns amber with Burnt Ink glyph, the name turns amber, the chevron appears. Hover is a 4% white wash.
- Under 860px they become compact horizontal chips on glass.

### Rank badge (signature)
A Raised Graphite chamfered chip in the header: an emblem of four stacked chevrons under a diamond, beside the rank name in 16px condensed caps. Chevrons light up and take a tier colour as the rank rises (unranked shows them all at 16% in Sand; silver stone, gold brass, platinum olive, diamond plaster, master pale brass, grandmaster white-hot; each step lights more chevrons, and the count is the main tier signal). Tier colours stay warm, never take the reserved amber and never use rust, which means a miss. They are scoped to this emblem.

### Cards / Containers
- **Corner Style:** chamfered 12px (16px on modals).
- **Background:** Graphite Glass with backdrop blur; modals and HUD in opaque Graphite.
- **Shadow Strategy:** sun-catch inset edge only (see Elevation & Depth).
- **Border:** none; inner structure uses Hairline dividers.
- **Internal Padding:** 22px 24px (20px on phones); stage 26px 28px.

### Inputs / Fields
- **Style:** Night fill, 1px Strong Hairline stroke, square corners, 210px wide (full width on phones), Dust placeholder.
- **Focus:** the stroke turns amber; no glow.
- **Range sliders** use the native control tinted amber. **Toggles** are square: a Night track with a Sand knob that slides 22px and turns amber on an amber-washed track when on. **Swatches** are 28px chamfered chips, dimmed until hover; the selected one scales up with an inset graphite ring.

### Navigation
A 64px sticky header on a 70% night glass bar with a hairline bottom edge. Tabs are 17px condensed caps in Sand; hover lifts to Plaster; the active tab is Plaster with a 3px amber underline and an amber glow rising from below. The brand is an amber reticle mark plus the wordmark in 800 caps with "Training" in Sand.

### Grade badges and results
Grades are chamfered chips in condensed 800: S on amber, A on Plaster (both with Burnt Ink), B in Plaster on Raised Graphite, lower grades in Sand. The results card leads with a 16px Sand title line, a huge condensed score and a 96px grade badge, then a three-up grid of stats on hairline rules.

### Game HUD
An opaque Graphite bar above the Night arena: mode tag with an amber wedge, condensed tabular stat values over Sand labels, a 44px centred timer that turns rust in the final seconds, combo count with an amber multiplier, and chamfered HUD buttons (Exit in Rust Text). A combo banner drops in from the top in amber.

## Do's and Don'ts

### Do:
- **Do** keep amber for selection, the action, focus and peak results; give it Burnt Ink text whenever it is a fill.
- **Do** chamfer every new container and control top-left and bottom-right (12px panels, 7px controls, 5px chips).
- **Do** set every number in Saira Condensed with tabular figures.
- **Do** float new lobby surfaces as Graphite Glass with the 16px blur and the 1px sun-catch top edge.
- **Do** keep uppercase to the brand, tabs, buttons, drill names, the stage name and the rank name.
- **Do** honour reduced motion: animations and transitions collapse to near zero and the preview holds still.

### Don't:
- **Don't** use CS2's (or any shipping game's) logos, typefaces, map art or UI layouts; the tactical-shooter feel is genre vernacular only.
- **Don't** turn the chrome into neon on near-black or cool grey; every neutral stays warm.
- **Don't** add border radius or outer drop shadows to interface surfaces.
- **Don't** use amber as decoration, a panel fill or body text, and don't add a second accent hue to the chrome.
- **Don't** set prose, labels or headings in uppercase, and don't put a small caps label above a heading.
- **Don't** use Dust for readable text.
