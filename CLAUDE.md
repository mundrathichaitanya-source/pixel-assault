# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the game

Open `shooter.html` directly in Chrome or Edge — no build step, no server required.

```
start chrome "shooter.html"
```

There are no tests, no linter, and no package manager. The entire game is a single self-contained HTML file.

## Git workflow

**Commit and push after every meaningful change.** Never leave completed work uncommitted. This ensures we can always revert to a known-good state and never lose progress.

After each feature, fix, or tuning pass:

```
git add shooter.html        # or whichever files changed
git commit -m "<type>: <concise description of what changed and why>"
git push
```

Commit message types: `feat` (new feature), `fix` (bug fix), `balance` (gameplay tuning), `refactor` (code restructure with no behaviour change), `docs` (CLAUDE.md or comments).

Good examples:
- `feat: add shield power-up that absorbs one hit`
- `fix: prevent tank charge from pushing player off-screen`
- `balance: reduce fast enemy speed in levels 1-2 to ease early difficulty`

The remote is `origin` → `https://github.com/mundrathichaitanya-source/pixel-assault`.

## Architecture of `shooter.html`

The file is one `<script>` block divided into 14 labeled sections. Read them in order to understand data flow:

| Section | What it owns |
|---|---|
| 1 — CONFIG | All magic numbers (canvas size, speeds, damage, fire rate, colors). **Tune gameplay here first.** |
| 2 — Utilities | Pure functions: `lerp`, `clamp`, `rand`, `circlesOverlap`, `angleBetween`, `dist` |
| 3 — InputManager | Keyboard `Set`, canvas-relative mouse coords with CSS-scale correction |
| 4 — ParticleSystem | Flat `particles[]` array. `emit()` is generic; named presets (`emitExplosion`, `emitMuzzle`, `emitHit`, `emitDust`) wrap it. Particles carry a `layer` flag (`'above'`/`'below'`) for two-pass rendering. |
| 5 — Entity | Base class: `x/y/radius/hp/dead`. `takeDamage()` sets `dead` at 0 HP. |
| 6 — Player | Extends Entity. `update()` reads InputManager, moves, rotates `angle` to mouse, fires `Bullet`. Animations: `walkAnim` (float, drives leg sin-offset), `recoilOffset` (lerps to 0), `muzzleFlashTimer`. |
| 7 — Bullet | Extends Entity. Moves along `angle` each frame, carries a short `trail[]` for the glow effect, expires off-screen or after `lifetime` ms. |
| 8 — Enemy classes | `Enemy` base (chase AI, damage flash, stun, health bar). Three subclasses: `EnemyBasic` (straight chase), `EnemyFast` (zigzag via `sin(timeAlive)`), `EnemyTank` (slow + timed charge burst). `EnemyFactory.create(type, x, y, mult)` instantiates by string. |
| 9 — WaveManager + WAVE_DATA | `WAVE_DATA[level-1][wave-1]` defines each wave's enemy composition, stat multiplier, and spawn interval. `WaveManager` owns the spawn queue and state machine (`idle → active → clearing → levelClear/complete`). |
| 10 — HUD | Stateless renderer called each frame. Draws HP bar, score, level/wave text, and the wave-announcement banner (fade-in/hold/fade-out driven by `bannerTimer`). |
| 11 — Screen overlays | Three free functions: `drawTitle`, `drawLevelClear`, `drawGameOver`. Called by `Game._draw()` based on `game.state`. |
| 12 — AudioManager | Web Audio API oscillator tones only — no audio files. `enable()` must be called after a user gesture (done in `startGame()`). |
| 13 — Game | Owns all subsystems and the `requestAnimationFrame` loop. `_update(dt)` runs subsystem updates then collision checks. `_draw()` applies screen-shake via `ctx.translate`, renders in layer order, then draws HUD and overlays outside the shake transform. |
| 14 — Bootstrap | `window.onload` entry point. |

## Key conventions

- **Delta time**: all movement is `velocity * dt * 60` (normalized to 60 fps). `dt` is capped at 50 ms to prevent spiral-of-death on tab switch.
- **Collision**: circle-circle only (`circlesOverlap`). Enemy-enemy soft separation runs after all other updates to prevent stacking.
- **Entity lifecycle**: `entity.dead = true` marks for removal; `game.enemies` and `game.bullets` are filtered at the end of each `_update` call.
- **Sprite style**: all sprites use `ctx.save() / ctx.translate(entity.x, entity.y) / ctx.restore()`. No image assets — everything is canvas rects and paths.
- **Adding a new enemy type**: add a class extending `Enemy`, register it in `EnemyFactory.create`, add it to `WAVE_DATA` entries.
- **Tuning difficulty**: change the `mult`, `interval`, or enemy counts in `WAVE_DATA` (Section 9), or the base stats in the enemy constructors (Section 8).
