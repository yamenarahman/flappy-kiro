# Requirements Document

## Introduction

Flappy Kiro is a browser-based game inspired by Flappy Bird. The player controls a ghost character (Kiro) that must navigate through gaps between green pipes by tapping/clicking to flap. The game features a hand-drawn, sketchy light-blue visual style, floating cloud obstacles in the background, and a score bar tracking current and high scores. All assets (sprite, sounds) are pre-existing in the `assets/` directory.

## Glossary

- **Game**: The Flappy Kiro browser application running in a single HTML page
- **Player**: The ghost character sprite (`assets/ghosty.png`) controlled by the user
- **Pipe**: A rectangular obstacle extending from the top or bottom of the screen, leaving a gap for the Player to fly through; either a Regular Pipe or a Fire Pipe
- **Regular Pipe**: A standard green Pipe with a Gap of 150px
- **Fire Pipe**: A Pipe with a fire animation, a narrower Gap of 100px, that multiplies the Score by 2 when the Player passes through it
- **Gap**: The vertical opening between a top Pipe and a bottom Pipe that the Player must pass through
- **Score**: The count of Pipe pairs the Player has successfully passed through in the current session, modified by any score multipliers
- **High Score**: The highest Score achieved across all sessions, persisted in browser local storage
- **Flap**: The upward impulse applied to the Player when the user presses Space, clicks, or taps
- **Game Over**: The state entered when the Player collides with a Pipe or the ground
- **Idle State**: The state before the first Flap of a session where the Player hovers and the game waits for input
- **Canvas**: The HTML5 `<canvas>` element on which the Game is rendered
- **Boost**: A temporary ability that applies a 2x score multiplier while active, earned by passing through 10 consecutive Pipe pairs without dying
- **Consecutive Pipe Counter**: A running count of Pipe pairs passed through without a Game Over, used to determine when the Player earns a Boost
- **Score Multiplier**: The factor applied to score increments; defaults to 1x, rises to 2x during Boost or when passing a Fire Pipe, and caps at 3x when both apply simultaneously

---

## Requirements

### Requirement 1: Game Initialization and Layout

**User Story:** As a player, I want the game to load instantly in my browser, so that I can start playing without any setup.

#### Acceptance Criteria

1. THE Game SHALL render entirely within a single HTML file that references only files in `assets/`.
2. THE Game SHALL display the Canvas centered on the page with a fixed width of 400px and height of 600px.
3. THE Game SHALL render a light-blue, sketchy/hand-drawn style background on the Canvas.
4. THE Game SHALL display a score bar below the Canvas showing "Score: X | High: X" where X is the current Score and High Score respectively.
5. WHEN the Game loads, THE Game SHALL enter the Idle State and display the Player centered horizontally at mid-screen height.

---

### Requirement 2: Player Physics and Controls

**User Story:** As a player, I want to control the ghost by tapping or pressing Space, so that I can navigate through pipes.

#### Acceptance Criteria

1. WHILE the Game is in the Idle State, THE Player SHALL hover with a gentle up-and-down animation and SHALL NOT fall due to gravity.
2. WHEN the user presses the Space key, clicks the Canvas, or taps the Canvas, THE Game SHALL apply a Flap impulse to the Player, moving the Player upward.
3. WHEN a Flap is applied, THE Game SHALL play `assets/jump.wav`.
4. WHILE the Game is active (not Idle State and not Game Over), THE Player SHALL continuously accelerate downward due to gravity.
5. WHEN the Player's vertical position reaches the bottom of the Canvas, THE Game SHALL trigger Game Over.
6. WHEN the Player's vertical position reaches the top of the Canvas, THE Game SHALL stop upward movement and begin downward acceleration.

---

### Requirement 3: Pipe Generation and Scrolling

**User Story:** As a player, I want pipes to scroll toward me continuously, so that the game presents an ongoing challenge.

#### Acceptance Criteria

1. WHILE the Game is active, THE Game SHALL spawn Pipe pairs at a fixed horizontal interval of 200px.
2. THE Game SHALL render each Regular Pipe pair as a green top Pipe extending downward from the top of the Canvas and a green bottom Pipe extending upward from the bottom of the Canvas, with a Gap of 150px between them.
3. THE Game SHALL randomize the vertical center position of each Gap within a safe range so the Gap is always fully reachable by the Player.
4. WHILE the Game is active, THE Game SHALL scroll all Pipes leftward at a constant speed of 2px per frame.
5. WHEN a Pipe pair moves entirely off the left edge of the Canvas, THE Game SHALL remove that Pipe pair from memory.

---

### Requirement 4: Collision Detection and Game Over

**User Story:** As a player, I want the game to end when I hit a pipe or the ground, so that the game has meaningful consequences.

#### Acceptance Criteria

1. WHEN the Player's bounding box overlaps with any Pipe's bounding box, THE Game SHALL trigger Game Over.
2. WHEN Game Over is triggered, THE Game SHALL play `assets/game_over.wav`.
3. WHEN Game Over is triggered, THE Game SHALL stop all Pipe scrolling and Player physics.
4. WHEN Game Over is triggered, THE Game SHALL display a "Game Over" message on the Canvas with the final Score and an instruction to restart.
5. WHEN the user presses Space, clicks, or taps after Game Over, THE Game SHALL reset all game state and re-enter the Idle State.

