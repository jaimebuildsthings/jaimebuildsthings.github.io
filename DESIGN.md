---
name: jaimebuildsthings.dev
description: Personal site and build log, styled as a technical drawing in blueprint (dark) and whiteprint (light).
colors:
  blueprint-navy: "#0d2b4e"
  print-line-blue: "#d6e6f5"
  print-line-blue-soft: "#b9d0e6"
  print-line-blue-muted: "#93b3d3"
  marking-orange: "#ffa552"
  print-tint-blue: "#7fb2ea"
  drafting-paper: "#f3efe4"
  ink-navy: "#14284a"
  ink-navy-soft: "#33496b"
  ink-navy-muted: "#4f6683"
  red-lead-orange: "#c2410c"
  on-red-lead: "#ffffff"
typography:
  display:
    fontFamily: "'Big Shoulders Display', 'Arial Narrow', sans-serif"
    fontSize: "clamp(92px, min(13vw, 16vh), 188px)"
    fontWeight: 900
    lineHeight: 0.84
    letterSpacing: "-0.01em"
  display-sm:
    fontFamily: "'Big Shoulders Display', 'Arial Narrow', sans-serif"
    fontSize: "clamp(60px, 10vw, 148px)"
    fontWeight: 900
    lineHeight: 0.86
  page-title:
    fontFamily: "'Big Shoulders Display', 'Arial Narrow', sans-serif"
    fontSize: "clamp(52px, 8vw, 112px)"
    fontWeight: 900
    lineHeight: 0.9
  headline:
    fontFamily: "'Big Shoulders Display', 'Arial Narrow', sans-serif"
    fontSize: "clamp(56px, 7vw, 88px)"
    fontWeight: 800
    lineHeight: 0.9
  title:
    fontFamily: "'Big Shoulders Display', 'Arial Narrow', sans-serif"
    fontSize: "clamp(32px, 28px + 1vw, 36px)"
    fontWeight: 800
    lineHeight: 1
  subhead:
    fontFamily: "'IBM Plex Sans', system-ui, sans-serif"
    fontSize: "clamp(20px, 16px + 0.8vw, 22px)"
    fontWeight: 500
    lineHeight: 1.3
  lede:
    fontFamily: "'IBM Plex Sans', system-ui, sans-serif"
    fontSize: "clamp(18px, 1.6vw, 21px)"
    fontWeight: 400
    lineHeight: 1.5
  prose:
    fontFamily: "'IBM Plex Sans', system-ui, sans-serif"
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.7
  body:
    fontFamily: "'IBM Plex Sans', system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.55
  small:
    fontFamily: "'IBM Plex Sans', system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.55
  ui:
    fontFamily: "'IBM Plex Mono', ui-monospace, SFMono-Regular, Menlo, monospace"
    fontSize: "14px"
    fontWeight: 400
    letterSpacing: "0.08em"
  label:
    fontFamily: "'IBM Plex Mono', ui-monospace, SFMono-Regular, Menlo, monospace"
    fontSize: "12px"
    fontWeight: 400
    letterSpacing: "0.12em"
  micro:
    fontFamily: "'IBM Plex Mono', ui-monospace, SFMono-Regular, Menlo, monospace"
    fontSize: "11px"
    fontWeight: 400
    letterSpacing: "0.12em"
rounded:
  none: "0px"
spacing:
  sheet-pad: "clamp(10px, 1.7vw, 24px)"
  gutter: "clamp(18px, 4vw, 56px)"
  section: "clamp(56px, 7vw, 88px)"
  card-gap: "32px"
  grid-minor: "24px"
  grid-major: "120px"
