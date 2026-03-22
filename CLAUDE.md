# Dhurandhar Game Project

## Overview
Two browser-playable retro games. No build step, no dependencies, no server required — just open the HTML file in a browser.

## Files
| File | Description |
|------|-------------|
| `shooter.html` | **Dhurandhar** — 2D top-down shooter (main game) |
| `tictactoe.html` | Two-player Tic Tac Toe with score tracking |

## How to Run
```bash
open shooter.html
open tictactoe.html
```

## Tech Stack
- Vanilla JS + HTML5 Canvas 2D API + Web Audio API
- No frameworks, no npm, no build tools
- All sprites drawn programmatically with Canvas `fillRect` / `arc` (no external images)
- All audio synthesized via Web Audio API (no external audio files)

---

## Shooter Game Architecture (`shooter.html`)

All code lives in one file, divided by `// ================================` section headers:

| Section | Key symbols |
|---------|-------------|
| `CONSTANTS` | `PLAYER_SPEED`, `BULLET_SPEED`, `FIRE_COOLDOWN`, `PLAYER_MAX_HP`, `DMG_COOLDOWN` |
| `ENEMY_DEFS` | `{ grunt, runner, tank }` — stat objects (color, speed, hp, score, radius) |
| `LEVELS` | 5-element array — each has `si` (spawn interval ms) and `q` (enemy type queue) |
| `MUSIC ENGINE` | `startMusic()`, `stopMusic()`, `musicTick()` — Web Audio step sequencer |
| `PARTICLES` | `spawnParticles()`, `muzzleFlash()`, `updateParticles()`, `drawParticles()` |
| `SPRITE DRAWING` | `drawPlayer(x, y, angle)`, `drawEnemy(e)` |
| `BACKGROUND / HUD` | `drawBackground()`, `drawHUD()` |
| `PLAYER` | `createPlayer()`, `updatePlayer(dt)`, `fireBullet()` |
| `ENEMIES` | `spawnEnemy(type)`, `updateEnemies(dt)` |
| `BULLETS` | `updateBullets(dt)`, `drawBullets()` |
| `STATE SCREENS` | `drawMenu()`, `drawLevelDone()`, `drawGameOver()`, `drawVictory()` |
| `GAME INIT` | `startGame()`, `loadLevel()` |
| `GAME LOOP` | `loop(ts)` via `requestAnimationFrame` |

### State Machine
```
MENU → PLAYING → LEVEL_DONE → PLAYING (next level)
                            ↘ VICTORY
       PLAYING → GAME_OVER
```
State variable: `state` (values in `ST` enum: `MENU`, `PLAYING`, `LEVEL_DONE`, `GAME_OVER`, `VICTORY`)

### Enemy Types
| Type | Color | Speed | HP | Score |
|------|-------|-------|----|-------|
| Grunt | Red | 78px/s | 2 | 10 |
| Runner | Orange | 165px/s | 1 | 15 |
| Tank | Purple | 44px/s | 6 | 30 — may drop +1 HP on death |

### Controls
| Input | Action |
|-------|--------|
| Arrow keys / WASD | Move player |
| Mouse | Aim (player rotates to face cursor) |
| Left click (hold) | Shoot |
| Enter / Space | Start / Retry |

---

## Git & GitHub Workflow

- **Remote:** https://github.com/bevbees/dhurandhar-game
- **Branch:** `main`
- **Rule: always commit + push after every meaningful change** so we can revert if needed

### Commit Message Format
```
<type>: <short summary under 72 chars>

<optional body explaining what changed and why>

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
```

**Types:** `feat` · `fix` · `style` · `refactor` · `chore`

### Typical workflow
```bash
git add <files>
git commit -m "feat: add new enemy type"
git push
```

---

## Coding Conventions
- Keep each game as a **single self-contained HTML file** — no splitting into separate JS/CSS files
- Section headers: `// ================================`
- Pixel-art sprites: `ctx.save()` → `ctx.translate(x,y)` → `ctx.rotate(angle)` → draw with `fillRect` → `ctx.restore()`
- Delta-time (`dt`) passed to all update functions; cap at `0.05s` to prevent physics tunnelling
- Music: use the Web Audio scheduling pattern in `musicTick()` (schedule ~180ms ahead, tick every 80ms)
