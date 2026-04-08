# Implementation Plan: Flappy Kiro

## Overview

Implement Flappy Kiro as a single `index.html` file using vanilla JS and HTML5 Canvas. Tasks are ordered to build up the game incrementally: constants and scaffolding first, then core systems (physics, pipes, scoring), then advanced mechanics (fire pipes, boost), then polish (visuals, audio), and finally the PBT test suite.

## Tasks

- [x] 1. Scaffold index.html with canvas, HUD, and game constants
  - Create `index.html` with a 400×600 `<canvas>` centered on the page, a score bar `<div>` below it, and a `<script>` block containing all game constants (`CANVAS_W`, `CANVAS_H`, `GRAVITY`, `FLAP_IMPULSE`, `PIPE_SPEED`, `PIPE_INTERVAL`, `PIPE_WIDTH`, `REGULAR_GAP`, `FIRE_GAP`, `FIRE_PIPE_CHANCE`, `BOOST_DURATION`, `BOOST_THRESHOLD`, `CLOUD_SPEED`, `PIPE_MIN_HEIGHT`)
  - Define the mutable `state` object with fields: `mode` (`'idle'|'playing'|'gameover'`), `score`, `highScore`, `consecutivePipes`, `boostAvailable`, `boostActive`, `boostTimer`, `pipes`, `clouds`, `lastPipeX`, `player`
  - Load `assets/ghosty.png` via `new Image()`; start the `requestAnimationFrame` loop only after `onload` fires
  - _Requirements: 1.1, 1.2, 1.5_

- [x] 2. Implement player physics, controls, and sprite rendering
  - [x] 2.1 Implement player update and flap
    - Write `flap()` — sets `player.vy = FLAP_IMPULSE`, plays `jump.wav` via `playSound()`
    - Write `updatePlayer()` — applies gravity only in `playing` state, clamps `player.y` to `[0, CANVAS_H]`, triggers game over when `player.y >= CANVAS_H`, updates `player.rotation` (negative after flap, proportional-positive while falling)
    - Wire `keydown` (Space → flap, B → boost), `mousedown`/`touchstart` on canvas (flap + double-tap boost detection)
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6_

  - [x] 2.2 Implement player sprite rendering
    - Write `drawPlayer(ctx)` — renders `ghosty.png` at `player.x, player.y` with rotation transform; adds a glowing outline when `boostActive`
    - _Requirements: 6.3, 6.4, 6.5, 9.5_

  - [ ]* 2.3 Write property test for gravity state gating (Property 2)
    - **Property 2: Gravity applies only in playing state**
    - **Validates: Requirements 2.1, 2.4**

  - [ ]* 2.4 Write property test for player rotation tracking velocity (Property 11)
    - **Property 11: Player rotation tracks velocity**
    - **Validates: Requirements 6.4, 6.5**

- [x] 3. Implement pipe generation, scrolling, and rendering
  - [x] 3.1 Implement pipe spawn, update, and removal
    - Write `spawnPipe()` — creates a pipe object with randomized `gapY` within safe range, assigns `type` (`'fire'` with 20% chance), sets `gapSize` (150 regular / 100 fire), `passed: false`, `fireFrame: 0`
    - Write `updatePipes()` — scrolls pipes left by `PIPE_SPEED` in `playing` state, removes pipes where `x + PIPE_WIDTH < 0`, spawns new pipe when rightmost pipe crosses `PIPE_INTERVAL` threshold
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 8.1, 8.3, 8.4_

  - [x] 3.2 Implement pipe rendering with sketchy style
    - Write `drawPipes(ctx)` — renders top and bottom pipe rectangles in green with a slightly rough/sketchy outline; fire pipes get animated flame decoration along inner gap edges using `fireFrame`
    - _Requirements: 3.2, 6.2, 8.2_

  - [ ]* 3.3 Write property test for pipe gap safe range (Property 4)
    - **Property 4: Pipe gap safe range**
    - **Validates: Requirements 3.3, 8.4**

  - [ ]* 3.4 Write property test for pipe scrolling speed invariant (Property 3)
    - **Property 3: Pipe scrolling speed invariant**
    - **Validates: Requirements 3.4, 4.3**

  - [ ]* 3.5 Write property test for off-screen pipe removal (Property 5)
    - **Property 5: Off-screen pipe removal**
    - **Validates: Requirements 3.5**

