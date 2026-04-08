# Design Document: Flappy Kiro

## Overview

Flappy Kiro is a self-contained browser game delivered as a single HTML file. The player controls a ghost sprite (Kiro) navigating through scrolling pipe obstacles. The game features two pipe types (Regular and Fire), a Boost/Nitro mechanic rewarding consecutive pipe clears, a hand-drawn sketchy visual style, and localStorage-persisted high scores.

The entire game runs in a `requestAnimationFrame` loop rendering to an HTML5 Canvas (400×600px). No build tools, bundlers, or external libraries are used — everything is vanilla HTML, CSS, and JavaScript in one file.

---

## Architecture

The game follows a simple state-machine architecture with a single game loop. All logic lives in one `<script>` tag inside `index.html`.

```mermaid
stateDiagram-v2
    [*] --> Idle : page load
    Idle --> Playing : first flap (Space / click / tap)
    Playing --> GameOver : collision or ground hit
    GameOver --> Idle : Space / click / tap
```

### Game Loop

```
requestAnimationFrame loop
  ├── update(dt)
  │     ├── updatePlayer()
  │     ├── updatePipes()
  │     ├── updateBackground()
  │     ├── checkCollisions()
  │     ├── checkScoring()
  │     └── updateBoost()
  └── render()
        ├── drawBackground()
        ├── drawClouds()
        ├── drawPipes()
        ├── drawPlayer()
        ├── drawHUD()
        └── drawOverlays()
```

### State Machine

| State | Description |
|-------|-------------|
| `idle` | Player hovers, no gravity, waiting for first input |
| `playing` | Full physics, pipes scrolling, scoring active |
| `gameover` | Everything frozen, overlay shown |

---

## Components and Interfaces

### GameState

Central mutable object holding all runtime state. No classes — plain objects and functions.

### Player

Manages position, velocity, rotation, and sprite rendering.

- `player.x`, `player.y` — position (x is fixed at ~80px)
- `player.vy` — vertical velocity (px/frame)
- `player.rotation` — tilt angle in radians
- `flap()` — applies upward impulse, plays jump sound
- `update()` — applies gravity, clamps to canvas bounds
- `draw(ctx)` — renders ghosty.png with rotation transform

### Pipe

Each pipe pair is a plain object:

```js
{
  x: Number,          // left edge x position
  gapY: Number,       // vertical center of the gap
  gapSize: Number,    // 150 (regular) or 100 (fire)
  type: 'regular' | 'fire',
  passed: Boolean,    // has player cleared this pair?
  fireFrame: Number   // animation frame counter for fire pipes
}
```

- `spawnPipe()` — creates a new pipe pair, randomly assigns type (fire ~20% chance)
- `updatePipes()` — scrolls pipes left, removes off-screen pipes, spawns new ones at 200px intervals
- `drawPipes(ctx)` — renders pipes with sketchy style; fire pipes get animated flame decoration

### Background / Clouds

```js
{
  x: Number,
  y: Number,
  width: Number,
  speed: Number   // slower than pipes for parallax
}
```

- At least 3 clouds initialized at game start
- Scroll at ~0.5px/frame vs pipes at 2px/frame
- Wrap around when off left edge

### Scoring

```js
{
  score: Number,
  highScore: Number,        // loaded from localStorage on init
  multiplier: Number,       // 1, 2, or 3
  consecutivePipes: Number, // resets on game over
  boostAvailable: Boolean,
  boostActive: Boolean,
  boostTimer: Number        // ms remaining
}
```

- `checkScoring()` — detects pipe clears, applies multiplier logic
- `activateBoost()` — sets boostActive, starts 5s timer
- `saveHighScore()` — writes to localStorage

### Input Handler

Listens for:
- `keydown` — Space (flap), B (boost)
- `mousedown` / `touchstart` on canvas — flap; double-tap detection for boost

### Audio

Two `Audio` objects pre-loaded at init:
- `jumpSound = new Audio('assets/jump.wav')`
- `gameOverSound = new Audio('assets/game_over.wav')`

Played by cloning (`sound.cloneNode()`) to allow rapid re-triggering.

### HUD

Rendered each frame below the canvas via DOM (a `<div>` beneath the canvas):
- "Score: X | High: X"

---

## Data Models

### Pipe Object

```js
{
  x: Number,           // current left-edge x (starts at 400, moves left)
  gapY: Number,        // center y of the gap (randomized within safe range)
  gapSize: Number,     // 150 for regular, 100 for fire
  type: 'regular' | 'fire',
  passed: Boolean,     // true once player's x > pipe.x + PIPE_WIDTH
  fireFrame: Number    // increments each frame for fire animation (fire pipes only)
}
```

Safe range for `gapY`: `[gapSize/2 + PIPE_MIN_HEIGHT, 600 - gapSize/2 - PIPE_MIN_HEIGHT]`
where `PIPE_MIN_HEIGHT = 50`.

### Player Object

