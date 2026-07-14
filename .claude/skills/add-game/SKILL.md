---
name: add-game
description: Scaffold a new self-contained browser game under src/<game>/ and register it in the shell sidebar. Use when the user wants to add a new game to the collection.
disable-model-invocation: true
---

# Add a game

Usage: `/add-game <name>` (e.g. `/add-game tetris`). Uses `$ARGUMENTS` as the game slug (lowercase, no spaces).

Games are self-contained: each lives in `src/<game>/`, is vanilla HTML/CSS/JS on a canvas/DOM (no framework, no build step), and is loaded into the shell's `<iframe>`. Do not touch other games.

## Steps

1. **Create `src/<game>/`** with:
   - `index.html` — a self-contained page that links its own `style.css` and `game.js`. Mirror the structure of an existing game (e.g. read `src/snake/index.html`) so the look matches the shell.
   - `style.css` — game-specific styles only.
   - `game.js` — the game logic.

2. **Register in the sidebar:** edit the root `index.html` and add a list item to the sidebar `<ul>`, following the existing entries exactly:
   ```html
   <li><button class="game-link" data-src="/src/<game>/index.html"><i class="fa-solid fa-…"></i> <Game Name></button></li>
   ```
   Pick a fitting FontAwesome `fa-solid` icon that matches the ones already used.

3. **Verify** by running the app (`uv run --with flask==2.3.3 --with Werkzeug==2.3.7 flask --app app run --port 5099`) and confirming the game loads from the sidebar. Consider adding a Playwright test under `src/<game>/test/` mirroring `src/snake/test/test_snake.py`.

Follow the repo workflow in CLAUDE.md: work on a feature branch, run `/test` before committing, and open a PR (do not push to `main`).