- [x] 4. Implement collision detection and game over
  - [x] 4.1 Implement AABB collision detection and game over transition
    - Write `checkCollisions()` — for each pipe, compute top-pipe and bottom-pipe bounding boxes, test AABB overlap with player bounding box; if overlap, call `triggerGameOver()`
    - Write `triggerGameOver()` — sets `mode = 'gameover'`, plays `game_over.wav`, updates high score if needed, calls `saveHighScore()`
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 8.6_

  - [x] 4.2 Implement game reset
    - Write `resetGame()` — resets `state` to initial values (`score=0`, `consecutivePipes=0`, `boostActive=false`, `boostAvailable=false`, `pipes=[]`), re-enters `idle` state; triggered by Space/click/tap in `gameover` state
    - _Requirements: 4.5, 9.7_

  - [ ]* 4.3 Write property test for collision detection completeness (Property 6)
    - **Property 6: Collision detection completeness**
    - **Validates: Requirements 4.1, 8.6**

  - [ ]* 4.4 Write property test for game reset restores initial state (Property 7)
    - **Property 7: Game reset restores initial state**
    - **Validates: Requirements 4.5, 9.7**

- [x] 5. Checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [x] 6. Implement scoring and high score persistence
  - [x] 6.1 Implement score logic and multiplier stacking
    - Write `checkScoring()` — detects when `player.x > pipe.x + PIPE_WIDTH` and `pipe.passed === false`; applies multiplier table: no boost + regular → `score += 1`; no boost + fire → `score *= 2`; boost + regular → `score += 2`; boost + fire → `score = score * 3`; sets `pipe.passed = true`; increments `consecutivePipes`
    - _Requirements: 5.1, 5.2, 8.5, 9.4, Requirement 9 stacking rule_

  - [x] 6.2 Implement high score persistence
    - Write `loadHighScore()` and `saveHighScore(score)` with try/catch wrapping localStorage calls
    - Load high score on init; save on game over when score exceeds high score
    - _Requirements: 5.4, 5.5_

  - [x] 6.3 Implement HUD score bar update
    - Update the score bar `<div>` text to `"Score: X | High: X"` each frame
    - _Requirements: 1.4, 5.3, 5.6_

  - [ ]* 6.4 Write property test for score bar display (Property 1)
    - **Property 1: Score bar reflects current values**
    - **Validates: Requirements 1.4, 5.3, 5.6**

  - [ ]* 6.5 Write property test for regular pipe scoring increment (Property 8)
    - **Property 8: Regular pipe scoring increment**
    - **Validates: Requirements 5.1**

  - [ ]* 6.6 Write property test for score multiplier stacking (Property 9)
    - **Property 9: Score multiplier stacking**
    - **Validates: Requirements 5.2, 8.5, 9.4, Requirement 9 stacking rule**

  - [ ]* 6.7 Write property test for high score persistence round-trip (Property 10)
    - **Property 10: High score persistence round-trip**
    - **Validates: Requirements 5.4, 5.5**

- [x] 7. Implement boost / nitro mechanic
  - [x] 7.1 Implement boost unlock and activation
    - Write `updateBoost(dt)` — decrements `boostTimer` by `dt` in `playing` state; sets `boostActive = false` when timer reaches 0
    - Write `activateBoost()` — sets `boostActive = true`, `boostAvailable = false`, `boostTimer = BOOST_DURATION`; called on B key or double-tap when `boostAvailable`
    - In `checkScoring()`, when `consecutivePipes` reaches `BOOST_THRESHOLD`, set `boostAvailable = true`
    - _Requirements: 9.1, 9.2, 9.3, 9.6_

  - [x] 7.2 Render boost availability and active indicators
    - In `drawHUD(ctx)` / overlay, show a "BOOST READY" indicator when `boostAvailable`; show a boost glow/trail on the player sprite when `boostActive`
    - _Requirements: 9.2, 9.5_

  - [ ]* 7.3 Write property test for consecutive pipe counter and boost unlock (Property 13)
    - **Property 13: Consecutive pipe counter and boost unlock**
    - **Validates: Requirements 9.1, 9.2**

  - [ ]* 7.4 Write property test for boost timer deactivation (Property 14)
    - **Property 14: Boost timer deactivation**
    - **Validates: Requirements 9.6**

