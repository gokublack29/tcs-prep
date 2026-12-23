---
name: "TCS iON NQT Prep Pad"
description: "Tear-off countdown pad: white matte sheets on a grey desk, black ink, signal orange for today"
colors:
  paper: "#ffffff"
  desk: "#ddd9cf"
  ink: "#171512"
  ink-soft: "#454036"
  faint: "#6b6557"
  hair: "#ddd6c6"
  signal: "#c2410c"
  signal-bright: "#e4572e"
  signal-wash: "#fdf0e7"
  quant: "#1d4ed8"
  quant-wash: "#eef3ff"
  verbal: "#6b21a8"
  verbal-wash: "#f5eefc"
  coding: "#136f37"
  coding-wash: "#ecf6ee"
  reason: "#9a3412"
  reason-wash: "#fdf0e7"
  hover-wash: "#faf7f0"
  selection: "#ffd9c9"
  perf-line: "#cfc8b6"
typography:
  display:
    fontFamily: "\"Libre Franklin\", system-ui, -apple-system, \"Segoe UI\", sans-serif"
    fontSize: "clamp(3.4rem, 9vw, 6rem)"
    fontWeight: 900
    lineHeight: 0.96
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "\"Libre Franklin\", system-ui, -apple-system, \"Segoe UI\", sans-serif"
    fontSize: "34px"
    fontWeight: 900
    letterSpacing: "-0.025em"
  title:
    fontFamily: "\"Libre Franklin\", system-ui, -apple-system, \"Segoe UI\", sans-serif"
    fontSize: "26px"
    fontWeight: 800
    letterSpacing: "-0.015em"
  body:
    fontFamily: "\"Libre Franklin\", system-ui, -apple-system, \"Segoe UI\", sans-serif"
    fontSize: "17px"
    lineHeight: 1.55
  label:
    fontFamily: "\"Libre Franklin\", system-ui, -apple-system, \"Segoe UI\", sans-serif"
    fontSize: "15px"
    fontWeight: 700
    letterSpacing: "0.06em"
rounded:
  sheet: "6px"
  panel: "14px"
  stamp: "4px"
  checkbox: "7px"
  pill: "999px"
  today: "10px"
  focus: "4px"
spacing:
  page: "28px 18px 64px"
  sheet: "34px 44px 40px"
  stack: "26px"
  hero-gap: "40px"
  task: "15px 10px"
  panel: "22px 24px"
  rail-row: "11px 18px"
components:
  button-primary:
    backgroundColor: "{colors.signal}"
    textColor: "#ffffff"
    rounded: "{rounded.pill}"
    padding: "9px 16px"
  button-primary-hover:
    backgroundColor: "{colors.ink}"
    textColor: "#ffffff"
    rounded: "{rounded.pill}"
    padding: "9px 16px"
  button-secondary:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "9px 16px"
  button-secondary-hover:
    backgroundColor: "{colors.ink}"
    textColor: "#ffffff"
    rounded: "{rounded.pill}"
    padding: "9px 16px"
  nav-pill:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "8px 13px"
  nav-pill-hover:
    backgroundColor: "{colors.ink}"
    textColor: "#ffffff"
    rounded: "{rounded.pill}"
    padding: "8px 13px"
  chip-free:
    backgroundColor: "{colors.coding-wash}"
    textColor: "{colors.coding}"
    rounded: "{rounded.pill}"
    padding: "6px 11px"
  chip-official:
    backgroundColor: "{colors.quant-wash}"
    textColor: "{colors.quant}"
    rounded: "{rounded.pill}"
    padding: "6px 11px"
  card-sheet:
    backgroundColor: "{colors.paper}"
    rounded: "{rounded.sheet}"
    padding: "34px 44px 40px"
  card-panel:
    backgroundColor: "{colors.paper}"
    rounded: "{rounded.panel}"
  stamp:
    backgroundColor: "{colors.signal-wash}"
    textColor: "{colors.signal}"
    rounded: "{rounded.stamp}"
    padding: "9px 15px"
  stamp-done:
    backgroundColor: "{colors.coding-wash}"
    textColor: "{colors.coding}"
    rounded: "{rounded.stamp}"
    padding: "9px 15px"
  task-checkbox:
    backgroundColor: "#ffffff"
    textColor: "{colors.ink}"
    rounded: "{rounded.checkbox}"
    size: "28px"
