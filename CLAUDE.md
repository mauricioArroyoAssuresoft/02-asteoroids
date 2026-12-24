# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Asteroids clone in plain HTML5 Canvas + vanilla JS (ES6+). No dependencies, no bundler, no package.json, no tests, no linter. Docs and in-game text are in Spanish (e.g. `NIVEL`, `PUNTAJE`); keep new UI strings and comments in Spanish for consistency.

## Running

Open `index.html` directly in a browser, or serve with `npx serve .` (http://localhost:3000). There is no build step; reload the page to see changes.

## Architecture

All logic lives in a single script, `game.js`, loaded by `index.html` onto an 800×600 `<canvas id="canvas">` (`W`/`H` constants in `game.js` must match the canvas attributes). Everything is top-level script scope (`'use strict'`, no modules).

- **Entities** (`Bullet`, `Asteroid`, `Ship`, `Particle`, `PowerUp`): each owns `update(dt)` and `draw()` and draws straight to the global `ctx`. Removal is by setting `dead = true`; the main `update` filters dead entities out of the arrays each frame.
- **Game state**: module-level globals (`ship`, `bullets`, `asteroids`, `particles`, `powerUps`, `score`, `lives`, `level`) reset by `initGame()`. `state` is `'playing' | 'dead' | 'gameover'`:
  - `dead`: 2s respawn timer; asteroids and particles keep moving, ship is reset afterward.
  - `gameover`: Space calls `initGame()`.
- **Loop**: `requestAnimationFrame` → `update(dt)` → `draw()`. `dt` is in seconds and clamped to 0.05 to avoid tunneling after tab switches. All speeds are in px/s (accelerations px/s²).
- **World** is toroidal: positions wrap via `wrap(v, max)`; collisions use simple circle distance (`dist` vs. `radius`). Ship–asteroid collision uses `a.radius * 0.82` for a forgiving hitbox.
- **Asteroid sizes** are 1–3, indexed into the parallel arrays `RADII`, `SPEEDS`, `POINTS` (index 0 unused). Destroyed asteroids `split()` into two of `size - 1`; size 1 yields none. Clearing all asteroids triggers `nextLevel()` (spawns `3 + level`).
- **Input**: `keys[code]` is held-state; `pressed(code)` is a one-shot "just pressed" consumed on read (used for Space to fire/restart, so holding Space does not auto-fire).

## Notes

Power-ups: three types, `PowerUp.type` `'triple'` | `'shield'` | `'slow'` (uniform random at drop, chosen from `POWERUP_TYPES` in `destroyAsteroid`; look in `POWERUP_STYLE`). Slow Motion: pickup sets `ship.slowMo = SLOW_DURATION` (6s); `update()` computes `adt = dt * SLOW_FACTOR (0.5)` and passes it only to `asteroids.forEach(a => a.update(adt))`; purple tint + HUD `SLOW-MO`; cleared in `killShip()`. Escudo Temporal: pickup sets `ship.shield = SHIELD_DURATION` (5s); a ship–asteroid hit with shield > 0 zeroes it and destroys that asteroid instead of `killShip()`; drawn as a `SHIELD_COLOR` (`#4f8`) circle around the ship, HUD line `ESCUDO <seg>s`. Disparo Triple: picking up a `PowerUp` sets `ship.tripleShot = POWERUP_DURATION` (10s) and `Ship.tryShoot` fires 3 bullets with a `TRIPLE_SPREAD` (0.18 rad, ~10°) fan. The pickup lives `POWERUP_TTL` (12s) and blinks during its last 2s. Drops: `POWERUP_DROP_CHANCE` (0.15) per destroyed asteroid, at most one per level (`powerUpSpawned`), guaranteed on the 5th kill (`killsSinceSpawn`); both reset in `initGame()`/`nextLevel()`. The HUD shows `3x <seg>s` in blue (`#4af`) under the score. Hiperpropulsión: `'hyper'` (en `POWERUP_TYPES`, ahora 4 tipos); pickup sets `ship.hyper = HYPER_DURATION` (8s); `Ship.update` multiplica `THRUST` por `HYPER_THRUST_MULT` (2.5) y limita la velocidad a `HYPER_MAX_SPEED` (650); HUD `HYPER`; cleared in `killShip()`. Bomba Nova: `PowerUp.type` `'nova'`, fuera de `POWERUP_TYPES`; `destroyAsteroid` la elige con `NOVA_DROP_SHARE` (0.2) antes del sorteo uniforme. Efecto instantáneo al recoger: `novaBomb()` mata todos los asteroides sin `split()`, suma `POINTS`, activa `novaFlash` (destello naranja en `draw`); `nextLevel()` se dispara si no queda ninguno. `README.md` also mentions a "shooting star" asteroid type, which does not exist in `game.js` yet.
