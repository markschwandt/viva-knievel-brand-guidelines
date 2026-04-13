# EV100 Eindhoven Cinematic Scroll Site — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a cinematic single-page scroll site that transforms the EV100 Eindhoven v5 deck into an immersive web experience for Eindhoven leadership.

**Architecture:** Single HTML file with embedded CSS and JS. CSS scroll-snap for full-viewport section transitions. IntersectionObserver for nav highlighting and scroll-triggered reveal animations. No build step, no dependencies — deploy-ready for Netlify.

**Tech Stack:** Vanilla HTML, CSS (custom properties, scroll-snap, keyframe animations, clamp), vanilla JS (IntersectionObserver, smooth scroll)

**Spec:** `docs/superpowers/specs/2026-04-12-ev100-eindhoven-site-design.md`

**Deploy target:** GitHub → Netlify

---

## File Structure

```
EV100 Project/site/
├── index.html          # Single-page site (all HTML, CSS, JS embedded)
├── assets/
│   └── ev-logo-white.svg   # Electro-Voice white logo
└── README.md           # Deploy notes
```

Single file keeps deployment trivial (drag to Netlify or git push). The only external asset is the SVG logo.

---

## Task 1: Scaffold — HTML skeleton + CSS foundation + scroll-snap

**Files:**
- Create: `site/index.html`
- Create: `site/assets/ev-logo-white.svg` (copy from Dropbox)

This task builds the structural foundation: 7 full-viewport sections with scroll-snap, CSS custom properties for the brand system, the grain texture overlay, and the progressive gradient background that shifts from red to blue across sections.

- [ ] **Step 1: Copy EV logo into project**

```bash
mkdir -p "/Users/vivaknievel/Documents/Claude/Projects/EV100 Project/site/assets"
cp "/Users/vivaknievel/Library/CloudStorage/Dropbox/EVDC Logos/EVDC Logos SVG copy/Electro-Voice_Standard_FullLogo_White.svg" "/Users/vivaknievel/Documents/Claude/Projects/EV100 Project/site/assets/ev-logo-white.svg"
```

- [ ] **Step 2: Create index.html with full scaffold**

Create `site/index.html` with:

**CSS (embedded in `<style>`):**
- CSS custom properties for the entire brand system:
  ```css
  :root {
    --ev-red: #ED1C24;
    --ev-purple: #6706EF;
    --ev-blue: #1EA0D2;
    --bg-base: #0D0D0D;
    --text-primary: #FFFFFF;
    --text-secondary: rgba(255, 255, 255, 0.6);
    --font-headline: 'Berthold Akzidenz Grotesk Pro', 'Arial Black', 'Helvetica Neue', sans-serif;
    --font-body: 'Berthold Akzidenz Grotesk Pro', 'Helvetica Neue', Arial, sans-serif;
  }
  ```
- Reset: `*, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }`
- `html { scroll-snap-type: y mandatory; scroll-behavior: smooth; }`
- `body { background: var(--bg-base); color: var(--text-primary); font-family: var(--font-body); overflow-x: hidden; }`
- Each `.scene` gets: `min-height: 100vh; scroll-snap-align: start; position: relative; display: flex; align-items: center; justify-content: center; padding: 80px 120px; overflow: hidden;`
- Grain texture overlay via `body::after` using CSS — a pseudo-element with:
  ```css
  body::after {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,..."); /* inline SVG noise pattern */
    opacity: 0.03;
    pointer-events: none;
    z-index: 9999;
  }
  ```
  Generate a subtle noise pattern as an inline SVG data URI using `<filter><feTurbulence>`.
- Progressive gradient backgrounds per section using `::before` pseudo-elements on each `.scene`:
  - `.scene-01::before, .scene-02::before` — radial gradient with `var(--ev-red)` dominant at 15-20% opacity
  - `.scene-03::before` — gradient blending red→purple
  - `.scene-04::before` — `var(--ev-purple)` dominant
  - `.scene-05::before` — gradient blending purple→blue
  - `.scene-06::before, .scene-07::before` — `var(--ev-blue)` dominant
  Each `::before` is `position: absolute; inset: 0; z-index: 0;` with the gradient, and content sits at `z-index: 1`.
- `.scene-content` wrapper inside each scene: `position: relative; z-index: 1; max-width: 1200px; width: 100%;`
- Typography classes:
  ```css
  .headline {
    font-family: var(--font-headline);
    font-size: clamp(48px, 8vw, 96px);
    font-weight: 900;
    text-transform: uppercase;
    line-height: 0.95;
    letter-spacing: -2px;
  }
  .subheadline {
    font-family: var(--font-headline);
    font-size: clamp(24px, 4vw, 44px);
    font-weight: 700;
    text-transform: uppercase;
    line-height: 1.1;
  }
  .stat-number {
    font-family: var(--font-headline);
    font-size: clamp(48px, 6vw, 80px);
    font-weight: 900;
    line-height: 1;
  }
  .body-text {
    font-size: 18px;
    line-height: 1.6;
    color: var(--text-secondary);
    max-width: 680px;
  }
  .label {
    font-size: 11px;
    text-transform: uppercase;
    letter-spacing: 3px;
    color: var(--text-secondary);
  }
  ```
- Scroll-triggered reveal animation classes (applied via JS later):
  ```css
  .reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.8s ease, transform 0.8s ease;
  }
  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }
  .reveal-delay-1 { transition-delay: 0.15s; }
  .reveal-delay-2 { transition-delay: 0.3s; }
  .reveal-delay-3 { transition-delay: 0.45s; }
  .reveal-delay-4 { transition-delay: 0.6s; }
  .reveal-delay-5 { transition-delay: 0.75s; }
  ```

**HTML structure:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>EV100 — Electro-Voice Centennial</title>
  <style>/* all CSS above */</style>
