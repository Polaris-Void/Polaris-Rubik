<div align="center">

<img src="PREVIEW.png" alt="Polaris Rubik — night and day themes side by side (English UI)" width="100%">

English | [فارسی](README.FA.md)

**The interactive 3D Rubik's Cube that lives in a single file — six standard sizes, auto-solve, Persian & English, dark & light, every screen.**

Polaris Rubik is a complete, touch-first Rubik's Cube simulator that ships as **one `index.html` file**: no build step, no dependencies to install, no account, no telemetry — and **no network, ever**. The whole Three.js engine and every font are embedded in the file, so it runs 100% offline straight from a double-click. Drag a sticker to twist a layer, drag the background to orbit, pinch or scroll to zoom — the zoom eases smoothly — on a phone in one hand or on a 4K desktop. It speaks **فارسی and English** — one fixed shell, two native readings: not a single control moves while every text, digit and detail flips to its language — and boots **English** and **dark**, offering all **six official WCA cube sizes — 2×2 through 7×7**, a one-tap **auto-solver** with a live progress bar, a solve timer with per-size best records, **previous/next move navigation** (undo & redo), and a **night / day theme** (exactly two modes, never the device's opinion) that reaches all the way into the 3D lighting of the scene. Scrambles and auto-solves run as one fluid cascade, a dragged layer springs into its notch, and the whole motion layer honours `prefers-reduced-motion`. The interface language borrows Rastyar's design whole: chunky ink outlines, hard-offset shadows, frosted glass, a doodle field and drifting aurora.