```js
{
  x: 80,              // fixed horizontal position
  y: Number,          // current vertical center
  vy: Number,         // vertical velocity (positive = downward)
  rotation: Number,   // radians; negative = nose up, positive = nose down
  width: 40,          // sprite render width
  height: 40          // sprite render height
}
```

### Cloud Object

```js
{
  x: Number,
  y: Number,
  w: Number,   // width (randomized 60–120px)
  h: Number    // height (randomized 30–50px)
}
```

### Game Constants

```js
const CANVAS_W = 400;
const CANVAS_H = 600;
const GRAVITY = 0.4;          // px/frame²
const FLAP_IMPULSE = -7;      // px/frame (upward)
const PIPE_SPEED = 2;         // px/frame
const PIPE_INTERVAL = 200;    // px between pipe spawns
const PIPE_WIDTH = 60;        // px
const REGULAR_GAP = 150;      // px
const FIRE_GAP = 100;         // px
const FIRE_PIPE_CHANCE = 0.2; // 20% probability
const BOOST_DURATION = 5000;  // ms
const BOOST_THRESHOLD = 10;   // consecutive pipes to earn boost
const CLOUD_SPEED = 0.5;      // px/frame
```

### Score Multiplier Logic

```
base increment = 1 (regular pipe) or current_score * 1 (fire pipe doubles total)

Multiplier resolution:
  - No boost, regular pipe:  score += 1
  - No boost, fire pipe:     score *= 2
  - Boost active, regular:   score += 2  (2x multiplier)
  - Boost active, fire pipe: score = score + score * 2  → effectively score * 3
    (capped at 3x, not 4x — intentional design decision)
```

### localStorage Schema

```
key:   "flappyKiroHighScore"
value: String(Number)   // e.g. "42"
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Score bar reflects current values

*For any* score value S and high score value H, the score bar rendering function should produce a string containing both S and H in the format "Score: S | High: H".

**Validates: Requirements 1.4, 5.3, 5.6**

---

### Property 2: Gravity applies only in playing state

*For any* player state, gravity (GRAVITY constant added to vy each frame) SHALL be applied if and only if the game is in the `playing` state. In `idle` or `gameover` states, player.vy SHALL NOT change due to gravity.

**Validates: Requirements 2.1, 2.4**

---

### Property 3: Pipe scrolling speed invariant

*For any* pipe at horizontal position x, after one update frame in the `playing` state, the pipe's x position SHALL equal x − PIPE_SPEED (2px). In `gameover` state, pipe positions SHALL remain unchanged.

**Validates: Requirements 3.4, 4.3**

---

### Property 4: Pipe gap safe range

*For any* spawned pipe pair (Regular or Fire), the vertical center of the gap (gapY) SHALL satisfy:

```
gapSize/2 + PIPE_MIN_HEIGHT ≤ gapY ≤ CANVAS_H − gapSize/2 − PIPE_MIN_HEIGHT
```

This guarantees the gap is always fully reachable by the player regardless of pipe type.

**Validates: Requirements 3.3, 8.4**

---

### Property 5: Off-screen pipe removal

*For any* pipe array, after an update step, no pipe with `x + PIPE_WIDTH < 0` SHALL remain in the array.

**Validates: Requirements 3.5**

---

### Property 6: Collision detection completeness

*For any* player bounding box and pipe bounding box, if the two rectangles overlap (standard AABB intersection), `checkCollisions()` SHALL return true and the game SHALL transition to `gameover`. This applies equally to Regular and Fire pipes.

**Validates: Requirements 4.1, 8.6**

---

### Property 7: Game reset restores initial state

*For any* game state (any score, pipe configuration, boost status, consecutive pipe count), after a restart action (Space/click/tap in gameover state), the game SHALL return to `idle` state with score = 0, consecutivePipes = 0, boostActive = false, boostAvailable = false, and an empty pipe array.

**Validates: Requirements 4.5, 9.7**

---

### Property 8: Regular pipe scoring increment

*For any* score value S with no active boost, when the player clears a Regular Pipe pair, the score SHALL become S + 1.

**Validates: Requirements 5.1**

---

### Property 9: Score multiplier stacking

*For any* score value S, the score update after clearing a pipe SHALL follow this rule:

| Boost active | Pipe type | New score |
|---|---|---|
| No | Regular | S + 1 |
| No | Fire | S × 2 |
| Yes | Regular | S + 2 |
| Yes | Fire | S × 3 |

The combined Boost + Fire multiplier is capped at 3× (not 4×).

**Validates: Requirements 5.2, 8.5, 9.4, Requirement 9 stacking rule**

---

### Property 10: High score persistence round-trip

*For any* high score value H, calling `saveHighScore(H)` followed by `loadHighScore()` SHALL return H. The value SHALL survive a simulated page reload (clearing and re-reading localStorage).

**Validates: Requirements 5.4, 5.5**

---

### Property 11: Player rotation tracks velocity

*For any* player vertical velocity vy:
- After `flap()`, player.rotation SHALL be negative (nose-up tilt).
- For any positive vy (falling), player.rotation SHALL be positive and monotonically increase with vy (nose-down tilt proportional to downward speed).

**Validates: Requirements 6.4, 6.5**

---

### Property 12: Cloud parallax speed

*For any* cloud at position x, after one update frame in `playing` state, cloud.x SHALL equal x − CLOUD_SPEED, where CLOUD_SPEED < PIPE_SPEED. When cloud.x + cloud.w < 0, the cloud SHALL be repositioned to x ≥ CANVAS_W.

**Validates: Requirements 7.2, 7.3**

---

### Property 13: Consecutive pipe counter and boost unlock

*For any* consecutivePipes value C < BOOST_THRESHOLD, after the player clears a pipe pair, consecutivePipes SHALL equal C + 1. When consecutivePipes reaches BOOST_THRESHOLD (10), boostAvailable SHALL become true.

**Validates: Requirements 9.1, 9.2**

---

### Property 14: Boost timer deactivation

*For any* game state where boostActive is true, after BOOST_DURATION milliseconds (5000ms) have elapsed since activation, boostActive SHALL become false and the visual boost effect SHALL be removed.

**Validates: Requirements 9.6**

---

## Error Handling

### Audio Failures

`Audio` playback can fail silently in some browsers (autoplay policy). All audio calls are wrapped in try/catch:

```js
function playSound(audio) {
  try {
    const clone = audio.cloneNode();
    clone.play().catch(() => {}); // swallow promise rejection
  } catch (e) {}
}
```

### localStorage Unavailability

localStorage may be unavailable (private browsing, storage quota). High score reads/writes are wrapped:

```js
function loadHighScore() {
  try {
    return parseInt(localStorage.getItem('flappyKiroHighScore')) || 0;
  } catch (e) {
    return 0;
  }
}

