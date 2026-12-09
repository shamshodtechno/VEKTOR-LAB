Faylni ko'rib chiqdim — bu VEKTOR LAB Experiments Hub: Three.js va GLSL shader'lar bilan yozilgan bir faylli WebGL portfolio sahifasi. Endi shu loyiha uchun GitHub'ga mos README tayyorlayman.

# VEKTOR LAB — Experiments Hub

A single-file WebGL portfolio piece: a curved gallery of ten creative-code experiments, viewed through a virtual glass slab.

The whole experience lives in one `index.html` — no build step, no framework, just custom GLSL shaders and vanilla JavaScript on top of Three.js.

---

## Features

- **Curved infinite gallery** — 10 experiment cards repeated in a seamless loop, laid out along a curved strip with eased inertia on scroll and drag.
- **Glass slab post-processing** — the scene is rendered to a render target, then refracted through a rounded glass viewport with chromatic RGB sampling, drifting RGB edge lights, and a soft inner rim.
- **List / Grid mode** — toggle between the curved strip and a 5×2 grid; cards morph between the two layouts with a dithered reveal.
- **Detail overlay** — click any card to open a full-screen detail view with a block-based dither transition, experiment number, title, and description.
- **Live title scramble** — the headline scrambles into random codes while scrolling and settles on the focused experiment's name.
- **Background palette** — switch between five background tints (black, red, green, yellow, blue) with smooth color interpolation.
- **Procedural SFX** — optional WebAudio blips (toggle in the footer) for focus changes, clicks, and jumps.
- **Cross video** — a looping video whose playback rate follows scroll velocity.
- **Keyboard & pointer support** — arrows to navigate, drag or wheel to scroll, `Esc` to close, click/`Enter` to open.
- **Responsive** — dedicated mobile layout below 760 px, capped device pixel ratio, and `prefers-reduced-motion` support.

## Controls

| Action            | Input                          |
| ----------------- | ------------------------------ |
| Scroll gallery    | Mouse wheel / drag             |
| Previous / next   | `←` `↑` / `→` `↓`              |
| Open experiment   | Click a card                   |
| Close overlay     | `Esc` or `CLOSE`               |
| Toggle layout     | `LIST/GRID` button             |
| Change background | Palette buttons (bottom right) |
| Toggle sound      | `SFX` button                   |

## Tech stack

- **Three.js r128** (via CDN) for rendering
- **Custom GLSL** vertex/fragment shaders for the cards, background, and glass pass
- **Vanilla JavaScript** (ES6, IIFE, no dependencies beyond Three.js)
- **WebAudio API** for the sound effects
- **JetBrains Mono** via Google Fonts

## Getting started

No installation or build required:

```bash
# Option 1: just open the file
open index.html        # macOS
start index.html       # Windows

# Option 2: serve locally (recommended)
npx serve .
# or
python -m http.server
```

> **Note:** Three.js, the font, and the experiment images/video are loaded from external CDNs, so an internet connection is required.

## Project structure

```
.
├── index.html   # everything: markup, styles, shaders, and logic
└── README.md
```

All code is organized inside `index.html` in clear sections: data, renderer, shaders, layout helpers, sound, input, overlay, and the render loop.

## Customizing

- **Experiments** — edit the `EXP` array in the script: each entry is `[imageId, title, description]`.
- **Palette** — add or tweak entries in the `PALETTE` object and the matching buttons in `#palette`.
- **Card layout** — adjust `CARD_W`, `PITCH`, and `VIS` constants to change card size, spacing, and visible range.
- **Glass effect** — tune the rim, spread, and edge-light parameters in the glass fragment shader.

## Browser support

Works in current versions of Chrome, Edge, Firefox, and Safari. Requires WebGL.

## Credits

Designed and developed as part of a personal portfolio. Experiment imagery generated with AI image tooling and hosted on CDN.
Tayyor ✅ README fayl HTML faylingiz yoniga yozildi: C:\Users\User Studio\Documents\README.md

Undagi bo'limlar:

Features — egri galereya, shisha (glass) shader effekti, List/Grid rejimi, detail overlay, title scramble, palette, SFX va boshqalar
Controls — jadval ko'rinishida boshqaruv tugmalari
Tech stack — Three.js r128, GLSL shader'lar, vanilla JS, WebAudio
Getting started — loyihani qanday ochish/yurg'izish
Project structure va Customizing — tajribalarni, palette va layout sozlamalarini qanday o'zgartirish
Browser support va Credits
README ingliz tilida yozildi, chunki loyihangizning o'zi ham ingliz tilida (VEKTOR LAB, experiment nomlari) va GitHub portfolio uchun shunday kengroq auditoriyaga mos bo'ladi. Agar o'zbekcha versiyasini ham xohlasangiz — ayting, qilib beraman.

Ha, hammasi to'g'ri ✅

Commit message: Create README.md — yaxshi
Commit directly to the main branch tanlangan — sizga shu kerak
Shunchaki yashil Commit changes tugmasini bosing. Shundan keyin README repo sahifasida chiroyli ko'rinishda paydo bo'ladi.

Extended description bo'sh qolsa ham bo'ladi — majburiy emas.
