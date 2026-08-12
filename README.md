# mayuravatare.dev — portfolio

Single-page portfolio for Mayur Avatare, Platform Engineer.

## What it is

One `index.html`. No build step, no framework, no bundler — open it and it runs.

- **Hero** — the name is rasterised to an offscreen canvas, sampled into ~25k particles,
  and spring-pulled into the letterforms on load. The cursor repels them; displacement
  from target drives colour, so disturbance runs hot.
- **Scroll** — the same particles dissolve out of the name into a dispersed constellation
  that stays behind the whole page. One system, not a hero gimmick.
- **Cards** — CSS 3D tilt toward the cursor with a tracked specular highlight.
- Type is [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque)
  and JetBrains Mono, both self-hosted.

## Run locally

```bash
python3 -m http.server 8899
# http://localhost:8899
```

A plain static server is required — the page uses ES modules and `fetch`-backed fonts,
which `file://` blocks.

## Layout

```
index.html            markup, styles and the particle system
vendor/three.module.js  three.js r160, vendored (no CDN, no npm)
fonts/*.woff2         self-hosted Bricolage Grotesque + JetBrains Mono
```

## Accessibility

- The real `<h1>` stays in the DOM and is only visually hidden once the particle field
  initialises — a WebGL failure still renders a normal headline.
- `prefers-reduced-motion` disables the animation loop, tilt, marquee and reveals.
- The custom cursor is hidden on touch devices.
