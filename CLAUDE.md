# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Asteroids clone on plain HTML5 Canvas. No dependencies, bundler, `package.json`, build step, linter or test suite. All game logic lives in `game.js`, loaded by `index.html` as a classic script (not a module), so it also works over `file://`. Keep it that way unless asked otherwise.

## Commands

```bash
npx serve .            # then open http://localhost:3000 (opening index.html directly also works)
node --check game.js   # syntax check only
```

Verify behavior changes by playing the game in a browser.

## Architecture of `game.js`

- **Loop**: `requestAnimationFrame` → `update(dt)` → `draw()`. `dt` is in seconds, capped at 0.05. Speeds, timers and cooldowns are per second; the exception is the ship's `DRAG`, applied once per frame and therefore frame-rate dependent.
- **State**: module-level globals (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, `deadTimer`) reset by `initGame()`. `state` is `'playing' | 'dead' | 'gameover'`, and `update()` returns early for the last two, each branch choosing which entities keep animating.
- **Entities**: `Bullet`, `Asteroid`, `Ship`, `Particle` each implement `update(dt)` and `draw()`. Removal is by setting `dead = true` and filtering the array afterwards. `Ship` is a single reused instance, restored with `reset()`, which also grants respawn invincibility.
- **Collisions**: handled inline in `update()` as circle distance checks. Asteroid fragments from `split()` are collected separately and concatenated after the bullet loop, so they cannot be hit in the frame they spawn.
- **Asteroid tuning**: `RADII`, `SPEEDS`, `POINTS` are indexed by size 1–3 (index 0 is a placeholder).
- **Input**: `keys` holds held state (use for rotation/thrust); `pressed(code)` consumes a one-shot press (use for shooting/restart).
- **Coordinates**: fixed 800×600 (`W`, `H`, duplicated in the canvas attributes in `index.html`). Positions wrap with `wrap()`, except particles. Collision distance does not account for wrapping across edges.

## Conventions

- Code comments, on-screen text and README are in Spanish.
- The only power-up is the triple shot (`PowerUp` class, at most one spawn per level). The README also mentions a "shooting star" asteroid type, which is not implemented in `game.js`.


