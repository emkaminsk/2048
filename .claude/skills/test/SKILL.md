---
name: test
description: Start the Flask dev server on port 5099, run all three Playwright test suites (2048, snake, arkanoid), report results, and tear the server down. Use before committing game changes or when asked to run the tests.
---

# Run all tests

The Playwright suites need the app already running on port 5099 — they do not start it themselves. This skill orchestrates the full run.

## Steps

1. **Start the server in the background:**
   ```bash
   uv run --with flask==2.3.3 --with Werkzeug==2.3.7 flask --app app run --port 5099
   ```
   Launch it with `run_in_background: true`. Then wait/poll until http://127.0.0.1:5099/ responds (e.g. `curl -sf http://127.0.0.1:5099/ >/dev/null`).

2. **Run each suite** (as plain scripts — not pytest), capturing output:
   ```bash
   uv run --with playwright python src/2048/test/test_shell.py
   uv run --with playwright python src/snake/test/test_snake.py
   uv run --with playwright python src/arkanoid/test/test_levels.py
   ```
   If Playwright reports missing browsers, run `uv run --with playwright playwright install chromium` once, then retry.

3. **Report** which suites passed/failed, with the relevant failure output for any that failed.

4. **Tear down** the background server (kill the process you started). Do not leave port 5099 occupied.

## Notes
- `BASE_URL` overrides the target URL if the app is already running elsewhere — in that case skip steps 1 and 4.
- The arkanoid suite validates every `src/arkanoid/levels/*.txt` and checks that `LEVEL_FILES` in `src/arkanoid/game.js` matches the files on disk.