</head>
<body>
  <!-- Navigation (built in Task 2) -->

  <section class="scene scene-01" id="hero">
    <div class="scene-content"><!-- Task 3 --></div>
  </section>

  <section class="scene scene-02" id="opportunity">
    <div class="scene-content"><!-- Task 4 --></div>
  </section>

  <section class="scene scene-03" id="filter">
    <div class="scene-content"><!-- Task 5 --></div>
  </section>

  <section class="scene scene-04" id="vision">
    <div class="scene-content"><!-- Task 6 --></div>
  </section>

  <section class="scene scene-05" id="focus-map">
    <div class="scene-content"><!-- Task 7 --></div>
  </section>

  <section class="scene scene-06" id="artist-of-the-year">
    <div class="scene-content"><!-- Task 8 --></div>
  </section>

  <section class="scene scene-07" id="program">
    <div class="scene-content"><!-- Task 9 --></div>
  </section>

  <script>/* JS added in Task 2 */</script>
</body>
</html>
```

- [ ] **Step 3: Verify scaffold renders**

Open `site/index.html` in browser. Confirm:
- 7 full-height sections are present and scroll-snap works
- Gradient backgrounds shift from red-tinted to blue-tinted across sections
- Grain texture overlay is visible but subtle
- Dark background is #0D0D0D

```bash
open "/Users/vivaknievel/Documents/Claude/Projects/EV100 Project/site/index.html"
```

- [ ] **Step 4: Commit scaffold**

```bash
cd "/Users/vivaknievel/Documents/Claude/Projects/EV100 Project"
git add site/
git commit -m "feat: scaffold EV100 cinematic scroll site with CSS foundation"
```

---

## Task 2: Fixed left-side navigation + IntersectionObserver + scroll JS

**Files:**
- Modify: `site/index.html` (add nav HTML before first section, add JS at bottom)

This task adds the fixed vertical navigation with section labels, scroll-highlighting via IntersectionObserver, click-to-jump, and the reveal animation observer.

- [ ] **Step 1: Add nav HTML**

Insert before the first `<section>`, after `<body>`:

```html
<nav class="side-nav" id="sideNav">
  <a href="/" class="nav-logo">
    <img src="assets/ev-logo-white.svg" alt="Electro-Voice" class="nav-logo-img">
  </a>
  <div class="nav-track">
    <div class="nav-line"></div>
    <a href="#hero" class="nav-item active" data-section="hero">
      <span class="nav-dot"></span>
      <span class="nav-label">EV100</span>
    </a>
    <a href="#opportunity" class="nav-item" data-section="opportunity">
      <span class="nav-dot"></span>
      <span class="nav-label">The Opportunity</span>
    </a>
    <a href="#filter" class="nav-item" data-section="filter">
      <span class="nav-dot"></span>
      <span class="nav-label">The Filter</span>
    </a>
    <a href="#vision" class="nav-item" data-section="vision">
      <span class="nav-dot"></span>
      <span class="nav-label">The Vision</span>
    </a>
    <a href="#focus-map" class="nav-item" data-section="focus-map">
      <span class="nav-dot"></span>
      <span class="nav-label">Focus Map</span>
    </a>
    <a href="#artist-of-the-year" class="nav-item" data-section="artist-of-the-year">
      <span class="nav-dot"></span>
      <span class="nav-label">Artist of the Year</span>
    </a>
    <a href="#program" class="nav-item" data-section="program">
      <span class="nav-dot"></span>
      <span class="nav-label">The Program</span>
    </a>
  </div>
</nav>
```

- [ ] **Step 2: Add nav CSS**

Add to the `<style>` block:

```css
.side-nav {
  position: fixed;
  left: 40px;
  top: 0;
  bottom: 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
  z-index: 1000;
  gap: 0;
}
.nav-logo {
  position: fixed;
  top: 32px;
  left: 32px;
  z-index: 1001;
}
.nav-logo-img {
  height: 24px;
  width: auto;
  opacity: 0.8;
  transition: opacity 0.3s;
}
.nav-logo-img:hover {
  opacity: 1;
}
.nav-track {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 24px;
  padding-left: 6px;
}
.nav-line {
  position: absolute;
  left: 9px;
  top: 10px;
  bottom: 10px;
  width: 1px;
  background: rgba(255, 255, 255, 0.1);
}
.nav-item {
  display: flex;
  align-items: center;
  gap: 14px;
  text-decoration: none;
  position: relative;
  cursor: pointer;
}
.nav-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.25);
  transition: background 0.4s, box-shadow 0.4s, transform 0.4s;
  flex-shrink: 0;
}
.nav-label {
  font-family: var(--font-body);
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 2px;
  color: rgba(255, 255, 255, 0.3);
  transition: color 0.4s;
  white-space: nowrap;
}
.nav-item.active .nav-dot {
  background: var(--ev-red);
  box-shadow: 0 0 12px rgba(237, 28, 36, 0.5);
  transform: scale(1.4);
}
.nav-item.active .nav-label {
  color: rgba(255, 255, 255, 0.9);
}
.nav-item:hover .nav-label {
  color: rgba(255, 255, 255, 0.7);
}
```

Also update the active dot color to shift with the gradient. Add these overrides:
```css
.nav-item.active[data-section="hero"] .nav-dot,
.nav-item.active[data-section="opportunity"] .nav-dot {
  background: var(--ev-red);
  box-shadow: 0 0 12px rgba(237, 28, 36, 0.5);
}
.nav-item.active[data-section="filter"] .nav-dot {
  background: #b906ef;
  box-shadow: 0 0 12px rgba(185, 6, 239, 0.5);
}
.nav-item.active[data-section="vision"] .nav-dot {
  background: var(--ev-purple);
  box-shadow: 0 0 12px rgba(103, 6, 239, 0.5);
}
.nav-item.active[data-section="focus-map"] .nav-dot {
  background: #3c6fd8;
  box-shadow: 0 0 12px rgba(60, 111, 216, 0.5);
}
.nav-item.active[data-section="artist-of-the-year"] .nav-dot,
.nav-item.active[data-section="program"] .nav-dot {
  background: var(--ev-blue);
  box-shadow: 0 0 12px rgba(30, 160, 210, 0.5);
}
```

- [ ] **Step 3: Add JavaScript**

Add inside `<script>` at end of body:

```javascript
// --- Navigation scroll highlighting ---
const navItems = document.querySelectorAll('.nav-item');
const sections = document.querySelectorAll('.scene');

const navObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      navItems.forEach(item => item.classList.remove('active'));
      const activeItem = document.querySelector(`.nav-item[data-section="${entry.target.id}"]`);
      if (activeItem) activeItem.classList.add('active');
    }
  });
}, { threshold: 0.5 });

