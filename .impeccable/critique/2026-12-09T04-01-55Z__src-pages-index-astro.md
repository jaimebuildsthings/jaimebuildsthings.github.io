---
target: critique (whole site, home page as entry)
p3_count: 1
url: "http://localhost:4329/"
pr: 14
title: "Jaime builds things — jaimebuildsthings.dev"
total_score: 22
max_score: 32
na_heuristics: 5,10
p0_count: 0
p1_count: 2
p2_count: 2
heuristics: [{"n":1,"score":3},{"n":2,"score":3},{"n":3,"score":3},{"n":4,"score":3},{"n":6,"score":2},{"n":7,"score":2},{"n":8,"score":3},{"n":9,"score":3}]
target_identity: "file:src/pages/index.astro"
target_fingerprint: "sha256:43059d16cfd1d80b9b6cbaf7a021738bc79c908e48abfc3ae30d3967cc217ae7"
target_path: src/pages/index.astro
timestamp: 2026-12-09T04-01-55Z
slug: src-pages-index-astro
---
Method: dual-agent (A: design review sub-agent · B: detector sub-agent)

Target: the home page (src/pages/index.astro) as the entry to the site, with the log, one post, a tag page and the 404 as the rest of the path.

## Design Health Score

| # | Heuristic | Score | Key issue |
|---|---|---|---|
| 1 | Visibility of system status | 3 | A post gives no position in its build |
| 2 | Match with the real world | 3 | "Rev H" and "Dwg. no." are unexplained to a search arrival |
| 3 | User control and freedom | 3 | Long posts on phones have no navigation after the first screen |
| 4 | Consistency and standards | 3 | "Build log" on a card lands on a page titled as a tag |
| 5 | Error prevention | n/a | No forms or destructive actions |
| 6 | Recognition rather than recall | 2 | Reader must work out what the project is and which step comes next |
| 7 | Flexibility and efficiency | 2 | No per-build reading order, no oldest-first view |
| 8 | Aesthetic and minimalist design | 3 | Project images are blue on blue at rest |
| 9 | Error recovery | 3 | The 404 offers two exits but no recent entries |
| 10 | Help and documentation | n/a | Content site |
| Total | | 22/32 (69%) | Acceptable, one point under Good |

## Design Specificity Verdict

Design review: the look is specific and earned. Part numbers, statuses, counts on the dimension lines, drawing numbers and the hero figure all carry real data. The structure underneath is a generic blog: a newest-first list, free-form tags, a global older/newer pager. Nothing models a build as ordered steps.

Detector: 10 findings in the source scan (31 files) and 4 to 17 per rendered page across five pages at 1440 and 390px, light theme only. Most are the identity itself or false positives. Real: post text runs 92 to 103 characters per line at desktop width (the 72ch cap is measured in the width of "0"); the light-theme accent #c2410c on #f3efe4 is 4.51:1 and used at 11 to 12px.

Overlays: not shown (step skipped; it needs a visible browser tab).

## Priority Issues

- [P1] A build has no page and a post has no place in its build. Card "Build log" links go to a generic tag page; the post pager and "Related" are site-wide (the pit-pyro measuring post's "older" link is a corner-scales post). Fix: when a tag matches a project, give its tag page a project header (summary, status, image, source link) with entries oldest-first and numbered; add a "Build / pit-pyro · 2 of 6" cell to the post meta strip; scope the pager to the build. Command: /impeccable shape
- [P1] The desktop first screen has no action and cuts off the lede. At 1440x900 the latest-entry link and both buttons are below the fold. Fix: cap the headline by height as well as width, or trim hero padding at desktop, so lede, latest entry and buttons show at 1440x900 and 1280x720. Command: /impeccable layout
- [P2] Project images are hard to read at rest on hover devices (greyscale under a blue multiply tint on navy), and the image is not clickable. Fix: lighten the rest state; make the image part of the card link. Command: /impeccable colorize
- [P2] The hirer path ends in a list of nouns. The spec paragraph repeats the hero; nothing links a skill to proof; no CV or LinkedIn. Fix: plain sentences about the work at Bestow, link skills to projects, add a CV link if one exists. Needs facts from the owner. Command: /impeccable clarify
- [P3] The log index over-tags: eleven equal-weight chips, six with a count of 1, housekeeping tags beside build tags. Fix: split into builds and topics, or hide single-entry tags. Command: /impeccable distill

## Persona Red Flags

- Maker from search (pit-pyro measuring post): no position in the build; "Rev C" and "LOG-003" are site-wide; only route to the repo is a link in paragraph one; project status appears only on the home card.
- Hirer (14-inch laptop): first screen has no button; no CV, LinkedIn or work detail; nothing says which projects show professional frontend work.
- First-timer: "Latest entry · Rev H" and "Dwg. no. JBT-001" unexplained; "Log" is not obviously build posts.
- Phone, one-handed: a post is about 12,000px tall with a non-sticky header and static section list.
- Keyboard and screen reader: light-theme accent on the contrast line at small sizes; open mobile menu holds a second nav landmark named "Primary".

## Minor Observations

- Dim.astro .val uses a literal 11px, not --fs-micro.
- .print-head is hard-coded to #ffa552 in both themes.
- .bom and .ruler use line opacities 0.3 and 0.2, outside the four line weights.
- .prose p, li and figcaption lack text-wrap: pretty (single-word last lines).
- OpenSCAD renders in posts have a pale yellow background.
- The title block shows the site's latest revision letter on every page, including posts with their own.
- Two posts share a date and the sort is by date only; a back-dated post would re-letter later revisions.
- Tag page title says "Posts tagged" while the page says "entries".

## Questions to Consider

- A drawing set has a sheet index. Why do builds have a tag instead?
- Would per-build revision letters carry more information than site-wide ones?
- "The log is the product": why is the filled button "Projects"?
- Should the hero figure be random, or follow the latest entry's build?
