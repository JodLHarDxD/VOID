# VOID — A Cinematic Journal, Vol. I

> *Six frames. Six temperatures of dark. Each one a room you've stood in, briefly, before the light changed.*

A dark, scroll-driven cinematic website. No frameworks. No dependencies. Just HTML, CSS, and vanilla JavaScript.

---

## Scenes

| # | Title | Mood |
|---|-------|------|
| 00 | **Arrival** | Warm organic dark |
| 01 | **Encounter** | Cold monochrome fog |
| 02 | **Cosmos** | Deep space streaks |
| 03 | **Signal** | Glitch / identity decay |
| 04 | **Relics** | Warm dim archive |
| 05 | **Storm** | Blue-black blizzard |

---

## Features

- **Full-viewport video scenes** — each with its own atmospheric footage and editorial copy
- **Smooth audio crossfade** — background audio fades in/out with the scene transitions (ease-out cubic via `requestAnimationFrame`)
- **Sound toggle** — browser autoplay-policy compliant; audio unlocks on first user gesture
- **IntersectionObserver engine** — no scroll-jacking, no lerp fighting; scenes activate at 45% visibility
- **Video lazy-loading** — videos load on demand; next scene preloads when within 1 viewport
- **Custom cursor** — minimal ring with expand-on-hover
- **Film grain + vignette** — CSS SVG noise overlay and radial gradient, always on top
- **Side dot navigator** — clickable scene indicators with labels
- **Keyboard navigation** — arrow keys move between scenes
- **Scroll progress bar** — 1px top bar tracks position through the journal
- **Responsive** — mobile nav collapses, type scales with `clamp()`

---

## Stack

```
HTML · CSS · Vanilla JS
Fonts: Bebas Neue · DM Serif Display · DM Mono (Google Fonts)
```

No build step. Open `index.html` in a browser.

---

## Structure

```
void-site/
├── index.html        ← everything: markup, styles, scripts
├── 01-flower.mp4
├── 02-fog.mp4
├── 03-cosmos.mp4
├── 04-glitch.mp4
├── 05-relics.mp4
└── 06-blizzard.mp4
```

---

## Deploy to Netlify

1. Push this repository to GitHub.
2. In Netlify, choose **Add new site** → **Import an existing project**.
3. Select the repository and keep the defaults:
   - **Build command:** *(leave empty)*
   - **Publish directory:** `.`
4. Deploy.

`netlify.toml` is included so Netlify serves the project root as a static site.

---

*VOID / VOL.I / 2026 · END OF TRANSMISSION ◆*