sections.forEach(section => navObserver.observe(section));

// --- Click to jump ---
navItems.forEach(item => {
  item.addEventListener('click', (e) => {
    e.preventDefault();
    const targetId = item.getAttribute('data-section');
    const target = document.getElementById(targetId);
    if (target) target.scrollIntoView({ behavior: 'smooth' });
  });
});

// --- Scroll-triggered reveals ---
const revealObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
    }
  });
}, { threshold: 0.15 });

document.querySelectorAll('.reveal').forEach(el => revealObserver.observe(el));
```

- [ ] **Step 4: Verify nav works**

Open in browser. Confirm:
- Logo appears top-left
- Side nav dots and labels are visible, vertically centered
- Clicking a nav item scrolls to that section
- Active dot highlights and shifts color as you scroll through sections
- Connecting line is visible between dots

- [ ] **Step 5: Commit**

```bash
cd "/Users/vivaknievel/Documents/Claude/Projects/EV100 Project"
git add site/index.html
git commit -m "feat: add fixed side navigation with scroll highlighting"
```

---

## Task 3: Scene 01 — Hero (EV100 title)

**Files:**
- Modify: `site/index.html` (Scene 01 content)

- [ ] **Step 1: Add hero content**

Replace the Scene 01 `<div class="scene-content">` contents:

```html
<div class="hero-title">
  <span class="hero-ev">EV</span><span class="hero-100">100</span>
</div>
```

- [ ] **Step 2: Add hero CSS**

```css
.scene-01 {
  justify-content: center;
  align-items: center;
}
.scene-01::before {
  content: '';
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse at 20% 50%, rgba(237, 28, 36, 0.3) 0%, transparent 60%),
    radial-gradient(ellipse at 80% 30%, rgba(103, 6, 239, 0.2) 0%, transparent 60%),
    radial-gradient(ellipse at 60% 80%, rgba(30, 160, 210, 0.1) 0%, transparent 50%);
  z-index: 0;
  animation: heroGradientShift 12s ease-in-out infinite alternate;
}

@keyframes heroGradientShift {
  0% {
    background:
      radial-gradient(ellipse at 20% 50%, rgba(237, 28, 36, 0.3) 0%, transparent 60%),
      radial-gradient(ellipse at 80% 30%, rgba(103, 6, 239, 0.2) 0%, transparent 60%),
      radial-gradient(ellipse at 60% 80%, rgba(30, 160, 210, 0.1) 0%, transparent 50%);
  }
  100% {
    background:
      radial-gradient(ellipse at 40% 60%, rgba(237, 28, 36, 0.25) 0%, transparent 55%),
      radial-gradient(ellipse at 70% 20%, rgba(103, 6, 239, 0.25) 0%, transparent 65%),
      radial-gradient(ellipse at 30% 70%, rgba(30, 160, 210, 0.15) 0%, transparent 55%);
  }
}

.hero-title {
  font-family: var(--font-headline);
  font-weight: 900;
  font-size: clamp(120px, 20vw, 280px);
  line-height: 0.85;
  letter-spacing: -8px;
  text-align: center;
  position: relative;
  z-index: 1;
}
.hero-ev {
  display: block;
  color: rgba(255, 255, 255, 0.12);
  /* Large ghosted text like the deck cover */
}
.hero-100 {
  display: block;
  color: rgba(255, 255, 255, 0.12);
}

/* Slot for video background — uncomment when video is available */
/*
.scene-01 .video-bg {
  position: absolute;
  inset: 0;
  object-fit: cover;
  z-index: 0;
  opacity: 0.4;
}
*/
```

Note: The hero text uses the same ghosted/translucent treatment as the v5 deck cover. The gradient atmosphere behind it does the heavy lifting visually.

- [ ] **Step 3: Verify hero**

Open in browser. Confirm:
- EV100 text is massive and centered
- Gradient background animates subtly
- Text has the translucent/ghosted treatment matching the deck cover

- [ ] **Step 4: Commit**

```bash
git add site/index.html
git commit -m "feat: add Scene 01 hero with animated gradient"
```

---

## Task 4: Scene 02 — The Opportunity

**Files:**
- Modify: `site/index.html` (Scene 02 content + CSS)

- [ ] **Step 1: Add opportunity content**

Replace Scene 02 `<div class="scene-content">` contents:

```html
<p class="label reveal">The Opportunity</p>
<h2 class="headline reveal reveal-delay-1" style="margin-top: 16px;">THIS ISN'T A BIRTHDAY.<br>IT'S AN OPPORTUNITY.</h2>
<p class="body-text reveal reveal-delay-2" style="margin-top: 32px;">
  Centennials celebrate the company. But nobody outside the company cares.<br><br>
  The brands that won their centennials did the opposite — they made it about the people.
</p>
<div class="case-studies reveal reveal-delay-3" style="margin-top: 56px;">
  <div class="case-study">
    <div class="case-study-brand">OREO 100</div>
    <div class="stat-number" data-count="433">0</div>
    <div class="stat-suffix">M</div>
    <div class="stat-label">earned impressions</div>
    <p class="case-study-detail">100 days of real-time creative → more than any paid campaign in brand history.</p>
  </div>
  <div class="case-study">
    <div class="case-study-brand">HARLEY-DAVIDSON 100</div>
    <div class="stat-number" data-count="250">0</div>
    <div class="stat-suffix">,000</div>
    <div class="stat-label">riders given the stage</div>
    <p class="case-study-detail">A rally the company didn't headline — the community did.</p>
  </div>
</div>
<p class="body-text reveal reveal-delay-4" style="margin-top: 48px; font-style: italic; color: var(--text-primary);">
  EV100 is the moment Electro-Voice earns cultural relevance, floods the market with content, and becomes top-of-mind for the next generation.