components:
  button:
    textColor: "{colors.print-line-blue}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0 24px"
    height: "48px"
  button-primary:
    backgroundColor: "{colors.marking-orange}"
    textColor: "{colors.blueprint-navy}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0 24px"
    height: "48px"
  button-outline-accent:
    textColor: "{colors.marking-orange}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0 18px"
    height: "44px"
  tag:
    textColor: "{colors.print-line-blue}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "4px 8px"
  tag-current:
    backgroundColor: "{colors.marking-orange}"
    textColor: "{colors.blueprint-navy}"
    rounded: "{rounded.none}"
    padding: "4px 8px"
  card:
    backgroundColor: "{colors.blueprint-navy}"
    textColor: "{colors.print-line-blue}"
    rounded: "{rounded.none}"
    padding: "8px 24px 24px"
---

# Design System: jaimebuildsthings.dev

## Overview

**Creative North Star: "The Blueprint"**

Every page is one sheet of a technical drawing. The page has a ruled border, a column ruler along the top, a two-level grid behind the content, and a title block in the footer that gives the project, the author, the sheet name and the current revision letter. Content is labelled the way a drawing is labelled: sections are numbered, projects have part numbers (PRJ-001), posts have drawing numbers (LOG-001) and revision letters, and headings carry dimension lines with a measured value.

The dark theme is a blueprint: pale blue lines on a navy ground. The light theme is a whiteprint: navy ink on cream drafting paper. Both use one orange accent. The theme follows the system setting unless the visitor picks one with the toggle in the header.

The system is flat and made of lines. Boxes are drawn with 1px rules at four fixed line weights, corners are square, and the grid is the only background. Type does the rest: very large condensed uppercase headings, a plain sans for reading, and uppercase monospace for every label.

**Key Characteristics:**
- One sheet per page: border, ruler, grid, title block.
- Two themes with the same structure: blueprint (dark) and whiteprint (light).
- Lines and borders separate things. Surfaces are flat.
- Square corners everywhere.
- One orange accent per theme.
- Drawing conventions carry real information: numbers, revision letters, dimensions, status.

## Colors

Two palettes with the same roles: pale blue on navy for the blueprint, navy on cream for the whiteprint, and one orange accent in each.

### Primary
- **Marking Orange** (`marking-orange`): the accent in the blueprint theme. Used for the primary button fill, the outline button, section eyebrows, revision letters, status markers, the `.dev` in the brand, the current nav item, prose links, list markers, focus outlines and text selection.
- **Red-Lead Orange** (`red-lead-orange`): the same accent role in the whiteprint theme, darker so it holds contrast on cream paper. Text on it is white (`on-red-lead`).

### Neutral
- **Blueprint Navy** (`blueprint-navy`): the page ground in the blueprint theme, and the text color on Marking Orange. Cards use it at 75% opacity and the hero figure plates at 92%, so the grid shows through faintly.
- **Print Line Blue** (`print-line-blue`): body text and headings in the blueprint theme. Every rule, border and grid line is this color at a fixed opacity.
- **Print Line Blue Soft** (`print-line-blue-soft`): secondary text, such as card summaries, post descriptions and section list links.
- **Print Line Blue Muted** (`print-line-blue-muted`): labels, dates, reading times, table headers and dimension lines.
- **Print Tint Blue** (`print-tint-blue`): the overlay that turns project images into a blue print at rest. It is blended with `multiply`, and is light enough that a white background prints as pale blue and the part stays readable.
- **Drafting Paper** (`drafting-paper`): the page ground in the whiteprint theme. Cards use it at 85% opacity and plates at 96%.
- **Ink Navy** (`ink-navy`): body text, headings and all line work in the whiteprint theme. It is also the image tint there, blended with `color`.
- **Ink Navy Soft** (`ink-navy-soft`): secondary text in the whiteprint theme.
- **Ink Navy Muted** (`ink-navy-muted`): labels and metadata in the whiteprint theme.

### Named Rules
**The Line Weight Rule.** Lines are never a separate color. They are the text color at one of four opacities: strong (0.55 dark, 0.6 light) for the sheet border, card borders and table frames; mid (0.35) for section dividers and inner cell borders; soft (0.22 dark, 0.16 light) for row dividers; faint (0.14 dark, 0.08 light) for fills. The grid uses 0.1 for major lines and 0.04 for minor lines (0.09 and 0.035 in light).

