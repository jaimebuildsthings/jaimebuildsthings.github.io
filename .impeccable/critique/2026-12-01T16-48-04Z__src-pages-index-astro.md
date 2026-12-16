---
target: home page
p3_count: 0
url: "http://127.0.0.1:4321/"
pr: 
title: "Jaime builds things"
total_score: 16
max_score: 24
na_heuristics: 5,7,9,10
p0_count: 0
p1_count: 2
p2_count: 3
heuristics: [{"n":1,"score":3},{"n":2,"score":2},{"n":3,"score":3},{"n":4,"score":3},{"n":6,"score":2},{"n":8,"score":3}]
target_identity: "file:src/pages/index.astro"
target_fingerprint: "sha256:8a0920d8369fde942943a0a0cf5608cd644605125ec40036aa94c353e2d1951f"
target_path: src/pages/index.astro
timestamp: 2026-12-01T16-48-04Z
slug: src-pages-index-astro
closed: true
---
Method: dual-agent (A: design review sub-agent · B: detector sub-agent)

## Design Health Score

| # | Heuristic | Score | Key issue |
|---|---|---|---|
| 1 | Visibility of System Status | 3 | Project status and latest revision are shown; nav marks no current section. |
| 2 | Match System / Real World | 2 | "Spec sheet", "Bill of materials", "Rev H" stand in for about, résumé and post order with no plain label alongside. |
| 3 | User Control and Freedom | 3 | Mobile menu has no Escape or outside-tap close; no way back to "follow system" theme. |
| 4 | Consistency and Standards | 3 | Nav says "About", heading says "Spec sheet"; Contact has no dimension line; card titles look like links and aren't. |
| 5 | Error Prevention | n/a | No forms or destructive actions. |
| 6 | Recognition Rather Than Recall | 2 | Nothing links a project to its posts; readers match "Pit-pyro:" title prefixes by memory. |
| 7 | Flexibility and Efficiency | n/a | Static personal page. |
| 8 | Aesthetic and Minimalist Design | 3 | Disciplined line system; the profile is stated three times and the hero figure carries no information. |
| 9 | Error Recovery | n/a | No error states on this page. |
| 10 | Help and Documentation | n/a | Nothing to document. |
| **Total** | | **16/24** | **Acceptable (67%)** |

## Design Specificity Verdict

**Design review:** the system is specific to this site; the home page's content placement is not. The sheet frame, title block, part numbers, revision letters and dimension lines with real counts could not be moved to another product. Three things could:

- **Hero figure:** the largest drawing on the site is labelled Idea / Experiment / Code / Test / Ship. Any agency could use it. The real exploded view of the corner-scales pad sits in a small tinted thumbnail below it.
- **Section order:** hero, projects, résumé, posts, contact is the default developer-portfolio order. PRODUCT.md says the log is the product, and it is the fourth block.
- **Project cards:** static summaries with outbound links. Nothing says pit-pyro has six dated entries behind it.

**Deterministic scan:** 23 advisory findings in source, 6 at 1440x900 and 4 at 390x844. The rendered scans ran in the light theme only.

- Three "slop" rules fired and all are false positives here: `hero-eyebrow-chip` (the drawing-number label above the headline), `cream-palette` (the Drafting Paper ground) and `codex-grid-background` (the ruled grid). DESIGN.md prescribes all three.
- One `low-contrast` warning is mostly a false positive: it measured a spec-table label against a 1px grid line (4.1:1). Against the paper it is 5.13:1, which passes AA.
- Three `straggler` findings are real and minor: single words alone on the last line of two card summaries at desktop ("garage.", "device.") and the spec paragraph on phone ("car.").
- All 23 source findings are `design-system-font-size`: 10 are sizes DESIGN.md documents in prose but not in its token block, and 11 are real but minor, mostly undocumented mobile sizes (10px, 11px, 13px, 15px, 16px). That is drift in DESIGN.md, not a visible defect.

**Visual overlays:** not run. The in-browser overlay needs the live server, which was left out of this run.

## Overall Impression

The identity is strong and consistent, and the numbers and letters on the page are true. The weakness is routing. The site's main content is the build log, and the home page neither leads with it nor connects the projects to it. The single biggest opportunity is linking each project card to its posts.

## What's Working

- **Drawing conventions carry real data.** "3 items", "7 rows", PRJ numbers and the revision letter in the footer keep the look from being decoration.
- **Project status is stated early.** Live / Prototype / Design in each card strip tells a maker whether something is buildable before they click.
- **The phone layout is considered.** The log table, title block and buttons all restructure, and tap targets stay at 44px or more.

## Priority Issues

