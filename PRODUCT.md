# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Two audiences, in this order:

1. **Makers.** Hardware and software hobbyists who arrive at a build log, often from a search or a link, and may want to build the project themselves. Some come for the motorsport projects, others for whatever else is being built. They read to find out what was built, what went wrong, and what parts and steps it took.
2. **Engineers and hirers.** Other engineers, recruiters and hiring managers who land on the home page to find out who Jaime is and what Jaime can do.

Build logs for makers are the main content. The home page also has to work as a professional profile.

## Product Purpose

jaimebuildsthings.dev is Jaime's personal site and build log. It lists the projects, describes Jaime as an engineer, and documents each hardware and software build as a series of dated posts.

Success means all four of these:

- Readers follow a log, clone a repo and build or use the hardware and tools.
- The site leads to job, contract or collaboration contact.
- Every build is documented honestly, mistakes included, whether or not anyone reads it.
- Readers subscribe via RSS or come back to follow a build to the end.

## Positioning

A working software engineer documenting hardware and software builds, step by step, with the failures left in. The projects are real, open source and in progress. The first three are for grassroots motorsport: Stringline (live), corner-scales (prototype) and pit-pyro (design). Motorsport is one subject among several, and projects on other subjects will be added.

## Operating Context

- Posts are Markdown files in `src/content/posts/`. The filename becomes the URL under `/log/`.
- Each post is one step of a build: a desk test, a measurement pass, a test fit. Posts link back to earlier steps in the same build.
- Posts carry photos, measurements and raw data files from the build.
- Revision letters, drawing numbers (LOG-001 …) and reading time are worked out automatically from publish order and length.
- The home page shows the hero, the project cards, the spec sheet, the latest four log entries and contact details. `/log/` lists every entry, and tags have their own pages.
- A build is a project plus the posts tagged with its tag, in date order. The tag page for a project's tag is its build page: the project's summary, status, stack and source link, then its posts as numbered steps, oldest first. A post in a build shows "Step n of N", its back link goes to the build page, and its previous and next links (at the top and the bottom of the post) stay within the build. A build's only post says so, and its previous and next links follow the whole log.
- Readers can subscribe at `/rss.xml`.
- Source for the projects lives on GitHub under `jaimebuildsthings`.

## Capabilities and Constraints

- Built with Astro, deployed to GitHub Pages by a GitHub Actions workflow on every push to `main`, served at `jaimebuildsthings.dev`.
- Dark and light themes with a toggle.
- Open Graph images are generated per page at build time.
- Fonts are self-hosted.
- **No tracking beyond Cloudflare Web Analytics.** No analytics or third-party scripts other than the optional Cloudflare beacon, which only loads when its token is set. The token is currently empty.
- The site is static today with no backend, accounts or comments. This is the current state, not a fixed constraint.

## Brand Commitments

- **Name:** "Jaime builds things", at jaimebuildsthings.dev.
- **Voice:** plain, flat statements. No clever or punchy wording.
- **Identity:** the blueprint (dark) / whiteprint (light) technical-drawing look is binding. So are the revision letters and drawing numbers. Future work extends this identity and does not replace it.

## Evidence on Hand

- Three projects with images, summaries, stacks and links in `src/data/projects.ts`.
- Eight log posts in `src/content/posts/`, with photos under `public/images/log/` and raw test data under `public/images/log/corner-scales-desk-test/data/`.
- The spec sheet rows in `src/pages/index.astro`: role, employer, location, languages, tooling and off-hours interests.
- No testimonials, user counts, press or case studies exist. Future work must not invent them.

## Product Principles

1. **The log is the product.** Build posts are the main content, and the rest of the site exists to lead readers to them.
2. **Show the real build.** Mistakes, broken parts and redesigns stay in the record.
3. **A reader should be able to build it.** Posts give the parts, measurements and steps someone else would need.
4. **State things plainly.** Copy says what happened and what something is, without selling it.
5. **The profile supports the builds.** The home page tells a hirer who Jaime is, and the projects and logs are the proof.