</p>
```

- [ ] **Step 2: Add opportunity CSS**

```css
.case-studies {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 48px;
  margin-top: 56px;
}
.case-study {
  padding: 32px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 12px;
}
.case-study-brand {
  font-family: var(--font-headline);
  font-size: 13px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 3px;
  color: var(--ev-red);
  margin-bottom: 12px;
}
.stat-number {
  display: inline;
}
.stat-suffix {
  display: inline;
  font-family: var(--font-headline);
  font-size: clamp(48px, 6vw, 80px);
  font-weight: 900;
  line-height: 1;
}
.stat-label {
  font-size: 14px;
  text-transform: uppercase;
  letter-spacing: 2px;
  color: var(--text-secondary);
  margin-top: 8px;
}
.case-study-detail {
  font-size: 15px;
  line-height: 1.5;
  color: var(--text-secondary);
  margin-top: 16px;
}
```

- [ ] **Step 3: Add number count-up animation to JS**

Add to the `<script>` block:

```javascript
// --- Count-up animation for stat numbers ---
function animateCountUp(el) {
  const target = parseInt(el.getAttribute('data-count'));
  const duration = 1500;
  const start = performance.now();
  function update(now) {
    const elapsed = now - start;
    const progress = Math.min(elapsed / duration, 1);
    const eased = 1 - Math.pow(1 - progress, 3); // ease-out cubic
    el.textContent = Math.floor(target * eased).toLocaleString();
    if (progress < 1) requestAnimationFrame(update);
  }
  requestAnimationFrame(update);
}

const countObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting && !entry.target.dataset.counted) {
      entry.target.dataset.counted = 'true';
      animateCountUp(entry.target);
    }
  });
}, { threshold: 0.5 });

document.querySelectorAll('.stat-number[data-count]').forEach(el => countObserver.observe(el));
```

- [ ] **Step 4: Verify Scene 02**

Open in browser, scroll to section 2. Confirm:
- Headline reveals first, then body text, then case study cards
- Numbers count up when the section enters view
- Two case study cards side by side with stat callouts

- [ ] **Step 5: Commit**

```bash
git add site/index.html
git commit -m "feat: add Scene 02 The Opportunity with count-up stats"
```

---

## Task 5: Scene 03 — The Filter

**Files:**
- Modify: `site/index.html` (Scene 03 content + CSS)

- [ ] **Step 1: Add filter content**

Replace Scene 03 `<div class="scene-content">` contents:

```html
<p class="label reveal">The Creative Filter</p>
<div class="filter-words">
  <h2 class="filter-word reveal">FUTURE-FOCUSED.</h2>
  <h2 class="filter-word reveal reveal-delay-2">PEOPLE-CENTERED.</h2>
  <h2 class="filter-word reveal reveal-delay-4">GENUINELY ORIGINAL.</h2>
</div>
<p class="body-text reveal reveal-delay-5" style="margin-top: 48px;">
  These are the three tests for every decision in the program. Every activation, every piece of content, every partnership gets measured against them.
</p>
<p class="filter-question reveal reveal-delay-5" style="margin-top: 32px;">
  <em>Does this story center a creator — or does it center us?</em><br>
  <span style="color: var(--text-secondary);">If it centers us, it goes back.</span>
</p>
```

- [ ] **Step 2: Add filter CSS**

```css
.filter-words {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-top: 24px;
}
.filter-word {
  font-family: var(--font-headline);
  font-size: clamp(40px, 7vw, 88px);
  font-weight: 900;
  text-transform: uppercase;
  line-height: 1.05;
  letter-spacing: -2px;
  background: linear-gradient(135deg, var(--ev-red), var(--ev-purple));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.filter-question {
  font-size: 22px;
  line-height: 1.5;
  color: var(--text-primary);
}
```

- [ ] **Step 3: Verify Scene 03**

Open in browser, scroll to section 3. Confirm:
- Three words stack vertically and are massive
- Each word reveals sequentially with staggered delays
- Words have gradient text treatment (red→purple)
- The question below is visually set apart

- [ ] **Step 4: Commit**

```bash
git add site/index.html
git commit -m "feat: add Scene 03 The Filter with staggered word reveals"
```

---

## Task 6: Scene 04 — The Vision

**Files:**
- Modify: `site/index.html` (Scene 04 content + CSS)

- [ ] **Step 1: Add vision content**

Replace Scene 04 `<div class="scene-content">` contents:

```html
<h2 class="headline reveal" style="font-size: clamp(36px, 5vw, 64px);">EV100</h2>

<div class="goals-grid reveal reveal-delay-1" style="margin-top: 40px;">
  <div class="goal-card">
    <div class="label" style="color: var(--ev-red);">External Goal</div>
    <p class="goal-text">Become THE Top-of-Mind audio brand in 2027</p>
  </div>
  <div class="goal-card">
    <div class="label" style="color: var(--ev-purple);">Internal Goal</div>
    <p class="goal-text">Close one chapter, start a new one</p>
  </div>
</div>

<p class="vision-mantra reveal reveal-delay-2" style="margin-top: 40px;">
  Our Past is a lesson. Our Future is a direction.<br>
  <strong>It is all about living in the Moment.</strong>
</p>

<div class="word-clouds reveal reveal-delay-3" style="margin-top: 48px;">
  <div class="word-cloud">
    <div class="label" style="margin-bottom: 16px;">What We Say</div>
    <div class="cloud-words" id="cloudWeSay"></div>
  </div>
  <div class="word-cloud-gap">
    <div class="gap-arrow">→</div>
  </div>
  <div class="word-cloud">
    <div class="label" style="margin-bottom: 16px;">What They Feel</div>
    <div class="cloud-words" id="cloudTheyFeel"></div>
  </div>
</div>

<p class="body-text reveal reveal-delay-4" style="margin-top: 40px; font-size: 15px;">
  <strong style="color: var(--text-primary);">The gap:</strong> We talk about content, campaigns, and product. They care about trust, belonging, and meaning. EV100 bridges this by centering human stories — not corporate milestones.
</p>
```

- [ ] **Step 2: Add vision CSS**

```css
.goals-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 32px;
}
.goal-card {
  padding: 28px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 12px;
}
.goal-text {
  font-family: var(--font-headline);
  font-size: 22px;
  font-weight: 700;
  margin-top: 12px;
  line-height: 1.3;
}
.vision-mantra {
  font-size: 20px;
  line-height: 1.5;
  color: var(--text-secondary);
  text-align: center;
}
.vision-mantra strong {
  color: var(--text-primary);
}
.word-clouds {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  gap: 24px;
  align-items: center;
}
.word-cloud {
  padding: 24px;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 12px;
}
.cloud-words {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
.cloud-word {
  padding: 6px 14px;
  border-radius: 20px;
  font-size: 13px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
  background: rgba(255, 255, 255, 0.05);
  color: var(--text-secondary);
  transition: opacity 0.6s, transform 0.6s;
}
.word-cloud-gap {
  display: flex;
  align-items: center;
  justify-content: center;
}
.gap-arrow {
  font-size: 32px;
  color: rgba(255, 255, 255, 0.2);
}
```

- [ ] **Step 3: Add word cloud JS**

Add to `<script>`:

```javascript
// --- Word clouds ---
const weSayWords = ['CONTENT', 'BRAND', 'PRODUCT', 'CAMPAIGN', 'EVENTS', 'STORYTELLING', 'SOCIAL', 'HISTORY', 'HERITAGE', 'CENTENNIAL', 'CELEBRATION', 'INNOVATION'];
const theyFeelWords = ['BELONGING', 'TRUST', 'MEANING', 'MUSIC', 'MOMENTS', 'RESPECT', 'CRAFT', 'FUTURE', 'COMMUNITY', 'PASSION', 'EXPERIENCE', 'ARTISTS'];

function populateCloud(containerId, words) {
  const container = document.getElementById(containerId);
  words.forEach((word, i) => {
    const el = document.createElement('span');
    el.className = 'cloud-word';
    el.textContent = word;
    el.style.opacity = '0';
    el.style.transform = 'translateY(10px)';
    el.style.transitionDelay = `${i * 0.08}s`;
    container.appendChild(el);
  });
}

populateCloud('cloudWeSay', weSayWords);
populateCloud('cloudTheyFeel', theyFeelWords);

// Animate cloud words when section is visible
const cloudObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.querySelectorAll('.cloud-word').forEach(w => {
        w.style.opacity = '1';
        w.style.transform = 'translateY(0)';
      });
    }
  });
}, { threshold: 0.3 });