**[P1] Project cards do not lead to their build logs**
- **Why it matters:** this is the primary reader's primary action. No project in `src/data/projects.ts` sets `notes`, so the "Build notes →" link never renders, and card titles and images are not links. Corner-scales' one post is reachable only through "Full log".
- **Fix:** set `notes` to the existing tag pages (`/log/tags/pit-pyro/`, `/log/tags/corner-scales/`), show the entry count on the card, and make the card title link there too.
- **Suggested command:** /impeccable layout

**[P1] The log is fourth on a page whose product is the log**
- **Why it matters:** makers get no signal above the fold that this is an active build log, and returning readers get no "what is new". Neither hero button goes to the log; the most prominent header control is the GitHub button, which leaves the site.
- **Fix:** move the revision log above the spec sheet; add one line in the hero with the latest revision, date and title; show descriptions and the project tag in the home log rows; put an RSS link beside "Full log →".
- **Suggested command:** /impeccable layout

**[P2] The hero figure is a generic process diagram**
- **Why it matters:** it takes 5/12 of the hero and costs about a full screen of scroll on phone, and it is the one element that breaks the rule that drawing conventions carry real information.
- **Fix:** keep the isometric plates, leaders and callouts, but draw a real assembly, such as the four layers of the corner-scales pad with part names. Or cap the figure much smaller at 960px and below.
- **Suggested command:** /impeccable bolder

**[P2] The profile gives a hirer nothing to verify**
- **Why it matters:** the home page is meant to work as a professional profile. The spec sheet has no outbound link: sqlx is unlinked with no note of what the contribution was, the employer is unlinked, and there is no résumé or profile link. The paragraph and three table rows repeat the hero lede. Contact does not say what kind of contact is welcome.
- **Fix:** link sqlx to the contribution and say what it was; add a résumé or profile row if one exists; cut the paragraph to what the table doesn't say; split Tooling into web and hardware rows; state in Contact what to write about.
- **Suggested command:** /impeccable clarify

**[P2] Drawing labels hide ordinary destinations**
- **Why it matters:** nav "About" lands on a heading that says "Spec sheet". A screen-reader user hears a bare "H" for each log row, because the header row is hidden from assistive tech and the rows are not table cells.
- **Fix:** keep the drawing terms and pair each with the plain word once (eyebrow "Section 02 · About"), add visually hidden "Revision" before each letter, and make the nav label and heading agree.
- **Suggested command:** /impeccable clarify

## Persona Red Flags

**Maker looking for a build log:** the pit-pyro and corner-scales cards offer only "Source ↗". The four home log rows show titles only, newest first, so someone who wants to build starts at the screen test, not at measuring. RSS is only in the footer.

**Recruiter or hiring manager:** the first screen gives a first name and a job description; employer, seniority and location wait until Section 02. Nothing in the spec table can be clicked. The Stringline screenshot, the one live product, rests as an unreadable blue tint on hover devices.

**First-time visitor:** "Spec sheet", "Bill of materials", "Dwg. no. JBT-001" and "Rev H" need translating. Cards look clickable but only the small text links respond.

**Phone, one-handed:** roughly a blank screen between the hero buttons and the figure before it animates, then three cards and a seven-row table before the first post title. "Full log →" sits above the list, so there is no next step at thumb height after reading it.

**Keyboard and screen reader:** each log row is one link read as "H 2026-11-12 Pit-pyro: the screen test 2 min →". The mobile menu has no Escape close and focus isn't managed when it closes. The light-theme accent on paper is about 4.5:1, right at the AA line, and it is used for 11-13px text.

## Minor Observations

- At 320px the headline is at its 92px floor with almost no margin for "THINGS."; check it for clipping.
- PRJ numbers come from array order, so reordering `projects.ts` renumbers them.
- Live, Prototype and Design all use the same orange dot and differ only by word.
- Contact has an eyebrow but no dimension line, unlike the other sections.
- The theme-switch bar hardcodes `#ffa552` and won't match the light accent.
- The theme toggle's `title` contradicts its more specific `aria-label`.
- A long project name has no `overflow-wrap` and could overflow a one-third column.
- An empty project list would render a heading with "0 items" and nothing below.
- Three one-word last lines (from the detector); no `text-wrap` is set anywhere.

## Questions to Consider

- If the log is the product, why does the home page give it four title-only rows and the résumé table seven?
- The site's best drawing is a real exploded view of a real part in a thumbnail. Why is the hero an invented one about a process?
- Could each project card be the build's own title block: part number, status, entry count, latest revision and date?

## Run Notes

The design review saw the dark theme only (the light theme was reasoned from tokens) and the detector saw the light theme only. Scroll-triggered animations, hover states, the open mobile menu and the 320px and tablet widths were judged from source, not screenshots.
