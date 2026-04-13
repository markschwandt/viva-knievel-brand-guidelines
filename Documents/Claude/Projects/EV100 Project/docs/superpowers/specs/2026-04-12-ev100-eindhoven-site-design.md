# EV100 Eindhoven — Cinematic Scroll Site

## Overview

A single-page cinematic scroll experience that transforms the EV100 Eindhoven leadership deck (v5, 7 slides) into an immersive web presentation. Serves dual purpose: interactive leave-behind URL for Eindhoven leadership AND potential live presentation replacement.

**Deadline:** April 13, 2026 (tomorrow)
**Deploy:** GitHub → Netlify (same pipeline as 7th Street case study)
**Brand context:** EVDC Combined (Red + Purple + Blue gradient spectrum)

## Design Decisions

### Format
- Single HTML file, no build step, no framework dependencies
- Vanilla HTML/CSS/JS — deploy-ready as-is
- CSS scroll-snap for full-viewport section transitions
- IntersectionObserver for nav highlighting and scroll-triggered animations

### Aesthetic: Cinematic Scroll
- Each of 7 sections occupies full viewport height
- Content reveals cinematically as sections enter view (staggered fade/slide animations)
- The red→purple→blue gradient shifts progressively across sections — the entire site feels like one continuous color journey
- Dark backgrounds (#0D0D0D base) with gradient atmosphere layered on top
- Grain/noise texture overlay for depth (reference: Mark's pixelated gradient image)
- Video embed slots for Mark's footage (placed during implementation)

### Typography
- Font: Berthold Akzidenz Grotesk Pro (fallback chain: Arial Black, Helvetica Neue Bold, sans-serif)
- Headlines: Bold/Super weight, ALL CAPS, tight line-height
- Headline scale: clamp(48px, 8vw, 96px) — headlines become architectural elements
- Stat callouts: 72px+ for numbers like "433M" and "250,000"
- Body text: 16–18px, Regular weight, 140% line-height, white on dark
- Section labels/kickers: 11–12px uppercase, letter-spacing 2–3px, reduced opacity

### Navigation
- Fixed left-side vertical nav with section labels
- Thin connecting line between section dots
- Active section highlighted with gradient accent color
- Labels visible at all times, current section emphasized
- Click-to-jump with smooth scroll
- EV logo pinned top-left corner

### Color System (EVDC Combined)
- Primary gradient: #ED1C24 (red) → #6706EF (purple) → #1EA0D2 (blue)
- Background: #0D0D0D base
- Text: #FFFFFF (primary), rgba(255,255,255,0.5–0.7) (secondary)
- Gradient shifts per section:
  - Sections 1–2: Red-dominant
  - Section 3: Red→Purple transition
  - Section 4: Purple-dominant
  - Section 5: Purple→Blue transition
  - Sections 6–7: Blue-dominant

## The 7 Scenes

### Scene 01: HERO — EV100
- Full-viewport title moment
- Giant "EV100" text, gradient-filled or white on gradient background
- Matches the cover slide aesthetic from the v5 deck
- Subtle ambient motion (CSS animation on gradient position or opacity layers)
- Slot for video background if Mark provides footage
- No body text — pure impact

### Scene 02: THE OPPORTUNITY
- Headline: "THIS ISN'T A BIRTHDAY. IT'S AN OPPORTUNITY."
- Opening thesis: "Centennials celebrate the company. But nobody outside the company cares."
- Bridge: "The brands that won their centennials did the opposite — they made it about the people."
- Two case study callouts with large stat numbers:
  - OREO 100: "433M" earned impressions, "100 days of real-time creative"
  - HARLEY-DAVIDSON 100: "250,000" riders, "the community did"
- Closing kicker: "EV100 is the moment Electro-Voice earns cultural relevance..."
- Animation: headline first, then case studies stagger in with number count-up effect

### Scene 03: THE FILTER
- Three words stacked massive, revealed sequentially on scroll:
  - FUTURE-FOCUSED.
  - PEOPLE-CENTERED.
  - GENUINELY ORIGINAL.
- Each word animates in one at a time (fade + slight upward slide)
- Supporting text below: "These are the three tests for every decision in the program."
- Key question set apart: "Does this story center a creator — or does it center us? If it centers us, it goes back."
- Minimal layout — the words ARE the design

### Scene 04: THE VISION
- Headline: "EV100"
- Two-column structure: EXTERNAL GOAL vs. INTERNAL GOAL
  - External: "Become THE Top-of-Mind audio brand in 2027"
  - Internal: "Close one chapter, start a new one"
- Center statement: "Our Past is a lesson. Our Future is a direction. It is all about living in the Moment."
- Word cloud visualization: WHAT WE SAY vs. WHAT THEY FEEL
  - Left cloud (internal language): Content, Brand, Product, Campaign, Events, etc.
  - Right cloud (audience perception): Trust, Belonging, Meaning, Music, etc.
- Gap insight at bottom: "The gap: We talk about content, campaigns, and product. They care about trust, belonging, and meaning. EV100 bridges this by centering human stories — not corporate milestones."
- Animation: word clouds could build word-by-word or have a subtle floating/pulsing treatment

### Scene 05: THE FOCUS MAP
- Headline: "FOCUS MAP"
- Program layers visualized as nested/tiered structure:
  - Layer types: Story / Experience / Product-Ecosystem
  - Activations mapped within layers:
    - Story: Meet the Moments, 100 Stories, EV Historians, Human Stories
    - Experience: AOTY Concerts, AOTY Summer Sessions, Future of Audio Events/Workshops/Community, Wall of Sound
    - Product: Moments Product Videos, Gen EV TikTok, Gen EV
  - AOTY (Artist of the Year) as the connecting thread
- Animated diagram that builds/reveals as the section enters view
- Faithful to the v5 deck's focus map structure but rendered as a living, interactive diagram

### Scene 06: ARTIST OF THE YEAR
- Headline: "ARTIST OF THE YEAR — A GLOBAL COMPETITION"
- Sub-headline: "THE LIGHTNING BOLT"
- Filter validation: Future-focused (next generation, not replaying the past), People-centered (the artist is the entire story), Genuinely original (centennial brand turning birthday into platform for unknowns)
- The format: "Open submissions → internal curation → regional showcases → fan voting → independent panel → global finale" — rendered as a visual pipeline/flow
- The position: "EV is the facilitator, never the judge. We build the stage."
- Content engine explanation: every submission = content, every finalist = story
- The partnership: "Format designed for TV, streaming, label partners."
- Closing: "That's one moment. EV100 is a year of them."

### Scene 07: THE PROGRAM
- Headline: "HOW 2026–2027 UNFOLDS"
- Three-phase timeline that builds/animates horizontally or vertically:
  - H2 2026: "CLOSE THE CHAPTER" — Heritage storytelling wraps, competition opens, anticipation builds
  - Q1 2027: "THE CENTENNIAL OPENS" — New brand identity launches, regional showcases begin, content engine at full velocity
  - 2027: "FULL CENTENNIAL YEAR" — Competition arc regional→global, EV residencies, Summer Sessions, product launches
- Content ecosystem tiers below the timeline:
  - Flagship: Competition hero content
  - Depth: Spotlight artists + BTS
  - Breadth: Community stories + UGC
  - Foundation: Heritage + internal
  - Commerce: Product launches
- Note: "Each tier has its own channel personality. The system produces volume. The filter ensures quality."
- **Program Ownership** (External / Internal / Mixternal) — second beat within this scene:
  - External (red accent): Artist of the Year story, Meet the Moments campaign, full social media calendar, multi-channel storytelling, high-volume UGC, "Moments" at center / "Future" as direction / "Heritage" as supporting
  - Mixternal (purple bridge): Connecting element between the two columns
  - Internal (blue accent): 100 Stories for 100 Years, "Our Moments" campaign (internal & HR-lead), regular town hall segments from mid-2026, content series spotlighting the team, reward employee engagement
  - Replaces the puzzle-piece visual from Marta's original slide with a clean three-column layout using glass cards and brand-colored accents

## Responsive Behavior
- Desktop-first (this is a boardroom presentation)
- Tablet: scales down gracefully, maintains scroll-snap and nav
- Mobile: nav collapses to minimal dots, headlines scale down via clamp(), sections may exceed viewport height if content requires scroll within section

## Assets Required
- EV logo (white, for top-left placement) — source from existing project files or Dropbox brand folder
- Mark's pixelated gradient image — use as texture/atmosphere reference, potentially as a CSS background layer with blend modes
- Video files — Mark will provide; slots built into Scene 01 (hero bg) and wherever else appropriate
- Berthold Akzidenz Grotesk Pro web font files (if available), otherwise fallback chain

## Performance
- No external dependencies or CDN calls (works offline)
- CSS animations preferred over JS for smooth 60fps
- Lazy-load video embeds
- Target: instant load, smooth scroll, no jank

## Out of Scope
- Lagos/Brooklyn vignettes (explicitly excluded by Mark)
- "Two Futures" failure/success contrast section
- The 3-part CTA/Ask slide
- Backend, CMS, or dynamic content
- Mobile-first optimization (desktop is primary context)