document.querySelectorAll('.word-clouds').forEach(el => cloudObserver.observe(el));
```

- [ ] **Step 4: Verify Scene 04**

Open in browser, scroll to section 4. Confirm:
- Goals display in two columns
- Mantra text is centered
- Word clouds populate and animate in with staggered delays
- Gap insight text appears at bottom

- [ ] **Step 5: Commit**

```bash
git add site/index.html
git commit -m "feat: add Scene 04 The Vision with animated word clouds"
```

---

## Task 7: Scene 05 — The Focus Map

**Files:**
- Modify: `site/index.html` (Scene 05 content + CSS)

- [ ] **Step 1: Add focus map content**

Replace Scene 05 `<div class="scene-content">` contents:

```html
<p class="label reveal">Program Architecture</p>
<h2 class="subheadline reveal reveal-delay-1" style="margin-top: 16px;">FOCUS MAP</h2>

<div class="focus-map reveal reveal-delay-2" style="margin-top: 48px;">
  <!-- Story Layer -->
  <div class="focus-layer">
    <div class="layer-header">
      <span class="layer-type">Story</span>
    </div>
    <div class="layer-items">
      <div class="focus-item">Meet the Moments</div>
      <div class="focus-item">100 Stories</div>
      <div class="focus-item">EV Historians</div>
      <div class="focus-item">Human Stories</div>
    </div>
  </div>

  <!-- AOTY bridge -->
  <div class="focus-bridge reveal reveal-delay-3">
    <div class="bridge-line"></div>
    <div class="bridge-label">AOTY</div>
    <div class="bridge-line"></div>
  </div>

  <!-- Experience Layer -->
  <div class="focus-layer">
    <div class="layer-header">
      <span class="layer-type">Experience</span>
    </div>
    <div class="layer-items">
      <div class="focus-item highlight">AOTY Concerts</div>
      <div class="focus-item highlight">AOTY Summer Sessions</div>
      <div class="focus-item">Future of Audio Events</div>
      <div class="focus-item">Future of Audio Workshops</div>
      <div class="focus-item">Wall of Sound</div>
      <div class="focus-item">Future of Audio Community</div>
    </div>
  </div>

  <!-- Product Layer -->
  <div class="focus-layer">
    <div class="layer-header">
      <span class="layer-type">Product / Ecosystem</span>
    </div>
    <div class="layer-items">
      <div class="focus-item">Moments Product Videos</div>
      <div class="focus-item">AOTY Finalists</div>
      <div class="focus-item">Gen EV TikTok</div>
      <div class="focus-item">Gen EV</div>
    </div>
  </div>
</div>
```

- [ ] **Step 2: Add focus map CSS**

```css
.focus-map {
  display: flex;
  flex-direction: column;
  gap: 24px;
  width: 100%;
}
.focus-layer {
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 12px;
  padding: 24px;
}
.layer-header {
  margin-bottom: 16px;
}
.layer-type {
  font-family: var(--font-headline);
  font-size: 14px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 3px;
  color: var(--ev-purple);
}
.layer-items {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}
.focus-item {
  padding: 10px 20px;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 8px;
  font-size: 14px;
  font-weight: 500;
  color: var(--text-secondary);
  transition: border-color 0.3s, color 0.3s;
}
.focus-item.highlight {
  border-color: rgba(103, 6, 239, 0.3);
  color: var(--text-primary);
}
.focus-bridge {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 0 24px;
}
.bridge-line {
  flex: 1;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(103, 6, 239, 0.3), transparent);
}
.bridge-label {
  font-family: var(--font-headline);
  font-size: 13px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 3px;
  color: var(--ev-purple);
}
```

- [ ] **Step 3: Verify Scene 05**

Confirm the focus map renders as three tiered layers with AOTY bridging between them. Items display as pill-shaped tags within each layer.

- [ ] **Step 4: Commit**

```bash
git add site/index.html
git commit -m "feat: add Scene 05 Focus Map with layered program architecture"
```

---

## Task 8: Scene 06 — Artist of the Year

**Files:**
- Modify: `site/index.html` (Scene 06 content + CSS)

- [ ] **Step 1: Add AOTY content**

Replace Scene 06 `<div class="scene-content">` contents. Note: this section has more content than a single viewport — allow it to scroll internally by adjusting `.scene-06` to `min-height: 100vh; height: auto;` and keeping `scroll-snap-align: start`.

```html
<p class="label reveal">What EV100 Looks Like</p>
<h2 class="headline reveal reveal-delay-1" style="margin-top: 16px; font-size: clamp(36px, 6vw, 72px);">ARTIST OF THE YEAR</h2>
<p class="subheadline reveal reveal-delay-1" style="margin-top: 8px; color: var(--ev-blue);">A GLOBAL COMPETITION</p>

