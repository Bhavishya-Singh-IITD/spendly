# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Spendly — a personal expense tracker built with Flask and server-rendered Jinja templates. The project is a step-by-step tutorial scaffold: only the landing, auth-page, terms and privacy templates exist so far. The rest is stubbed for later steps.

## Commands

```bash
source venv/bin/activate          # local virtualenv is in ./venv
pip install -r requirements.txt   # flask, werkzeug, pytest, pytest-flask
python app.py                     # dev server on http://localhost:5001 (debug=True)
pytest                            # run tests (none exist yet)
pytest path/to/test_file.py::test_name   # run a single test
```

There is no linter or build step configured.

## Architecture

- `app.py` — single Flask app; all routes live here. Real routes (`/`, `/register`, `/login`, `/terms`, `/privacy`) only render templates; they have no form handling or auth yet. The remaining routes (`/logout`, `/profile`, `/expenses/add`, `/expenses/<id>/edit`, `/expenses/<id>/delete`) are placeholders returning plain strings, labeled with the tutorial step that will implement them. Replace the placeholder when implementing a step; don't add duplicate routes.
- `database/db.py` — intentionally comment-only for now. It is meant to hold `get_db()` (SQLite connection with `row_factory` and foreign keys on), `init_db()` (`CREATE TABLE IF NOT EXISTS`) and `seed_db()`. Nothing imports it yet.
- `templates/` — `base.html` provides the navbar, footer and the `title`, `head` and `content` blocks. Pages extend it. Link with `url_for(...)`, not hardcoded paths.
- `static/css/style.css` is the global stylesheet loaded by `base.html`. `static/css/landing.css` is landing-page-only. Pull it in through the `head` block.
- `static/js/main.js` is currently essentially empty. The "See how it works" YouTube modal logic lives with the landing page. The project uses vanilla JS only, with no frameworks or JS libraries.
- Design language: DM Serif Display and DM Sans fonts, loaded from Google Fonts in `base.html`. New pages should match the existing theme (see `terms.html` and `privacy.html`).

## Conventions

- Commits are small and scoped to one change, with messages prefixed by area, e.g. `landing: add terms and conditions page and route`.
- `file.txt` holds the author's past prompts and commit messages; it is not used by the app.
