# King of Fighting - Game Specification

## 1. Project Overview

**Project Name:** King of Fighting  
**Type:** 2D Fighting Game  
**Core Functionality:** A classic arcade-style fighting game where two fighters battle until one loses all health. Single player mode against AI opponent.  
**Target Users:** Casual gamers, retro game enthusiasts

---

## 2. UI/UX Specification

### Layout Structure

- **Canvas Size:** 1024x576 pixels (16:9 aspect ratio)
- **Game Area:** Full canvas for gameplay
- **HUD Elements:**
  - Top-left: Player 1 health bar + name
  - Top-right: Player 2 (AI) health bar + name
  - Center-top: Round indicator and timer
  - Center: Win/Lose announcements

### Visual Design

**Color Palette:**

- Background: Dark arena with warm lighting (#1a0a0a, #2d1515)
- Player 1: Blue fighter (#0066cc, #00aaff)
- Player 2 (AI): Red fighter (#cc0000, #ff3333)
- Health Bar P1: Gradient blue (#00ff88 to #00cc66)
- Health Bar P2: Gradient red (#ff4444 to #cc0000)
- UI Text: Gold (#ffd700) with dark outline
- Stage floor: Stone texture colors (#4a3728, #5c4433)

**Typography:**

- Game Title: "Press Start 2P" or similar retro font, 32px
- HUD Text: Bold sans-serif, 18px
- Win/Lose Text: 48px, gold with shadow

**Visual Effects:**

- Attack animations with motion blur effect
- Hit sparks on successful attacks
- Screen shake on heavy hits
- Health bar flash when damaged
- Particle effects for special moves

### Characters

**Player 1 (Player Character):**

- Name: "Blue Dragon"
- Color scheme: Blue/Cyan
- Height: ~180px
- Idle animation: Subtle breathing motion
- Moves: Punch, Kick, Special (energy wave)

**Player 2 (AI Opponent):**

- Name: "Red Fury"
- Color scheme: Red/Orange
- Height: ~180px
- AI behavior: Attack patterns, block randomly

### Stages

**Stage: Dragon Arena**

- Ancient fighting arena background
- Stone pillars on sides
- Atmospheric fire/lights
- Parallax background layers

---

## 3. Functionality Specification

### Core Features

1. **Character Movement:**
   - Left/Right movement (A/D or Arrow keys)
   - Jump (W or Up Arrow)
   - Crouch (S or Down Arrow)
   - Movement speed: 5px per frame
   - Jump height: ~150px

2. **Combat System:**
   - Punch (J key): Quick attack, low damage (5 HP)
   - Kick (K key): Medium attack, medium damage (8 HP)
   - Special Move (L key): Heavy attack, high damage (15 HP), has cooldown
   - Block (Space): Reduces damage by 70%

3. **Health System:**
   - Each fighter starts with 100 HP
   - Health bars deplete when hit
   - Round ends when one fighter reaches 0 HP

4. **Round System:**
   - Best of 3 rounds
   - 60-second timer per round
   - 3 second pause between rounds

5. **AI Opponent:**
   - Random movement patterns
   - Attacks when in range
   - Blocks occasionally
   - Difficulty: Medium

6. **Game States:**
   - Title Screen
   - Fighting (active gameplay)
   - Round End
   - Game Over (win/lose screen)

### User Interactions

- **Title Screen:** Press SPACE or ENTER to start
- **During Fight:** Control Player 1 with keyboard
- **Game Over:** Press SPACE to restart

### Controls

| Action     | Key   |
| ---------- | ----- |
| Move Left  | A / ← |
| Move Right | D / → |
| Jump       | W / ↑ |
| Crouch     | S / ↓ |
| Punch      | J     |
| Kick       | K     |
| Special    | L     |
| Block      | Space |

---

## 4. Acceptance Criteria

### Visual Checkpoints

- [ ] Canvas renders at 1024x576
- [ ] Both fighters visible with distinct colors
- [ ] Health bars display correctly at top
- [ ] Background stage renders with atmosphere
- [ ] Attack animations play on key press
- [ ] Hit effects visible when attacks connect

### Functional Checkpoints

- [ ] Player 1 moves smoothly with keyboard
- [ ] All attack types work (punch, kick, special)
- [ ] Health decreases on hits
- [ ] AI opponent moves and attacks
- [ ] Round timer counts down
- [ ] Round ends when timer hits 0 or health = 0
- [ ] Win/Lose screen displays correctly
- [ ] Game can be restarted

### Performance

- [ ] Smooth 60 FPS gameplay
- [ ] No input lag
- [ ] Responsive controls