function saveHighScore(score) {
  try {
    localStorage.setItem('flappyKiroHighScore', String(score));
  } catch (e) {}
}
```

### Image Loading

The ghosty.png sprite is loaded via `new Image()`. The game loop only starts after the image's `onload` fires, preventing rendering with an unloaded sprite.

### Out-of-Bounds Player

Player y is clamped to `[0, CANVAS_H]` each frame to prevent runaway positions from accumulating floating-point drift.

---

## Testing Strategy

### PBT Applicability Assessment

This feature is a browser game with pure logic functions (scoring, physics, collision detection, pipe generation) that are well-suited to property-based testing. The core game logic — score calculation, pipe gap generation, collision detection, physics updates — are pure or near-pure functions where input variation meaningfully reveals edge cases.

Visual rendering (sketchy style, fire animation, boost glow) is not testable via PBT and will be verified manually.

### Property-Based Testing

Library: **fast-check** (loaded via CDN in the test HTML, or via npm for a test runner environment).

Each property test runs a minimum of **100 iterations**.

Tag format: `// Feature: flappy-kiro, Property N: <property_text>`

Properties to implement as PBT:

| Property | Test focus |
|---|---|
| P1: Score bar display | Generate random score/highScore pairs, verify format string |
| P2: Gravity state gating | Generate random vy values, verify gravity only applies in playing state |
| P3: Pipe scroll + freeze | Generate random pipe x values, verify movement in playing, freeze in gameover |
| P4: Pipe gap safe range | Generate many pipe spawns, verify gapY within bounds for all types |
| P5: Off-screen pipe removal | Generate pipes at various x positions, verify cleanup |
| P6: Collision detection | Generate overlapping and non-overlapping bounding boxes, verify AABB result |
| P7: Game reset | Generate arbitrary game states, verify reset produces clean initial state |
| P8: Regular pipe scoring | Generate random scores, verify +1 increment |
| P9: Multiplier stacking | Generate random scores × all 4 boost/pipe-type combinations, verify table |
| P10: High score persistence | Generate random high scores, verify localStorage round-trip |
| P11: Player rotation | Generate random vy values, verify rotation sign and monotonicity |
| P12: Cloud parallax | Generate random cloud positions, verify speed and wrap-around |
| P13: Consecutive counter | Generate random counter values, verify increment and threshold unlock |
| P14: Boost timer | Generate activation times, verify deactivation after BOOST_DURATION |

### Unit / Example-Based Tests

- Canvas dimensions: verify 400×600
- Initial state: verify idle state, player centered
- Flap impulse: verify vy = FLAP_IMPULSE after flap()
- Fire pipe gap: verify gapSize = 100
- Regular pipe gap: verify gapSize = 150
- Game over overlay: verify "Game Over" text rendered in gameover state
- Audio calls: mock Audio, verify play() called on flap and game over

### Manual / Visual Tests

- Sketchy background rendering
- Fire pipe flame animation
- Boost glow effect on player
- Parallax cloud movement feels natural
- Sprite tilt looks correct during play
