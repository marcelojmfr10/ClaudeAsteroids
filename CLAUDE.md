# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running locally

```
npx serve .
```

Or open `index.html` directly in a browser. There is no build step — changes to `game.js` are live on browser refresh.

## Gotchas

- **Canvas size is hardcoded in two places:** `const W = 800; const H = 600;` in `game.js` AND the `width`/`height` attributes on the `<canvas>` element in `index.html`. Both must match.
- **`pressed()` is a destructive read** — it clears the key flag after the first call. Call it at most once per frame per key; calling it twice in the same frame will silently miss the second check.
- **`dt` is capped at 50ms** (`Math.min((ts - lastTime) / 1000, 0.05)`) to prevent physics explosions when the tab loses focus.

## Code style

- 2-space indentation
- Single quotes for strings
- Semicolons required
- ES6 classes for game entities (`Ship`, `Asteroid`, `Bullet`, `Particle`)
- Comments written in Spanish
- Section dividers use the form: `// ── Label ─────────────────`