---

### Requirement 5: Scoring

**User Story:** As a player, I want to see my score increase as I pass pipes, so that I have a sense of progress and achievement.

#### Acceptance Criteria

1. WHEN the Player passes through a Regular Pipe Gap (the Player's horizontal position clears the right edge of a Regular Pipe pair), THE Game SHALL increment the Score by 1.
2. WHEN the Player passes through a Fire Pipe Gap (the Player's horizontal position clears the right edge of a Fire Pipe pair), THE Game SHALL multiply the Score by 2.
2. THE Game SHALL display the current Score in the score bar in real time.
3. WHEN Game Over is triggered and the current Score exceeds the stored High Score, THE Game SHALL update the High Score.
4. THE Game SHALL persist the High Score using browser `localStorage` so it survives page reloads.
5. THE Game SHALL display the High Score in the score bar at all times.

---

### Requirement 6: Visual Style

**User Story:** As a player, I want the game to have a charming hand-drawn aesthetic, so that it feels visually distinct and fun.

#### Acceptance Criteria

1. THE Game SHALL render the background with a light-blue fill and sketchy, hand-drawn style decorative elements (e.g., clouds or doodle shapes).
2. THE Game SHALL render Pipes in green with a slightly rough/sketchy outline consistent with the hand-drawn style.
3. THE Game SHALL render the Player using the `assets/ghosty.png` sprite.
4. WHEN a Flap is applied, THE Game SHALL tilt the Player sprite slightly upward to indicate upward movement.
5. WHILE the Player is falling, THE Game SHALL tilt the Player sprite progressively downward proportional to the Player's downward velocity.

---

### Requirement 7: Background Decoration

**User Story:** As a player, I want floating clouds or platform shapes in the background, so that the game world feels alive.

#### Acceptance Criteria

1. THE Game SHALL render at least 3 floating cloud or platform shapes in the background layer, behind Pipes and the Player.
2. WHILE the Game is active, THE Game SHALL scroll background decorations leftward at a slower speed than Pipes to create a parallax effect.
3. WHEN a background decoration moves off the left edge of the Canvas, THE Game SHALL reposition it to the right edge with a randomized vertical position.

---

### Requirement 8: Fire Pipes

**User Story:** As a player, I want to encounter fire pipes with a narrower gap but a score bonus, so that I can take risks for greater reward.

#### Acceptance Criteria

1. WHEN the Game spawns a Pipe pair, THE Game SHALL randomly designate it as a Fire Pipe pair with a probability that creates occasional but not constant challenge.
2. THE Game SHALL render Fire Pipe pairs with a fire animation along the inner edges of the Gap to visually distinguish them from Regular Pipe pairs.
3. THE Game SHALL render the Gap of a Fire Pipe pair at 100px, narrower than the Regular Pipe Gap of 150px.
4. THE Game SHALL randomize the vertical center position of each Fire Pipe Gap within a safe range so the Gap is always fully reachable by the Player.
5. WHEN the Player passes through a Fire Pipe Gap, THE Game SHALL multiply the current Score by 2 instead of incrementing it by 1.
6. WHEN the Player's bounding box overlaps with any Fire Pipe's bounding box, THE Game SHALL trigger Game Over using the same rules as Regular Pipe collision.

---

### Requirement 9: Boost / Nitro Mechanic

**User Story:** As a player, I want to earn a boost ability by passing 10 consecutive pipes, so that skilled play is rewarded with a temporary scoring advantage.

#### Acceptance Criteria

1. THE Game SHALL maintain a Consecutive Pipe Counter that increments by 1 each time the Player successfully passes through any Pipe pair (Regular or Fire) without a Game Over.
2. WHEN the Consecutive Pipe Counter reaches 10, THE Game SHALL unlock the Boost ability and display a visual indicator on the Canvas showing the Boost is available.
3. WHEN the Boost is available and the user presses the `B` key or performs a double-tap on the Canvas, THE Game SHALL activate the Boost.
4. WHILE the Boost is active, THE Game SHALL apply a 2x Score Multiplier to all score increments.
5. WHILE the Boost is active, THE Game SHALL display a distinct visual effect (e.g., a glowing outline or trail on the Player) to indicate the Boost is in effect.
6. THE Boost SHALL remain active for a fixed duration of 5 seconds, after which THE Game SHALL deactivate the Boost and remove the visual effect.
7. WHEN Game Over is triggered, THE Game SHALL reset the Consecutive Pipe Counter to 0 and deactivate any active Boost.

#### Score Multiplier Stacking Rule

When the Player passes through a Fire Pipe Gap while the Boost is active, the two 2x multipliers do **not** multiply together (which would yield 4x). Instead, THE Game SHALL apply a combined Score Multiplier of 3x — rewarding the risk of a Fire Pipe while keeping scores reasonable. This decision is intentional: a 4x multiplier would make Fire Pipes during Boost disproportionately dominant and distort the High Score leaderboard.
