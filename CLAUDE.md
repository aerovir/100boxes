# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A single-file interactive simulation of the "100 prisoners" problem, rendered as an 8-bit-style pixel-art game. The entire application is a self-contained HTML file with embedded CSS and JavaScript (~560 lines).

## Simulation Logic

- **The problem**: 100 prisoners each may open up to 50 of 100 boxes. Their optimal strategy — every prisoner starts at the box matching their own number and follows the paper trail (the "loop strategy") — yields ~31% success.
- **Core algorithm** (`genPerm`, `findCycles`, `simOne`): generates a random permutation, decomposes it into cycles, then simulates each prisoner following their chain. A prisoner succeeds if their chain length ≤ 50.
- **Game state**: stored in a single global `gData` object returned by `runGame()` — includes the permutation, cycle decomposition, per-prisoner results, and whether all were freed.

## Architecture

- **No build step, no dependencies, no framework** — just open `100_prisoners.html` in a browser.
- The file is organized as: styles → HTML → i18n → permutation engine → canvas renderer → game-loop state machine → event handlers.
- **Rendering**: pixel-art aesthetic via Canvas 2D API, using a `Press Start 2P` retro font from Google Fonts, with a custom palette (`C` object) and sprite-like functions (`drawPris`, `drawBox`).
- **State machine** (`advance`): phases are `enter → walk → open → reveal → found` (or `fail`). Each phase advances through a fixed number of animation frames before transitioning.
- **I18n**: inline RU/EN translations in the `I18N` object; no framework, just `data-i18n` attributes updated by `updI18n()`.
- **Performance**: animation loop via `requestAnimationFrame`; speed multiplier (1x/2x/4x/8x) runs multiple `advance()` ticks per frame. No requestIdleCallback or worker usage — the single-page pattern keeps it simple.

## Development

- **Run**: open `100_prisoners.html` in any browser with file:// access or a local static server (`python3 -m http.server`, `npx serve`, etc.).
- **Testing**: manual visual testing only. No test framework. The permutation engine (`genPerm`, `findCycles`, `simOne`) is the unit-testable core — running simulations headlessly via `node -e "eval(require('fs').readFileSync('100_prisoners.html','utf8').match(/<script>([\\s\\S]*?)<\\/script>/)[1]); ..."` can verify statistical correctness.
- **Relevant config**: `.claude/settings.local.json` permits `node` and headless Chrome commands for testing.