**The Same Roles Rule.** Every color is a role with a blueprint value and a whiteprint value. Components use the role (`--ground`, `--ink`, `--soft`, `--muted`, `--accent`, `--on-accent`), never a literal color, so both themes stay in step.

## Typography

**Display Font:** Big Shoulders Display (with Arial Narrow, sans-serif)
**Body Font:** IBM Plex Sans (with system-ui, sans-serif)
**Label/Mono Font:** IBM Plex Mono (with ui-monospace, SFMono-Regular, Menlo, monospace)

**Character:** Tall condensed uppercase headings set very large and very tight, like the lettering on a drawing's title. Reading text is a plain technical sans. Everything that labels, numbers or measures is uppercase monospace with wide tracking.

### Hierarchy
Every font size is a role token (`--fs-*` in `src/styles/global.css`). Styles use the token, never a literal size.

Display face, uppercase:
- **Display** (`--fs-display`, 900, clamp(92px, min(13vw, 16vh), 188px), line-height 0.84): the home page headline only. It also shrinks on short windows so the lede, latest entry and buttons stay on the first screen.
- **Display small** (`--fs-display-sm`, 900, clamp(60px, 10vw, 148px)): the contact heading.
- **Page title** (`--fs-page-title`, 900, clamp(52px, 8vw, 112px), line-height 0.9): post titles (22ch maximum width), the log page title and tag page titles.
- **Headline** (`--fs-headline`, 800, clamp(56px, 7vw, 88px), line-height 0.9): section titles.
- **Title** (`--fs-title`, 800, clamp(32px, 28px + 1vw, 36px), line-height 1): project card names and post section headings (`h2` in prose).

Sans face:
- **Subhead** (`--fs-subhead`, 500 to 600, clamp(20px, 16px + 0.8vw, 22px)): log entry titles, `h3` in prose, the 404 message.
- **Lede** (`--fs-lede`, clamp(18px, 1.6vw, 21px)): the hero lede and post descriptions.
- **Prose** (`--fs-prose`, 18px, line-height 1.7, 72ch maximum width): post text, the spec sheet paragraph, intros. Post text drops to Body at 600px and below.
- **Body** (`--fs-body`, 17px, line-height 1.55): the page default.
- **Small** (`--fs-small`, 16px): card summaries, post descriptions in the log table, tables.

Mono face:
- **UI** (`--fs-ui`, 14px, 0.08em to 0.14em, mostly uppercase): navigation, buttons, text links, eyebrows, dates, title block values, figure captions, code blocks.
- **Label** (`--fs-label`, 12px, 0.12em, uppercase): card strips, tags, table headers, dimension line values.
- **Micro** (`--fs-micro`, 11px): the column ruler and the small labels above title block and post meta values.

Three sizes sit outside the scale on purpose: the 404 numeral (clamp(120px, 22vw, 280px)), the contact links (clamp(15px, 1.5vw, 20px), sized so the email address fits a 320px screen), and the hero figure callouts, which are in SVG drawing units.

Headings use `text-wrap: balance`. Paragraphs use `text-wrap: pretty`.

### Named Rules
**The Three Faces Rule.** Display is for headings, sans is for sentences, mono is for labels, numbers, dates, tags, buttons and navigation. A given kind of text always uses the same face.

**The Uppercase Rule.** Display headings and mono labels are uppercase. Sentences in the sans face are never uppercase.

## Layout

The page is a sheet. `.sheet` pads the viewport by `sheet-pad`, and `.frame` draws a 1.5px border inside it at full viewport height. Inside the frame, top to bottom: the column ruler, the header, the main content, and the title block footer.

The body background is a two-level grid drawn from the same line color: minor lines every 24px and major lines every 120px, offset by `sheet-pad` so the grid lines up with the frame.