[![release](https://img.shields.io/badge/release-v2.0.0-2ea44f)](https://github.com/Polaris-Void/Polaris-Rubik/releases)
[![three.js](https://img.shields.io/badge/three.js-r165%20%C2%B7%20embedded-3178c6)](#how-it-works)
[![WebGL 2](https://img.shields.io/badge/WebGL-2-e8710a)](#requirements)
[![offline](https://img.shields.io/badge/offline-one%20file%20%C2%B7%20zero%20network-2dd4bf)](#run)
[![telemetry](https://img.shields.io/badge/telemetry-none-0b7d72)](#privacy--permissions)
[![i18n](https://img.shields.io/badge/i18n-fa%20%C2%B7%20en-d4a72c)](#features)

</div>

---

*Polaris* is the North Star — the fixed point in a turning sky. A scrambled 3×3 has 43,252,003,274,489,856,000 possible states; whatever the cube does, Polaris Rubik is the point that never spins away.

## Why another cube simulator?

Most web cubes fall into one of two traps. The **demo trap**: a spinning showcase where you can look but barely touch — button-triggered turns, no real dragging, unusable on touch. The **app trap**: a framework project with a package.json per feature — clone, install, build, serve, and *then* maybe it works. Polaris Rubik refuses both:

| | Typical demo | Typical app | Polaris Rubik |
| :--- | :--- | :--- | :--- |
| Real layer dragging (raycast + snap) | rarely | sometimes | **always, touch-first** |
| Runs by opening a file, fully offline | — | no | **yes — one `index.html`, zero network** |
| Persian UI, real RTL | — | — | **native, with Persian digits** |
| Fits phone portrait without scrolling | — | sometimes | **reframed camera on every screen** |
| Six WCA sizes + auto-solve + timer + records | — | maybe | **built in, stored per size** |

## The drag model

The heart of Polaris Rubik is gesture fidelity — the cube should feel like it is under your finger, not behind a wall of buttons:

1. **Pointer down** — a raycast finds the cubie under the cursor; the camera quietly steps aside so the gesture belongs to the layer.
2. **Drag** — the two axes perpendicular to the touched face are the only legal turns; each one's screen-space tangent is projected and scored against your drag, and the winner rotates live under your finger — 1:1, with gain-tuned sensitivity.
3. **Release** — the layer springs onto the nearest 90° with a gentle back-ease that settles just past its notch and glides back; if the turn never crossed the 45° threshold it politely returns to zero.

Everything else — orbit, pinch-zoom, double-tap re-framing — lives on the background, so foreground and background never fight over a gesture.

## The auto-solver

The cube never forgets how it got here: **every executed move — the scramble included — is recorded** into a full history. Press the sparkle button and Polaris Rubik:

1. **Compresses** the history — but only where it is provably safe: moves merge and cancel solely inside a run of same-axis turns (same-axis rotations commute with each other), so a noisy path becomes a short one without ever changing where the cube ends up.
2. **Replays the inverse in reverse order** — layered rotations only undo backwards; the replay runs as one fluid cascade with a live progress bar in the status pill (2×2 finishes in a blink, 7×7 turns into a proper little show), and the arrival is verified against the real cube state before "Solved" is declared.
3. **Can be stopped mid-way** — the button becomes *Stop*; the history already holds the exact remaining way home, and a second press picks the solve right back up — even after manual turns or undos in between.

Both the compression and the reverse-order replay are brute-force-verified against a permutation model over thousands of random paths for every size from 2×2 to 7×7, and every solve is confirmed sticker-by-sticker — the "Solved" label can't lie.

Auto-solving earns no record — it is the cube performing, not you.

## What makes it different

- **One file, zero build, zero network** — markup, design system, i18n dictionary, the whole Three.js engine and all fonts live inside a single `index.html` (~1 MB); download it, double-click it, play — online or offline.
- **Six standard sizes, WCA-grade scrambles** — 2×2 to 7×7 with scramble depths that follow the official cube events (see the table below).
- **A shell that never moves** — 22 audited controls, one fixed footprint each: switching language swaps every label, digit and reading direction — English left-to-right, فارسی right-to-left — without a single box budging. Persian reads genuinely RTL *inside* the fixed chrome: the status dot leads at the reading start, the help sheet anchors its title on the reading side, and the numbers sit pixel-identical in both languages.
- **Dynamic camera framing** — on every resize, language switch or size change, the camera recomputes its distance so the cube always fits *between* the HUD — portrait phones included — and re-frames glide there instead of teleporting.
- **Smooth zoom & orbit** — the wheel eases the camera distance instead of stepping it, orbit motion is damped, and your zoom level survives re-frames and language switches.
- **Fluid motion everywhere** — scrambles and auto-solves run as one continuous cascade: turns chain on a single timeline at constant angular velocity, with slope-matched take-off and landing curves, so the cube never stutters between moves. A dragged layer springs a hair past its notch and settles, and the theme crossfades surfaces and 3D lighting together — all of it honours `prefers-reduced-motion`.
- **Adaptive resolution** — frame time is continuously smoothed; if the render slips below ~45 fps (heavy 7×7 on weak hardware) the pixel ratio steps down until it's fluid again, and climbs back when there is head-room. Big cubes also use a lighter shadow map.
- **Theme that reaches the scene** — night/day is not a CSS class swap: hemisphere, key and fill lights, shadow opacity, tone-mapping exposure and environment intensity are re-lit per theme, and the switch itself crossfades through the 3D world.
- **One typeface, properly Persian** — Vazirmatn is the entire voice of Polaris Rubik (embedded woff2, weights 400 / 600 / 800): brand, stats, status, keys and chips, Persian and Latin alike — one family, so every fixed width holds identically in both languages. Letter-spacing collapses to zero for the cursive script, numbers render as Persian digits (۰–۹) with the ٫ decimal separator, and the layout is mirrored via logical properties.
- **Honest records** — solving by rewinding your own scramble earns nothing; only a real solve after a real scramble is timed, counted and recorded — per cube size.

## Features

- **All six WCA cube sizes** — 2×2, 3×3, 4×4, 5×5, 6×6, 7×7 — one tap to rebuild, radial reassembly animation.
- **Auto-solve** — compressed inverse replay with progress bar, mid-solve stop/resume, celebration on arrival.
- **Touch-first gestures** — one finger on the cube turns a layer, one finger on the background orbits, two fingers pinch-zoom, wheel-zoom eases smoothly, double-click re-frames.
- **Solve timer & move counter** — the clock starts on your first turn after a scramble and stops the instant the cube is solved.
- **Best records per size** — best time and move count, stored locally per cube size, celebrated with a toast.
- **Undo & redo** — full move history with timeline navigation; `Ctrl+Z` / `Ctrl+Y` work too, and a fresh turn forks the timeline.
- **Confetti celebration** — 170 particles in the six cube colours burst from the centre on a real solve (respecting reduced-motion).
- **فارسی / English** — the entire UI, including ARIA labels, tooltips, digits and document title, switches live and persists — with every box staying exactly where it was. The language button wears its destination: **فارسی** while you are in English, **EN** in Persian.
- **Night / day theme, Rastyar's design language** — 2–2.5px ink outlines with hard-offset shadows that grow on hover and press down on click, frosted-glass cards, the doodle field, drifting aurora and floating glyphs (cube notation in English, Rastyar's punctuation in Persian). Nothing on the page can be selected — every surface behaves like a native control.
- **Keyboard complete** — `M` scramble, `A` auto-solve, `R` reset, `U`/`Ctrl+Z` previous move, `Y`/`Ctrl+Y` next move, `T` theme, `L` language, `?` help.
- **Accessible touches** — focus-visible outlines, `aria-pressed` size segments, polite live regions for status and toasts, reduced-motion support, WebGL-failure fallback.

## The six sizes — and their standards

The sizes and their scramble depths follow the **official World Cube Association cube events** (as generated by TNoodle, the WCA scramble program):

| Size | Pieces rendered | Scramble depth |
| :--- | :--- | :--- |
| 2×2 | 8 | ~10 moves — random-state scrambles average about ten quarter turns |
| 3×3 | 26 | ~20 moves — random-state scrambles average ≈19–21 moves |
| 4×4 | 56 | 45 moves — TNoodle default for the 4×4×4 event |
| 5×5 | 98 | 60 moves — TNoodle default for the 5×5×5 event |
| 6×6 | 152 | 80 moves — TNoodle default for the 6×6×6 event |
| 7×7 | 218 | 100 moves — TNoodle default for the 7×7×7 event |

Interior pieces are never built — 7×7 renders 218 cubies, not 343. The sticker colours follow the WCA scheme too: white opposite yellow, red opposite orange, blue opposite green.

## Run

Three ways, in order of simplicity:

1. **Just open it.** Download `index.html` and double-click — that's the whole app.
2. **Serve it locally.**
   ```bash
   git clone https://github.com/Polaris-Void/Polaris-Rubik.git
   cd Polaris-Rubik
   python3 -m http.server 8000
   # → http://localhost:8000
   ```
3. **GitHub Pages.** Settings → Pages → deploy from the `main` branch root; the repo needs nothing else — no workflow, no config.

<details>
<summary>No install — the ten-second path</summary>

Open `index.html` straight from this repository (the *Code* button → *Download ZIP*, or a raw-URL save), double-click the file, and you are playing. No internet connection is needed after the file is on your machine — the engine and the fonts travel inside it.
</details>

## Usage

<table>
<tr><th align="center">Dark — فارسی</th><th align="center">Light — فارسی</th><th align="center">Portrait — phone</th></tr>
<tr>
<td align="center"><img src="preview-dark.png" alt="Polaris Rubik in dark theme (Persian, RTL)" width="420"></td>
<td align="center"><img src="preview-light.png" alt="Polaris Rubik in light theme (Persian, RTL)" width="420"></td>
<td align="center"><img src="preview-mobile.png" alt="Polaris Rubik in phone-portrait framing" width="180"></td>
</tr>
</table>

**Gestures**

| Gesture | Action |
| :--- | :--- |
| Drag on the cube | Turn that layer (live, 1:1) |
| Drag on the background | Orbit the camera (damped, fluid) |
| Wheel / pinch | Zoom (smoothly eased) |
| Double-click the background | Re-frame the camera (glides) |

**Keyboard**

| Key | Action |
| :--- | :--- |
| `M` / `S` | Scramble |
| `A` | Auto-solve (press again to stop) |
| `R` | Reset to solved |
| `U` or `Ctrl+Z` | Previous move (undo) |
| `Y` or `Ctrl+Y` | Next move (redo) |
| `T` | Toggle theme (night ↔ day) |
| `L` | Switch language (fa ↔ en) |
| `?` / `H` | Toggle the help sheet |
| `Esc` | Close the help sheet |

**On-screen controls**

| Control | Where | What it does |
| :--- | :--- | :--- |
| Scramble | dock | WCA-depth random scramble, resets the clock |
| Auto-solve | dock (the big one) | Compressed inverse replay — tap again to stop mid-way |
| Previous / next | dock | Rewind and replay your own moves (undo / redo); a fresh turn forks the timeline |
| Reset | console, top right | Animates every piece back home |
| Help | header | Full gesture, keyboard & notes reference in the current language |
| Size segments (۲×۲…۷×۷) | console | Rebuild the cube at the chosen WCA size |

## How it works

1. **Boot script** in `<head>` reads the stored theme and language and stamps `<html>` attributes before first paint — no flash of wrong colours or wrong direction.
2. **Offline engine loader** — Three.js r165 and the three addons ship inside the file as plain-text blocks and are booted through blob-module imports; every woff2 font is a base64 `@font-face`. The app makes **zero network requests** from start to finish.
3. **Theme engine** holds exactly two modes — night and day, with night as the default; the device's preference is never consulted. Switching calls into the 3D layer to crossfade the scene's lighting.
4. **Cube builder** places cubies on a half-integer lattice (`snapPos` rounds to 0.5), skips every interior piece, and assigns the six WCA sticker materials only to exterior faces.
5. **Layer dragging** raycasts on pointer-down; on threshold, screen-space tangent projection picks the axis whose positive rotation best matches your drag; the layer pivots live.
6. **Snap & finalise** rounds the pivot to 90°, re-parents the layer, and de-drifts positions and quaternions back to the exact lattice so nothing ever accumulates error.
7. **One master timeline for scripted moves** — scrambles and auto-solves chain their turns inside a single tween: the finished layer and its successor are swapped within the same animation frame, so no frame is ever a stall; interior turns cruise at constant angular velocity while the first ramps up from rest and the last glides to rest, with slope-matched curves at both seams.
8. **Solve detection** checks every sticker's world direction against its own colour — size-agnostic, works for 2×2 through 7×7.
9. **Full history** is the exact path from solved to the current state — every executed layer move (scramble, player, undo, redo, solve) is appended. The auto-solver compresses it (merges only inside same-axis runs), inverts it **backwards** — the only order in which layered rotations undo — and replays it with a progress bar; a mid-solve stop leaves the remaining way home intact, so the next press simply continues. Undo rewinds a move onto a redo stack; redo replays it, and any fresh player turn clears the stack — classic timeline navigation, wired to the dock's prev/next pair.
10. **Timer & records** start on the first counted move after a scramble, stop on solve, and store the best per size in `localStorage`.
11. **Framing** measures the HUD's real rectangles and fits the bounding sphere into the *free* rectangle, shifting the camera aim so the cube centres in visible space — and the re-frame glides there, handing the camera back the moment you touch it.
12. **Smooth zoom** intercepts the wheel before OrbitControls and eases the camera distance exponentially; pinch zoom stays native and is adopted on the fly.
13. **Adaptive resolution** smooths frame time (EMA) and steps the pixel ratio between 1 and the device cap to keep 7×7 fluid; the shadow map halves for 6×6 and up.
14. **i18n** is a dictionary + `applyLang()` pass that re-renders every label, digit format and the document title on the fly — the shell itself never moves.
15. **Render loop** steps tweens, confetti and the timer, renders, and pauses completely when the tab is hidden.

## Project structure

```
Polaris-Rubik/
├── index.html                     ← the whole app (~1 MB — engine + fonts embedded, runs offline)
├── README.md · README.FA.md      ← this file, and its Persian twin
├── PREVIEW.png                    ← hero banner (night | day, English UI)
├── PREVIEW.FA.png                 ← hero banner (night | day, Persian UI)
├── preview-dark.png               ← dark-theme screenshot (Persian UI)
├── preview-light.png              ← light-theme screenshot (Persian UI)
├── preview-mobile.png             ← phone-portrait framing
└── assets/
    ├── logo.svg                   ← 512 mark — ink tile, six-colour grid cube, hard shadow
    ├── logo-512.png               ← rasterised mark
    ├── logo-wordmark.svg/.png     ← mark + POLARIS RUBIK wordmark
    └── favicon.svg                ← 32px tile
```

The favicon inside `index.html` is an inline data-URI twin of `assets/favicon.svg` — the logo travels with the file even when downloaded alone. Inside, the file is one labelled module:

```
index.html
├── <head> boot script             # stamps theme + language on <html> before first paint
├── <style> design system          # tokens, ink shadows, glass, aurora, doodle, reduced-motion
└── <script type="module">
    ├── 1 · i18n · storage · formatting      # dictionary, localStorage wrapper, Persian digits & formats
    ├── 2 · theme engine                     # night / day, nothing else — CSS vars + 3D crossfade
    ├── 3 · scene · materials · NxN cube · responsive camera
    ├── 4 · gestures                         # raycast layer-drag, orbit fallback, hover affordance
    ├── 5 · gameplay                         # tweens · flow sequencer · scramble · undo/redo · timer · best · celebration
    └── 6 · wiring                           # dock · size segments · help sheet · keyboard · render loop
```

## Privacy & permissions

Polaris Rubik makes **no network requests** and collects no data. Three kinds of keys live in `localStorage`, all namespaced `polarisRubik.*` — clear them from the browser at any time; nothing ever leaves the device:

| Key | What lives there |
| :--- | :--- |
| `polarisRubik.theme` | your theme choice — `dark` or `light` |
| `polarisRubik.lang` | your language choice — `fa` or `en` |
| `polarisRubik.best2` … `polarisRubik.best7` | best time + move count, one entry per cube size |

No permissions are requested, no service worker is registered, no cookie is set — the page is a plain local file that happens to be a game.

## Requirements

- Any modern browser with **WebGL 2** — Chrome/Edge 111+, Firefox 100+, Safari 16+ — desktop *and* mobile.
- Nothing else. No internet, no keyboard — every feature is reachable by touch.

## FAQ

**Does it work on my phone?**
That is the primary target. The camera re-frames for portrait screens, gestures are one-thumb friendly, and every button is at least 44 px. Adaptive resolution keeps even 7×7 fluid on modest hardware.

**What are the six modes?**
The six official WCA cube sizes — 2×2, 3×3, 4×4, 5×5, 6×6, 7×7 — each with its standard scramble depth. Switch them in the console strip.

**How does the auto-solver work? Is it a real solver?**
It is the honest kind: the cube remembers every move that got it into its state, so the solver compresses that history and walks it back — in the reverse order, which is the only order in which layered rotations actually undo. It works for every size, always terminates, verifies the final state sticker-by-sticker before claiming solved, and never pretends a scripted solve was yours — no record, nothing shareable.

**Can I stop the auto-solve?**
Yes — press the button (or `A`) again mid-solve. The cube stays wherever it stopped, and a second press resumes toward solved; manual turns or undos in between are fine too.

**Is it in Persian or English?**
Both — `L`, or the language button that wears its destination: **فارسی** while you are in English, **EN** in Persian. Your choice persists; first visit follows your browser language.

**Does switching language reshuffle the layout?**
Neither — the shell is deliberately fixed and both languages read honestly inside it: every control keeps its exact size and place in both languages (a 22-control geometry audit shows zero movement), English reads left-to-right, فارسی right-to-left, with the RTL details native — the status dot at the reading start, the help sheet's title anchored on the reading side — and stat boxes keep fixed footprints, so the numbers never shift while the labels swap.

**Why Persian digits ۰۱۲۳ in the counter?**
Because in the Persian interface, numbers are numbers — Vazirmatn renders real Persian digits with the ٫ decimal separator, tabular in the timer.

**Can I cheat the records?**
Rewinding to solved with Undo earns no record, and solves under 4 moves are not recorded. Beyond that, records are casual self-tracking — this is a toy, not a leaderboard.

**Where are my best times stored?**
In `localStorage`, per cube size — your 3×3 record never competes with your 7×7.

**Does it teach me how to solve?**
Not yet — it is a faithful simulator: scramble, timer, undo, auto-solve, records. A hint layer is on the roadmap, not in the box.

**The cube looks too small / too large.**
Scroll or pinch to zoom freely; double-click the background to re-frame perfectly at any time.

**Does it work offline?**
Completely. The Three.js engine and every font are embedded in the file (that is most of its ~1 MB), and the app issues zero network requests from start to finish. Double-click it from a USB stick on a plane — it just works.

**Why one HTML file?**
Because the best toy is the one you can carry: one file, no build, no server, no ceremony — mail it, fork it, host it anywhere.

## Roadmap

The core is shipped: six WCA sizes, the auto-solver, two languages, two theme modes (night / day), the full gesture set, fluid-motion layer, timer, records, undo/redo navigation — and a fully offline single file. Nothing beyond that is promised — the natural next steps, in rough order of temptation: a real hint/solver layer for 3×3, per-session statistics history, and gamepad or notated-input support. Issues vote louder than plans.

## Security

Found a vulnerability? Please report it through the [Issues](https://github.com/Polaris-Void/Polaris-Rubik/issues) tab with details and a reproduction; reports are welcome and handled with care.

## Acknowledgements

- **[Three.js](https://threejs.org)** — the renderer, `OrbitControls`, `RoundedBoxGeometry` and `RoomEnvironment` do the heavy lifting.
- **[Vazirmatn](https://github.com/rastikerdar/vazirmatn)** by Saber Rastikerdar — the single voice of Polaris Rubik: every text, in both languages.
- **[Rastyar](https://github.com/Polaris-Void/Rastyar)** — the browser extension whose design language Polaris Rubik borrows and extends: glass cards, hard-offset ink shadows, drifting aurora, and the crimson · cyan · gold accent trio.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
