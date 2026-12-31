<div align="center">

<img src="PREVIEW.png" alt="Polaris Rubik — the 3D cube in the night (dark) theme (English UI)" width="100%">

English | [فارسی](README.FA.md)

**The interactive 3D Rubik's Cube that lives in a single file — six standard sizes, auto-solve, Persian & English, dark & light, every screen.**

Polaris Rubik is a complete, touch-first Rubik's Cube simulator that ships as **one `index.html` file**: no build step, no dependencies to install, no account, no telemetry — and **no network, ever**. The whole Three.js engine and every font are embedded in the file, so it runs 100% offline straight from a double-click. Drag a sticker to twist a layer, drag the background to orbit, pinch or scroll to zoom — the zoom eases smoothly — on a phone in one hand or on a 4K desktop. It speaks **فارسی and English** — one fixed shell, two native readings: not a single control moves while every text, digit and detail flips to its language — and boots **English** and **dark**, offering all **six official WCA cube sizes — 2×2 through 7×7**, a one-tap **auto-solver** with a live progress bar, a solve timer with per-size best records, **previous/next move navigation** (undo & redo), and a **night / day theme** (exactly two modes, never the device's opinion) that reaches all the way into the 3D lighting of the scene. Scrambles and auto-solves run as one fluid cascade, a dragged layer springs into its notch, and the whole motion layer honours `prefers-reduced-motion`. The interface language borrows Rastyar's design whole: chunky ink outlines, hard-offset shadows, frosted glass, a doodle field and drifting aurora.

**V6 · 6 WCA sizes (2×2–7×7) · ≈941 KiB**

