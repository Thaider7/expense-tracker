# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies (activate venv first)
pip install -r requirements.txt

# Run the development server (port 5001)
python app.py

# Run tests
pytest

# Run a single test file
pytest tests/test_something.py

# Run a single test by name
pytest -k "test_name"
```

> The app runs in debug mode on `http://localhost:5001` by default.

## Architecture

**Spendly** is a Flask web application for expense tracking targeting the Indian market (₹ currency). It follows a traditional server-rendered MVC pattern with no frontend build step.

### Stack

- **Backend**: Python / Flask 3.x with Jinja2 templating
- **Database**: SQLite via raw connections (no ORM) — file: `expense_tracker.db`
- **Frontend**: Vanilla JS, CSS custom design system, no framework or bundler
- **Testing**: pytest + pytest-flask

### Key Files

| File | Role |
|---|---|
| `app.py` | Flask app init, all route definitions |
| `database/db.py` | `get_db()`, `init_db()`, `seed_db()` — SQLite connection factory |
| `templates/base.html` | Shared layout; defines `title`, `head`, `content`, `scripts` blocks |
| `static/css/style.css` | Full design system (color palette, typography, components) |
| `static/js/main.js` | Client-side JS (progressively built as features are added) |

### Routing

All routes are registered directly on `app` in `app.py` using `@app.route()` — no Flask blueprints. Currently implemented routes are `GET /`, `/register`, `/login`, `/terms`, `/privacy`. Stub routes for CRUD expenses and auth actions (`/logout`, `/profile`, `/expenses/add`, `/expenses/<id>/edit`, `/expenses/<id>/delete`) are placeholders pending implementation.

### Database Layer

`database/db.py` exposes three functions used across the app:
- `get_db()` — returns a SQLite connection with `row_factory = sqlite3.Row` and foreign keys enabled
- `init_db()` — runs `CREATE TABLE IF NOT EXISTS` DDL
- `seed_db()` — inserts sample data for development

The database file (`expense_tracker.db`) is gitignored and created on first `init_db()` call.

### Frontend Conventions

Templates extend `base.html` via `{% extends "base.html" %}`. Page-specific styles go in `{% block head %}`, content in `{% block content %}`, scripts in `{% block scripts %}`. The CSS design system uses CSS custom properties-style naming with classes like `.auth-card`, `.btn-primary`, `.form-group`, `.form-input`.

### Authentication

Not yet implemented. Forms in `login.html` and `register.html` are wired to POST endpoints that are stubs. Authentication will use Flask sessions (no external auth library).
