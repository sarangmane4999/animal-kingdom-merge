# Animal Kingdom Merge

[![HTML5](https://img.shields.io/badge/HTML5-Puzzle_Game-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-Animations-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-Game_Logic-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Canvas](https://img.shields.io/badge/Canvas-Particle_FX-FF6BCB?style=for-the-badge)](#-key-features)
[![Web Audio](https://img.shields.io/badge/Web_Audio-Synth_SFX-7C3AED?style=for-the-badge)](#-key-features)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> A colorful 2048-style creature evolution puzzle game where players merge matching animals across 50 tiers — evolving from a tiny Ant all the way to the mythical King Dragon.

---

## Project Description

**Animal Kingdom Merge** transforms classic `4×4` sliding tile mechanics into a lively creature collection game. Instead of plain numbers, every merge unlocks the next tier in a 50-animal evolutionary chain, complete with an interactive **Encyclopedia**, live score & best-tier tracking, procedural Web Audio feedback, and responsive keyboard + touch-swipe controls.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| **Core Game** | HTML5, CSS3, Vanilla JavaScript (single-file zero-dependency architecture) |
| **Graphics & Effects** | Inline SVG animal badges, HTML5 Canvas animated particle splash (`initSplash`) |
| **Audio & Persistence** | Web Audio API synthesized SFX (`initAudio`), browser `localStorage` best score & encyclopedia tracking |
| **Typography** | Google Fonts (`Fredoka One`, `Nunito`) |

---

## Key Features

- **50-Tier Evolution Chain**: Merge identical tiles on the `4×4` board to discover new creatures from **Ant** up to **King Dragon**.
- **Creature Encyclopedia (`Book`)**: Track all discovered animals (`1/50` → `50/50`) and view unlock progress.
- **Smooth Controls Everywhere**: Responsive touch-swipe detection on mobile and `Arrow Keys` / `WASD` on desktop.
- **Instant Zero-Setup Play**: Everything runs natively in one self-contained `index.html` with synthesized Web Audio sound effects.

---

## Screenshots & Demo

### Splash Screen & Active 4×4 Game Board
| Splash Menu | Active 4×4 Puzzle Board |
|---|---|
| ![Animal Kingdom Merge Splash](screenshots/preview.png) | ![Animal Kingdom Merge Board](screenshots/board.png) |

---

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `↑` / `W` | Slide & merge tiles up |
| `↓` / `S` | Slide & merge tiles down |
| `←` / `A` | Slide & merge tiles left |
| `→` / `D` | Slide & merge tiles right |

*(On touch devices, swipe in any direction across the board.)*

---

## Development Process

1. **Grid & Merge Mechanics**: Built deterministic row/column sliding and single-merge-per-turn state transitions with game-over detection.
2. **Progression Motivation**: Replaced numeric tiles with 50 themed animal tiers and an Encyclopedia (`BOOK` & `STATS` tabs) to reward discovery beyond high scores.
3. **Polish & Responsiveness**: Added an animated Canvas starfield splash screen, synthesized Web Audio click/merge cues, and touch swipe threshold tuning (`28px`).

---

## What I Learned

- Implementing responsive `4×4` tile merge logic that supports both keyboard listeners and mobile touch-swipe gestures without scroll interference (`touch-action: none`).
- Synthesizing lightweight UI sound effects with the Web Audio API instead of loading external audio files.
- Crafting smooth CSS transitions and Canvas particle backgrounds in a single portable HTML bundle.

---

## Future Improvements

- Add an **Undo Move** power-up and animated tile slide interpolation between cells.
- Add optional `5×5` endless board mode and daily challenge seeds.
- Add shareable score/encyclopedia cards.

---

## Installation & Setup

```bash
git clone https://github.com/sarangmane4999/animal-kingdom-merge.git
cd animal-kingdom-merge
```

Double-click [`index.html`](index.html) in any browser, or run a local static server:

```bash
python -m http.server 8000
```

Then visit **http://localhost:8000**.

---

## Live Demo

Playable immediately by opening `index.html` locally or hosting statically on GitHub Pages.

---

## License

Licensed under the [MIT License](LICENSE).