Content sits inside the frame with a horizontal `gutter` and no maximum width on the frame itself. Sections are full-width bands with `section` vertical padding and a 1px mid-weight rule between them.

- **Hero:** two columns, 7fr copy and 5fr figure, 24px gap. Under the lede, the latest entry link and the two buttons share a row when the column is wide enough and stack otherwise. Top padding and the gaps in the copy column shrink with window height. One column at 960px and below, with the figure capped at 440px and centered.
- **Project cards:** three columns with a 32px gap. Two columns at 1100px and below, where an odd last card spans the row with media and text side by side. One column at 760px and below with a 28px gap.
- **Spec sheet:** 5fr copy and 6fr table. One column at 960px and below.
- **Post page:** a 220px sticky section list and a prose column, 56px gap. Without a section list the prose is centered.
- **Log table:** four columns (96px, 160px, flexible, 120px). At 760px and below the header row is hidden and each row becomes two lines: revision, date and reading time, then the title.
- **Column ruler:** eight numbered cells, four at 760px and below.
- **Header:** 88px tall with inline navigation. At 1180px and below it is 64px tall with a menu button, and the navigation opens as a full-width panel under the header.

Breakpoints in use: 1180px (header only), 1100px, 960px, 760px, 600px and 360px. At 360px the logo mark is hidden so the site name fits.

## Elevation & Depth

The system is flat. Nothing is lifted off the sheet. Separation comes from rules and borders at the four line weights, and from the card and plate fills, which are the ground color at partial opacity so the grid shows through.

The mobile menu panel is the only overlapping surface. It uses the solid ground color and a strong border, not a shadow.

### Shadow Vocabulary
- **Print head glow** (`box-shadow: 0 0 12px 2px rgba(255, 165, 82, 0.55)`): the 3px orange bar that crosses the screen during a theme switch. This is the only shadow in the system, and it is a light effect, not depth.

## Shapes

Every box is a rectangle with square corners. Buttons, cards, tags, images, tables, code blocks, the menu panel and the sheet frame all have a radius of 0.

Borders are 1px. The sheet frame and the title block's top edge are 1.5px. Dimension line bars and ticks are 1.5px. Accent marks are 2px: registration corners on cards and the underline on the email link.

Dashed lines mean something specific: notes (blockquotes) and horizontal rules in prose are dashed, and in the hero figure the centre axis and assembly lines are dashed in different patterns, as on a drawing.

The hero figure (Fig. 1) is an isometric exploded view of a real build, drawn in 1.5px strokes, with one layer in the accent and a leader line and numbered label per layer. There are two, the corner-scales pad and the pit-pyro, and one is shown at random on each page load. Its geometry is the source for any future diagram.

## Components

### Buttons
Rectangular outline boxes with a mono uppercase label.
- **Shape:** square corners (0), at least 48px tall, 24px horizontal padding.
- **Default:** transparent with a 1px strong-weight border and text in the ink color. On hover the border becomes full ink.
- **Primary:** accent fill and border, text in the on-accent color, weight 500. On hover it brightens (`filter: brightness(1.08)`).
- **Outline accent:** accent border and accent text, used for the GitHub link in the header at 44px tall.
- **Focus:** a 2px accent outline offset by 3px, the same on every focusable element.

### Tags
- **Style:** mono 12px in a 1px mid-weight box, 4px by 8px padding, square corners. On project cards they are plain labels.
- **State:** on post and log pages tags are links. Hover turns the border and text to the accent. The current tag has an accent fill with on-accent text, and its count is at 75% opacity.

### Cards / Containers
- **Corner Style:** square (0).
- **Background:** the ground color at partial opacity (`--card`).
- **Shadow Strategy:** none. See Elevation & Depth.
- **Border:** 1px strong-weight.
- **Structure:** a label strip across the top with the part number on the left and an accent status on the right, then a 16:10 image in a mid-weight frame with a 16px margin, then the body.
- **Internal Padding:** 12px by 16px in the strip, 8px 24px 24px in the body, 14px between body items.
- **Image behavior:** on devices with hover, images rest in greyscale under the theme tint. Hovering or focusing the card brings the image to full color over 0.45s and snaps 12px accent registration marks onto the four corners over 0.3s. Touch devices show full color. Reduced motion removes the transitions. The image links to the same place as the card title.