[![offline 100%](https://img.shields.io/badge/offline-100%25-0b7d72)](#privacy--permissions)
[![one HTML file](https://img.shields.io/badge/file-one%20HTML-2dd4bf)](#run)
[![no telemetry](https://img.shields.io/badge/telemetry-none-0b7d72)](#privacy--permissions)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-2ea44f)](#how-it-works)
[![Persian and English](https://img.shields.io/badge/i18n-fa%20%C2%B7%20en-d4a72c)](#features)
[![Apache 2.0 license](https://img.shields.io/badge/license-Apache--2.0-blue)](#license)

**▶ [Play online](https://polaris-void.github.io/Polaris-Rubik/#lang=en)** · **⬇ [Download Polaris-Rubik.html (V6)](https://github.com/Polaris-Void/Polaris-Rubik/releases/download/V6/Polaris-Rubik.html)** · [Features](#features) · [Run](#run) · [How it works](#how-it-works)

</div>

---

*Polaris* is the North Star — the fixed point in a turning sky. A scrambled 3×3 has 43,252,003,274,489,856,000 possible states; whatever the cube does, Polaris Rubik is the point that never spins away.


## Dark & light

Both themes, side by side — your choice, remembered.

<p align="center"><img src="PREVIEW-THEMES.png" alt="Dark and light themes" width="100%"></p>

## Why another cube simulator?

Most web cubes fall into one of two traps. The **demo trap**: a spinning showcase where you can look but barely touch — button-triggered turns, no real dragging, unusable on touch. The **app trap**: a framework project with a package.json per feature — clone, install, build, serve, and *then* maybe it works. Polaris Rubik refuses both:

<table width="100%">
<thead><tr><th align="left"></th><th align="left">Typical demo</th><th align="left">Typical app</th><th align="left">Polaris Rubik</th></tr></thead>
<tbody>
<tr><td align="left">Real layer dragging (raycast + snap)</td><td align="left">rarely</td><td align="left">sometimes</td><td align="left"><strong>always, touch-first</strong></td></tr>
<tr><td align="left">Runs by opening a file, fully offline</td><td align="left">—</td><td align="left">no</td><td align="left"><strong>yes — one <code>index.html</code>, zero network</strong></td></tr>
<tr><td align="left">Persian UI, real RTL</td><td align="left">—</td><td align="left">—</td><td align="left"><strong>native, with Persian digits</strong></td></tr>
<tr><td align="left">Fits phone portrait without scrolling</td><td align="left">—</td><td align="left">sometimes</td><td align="left"><strong>reframed camera on every screen</strong></td></tr>
<tr><td align="left">Six WCA sizes + auto-solve + timer + records</td><td align="left">—</td><td align="left">maybe</td><td align="left"><strong>built in, stored per size</strong></td></tr>
</tbody></table>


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

Every solve is confirmed sticker-by-sticker against the real cube state before it is declared — the "Solved" label can't lie.

Auto-solving earns no record — it is the cube performing, not you.

## What makes it different

- **One file, zero build, zero network** — markup, design system, i18n dictionary, the whole Three.js engine and all fonts live inside a single `index.html` (≈941 KiB); download it, double-click it, play — online or offline.
- **Six standard WCA sizes, honest scrambles** — 2×2 to 7×7 with scramble lengths close to the official depths (see the table below). The scramble itself is random-move (quarter and half turns), not an official WCA random-state scramble.
- **A shell that never moves** — every control with one fixed footprint: switching language swaps every label, digit and reading direction — English left-to-right, فارسی right-to-left — without a single box budging. Persian reads genuinely RTL *inside* the fixed chrome: the status dot leads at the reading start, the help sheet anchors its title on the reading side, and the numbers sit pixel-identical in both languages.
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
- **Confetti celebration** — 170 particles in the cube-and-accent colours burst from the centre on a real solve (respecting reduced-motion).
- **فارسی / English** — the entire UI, including ARIA labels, tooltips, digits and document title, switches live and persists — with every box staying exactly where it was. The language button wears its destination: **فارسی** while you are in English, **EN** in Persian.
- **Night / day theme, Rastyar's design language** — 2–2.5px ink outlines with hard-offset shadows that grow on hover and press down on click, frosted-glass cards, the doodle field, drifting aurora and floating glyphs (cube notation in English, Rastyar's punctuation in Persian). Nothing on the page can be selected — every surface behaves like a native control.
- **Keyboard complete** — `M` scramble, `A` auto-solve, `R` reset, `U`/`Ctrl+Z` previous move, `Y`/`Ctrl+Y` next move, `T` theme, `L` language, `?` help.
- **Accessible touches** — focus-visible outlines, `aria-pressed` size segments, polite live regions for status and toasts, reduced-motion support, WebGL-failure fallback.

## The six sizes — and their standards

The sizes are the six **official World Cube Association cube sizes**, and the scramble lengths below are close to the official depths. The scrambles themselves are generated as random moves (including 180° turns) — they are **not** official WCA random-state scrambles of the kind TNoodle produces:

<table width="100%">
<thead><tr><th align="left">Size</th><th align="left">Pieces rendered</th><th align="left">Scramble depth</th></tr></thead>
<tbody>
<tr><td align="left">2×2</td><td align="left">8</td><td align="left">10 random moves (official random-state scrambles average about ten)</td></tr>
<tr><td align="left">3×3</td><td align="left">26</td><td align="left">20 random moves (official random-state scrambles average ≈19–21)</td></tr>
<tr><td align="left">4×4</td><td align="left">56</td><td align="left">45 random moves — the TNoodle default length for 4×4×4</td></tr>
<tr><td align="left">5×5</td><td align="left">98</td><td align="left">60 random moves — the TNoodle default length for 5×5×5</td></tr>
<tr><td align="left">6×6</td><td align="left">152</td><td align="left">80 random moves — the TNoodle default length for 6×6×6</td></tr>
<tr><td align="left">7×7</td><td align="left">218</td><td align="left">100 random moves — the TNoodle default length for 7×7×7</td></tr>
</tbody></table>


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
3. **Play online.** [polaris-void.github.io/Polaris-Rubik](https://polaris-void.github.io/Polaris-Rubik/#lang=en) — GitHub Pages serves this same file from the `main` branch root; the repo needs nothing else — no workflow, no config.

<details>
<summary>No install — the ten-second path</summary>

Take the `Polaris-Rubik.html` asset from the **V6** release, or `index.html` straight from this repository (the *Code* button → *Download ZIP*, or a raw-URL save), double-click the file, and you are playing. No internet connection is needed after the file is on your machine — the engine and the fonts travel inside it.
</details>

## Usage

<table width="100%">
<tr><th align="center">English — night theme</th><th align="center">فارسی — تم شب</th></tr>
<tr>
<td align="center"><img src="PREVIEW.png" alt="Polaris Rubik in the night theme (English UI)" width="100%"></td>
<td align="center"><img src="PREVIEW.FA.png" alt="پولاریس روبیک در تم شب (رابط فارسی)" width="100%"></td>
</tr>
</table>

**Gestures**

<table width="100%">
<thead><tr><th align="left">Gesture</th><th align="left">Action</th></tr></thead>
<tbody>
<tr><td align="left">Drag on the cube</td><td align="left">Turn that layer (live, 1:1)</td></tr>
<tr><td align="left">Drag on the background</td><td align="left">Orbit the camera (damped, fluid)</td></tr>
<tr><td align="left">Wheel / pinch</td><td align="left">Zoom (smoothly eased)</td></tr>
<tr><td align="left">Double-click the background</td><td align="left">Re-frame the camera (glides)</td></tr>
</tbody></table>


**Keyboard**

<table width="100%">
<thead><tr><th align="left">Key</th><th align="left">Action</th></tr></thead>
<tbody>
<tr><td align="left"><code>M</code> / <code>S</code></td><td align="left">Scramble</td></tr>
<tr><td align="left"><code>A</code></td><td align="left">Auto-solve (press again to stop)</td></tr>
<tr><td align="left"><code>R</code></td><td align="left">Reset to solved</td></tr>
<tr><td align="left"><code>U</code> or <code>Ctrl+Z</code></td><td align="left">Previous move (undo)</td></tr>
<tr><td align="left"><code>Y</code> or <code>Ctrl+Y</code></td><td align="left">Next move (redo)</td></tr>
<tr><td align="left"><code>T</code></td><td align="left">Toggle theme (night ↔ day)</td></tr>
<tr><td align="left"><code>L</code></td><td align="left">Switch language (fa ↔ en)</td></tr>
<tr><td align="left"><code>?</code> / <code>H</code></td><td align="left">Toggle the help sheet</td></tr>
<tr><td align="left"><code>Esc</code></td><td align="left">Close the help sheet</td></tr>
</tbody></table>


**On-screen controls**

<table width="100%">
<thead><tr><th align="left">Control</th><th align="left">Where</th><th align="left">What it does</th></tr></thead>
<tbody>
<tr><td align="left">Scramble</td><td align="left">dock</td><td align="left">random-move scramble (near-official length), resets the clock</td></tr>
<tr><td align="left">Auto-solve</td><td align="left">dock (the big one)</td><td align="left">Compressed inverse replay — tap again to stop mid-way</td></tr>
<tr><td align="left">Previous / next</td><td align="left">dock</td><td align="left">Rewind and replay your own moves (undo / redo); a fresh turn forks the timeline</td></tr>
<tr><td align="left">Reset</td><td align="left">console, top right</td><td align="left">Animates every piece back home</td></tr>
<tr><td align="left">Help</td><td align="left">header</td><td align="left">Full gesture, keyboard &amp; notes reference in the current language</td></tr>
<tr><td align="left">Size segments (۲×۲…۷×۷)</td><td align="left">console</td><td align="left">Rebuild the cube at the chosen WCA size</td></tr>
</tbody></table>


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
├── index.html        ← the whole app (≈941 KiB — engine + fonts embedded, runs offline)
├── README.md         ← this file (English)
├── README.FA.md      ← its Persian twin
├── PREVIEW.png       ← hero banner (night theme, English UI)
├── PREVIEW.FA.png    ← hero banner (night theme, Persian UI)
├── PREVIEW-THEMES.png    ← dark/light themes side by side (English UI)
├── PREVIEW-THEMES.FA.png ← dark/light themes side by side (Persian UI)
├── LICENSE           ← Apache License 2.0
└── SECURITY.md       ← security policy & legal disclaimer
```

The favicon inside `index.html` is an inline data-URI — the logo travels with the file even when downloaded alone. Inside, the file is one labelled module:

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
    ├── 6 · wiring                           # dock · size segments · help sheet · keyboard · GitHub link
    └── 7 · main loop                        # adaptive resolution · tweens · visibility pause
```

## Privacy & permissions

Polaris Rubik makes **no network requests** and collects no data. Three kinds of keys live in `localStorage`, all namespaced `polarisRubik.*` — clear them from the browser at any time; nothing ever leaves the device:

<table width="100%">
<thead><tr><th align="left">Key</th><th align="left">What lives there</th></tr></thead>
<tbody>
<tr><td align="left"><code>polarisRubik.theme</code></td><td align="left">your theme choice — <code>dark</code> or <code>light</code></td></tr>
<tr><td align="left"><code>polarisRubik.lang</code></td><td align="left">your language choice — <code>fa</code> or <code>en</code></td></tr>
<tr><td align="left"><code>polarisRubik.best2</code> … <code>polarisRubik.best7</code></td><td align="left">best time + move count, one entry per cube size</td></tr>
</tbody></table>


No permissions are requested, no service worker is registered, no cookie is set — the page is a plain local file that happens to be a game.

## Requirements

- Any modern browser with **WebGL 2** — Chrome/Edge 111+, Firefox 100+, Safari 16+ — desktop *and* mobile.
- Nothing else. No internet, no keyboard — every feature is reachable by touch.

## FAQ

**Does it work on my phone?**
That is the primary target. The camera re-frames for portrait screens, gestures are one-thumb friendly, and every button is touch-sized. Adaptive resolution keeps even 7×7 fluid on modest hardware.

**What are the six modes?**
The six official WCA cube sizes — 2×2, 3×3, 4×4, 5×5, 6×6, 7×7 — each with a scramble length close to the official depth (random-move, not official random-state). Switch them in the console strip.

**How does the auto-solver work? Is it a real solver?**
It is the honest kind: the cube remembers every move that got it into its state, so the solver compresses that history and walks it back — in the reverse order, which is the only order in which layered rotations actually undo. It works for every size, always terminates, verifies the final state sticker-by-sticker before claiming solved, and never pretends a scripted solve was yours — no record, nothing shareable.

**Can I stop the auto-solve?**
Yes — press the button (or `A`) again mid-solve. The cube stays wherever it stopped, and a second press resumes toward solved; manual turns or undos in between are fine too.

**Is it in Persian or English?**
Both — `L`, or the language button that wears its destination: **فارسی** while you are in English, **EN** in Persian. Your choice persists; the first visit boots in English and dark — fixed defaults, never guessed from your device.

**Does switching language reshuffle the layout?**
Neither — the shell is deliberately fixed and both languages read honestly inside it: every control keeps its exact size and place in both languages (zero movement between the two languages), English reads left-to-right, فارسی right-to-left, with the RTL details native — the status dot at the reading start, the help sheet's title anchored on the reading side — and stat boxes keep fixed footprints, so the numbers never shift while the labels swap.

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
Completely. The Three.js engine and every font are embedded in the file (that is most of its ≈941 KiB), and the app issues zero network requests from start to finish. Double-click it from a USB stick on a plane — it just works.

**Why one HTML file?**
Because the best toy is the one you can carry: one file, no build, no server, no ceremony — mail it, fork it, host it anywhere.

## Roadmap

The core is shipped: six WCA sizes, the auto-solver, two languages, two theme modes (night / day), the full gesture set, fluid-motion layer, timer, records, undo/redo navigation — and a fully offline single file. Nothing beyond that is promised — the natural next steps, in rough order of temptation: a real hint/solver layer for 3×3, per-session statistics history, and gamepad or notated-input support. Issues vote louder than plans.

## Security

Found a vulnerability? Please report it through the [Issues](https://github.com/Polaris-Void/Polaris-Rubik/issues) tab with details and a reproduction; reports are welcome and handled with care. See the [security policy](SECURITY.md).

## Acknowledgements

- **[Three.js](https://threejs.org)** — the renderer, `OrbitControls`, `RoundedBoxGeometry` and `RoomEnvironment` do the heavy lifting.
- **[Vazirmatn](https://github.com/rastikerdar/vazirmatn)** by Saber Rastikerdar — the single voice of Polaris Rubik: every text, in both languages.
- **[Rastyar](https://github.com/Polaris-Void/Rastyar)** — the browser extension whose design language Polaris Rubik borrows and extends: glass cards, hard-offset ink shadows, drifting aurora, and the crimson · cyan · gold accent trio.

## License

Polaris Rubik is released under the [Apache License 2.0](LICENSE). The [security policy](SECURITY.md) supplements its warranty and liability terms.
