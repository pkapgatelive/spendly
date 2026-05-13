# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Run the development server (port 5001)
python app.py

# Run tests
pytest

# Run a single test file
pytest tests/test_filename.py

# Run a single test
pytest tests/test_filename.py::test_function_name
```

Activate the virtual environment first: `source venv/bin/activate`

## Architecture

This is a step-by-step educational Flask project called **Spendly** — a personal expense tracker. The project is built incrementally; many routes in `app.py` return placeholder strings for steps not yet implemented.

**Request flow:** `app.py` (routes) → `templates/` (Jinja2 HTML) → `static/` (CSS/JS)

**Database layer** (`database/`): `db.py` is the target file for Step 1 — students implement `get_db()`, `init_db()`, and `seed_db()`. `get_db()` should return a SQLite connection with `row_factory = sqlite3.Row` and `PRAGMA foreign_keys = ON`. The DB file is `expense_tracker.db` (gitignored).

**Templates** extend `base.html`. All pages share `static/css/style.css` and `static/js/main.js`. No JS framework — vanilla JS only.

**Planned route progression** (from `File_prompt.txt`):
- Steps 1–2: DB setup, auth (register/login/logout)
- Steps 3–4: Session handling, profile
- Steps 7–9: Expense CRUD (`/expenses/add`, `/expenses/<id>/edit`, `/expenses/<id>/delete`)
