# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No dependencies, no `package.json`, no build, no tests, no linter. The README is in Spanish, as is the UI text (overlay, HUD labels).

## Running

Open `index.html` directly, or serve statically: `python -m http.server 8000` and visit `http://localhost:8000`.

## Architecture

Three files; all logic lives in `game.js` (a single script loaded via a plain `<script>` tag, strict mode, global state):

- `index.html` defines the DOM that `game.js` looks up by id at load (`board`, `next-canvas`, `score`, `lines`, `level`, `overlay`, `overlay-title`, `overlay-score`, `restart-btn`). Renaming an id requires updating the lookups at the top of `game.js`.
- Game state is a set of module-level `let` variables (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, ...) reset in `init()`, which also serves as the restart handler.
- Board cells hold `0` or a piece type index `1–7`. That same index is used for `PIECES` shapes and `COLORS`, so adding or reordering pieces means editing both arrays together.
- Piece lifecycle: `spawn()` (promotes `next`, ends the game if it collides immediately) → movement/rotation via `collide()` → `lockPiece()` = `merge()` + `clearLines()` + `spawn()`. Both gravity (`loop`) and soft/hard drop funnel into `lockPiece()`.
- `loop` is a `requestAnimationFrame` loop. It accumulates elapsed time against `dropInterval`. Pause and game over stop it with `cancelAnimationFrame(animId)`, and unpausing restarts it manually. Any new code that stops or starts the loop must keep `animId` and `lastTime` consistent.
- Rotation is a simple matrix rotation plus horizontal kicks `[0, -1, 1, -2, 2]` (no SRS tables). Pieces are not rotated about a fixed pivot beyond their matrix size (O is 2×2, I is 4×4, others 3×3).

## Gotchas

- Canvas size is hardcoded in `index.html` (`300×600` for the board, `120×120` for next). If `COLS`, `ROWS` or `BLOCK` change in `game.js`, update the canvas attributes to match.
- The next-piece preview uses its own block size (`NB = 30` inside `drawNext`) in a 4×4 grid.
- Speed formula: `max(100, 1000 - (level - 1) * 90)` ms, duplicated as the initial `1000` in `init()` and in `clearLines()`. Score for line clears is `LINE_SCORES[n] * level`; hard drop gives +2 per cell, soft drop +1 per row.