<div class="aoty-badge reveal reveal-delay-2" style="margin-top: 40px;">
  <span>THE LIGHTNING BOLT</span>
</div>

<div class="filter-check reveal reveal-delay-2" style="margin-top: 32px;">
  <div class="filter-check-item">
    <span class="filter-check-label">Future-focused:</span>
    <span class="filter-check-text">We're surfacing the next generation, not replaying the past.</span>
  </div>
  <div class="filter-check-item">
    <span class="filter-check-label">People-centered:</span>
    <span class="filter-check-text">The artist is the entire story.</span>
  </div>
  <div class="filter-check-item">
    <span class="filter-check-label">Genuinely original:</span>
    <span class="filter-check-text">A centennial brand turning its biggest birthday into a platform for unknowns.</span>
  </div>
</div>

<p class="body-text reveal reveal-delay-3" style="margin-top: 32px; color: var(--text-primary);">
  A global open call inviting artists at any level, any genre to show the world what they sound like right now. Full production, stripped-back acoustic, a beat made in a bedroom, a live band in a warehouse — it doesn't matter how they get there. What matters is that the performance is theirs and it hits.
</p>

<div class="aoty-pipeline reveal reveal-delay-3" style="margin-top: 40px;">
  <div class="pipeline-step">
    <div class="pipeline-num">01</div>
    <div class="pipeline-text">Open Submissions</div>
  </div>
  <div class="pipeline-arrow">→</div>
  <div class="pipeline-step">
    <div class="pipeline-num">02</div>
    <div class="pipeline-text">Internal Curation</div>
  </div>
  <div class="pipeline-arrow">→</div>
  <div class="pipeline-step">
    <div class="pipeline-num">03</div>
    <div class="pipeline-text">Regional Showcases</div>
  </div>
  <div class="pipeline-arrow">→</div>
  <div class="pipeline-step">
    <div class="pipeline-num">04</div>
    <div class="pipeline-text">Fan Voting</div>
  </div>
  <div class="pipeline-arrow">→</div>
  <div class="pipeline-step">
    <div class="pipeline-num">05</div>
    <div class="pipeline-text">Independent Panel</div>
  </div>
  <div class="pipeline-arrow">→</div>
  <div class="pipeline-step">
    <div class="pipeline-num">06</div>
    <div class="pipeline-text">Global Finale</div>
  </div>
</div>

<div class="aoty-position reveal reveal-delay-4" style="margin-top: 40px;">
  <p class="body-text" style="font-size: 20px; color: var(--text-primary);">
    EV is the facilitator, never the judge. We build the stage. Fans and partners decide.
  </p>
  <p class="body-text" style="margin-top: 16px;">
    Content Engine: every submission is a piece of content. Every finalist has a story. The competition itself becomes a months-long narrative.
  </p>
  <p class="body-text" style="margin-top: 16px;">
    The Partnership: format designed for TV, streaming, label partners. Reach beyond our marketing budget.
  </p>
</div>

<p class="reveal reveal-delay-5" style="margin-top: 40px; font-size: 20px; font-style: italic; color: var(--text-primary);">
  That's one moment. EV100 is a year of them.