---

# Design System: TCS iON NQT Prep Pad

## Overview

**Creative North Star: "The Tear-Off Countdown Pad"**

White matte sheets sit on a grey desk.
Each sheet is one section of an eight-day exam countdown, and only today's sheet is live.
Black ink does most of the work.
Signal orange marks today and the exam, and subject colours stay fixed to their subjects.
The page reads as printed stationery because the sheets carry perforated edges, hairline seams, heavy ink rules, and tabular numerals.
A rotated stamp states the days left and turns green when today's blocks are done.

**Key Characteristics:**
- White paper sheets (6px radius) stacked on a warm grey desk ground (#ddd9cf).
- Black ink text and 2px to 3px ink borders carry structure inside each sheet.
- Signal orange (#c2410c) is reserved for today, the exam, and the days-left stamp.
- Subject colours are fixed: blue for quantitative, purple for verbal, rust for reasoning, green for coding and done states.
- Tabular numerals keep dates, counts, and table figures aligned.

## Colors

The palette is warm paper and ink with one signal accent and four fixed subject colours.

### Primary
- **Signal Orange** (#c2410c): Today's date, the exam row, the days-left stamp, and the primary action link.
- **Signal Bright** (#e4572e): Focus outlines, resource-link underlines, and the today/exam entry in the subject legend.
- **Quant Blue** (#1d4ed8): Numerical subject markers, inline links, and the official-resource tag.
- **Verbal Purple** (#6b21a8): Verbal subject markers in the topics panel and legend.
- **Reason Rust** (#9a3412): Reasoning subject markers in the topics panel and legend.
- **Coding Green** (#136f37): Coding subject markers, free-resource tags, checked task boxes, done progress, and the completed stamp.

### Neutral
- **Paper White** (#ffffff): Sheet backgrounds and the task checkbox face.
- **Desk Grey** (#ddd9cf): The page ground behind the sheets and the colour punched through the perforated edge.
- **Ink** (#171512): Body text, heavy rules, panel borders, and the date-rail header band.
- **Soft Ink** (#454036): Secondary body text, ledes, and subject descriptions.
- **Faint Ink** (#6b6557): Meta lines, task help text, footnotes, and skip items.
- **Hairline** (#ddd6c6): Row separators inside sheets, panels, tables, and the date rail.
- **Hover Wash** (#faf7f0): Hover ground for task rows and date-rail rows, plus the free column of the paid-versus-free panel and the rail footer.
- **Selection Wash** (#ffd9c9): Text selection ground.
- **Perf Line** (#cfc8b6): The dashed tear line under the perforated hero edge.

### Named Rules
**The Signal Rule.** Signal orange marks today and the exam only.
**The Subject Rule.** Each subject keeps its own colour wherever subjects are labelled.
**The Wash Rule.** Pale washes (#fdf0e7, #eef3ff, #f5eefc, #ecf6ee) carry state and subject tints behind ink text.
The reason wash and the signal wash share the same value (#fdf0e7) in the built CSS.

## Typography

**Display Font:** Libre Franklin (with system-ui, -apple-system, "Segoe UI", sans-serif)
**Body Font:** Libre Franklin (with system-ui, -apple-system, "Segoe UI", sans-serif)
**Label/Mono Font:** None.

Libre Franklin loads as a local variable font registered at weight 100 900, in latin and latin-ext subsets from assets/fonts/.
One family carries the whole page.
Weight and tight tracking separate display text from body text.
Large numerals use tabular figures so dates and counts hold their width.

### Hierarchy
- **Display** (900, clamp(3.4rem, 9vw, 6rem), 0.96): The hero date numeral.
- **Headline** (900, 34px, -0.025em tracking): Section headings on each sheet.
- **Title** (800, 26px, -0.015em tracking): Today's task heading.
- **Body** (17px, 1.55): Default text size and leading for the page.
- **Label** (700, 15px, 0.06em tracking): Today meta lines and other tracked meta text set in capitals by their text content.

### Named Rules
**The Tabular Rule.** Dates, day counts, table figures, and exam numbers use tabular numerals.

## Layout

Sheets are centred at a maximum width of 1120px with a 26px gap between them.
The page ground adds 28px top and 18px side padding on desktop, rising to 64px at the bottom after the last sheet.
Sheet padding is 34px top, 44px sides, and 40px bottom on desktop.
The hero grid places the date and today's tasks in a flexible column beside a fixed 308px date rail, with a 40px gap.
Sections stack as full sheets below the hero.
At 900px and below, the hero grid and the paid-versus-free panel collapse to one column and the topics panel drops from four columns to two.
At 640px and below, sheet padding falls to 22px 20px 26px, the topics panel becomes one column, resource rows stack, and body text falls to 16px.
The pattern table scrolls sideways inside its sheet on small screens instead of squeezing its columns.

## Elevation & Depth

Depth comes from paper on a desk.
Each sheet lifts off the grey ground with one soft shadow.
Inside a sheet, depth stays flat and is drawn with ink borders, hairlines, and pale washes.
The date rail's today row adds an inset signal ring in place of a shadow.

### Shadow Vocabulary
- **Sheet Lift** (`box-shadow: 0 22px 55px rgba(23,21,18,.20),0 3px 10px rgba(23,21,18,.12)`): The offset shadow under each white sheet on the desk ground.
- **Today Ring** (`box-shadow: inset 0 0 0 3px var(--signal)`): The inner ring marking today's row in the date rail.

### Named Rules
**The Paper-on-Desk Rule.** Paper lifts off the desk with the sheet shadow, and nothing inside a sheet casts a drop shadow.

## Shapes

Sheets use a small 6px radius.
Panels bordered in 2px ink use a larger 14px radius.
Pills use a full 999px radius.
Task checkboxes use a 7px radius, the stamp uses 4px, and today's day sheet uses 10px.
Borders do the structural work: 3px ink rules under the top bar and section tables, 2px ink borders on panels, tags, and pills, and 1px hairlines between rows.
The hero sheet opens with a perforated edge made of desk-coloured dots over a 2px dashed tear line (#cfc8b6).
Exam-day numbers sit in plain 34px circles with 2px ink borders.

## Components

### Buttons
- **Shape:** Full pill (999px radius).
- **Primary:** Signal orange ground with white text and 9px 16px padding.
- **Hover / Focus:** The primary button turns ink on hover.
- **Secondary:** White ground, 2px ink border, ink text, and an ink ground with white text on hover.
- **Focus:** A 3px signal-bright outline at a 3px offset, with a 4px radius.

### Chips
- **Style:** 13px, weight 800, 0.1em tracking, 6px 11px padding, full pill radius, and a 2px coloured border.
- **Free:** Green text and border (#136f37) on a green wash (#ecf6ee).
- **Official:** Blue text and border (#1d4ed8) on a blue wash (#eef3ff).

### Cards / Containers
- **Corner Style:** Sheets at 6px radius and bordered panels at 14px radius.
- **Background:** Paper white (#ffffff) on the desk ground (#ddd9cf).
- **Shadow Strategy:** The sheet shadow from the Elevation & Depth section.
- **Border:** Panels carry a 2px ink border, and columns inside panels split on 1px hairlines.
- **Internal Padding:** 34px 44px 40px on sheets and 22px 24px inside the paid-versus-free panel.

### Inputs / Fields
- **Task checkbox:** A 28px square with a 3px ink border, 7px radius, and a white face.
- **Checked:** Green ground (#136f37) with a white tick drawn as an inline SVG check.
- **Focus:** A 3px signal-bright outline at a 2px offset.

### Navigation
- **Style:** Pill links with 2px ink borders, 8px 13px padding, weight 700, and 15px text.
- **Hover:** Ink ground with white text.
- **Mobile:** At 640px and below the links shrink to 13.5px text with 6px 10px padding and stay on one line each.

### Date Stamp
The days-left stamp is a rotated (-2deg) bordered label in signal orange on a signal wash.
It carries 3px borders, a 4px radius, and 9px 15px padding.
When today's tasks are complete, the stamp switches to green on a green wash.
A short scale-in slam animation marks the moment the last task is ticked.
The stamp rotation and animation stop under reduced-motion settings.

### Date Rail
The date rail lists 17 to 25 December in a 2px ink panel with 14px radius.
Its header is an ink band with white tracked capitals.
Rows show the date numeral in weight 800 with the day label and tick progress at right.
Today's row takes a signal wash with an inset signal ring, and the exam row labels its progress in signal orange.

### Task Row
Task rows are full-width labels with a checkbox, a 15px gap, and a hairline rule underneath.
Hover takes the hover wash (#faf7f0).
Checked task text fades to faint ink.
Help text under each task sits at 14.5px in faint ink.

### Topics Panel
The topics panel splits four subjects across bordered columns.
Each subject heading carries a 12px colour square in its subject colour.
Skip items drop to faint ink to mark what to leave for later.

## Do's and Don'ts

### Do:
- **Do** reserve signal orange (#c2410c) for today, the exam, and the days-left stamp.
- **Do** set dates, counts, and table figures in tabular numerals.
- **Do** keep sheet corners at 6px and bordered panel corners at 14px.
- **Do** lift sheets off the desk with the sheet shadow and keep panel interiors flat.
- **Do** mark completed work in coding green (#136f37), including checked boxes and the finished stamp.
- **Do** keep Libre Franklin as the single type family, loaded locally at weight 100 900.

### Don't:
- **Don't** use signal orange for a subject, a resource tag, or a done state.
- **Don't** swap subject colours between quantitative, verbal, reasoning, and coding.
- **Don't** add drop shadows inside a sheet.
- **Don't** round sheets to the 14px panel radius or pills to a small radius.
- **Don't** load Libre Franklin from a webfont service or add a second display family.
- **Don't** set the page in a dark colour scheme.
The built page declares a light colour scheme only.

## Motion & Touch Baseline

All interactive controls stay fast and physical without adding decorative scroll animations.

- **Easing tokens:** `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)` for entrances and state feedback, and `--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1)` for reversals.
- **Durations:** Keep button and option transitions between 120ms and 180ms, and never animate keyboard navigation jumps.
- **Properties:** Always list exact properties (`transform`, `background-color`, `border-color`, `color`, `opacity`) instead of `transition: all`.
- **Press feel:** Buttons and option cards respond with `:active { transform: scale(0.98); }` on click or tap.
- **Hover gating:** Wrap hover states in `@media (hover: hover) and (pointer: fine)` so touch screens do not leave sticky highlights.
- **Tap targets:** Interactive controls, nav pills, and option rows keep at least 44px height on touch viewports.
- **Mobile inputs:** Form controls use at least `16px` font size on small screens to avoid iOS auto-zoom.
- **Native baseline:** Set `-webkit-tap-highlight-color: transparent` on `html`, `touch-action: manipulation` on buttons and links, `user-select: none` on button labels, and `overscroll-behavior: contain` on scrollable question maps.
- **Reduced motion:** Keep color, border, and opacity transitions at 150ms while disabling movement, scale, and smooth scroll.
