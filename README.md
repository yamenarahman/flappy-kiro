# 👻 Flappy Kiro

A browser-based Flappy Bird-inspired game featuring a ghost character navigating through scrolling pipe obstacles — built entirely as a **single `index.html` file** with zero dependencies, zero build steps, and zero frameworks.

![Flappy Kiro gameplay](img/example-ui.png)

---

## 🎮 How to Play

| Action | Control |
|--------|---------|
| Flap | `Space`, click, or tap |
| Activate Boost | `B` key or double-tap |
| Restart after Game Over | `Space`, click, or tap |

**Survive as long as possible** by flying through the gaps between pipes. Pass through fire pipes for a score multiplier. Chain 5 consecutive pipes to unlock the Boost.

---

## ✨ Features

- **Two pipe types** — Regular pipes (+1 score) and Fire pipes (×2 score multiplier) with animated gradient flames
- **Boost / Nitro mechanic** — Pass 5 consecutive pipes to unlock a 5-second boost that doubles your score multiplier. The entire game theme shifts to a purple/magenta mode while active — dark sky, speed lines, glowing pipes, and a pulsing timer bar
- **Score multiplier stacking** — Boost + Fire pipe = ×3 (intentionally capped, not ×4)
- **Persistent high score** — Saved to `localStorage`, survives page reloads
- **Hand-drawn sketchy visual style** — Light-blue sky, fluffy clouds with parallax scrolling, green pipes with rough outlines
- **Idle hover animation** — Ghost gently bobs while waiting for input
- **Full audio** — Jump and game-over sounds with graceful fallback for browser autoplay restrictions

---

## 🚀 How to Run

No build step required. Just serve the folder with any static file server:

```bash
# Python
python3 -m http.server 8080

# Node
npx serve .
```

Then open **http://localhost:8080** in your browser.

> You can't open `index.html` directly via `file://` because browsers block audio loading under that protocol.

---

## 🧪 Property-Based Tests

Open **http://localhost:8080/tests.html** to run the full test suite — 16 property-based tests covering all core game logic (physics, scoring, collision detection, pipe generation, boost mechanics, and more), powered by [fast-check](https://github.com/dubzzz/fast-check).

Each property runs 100 iterations and validates a universal correctness guarantee of the game engine.

---

## 🤖 How This Was Built

This project was built using **[Kiro](https://kiro.dev)** — an AI-powered IDE that uses a spec-driven development workflow.

The process:

1. **Requirements** — Kiro helped define detailed user stories and acceptance criteria covering all game mechanics, visual style, audio, scoring rules, and edge cases
2. **Design** — A full technical design document was produced covering architecture, data models, the game loop, state machine, correctness properties, and testing strategy
3. **Tasks** — An incremental implementation plan was generated with 13 tasks, each referencing specific requirements for traceability
4. **Implementation** — Kiro executed all tasks autonomously, building the game incrementally: scaffold → physics → pipes → collision → scoring → boost → background → overlays → audio → PBT suite
5. **Iteration** — Gameplay tuning (gap sizes, fire pipe frequency, boost threshold) and visual polish (fire flame gradients, boost theme) were applied through natural conversation

The entire game — including the test suite — was produced through spec-driven AI-assisted development without manually writing a single line of code.

---

## 📁 Project Structure

```
flappy-kiro/
├── index.html        # The entire game (single file)
├── tests.html        # Property-based test suite (fast-check)
├── assets/
│   ├── ghosty.png    # Player sprite
│   ├── jump.wav      # Flap sound
│   └── game_over.wav # Game over sound
└── img/
    └── example-ui.png
```

---

## 📜 Scoring Rules

| Situation | Score effect |
|-----------|-------------|
| Pass regular pipe | +1 |
| Pass fire pipe | ×2 |
| Pass regular pipe (boost active) | +2 |
| Pass fire pipe (boost active) | ×3 |

---

## 🪪 Licence

See [LICENCE.md](LICENCE.md).