### Navigation
- **Style:** mono 14px uppercase at 0.1em. Each item has a two-digit number in the muted color before its label.
- **States:** hover underlines. The current page is in the accent color.
- **Brand:** the logo mark in an accent stroke and the site name in mono 14px (12px at 1180px and below), with `.dev` in the accent.
- **Mobile:** a 48px menu button opens a panel under the header with one full-width row per item, separated by soft rules. Picking an in-page link closes it.
- **Theme toggle:** a 48px icon button that shows the icon for the theme it switches to. Hover turns it accent.

### Sheet frame, ruler and title block
The frame is the 1.5px border around every page. The ruler is a row of numbered cells in mono 11px under the top edge. The title block is the footer: a six-cell grid (project, drawn by, sheet, site rev, feed, year) in mono 14px, each cell with an 11px label above its value and a mid-weight rule between cells. The site rev is the newest post's revision letter, in the accent; it is labelled "Site rev" so it does not read as the revision of the post on the sheet. Navigation labels use the same names as the headings they lead to (Projects, Revision log, Spec sheet, Contact). At 960px and below it becomes a two-column grid.

### Dimension line
A measured line under a section heading: a 1.5px bar with a tick at each end and a small mono accent value sitting on the bar (for example "3 items"). When the heading scrolls into view the eyebrow types in, then the left tick, bar, right tick and value draw in order. A second form (`.dim`) puts a label between two bars, used above the hero headline.

### Log table
A list of posts styled as a revision table: a strong rule on top, a label header row, and one row per post with the revision letter in accent mono, the date and reading time in muted mono, and the title at 20px to 22px weight 500 with the description below in the soft color. Hovering a row turns the title accent.

### Build page
A tag page whose tag belongs to a project. The head has the project name as the page title, its summary, a status and stack fact list in mono, text links to the source and live site, and the project image in a strong-weight frame beside it (below it at 960px and below). The log table under it lists the build's posts oldest first, with a step number (01, 02 …) in the accent in place of the revision letter. On a post, the same step table replaces the related list; the row for the post being read is not a link and says "This entry" in the accent.

### Post meta strip
A row of boxed cells under a post title (build and step when the post belongs to a build, drawing number, revision, date, reading time), each with an 11px label over a 14px mono value, in a strong-weight frame with mid-weight dividers.

### Prose
Post body text. `h2` headings are display 32px to 36px uppercase with a rule above and an accent "§ n" counter in mono. List markers are an accent dash. Links are accent and underlined. Blockquotes are dashed boxes labelled NOTE. Images, tables and code blocks have a strong-weight border, and inline code sits in a mid-weight box on the card fill. Tables scroll on their own at 600px and below.

## Do's and Don'ts

### Do:
- **Do** keep every corner square (radius 0) on every box, image and control.
- **Do** draw separation with 1px rules at the four line weights from the Line Weight Rule.
- **Do** use the color roles (`--ground`, `--ink`, `--soft`, `--muted`, `--accent`, `--on-accent`) so a change works in both themes, and check both themes.
- **Do** use mono uppercase for labels, numbers, dates, tags, buttons and navigation.
- **Do** make drawing conventions carry real information: a real count on a dimension line, a real revision letter, a real status.
- **Do** keep touch targets at 44px or taller, as the buttons, menu and toggle already are.
- **Do** honor `prefers-reduced-motion` for any new motion, as the card and dimension-line animations do.

### Don't:
- **Don't** round corners. No `border-radius` on buttons, cards, tags, images, inputs or panels.
- **Don't** add decorative gradients, blur or translucent glass panels. The ruled grid is the only background.
