# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Vanilla JS Tetris clone (HTML5 Canvas + CSS). No dependencies, no `package.json`, no build, no tests, no linter. UI text and README are in Spanish.

## Run

```bash
open index.html                 # direct
python3 -m http.server 8000     # or any static server → http://localhost:8000
```

## Architecture

Three files: `index.html` (DOM, two canvases, HUD, overlay), `style.css` (dark theme), `game.js` (all logic, global script, `'use strict'`, no modules).

`game.js` key points:
- **State** is module-level `let` globals (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, `dropAccum`, `animId`…), reset in `init()`.
- **Board**: `ROWS × COLS` matrix; `0` = empty, `1–7` = piece type. Piece shapes in `PIECES` store their type index as cell value, which doubles as the index into `COLORS` — keep `PIECES`, `COLORS` order in sync.
- **Loop**: `requestAnimationFrame(loop)` accumulates `dt` into `dropAccum`; on `≥ dropInterval` piece falls or `lockPiece()` (`merge` → `clearLines` → `spawn`). `spawn()` collision → `endGame()`.
- **Rotation**: `rotateCW` (transpose+reverse) + `tryRotate` with simple horizontal kicks `[0,-1,1,-2,2]` (not SRS).
- **Scoring/speed**: `LINE_SCORES[n] * level`; hard drop +2/cell, soft drop +1/row; level = `floor(lines/10)+1`; `dropInterval = max(100, 1000 - (level-1)*90)`.
- **Rendering**: `draw()` redraws grid, board, ghost (`alpha 0.2`), current piece every frame; `drawNext()` only on spawn. `drawBlock` shared by both canvases.
- Input: single `keydown` listener (`e.code`): arrows, `KeyX` rotate, `Space` hard drop, `KeyP` pause.

## Gotchas

- Changing `COLS`/`ROWS`/`BLOCK` requires updating `<canvas id="board">` `width`/`height` in `index.html` (`COLS*BLOCK` × `ROWS*BLOCK`).
- Next-piece preview assumes a 4×4 area at 30px (`next-canvas` is 120×120).
- Known bugs: resuming from pause doesn't re-hide the overlay; game over triggered inside `loop` doesn't stop the loop (`animId` reassigned after `cancelAnimationFrame`).
