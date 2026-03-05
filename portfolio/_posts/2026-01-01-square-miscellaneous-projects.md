---
layout: portfolio
published: false
title: "Square: Miscellaneous Projects"
excerpt: "A collection of self-initiated projects, hackweek wins, internal tooling, and platform strategy work from my time at Square."
category: portfolio
src: /assets/projects/square/misc-thumbnail.jpg
---

<h3 class="lead">
    <strong>Self-initiated projects, hackweek wins, tooling, and platform strategy</strong>
</h3>

<div class="bar"></div>
<label>Design Playground — Internal Creative Sharing Platform</label>

Co-designed the concept with 3 collaborators, then personally built the entire application — frontend to backend — in ~3 weeks. Navigated real infrastructure challenges: Terraform, S3, database setup, PR approval bottlenecks. Launched with role-based access, timeline view, Slack integration, and 50 seed posts.

Post-launch: added tag filtering, AI-assisted metadata feedback (Zod schema validation, debounced API calls, AI rules config), and a one-command production-to-local data sync system.

**Impact:**
- Sole engineer — prototype to production in 3 weeks
- **136% post growth** in first 6 weeks (50 → 118 posts)
- One-command dev setup: S3 backup/restore, duplicate detection, retry logic, env safety guards
- AI feedback system with Zod schema validation and debounced API calls

<!-- TODO: Screen recording: full flow — browse, upload, timeline, tag filter, AI feedback -->
<!-- TODO: Growth chart: 50 → 118 posts over 6 weeks -->

<div class="bar"></div>
<label>SuperLottie — Self-initiated Contentful App</label>

Originally prototyped as a Contentful UI Extension during a 2020 hackweek. Became a formal AP brief submission in 2022 annual planning before being fully built and launched in 2023. The final product — a Contentful app providing progressive enhancement on the existing animation component — let production designers ship and localize Lottie animations directly, removing an engineering dependency from every update.

**Impact:**
- Unblocked production designers from needing eng support for every Lottie animation
- Enabled localization of animations directly in Contentful
- 3-year arc: hackweek idea (2020) → AP brief (2022) → shipped (2023)

<!-- TODO: Screen recording of SuperLottie in Contentful — show the authoring experience -->

<div class="bar"></div>
<label>Public Web Holistic Testing</label>

Led end-to-end — originally scoped to just Synthetic tests, but expanded ownership across all pillars. Audited codebases for missing tests, distributed P0 test assignments, set up Cypress e2e on XMS, created Datadog Synthetic tests, and introduced smoke testing as part of deploy steps. Tests caught multiple SEVs within short windows. Published testing guidelines later adopted by other Block teams.

**Impact:**
- Cypress e2e + Datadog Synthetic + smoke tests covering production public web
- Caught multiple SEVs within hours of deployment
- Testing guidelines adopted by teams beyond Public Web
- Proactively reported a URL metadata bug 2 months before it escalated to a SEV

<!-- TODO: Datadog Synthetic test dashboard screenshot -->

> "Anand was originally the DRI for only the Synthetic testing scope. However, in order to ensure success of the project overall, Anand leaned in on every aspect — scoping, planning, execution, and introducing Smoke testing as part of deploy steps." — 2023

<div class="bar"></div>
<label>Hackweek Projects</label>

**Square Home** *(2021)*
Helped build the product concept for Square Home during the lifecycle hackweek. Won **4 out of 5 judging categories**.

**Design Summit Website** *(2021)*
Led engineering for a fully customized website for Square's annual Design Summit. Brought in other Design Technologists on the build. Used the landing page as a live demonstration of the new public web grid and type proposal — turning an internal event site into a proof-of-concept for the broader design system direction.

> "Anand lead the engineering effort to build a fully customized webpage [for the Design Summit] that turned out amazing. His keen eye for design and usability is inspiring." — 2021

**Augmented Search** *(GPT + RAG)*
Co-led planning, management, and design of Augmented Search: a search component generating direct answers using GPT and Retrieval Augmented Generation.

> "Great work on Augmented Search! What we achieved in less than a week completely blew away my expectations. Great teamwork!" — John Qi

**Voice Inventory** *(Web Speech API + AI)*
Guided a teammate through Web Speech API (STT and TTS), collaborated with designers on the interaction, and animated an AI icon and Gen AI interaction states for a voice-driven inventory experience prototype.

<!-- TODO: Screen recordings for each hackweek project -->

<div class="bar"></div>
<label>Scripts & Utilities</label>

A series of practical tools born from real friction:

- **CSS `@layer` migration script** — Node script that auto-wraps CSS in `@layer`, migrating 300+ files
- **Deployment checklists** for XMS and XMS-FE — eliminated the missed pre-warm cluster step, preventing downtime
- **Slack message fetcher/processor** — ~700 lines handling fetch, processing, and storage for internal analysis
- **Transparent video workflow** — unblocked production designers on Safari-incompatible video formats

**Impact:**
- `@layer` script: 300+ files migrated, reducing manual work
- Deployment checklists: eliminated a recurring source of downtime on every deploy

<div class="bar"></div>
<label>Optimizely Flicker Fix</label>

When the team was investigating the Optimizely Web experiment flickering issue, leveraged dual design + engineering perspective to propose a creative, low-cost solution that addressed most use cases. A junior engineer executed the solution, and it was adopted into the Optimizely Web experiments playbook.

> "Anand leveraged his expertise in both design and engineering to propose a creative, low-cost solution to the Optimizely flickering issue that addressed most use cases. It's now part of the Optimizely Web experiments playbook." — 2021

<div class="bar"></div>
<label>Org & Platform Strategy</label>

Selected as an IC (over leads) to participate in Square Engineering's Functionalization Working Group. Influenced the decision to keep the Public Web Eng team intact as fullstack rather than splitting. Advocated successfully for Design Technologists remaining in the Design org. Identified that the proposed PWX platform was solving the wrong problem — reorienting the XMS2 roadmap to align with how pages are actually built. Wrote a platform vision document to fill a recognized strategy gap.

**Impact:**
- Kept Public Web Eng as a fullstack team — preventing a split that would have slowed XFN work
- Advocated successfully for DTs remaining in Design org
- Identified PWX was solving the wrong problem — directly influenced XMS2 roadmap
- 100% Manager Effectiveness survey scores while carrying IC responsibilities simultaneously

> "Anand identified that the proposed platform was working to solve the wrong problem. His feedback helped reorient Engineering's next gen platform roadmap to align with how pages are actually built." — 2024

> "Selected as an IC over any of the leads in Public Web Engineering for the Functionalization Working Group." — 2024
