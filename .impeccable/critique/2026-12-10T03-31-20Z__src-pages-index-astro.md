---
target: critique (whole site, home page as entry)
p3_count: 1
url: "http://localhost:4329/"
pr: 
title: "Jaime builds things — jaimebuildsthings.dev"
total_score: 24
max_score: 36
na_heuristics: 5
p0_count: 0
p1_count: 1
p2_count: 3
heuristics: [{"n":1,"score":3},{"n":2,"score":2},{"n":3,"score":3},{"n":4,"score":2},{"n":6,"score":3},{"n":7,"score":3},{"n":8,"score":3},{"n":9,"score":3},{"n":10,"score":2}]
target_identity: "file:src/pages/index.astro"
target_fingerprint: "sha256:ff928bfc710a4428ecd362a04cea46f6a8e53078757ad8a74d1cfae030a143e9"
target_path: src/pages/index.astro
timestamp: 2026-12-10T03-31-20Z
slug: src-pages-index-astro
---
Method: dual-agent (A: design review sub-agent · B: detector sub-agent)

Target: the home page (src/pages/index.astro) as the entry to the site, plus the log, a build page, a plain tag page, two posts and the 404, on main with PRs #15 to #20 merged.

## Design Health Score

| # | Heuristic | Score | Key issue |
|---|---|---|---|
| 1 | Visibility of system status | 3 | The post's section list has no current-section marker |
| 2 | Match with the real world | 2 | "Rev", "Dwg. no." and "Bill of materials" for a bio need translating |
| 3 | User control and freedom | 3 | A post's back link goes to the whole log, not its build |
| 4 | Consistency and standards | 2 | Nav says "About" and "Log"; the headings say "Spec sheet" and "Revision log" |
| 5 | Error prevention | n/a | No forms or input |
| 6 | Recognition rather than recall | 3 | A build doesn't say what is done and what is left |
| 7 | Flexibility and efficiency | 3 | No per-build feed |
| 8 | Aesthetic and minimalist design | 3 | Rev and Dwg. no. state the same fact twice |
| 9 | Error recovery | 3 | The 404 has two exits but no build links |
| 10 | Help and documentation | 2 | Nothing says where to start a build |
| Total | | 24/36 (67%) | Acceptable |

Not like-for-like with the previous 22/32: this run scored heuristic 10, the previous marked it n/a. On the same eight heuristics the total is 22/32 again; 6 and 7 rose a point each (build pages), 2 and 4 fell a point each (naming).

## Design Specificity Verdict

Design review: the look is grounded in this site. The build model works end to end: project card, build page, numbered steps, "Step 2 of 6", pager scoped to the build. The weak spot is where the drawing metaphor renames things that have plain names.

Detector: 10 findings in the source scan (31 files) and 4 to 15 per rendered page across five pages at 1440 and 390px, light theme only. Most restate the identity or come from the OG image code. Real: post text runs about 95 characters per line at desktop (72ch is measured in the width of "0"); .prose p, figcaption and the 404 message lack text-wrap: pretty, which DESIGN.md says paragraphs use. Low-contrast findings are false positives (sampled at a grid-line crossing); light accent #c2410c on #f3efe4 is 4.51:1 with no headroom.

Overlays: not shown (needs a visible browser tab).

## Priority Issues

- [P1] A post points at the log, not its build. The top link is "← Revision log" (src/pages/log/[slug].astro); the build link is a small value in the meta box and the next step appears about 10,000px down. Fix: on build posts make the back link go to the build and add a previous/next step row under the header. Command: /impeccable layout
- [P2] A one-step build post is a dead end. /log/corner-scales-desk-test/ shows "Step 1 of 1", has no previous/next link, and its Related list is three pit-pyro posts. Fix: say it is the only step so far, link the build page, fall back to the site-wide pager. Command: /impeccable harden
- [P2] On phones the section list sits ahead of the text (static block at 960px and below); the first paragraph starts after about 800px of header and a seven-item list. Fix: collapse into a closed details on small screens. Command: /impeccable adapt
- [P2] Names and numbers disagree. Nav "About" leads to "Spec sheet", "Log" to "Revision log"; a post shows its own Rev in the meta box while the footer title block shows the site's latest Rev. Fix: one name per destination; label the footer value as the site revision. Command: /impeccable clarify
- [P3] Reading comfort in posts: about 95 characters per line on desktop, single-word last lines, and the build page image is an untinted white block on navy (src/pages/log/tags/[tag].astro). Fix: narrow the text column, add text-wrap: pretty, reuse the card tint on the build image. Command: /impeccable typeset

## Persona Red Flags

- Maker from search on a build post: can't reach step 1 from the first screen; the build page says status "Design" while step 05 describes a printed enclosure.
- Phone reader: the section list blocks the text; the pager stacks below a six-row step table.
- First-timer: "Rev H", "Dwg. no. JBT-001" and "Bill of materials — Jaime" unexplained; the Stringline card title leaves the site with no ↗.
- Edge cases: "Step 1 of 1"; five single-entry tag pages; tag pages list all eleven tags under "All tags".
- Keyboard and screen reader: focus outline and skip link present in CSS; mobile menu and focus states untested.

## Minor Observations

- The hero has four accent-weight targets: latest entry, Projects, Contact and the GitHub button.
- Contact gets a hero button while the log gets a text link; the owner is not job hunting, so the second button could be "Log".
- All four home log rows start "Pit-pyro:"; a build column would remove the repeat.
- Section eyebrows and dimension lines wait for scroll (src/components/Dim.astro); print is unchecked.
- The hero figure looked small in stills (about 230px in a 560px column); possibly mid-animation.

## Questions to Consider

- If the log is the product, why does the main hero button scroll to cards and not open a build?
- Does a revision letter tell a reader anything the date and drawing number don't?
- Should the build page, not the post, be the page the site is built around, with current state and what is left?