</p>
```

- [ ] **Step 2: Add AOTY CSS**

```css
.scene-06 {
  height: auto;
  padding-top: 120px;
  padding-bottom: 120px;
}
.aoty-badge {
  display: inline-block;
  padding: 10px 24px;
  border: 2px solid var(--ev-blue);
  border-radius: 4px;
  font-family: var(--font-headline);
  font-size: 14px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 4px;
  color: var(--ev-blue);
}
.filter-check {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.filter-check-item {
  font-size: 15px;
  line-height: 1.5;
}
.filter-check-label {
  font-weight: 700;
  color: var(--ev-blue);
}
.filter-check-text {
  color: var(--text-secondary);
}
.aoty-pipeline {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}
.pipeline-step {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 20px;
  background: rgba(30, 160, 210, 0.08);
  border: 1px solid rgba(30, 160, 210, 0.2);
  border-radius: 8px;
}
.pipeline-num {
  font-family: var(--font-headline);
  font-size: 11px;
  font-weight: 700;
  color: var(--ev-blue);
  opacity: 0.6;
}
.pipeline-text {
  font-size: 13px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
}
.pipeline-arrow {
  color: rgba(255, 255, 255, 0.2);
  font-size: 18px;
}
```

- [ ] **Step 3: Verify Scene 06**

Confirm:
- Lightning bolt badge renders
- Filter check items show three validation points
- Pipeline renders as a horizontal flow with arrows
- Section allows scrolling past one viewport if needed
- Closing italic line is visible

- [ ] **Step 4: Commit**

```bash
git add site/index.html
git commit -m "feat: add Scene 06 Artist of the Year with pipeline flow"
```

---

## Task 9: Scene 07 — The Program

**Files:**
- Modify: `site/index.html` (Scene 07 content + CSS)

- [ ] **Step 1: Add program content**

Replace Scene 07 `<div class="scene-content">` contents. This section also may need more than one viewport:

```html
<p class="label reveal">The Program</p>
<h2 class="subheadline reveal reveal-delay-1" style="margin-top: 16px;">HOW 2026–2027 UNFOLDS</h2>

<div class="timeline reveal reveal-delay-2" style="margin-top: 48px;">
  <div class="timeline-phase">
    <div class="timeline-marker"></div>
    <div class="timeline-period">H2 2026</div>
    <h3 class="timeline-title">CLOSE THE CHAPTER</h3>
    <p class="timeline-desc">Heritage storytelling wraps — 100 Stories on internal channels + LinkedIn. Employee submissions. Competition opens. Anticipation builds.</p>
  </div>
  <div class="timeline-phase">
    <div class="timeline-marker"></div>
    <div class="timeline-period">Q1 2027</div>
    <h3 class="timeline-title">THE CENTENNIAL OPENS</h3>
    <p class="timeline-desc">New brand identity launches through EV100. Regional showcases begin. Content engine at full velocity.</p>
  </div>
  <div class="timeline-phase">
    <div class="timeline-marker"></div>
    <div class="timeline-period">2027</div>
    <h3 class="timeline-title">FULL CENTENNIAL YEAR</h3>
    <p class="timeline-desc">Competition arc builds regional → global. EV residencies. Summer Sessions pop-ups. Weekly series. Product launches draft behind centennial energy. Global participation.</p>
  </div>
</div>

<div class="content-tiers reveal reveal-delay-3" style="margin-top: 56px;">
  <h3 class="label" style="margin-bottom: 20px;">Content Ecosystem</h3>
  <div class="tiers-grid">
    <div class="tier">
      <div class="tier-level">Flagship</div>
      <div class="tier-desc">Competition hero content</div>
    </div>
    <div class="tier">
      <div class="tier-level">Depth</div>
      <div class="tier-desc">Spotlight artists + BTS</div>
    </div>
    <div class="tier">
      <div class="tier-level">Breadth</div>
      <div class="tier-desc">Community stories + UGC</div>
    </div>
    <div class="tier">
      <div class="tier-level">Foundation</div>
      <div class="tier-desc">Heritage + internal</div>
    </div>
    <div class="tier">
      <div class="tier-level">Commerce</div>
      <div class="tier-desc">Product launches</div>
    </div>
  </div>
  <p class="body-text" style="margin-top: 24px; font-size: 15px;">
    Each tier has its own channel personality. The system produces volume. The filter ensures quality.
  </p>
</div>

<!-- External / Internal / Mixternal -->
<div class="ownership-split reveal reveal-delay-4" style="margin-top: 72px;">
  <h3 class="label" style="margin-bottom: 24px;">Program Ownership</h3>
  <div class="ownership-grid">
    <div class="ownership-col ownership-external">
      <div class="ownership-header" style="color: var(--ev-red);">EXTERNAL</div>
      <div class="ownership-items">
        <div class="ownership-lead">
          <span class="ownership-num">1.</span> "Artist of the Year" story
        </div>
        <div class="ownership-lead">
          <span class="ownership-num">2.</span> "Meet the Moments" campaign
        </div>
      </div>
      <ul class="ownership-details">
        <li>Full social media calendar</li>
        <li>Multi-channel storytelling</li>
        <li>High-volume of User-Generated Content</li>
        <li>"Moments" at the center; "Future" as a new direction; "Heritage" as supporting content</li>
      </ul>
    </div>

    <div class="ownership-col ownership-mixternal">
      <div class="ownership-header" style="color: var(--ev-purple);">MIXTERNAL</div>
    </div>

    <div class="ownership-col ownership-internal">
      <div class="ownership-header" style="color: var(--ev-blue);">INTERNAL</div>
      <div class="ownership-items">
        <div class="ownership-lead">
          <span class="ownership-num">1.</span> "100 Stories for 100 Years"
        </div>
        <div class="ownership-lead">
          <span class="ownership-num">2.</span> "Our Moments" campaign — internal &amp; HR-lead
        </div>
      </div>
      <ul class="ownership-details">
        <li>Regular town hall segments from mid-2026 onwards</li>
        <li>Content series and channel strategy allowing more spotlight on the Team</li>
        <li>Reward employee engagement</li>
      </ul>
    </div>
  </div>
</div>
```

- [ ] **Step 2: Add program CSS**

```css
.scene-07 {
  height: auto;
  padding-top: 120px;
  padding-bottom: 120px;
}
.timeline {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 32px;
  position: relative;
}
.timeline::before {
  content: '';
  position: absolute;
  top: 14px;
  left: 14px;
  right: 14px;
  height: 2px;
  background: linear-gradient(90deg, var(--ev-red), var(--ev-purple), var(--ev-blue));
  opacity: 0.3;
}
.timeline-phase {
  position: relative;
  padding-top: 40px;
}
.timeline-marker {
  position: absolute;
  top: 6px;
  left: 0;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: var(--ev-blue);
  border: 3px solid var(--bg-base);
  box-shadow: 0 0 12px rgba(30, 160, 210, 0.4);
}
.timeline-period {
  font-family: var(--font-headline);
  font-size: 13px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 3px;
  color: var(--ev-blue);
}
.timeline-title {
  font-family: var(--font-headline);
  font-size: 20px;
  font-weight: 900;
  text-transform: uppercase;
  margin-top: 8px;
  line-height: 1.2;
}
.timeline-desc {
  font-size: 15px;
  line-height: 1.6;
  color: var(--text-secondary);
  margin-top: 12px;
}
.tiers-grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 12px;
}
.tier {
  padding: 20px 16px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 8px;
  text-align: center;
}
.tier-level {
  font-family: var(--font-headline);
  font-size: 14px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 2px;
  color: var(--text-primary);
  margin-bottom: 8px;
}
.tier-desc {
  font-size: 13px;
  color: var(--text-secondary);
  line-height: 1.4;
}

