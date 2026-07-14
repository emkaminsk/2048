# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Flask app that serves several self-contained browser games (for example 2048, Snake, Arkanoid) through a shared shell (`index.html` + `shell.js` + `style.css`). Each game lives in `src/<game>/` and is loaded into an `<iframe>`. Games are vanilla HTML/CSS/JS on a canvas/DOM — no framework, no build step, no bundler. `app.py` is a thin Flask static-file server.

## Commands

Run the app locally (needed before tests — they do not start the server):
```bash
uv run --with flask==2.3.3 --with Werkzeug==2.3.7 flask --app app run --port 5099
```
Then open http://127.0.0.1:5099/

Run tests (require the app already running on port 5099 in another terminal; they are plain scripts, not pytest):
```bash
uv run --with playwright python src/2048/test/test_shell.py
uv run --with playwright python src/snake/test/test_snake.py
uv run --with playwright python src/arkanoid/test/test_levels.py
```
`BASE_URL` env var overrides the test target (default `http://127.0.0.1:5099`). Use the `/test` skill to start the server, run all suites, and tear down.

Python deps use `uv` only (never pip/poetry/conda). Lint/format Python with Ruff (config in `ruff.toml`):
```bash
uv run --with ruff ruff check .
uv run --with ruff ruff format .
```
JS/HTML/CSS have no linter or formatter; edited `.js`/`.py` files are syntax-checked automatically by a PostToolUse hook (`.claude/settings.json`).

## Workflow

- **Pushing to `main` auto-deploys to production** via `.github/workflows/deploy.yml` (SSH to VPS, `git pull`, restart `game2048.service`). Never commit or push directly to `main`.
- Work on a feature branch and open a PR; the user merges to deploy.
- **Run the Playwright tests before every commit** that touches game code, and only commit if they pass.
- Port 5099 is dev/tests only — do not conflate it with the production gunicorn port.

## Adding content

- **New game:** create `src/<game>/index.html` (self-contained), then register it in `index.html`'s sidebar: `<li><button class="game-link" data-src="/src/<game>/index.html">…</button></li>`. The `/add-game` skill scaffolds this.
- **New Arkanoid level:** dropping a `src/arkanoid/levels/level*.txt` is not enough — you must also add it to the `LEVEL_FILES` array in `src/arkanoid/game.js`. Format reference: `src/arkanoid/levels/README.txt`. Rules the test enforces: ≤10 columns, valid tile chars only, ≥1 destructible tile, and rock tiles (`X`) must not wall off a destructible tile (the level must stay winnable).