- [x] 8. Implement background, clouds, and parallax
  - [x] 8.1 Implement cloud initialization, update, and rendering
    - Initialize at least 3 cloud objects with randomized `x`, `y`, `w` (60–120px), `h` (30–50px)
    - Write `updateBackground()` — scrolls clouds left by `CLOUD_SPEED` in `playing` state; wraps clouds to right edge when `x + w < 0`
    - Write `drawBackground(ctx)` — fills canvas with light-blue; draws sketchy cloud shapes
    - Write `drawClouds(ctx)` — renders each cloud as a sketchy ellipse/blob behind pipes and player
    - _Requirements: 1.3, 6.1, 7.1, 7.2, 7.3_

  - [ ]* 8.2 Write property test for cloud parallax speed (Property 12)
    - **Property 12: Cloud parallax speed**
    - **Validates: Requirements 7.2, 7.3**

- [x] 9. Implement overlays and idle animation
  - Write `drawOverlays(ctx)` — renders "Tap / Space to start" in `idle` state; renders "Game Over", final score, and restart instruction in `gameover` state
  - Implement idle hover animation: gentle sinusoidal `player.y` oscillation when `mode === 'idle'`
  - _Requirements: 1.5, 4.4_

- [x] 10. Implement audio with error handling
  - Pre-load `jumpSound = new Audio('assets/jump.wav')` and `gameOverSound = new Audio('assets/game_over.wav')`
  - Write `playSound(audio)` using `cloneNode()` with try/catch and `.catch(() => {})` on the play promise
  - _Requirements: 2.3, 4.2_

- [x] 11. Checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [x] 12. Create PBT test suite using fast-check
  - Create `tests.html` (or `tests.js` for a Node/npm environment) that loads fast-check via CDN and exports/runs all 14 property tests
  - Each test runs a minimum of 100 iterations and is tagged with `// Feature: flappy-kiro, Property N: <property_text>`
  - Extract pure logic functions from `index.html` into testable form (or duplicate minimal stubs) so tests can run without a DOM/canvas
  - Implement all 14 property tests:
    - P1: Score bar display — generate random score/highScore pairs, verify format string
    - P2: Gravity state gating — generate random vy values, verify gravity only applies in `playing`
    - P3: Pipe scroll + freeze — generate random pipe x values, verify movement in `playing`, freeze in `gameover`
    - P4: Pipe gap safe range — generate many pipe spawns, verify `gapY` within bounds for both types
    - P5: Off-screen pipe removal — generate pipes at various x positions, verify cleanup
    - P6: Collision detection — generate overlapping and non-overlapping bounding boxes, verify AABB result
    - P7: Game reset — generate arbitrary game states, verify reset produces clean initial state
    - P8: Regular pipe scoring — generate random scores, verify `+1` increment
    - P9: Multiplier stacking — generate random scores × all 4 boost/pipe-type combinations, verify table
    - P10: High score persistence — generate random high scores, verify localStorage round-trip
    - P11: Player rotation — generate random vy values, verify rotation sign and monotonicity
    - P12: Cloud parallax — generate random cloud positions, verify speed and wrap-around
    - P13: Consecutive counter — generate random counter values, verify increment and threshold unlock
    - P14: Boost timer — generate activation times, verify deactivation after `BOOST_DURATION`
  - _Requirements: all (cross-cutting correctness validation)_

- [x] 13. Final checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation
- Property tests validate universal correctness properties defined in the design document
- Unit tests validate specific examples and edge cases
- The entire game ships as a single `index.html` — no build step required