/* External / Internal / Mixternal */
.ownership-grid {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  gap: 24px;
  align-items: stretch;
}
.ownership-col {
  padding: 28px;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 12px;
}
.ownership-mixternal {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 16px;
  background: rgba(103, 6, 239, 0.06);
  border-color: rgba(103, 6, 239, 0.2);
  writing-mode: vertical-rl;
  text-orientation: mixed;
  letter-spacing: 4px;
}
.ownership-header {
  font-family: var(--font-headline);
  font-size: 20px;
  font-weight: 900;
  text-transform: uppercase;
  letter-spacing: 3px;
  margin-bottom: 20px;
}
.ownership-items {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 20px;
}
.ownership-lead {
  font-size: 15px;
  font-weight: 600;
  color: var(--text-primary);
}
.ownership-num {
  color: var(--text-secondary);
  margin-right: 4px;
}
.ownership-details {
  list-style: none;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.ownership-details li {
  font-size: 14px;
  line-height: 1.5;
  color: var(--text-secondary);
  padding-left: 16px;
  position: relative;
}
.ownership-details li::before {
  content: '';
  position: absolute;
  left: 0;
  top: 8px;
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.2);
}
.ownership-external {
  border-color: rgba(237, 28, 36, 0.15);
}
.ownership-internal {
  border-color: rgba(30, 160, 210, 0.15);
}
```

- [ ] **Step 3: Verify Scene 07**

Confirm:
- Three timeline phases display horizontally with gradient connecting line
- Timeline markers (dots) are visible
- Content tiers display as 5-column grid below
- Closing note about filter/quality is readable

- [ ] **Step 4: Commit**

```bash
git add site/index.html
git commit -m "feat: add Scene 07 The Program with timeline and content tiers"
```

---

## Task 10: Polish — gradient backgrounds, responsive, final touches

**Files:**
- Modify: `site/index.html` (CSS refinements)

- [ ] **Step 1: Finalize all section gradient backgrounds**

Ensure each scene's `::before` has its gradient background defined. Add or refine:

```css
.scene-02::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse at 70% 40%, rgba(237, 28, 36, 0.15) 0%, transparent 60%);
  z-index: 0;
}
.scene-03::before {
  content: '';
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse at 30% 60%, rgba(237, 28, 36, 0.1) 0%, transparent 50%),
    radial-gradient(ellipse at 70% 30%, rgba(103, 6, 239, 0.15) 0%, transparent 50%);
  z-index: 0;
}
.scene-04::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse at 50% 50%, rgba(103, 6, 239, 0.15) 0%, transparent 60%);
  z-index: 0;
}
.scene-05::before {
  content: '';
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse at 40% 40%, rgba(103, 6, 239, 0.1) 0%, transparent 50%),
    radial-gradient(ellipse at 70% 60%, rgba(30, 160, 210, 0.12) 0%, transparent 50%);
  z-index: 0;
}
.scene-06::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse at 60% 30%, rgba(30, 160, 210, 0.15) 0%, transparent 60%);
  z-index: 0;
}
.scene-07::before {
  content: '';
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse at 30% 50%, rgba(30, 160, 210, 0.1) 0%, transparent 50%),
    radial-gradient(ellipse at 80% 70%, rgba(103, 6, 239, 0.08) 0%, transparent 50%);
  z-index: 0;
}
```

- [ ] **Step 2: Add basic responsive breakpoints**

```css
@media (max-width: 1024px) {
  .scene { padding: 60px 60px 60px 80px; }
  .case-studies { grid-template-columns: 1fr; }
  .goals-grid { grid-template-columns: 1fr; }
  .word-clouds { grid-template-columns: 1fr; }
  .word-cloud-gap { transform: rotate(90deg); }
  .timeline { grid-template-columns: 1fr; }
  .timeline::before { display: none; }
  .tiers-grid { grid-template-columns: repeat(3, 1fr); }
  .aoty-pipeline { justify-content: center; }
  .ownership-grid { grid-template-columns: 1fr; }
  .ownership-mixternal { writing-mode: horizontal-tb; padding: 12px 24px; }
}

@media (max-width: 768px) {
  .side-nav { display: none; }
  .scene { padding: 48px 24px; }
  .tiers-grid { grid-template-columns: 1fr 1fr; }
  .pipeline-arrow { display: none; }
  .aoty-pipeline { flex-direction: column; align-items: stretch; }
  .pipeline-step { justify-content: center; }
}
```

- [ ] **Step 3: Add EV footer branding**

Add before closing `</body>`:

```html
<footer class="site-footer">
  <img src="assets/ev-logo-white.svg" alt="Electro-Voice" style="height: 18px; opacity: 0.4;">
  <span class="footer-text">EV100 Centennial Program — Confidential</span>
</footer>
```

CSS:
```css
.site-footer {
  position: fixed;
  bottom: 24px;
  right: 32px;
  display: flex;
  align-items: center;
  gap: 16px;
  z-index: 1000;
}
.footer-text {
  font-size: 10px;
  text-transform: uppercase;
  letter-spacing: 2px;
  color: rgba(255, 255, 255, 0.25);
}
```

- [ ] **Step 4: Verify full site end-to-end**

Open in browser and scroll through all 7 sections. Confirm:
- Gradient journey is cohesive (red → purple → blue progression)
- All reveals trigger on scroll
- Nav highlights correctly for each section
- Responsive: resize to tablet and mobile, verify graceful degradation
- No content is cut off or overlapping
- Footer branding is visible but unobtrusive

- [ ] **Step 5: Commit**

```bash
git add site/index.html
git commit -m "feat: polish gradients, responsive breakpoints, footer branding"
```

---

## Task 11: Deploy to GitHub + Netlify

**Files:**
- Create: `site/README.md`

- [ ] **Step 1: Create README**

Create `site/README.md`:

```markdown
# EV100 — Electro-Voice Centennial

Cinematic scroll experience for the EV100 Eindhoven leadership presentation.

## Deploy

This is a static site — drag the `site/` folder to Netlify or push to GitHub with Netlify auto-deploy.

## Brand Context

EVDC Combined palette. See `docs/superpowers/specs/2026-04-12-ev100-eindhoven-site-design.md` for full spec.
```

- [ ] **Step 2: Push to GitHub**

```bash
cd "/Users/vivaknievel/Documents/Claude/Projects/EV100 Project"
git add site/
git commit -m "feat: EV100 cinematic scroll site ready for deploy"
```

Ask Mark to confirm the GitHub repo name and whether to create a new repo or push to the existing EV100 Project repo. Then:

```bash
git push origin main
```

- [ ] **Step 3: Deploy to Netlify**

Connect the GitHub repo to Netlify with:
- Base directory: `site`
- Build command: (none)
- Publish directory: `site`

Or use Netlify CLI:
```bash
npx netlify-cli deploy --dir=site --prod
```

- [ ] **Step 4: Verify live site**

Open the Netlify URL. Walk through all 7 sections. Confirm everything works on the live deployment.

- [ ] **Step 5: Final commit with deploy URL**

Update README with the live Netlify URL, commit, and push.
