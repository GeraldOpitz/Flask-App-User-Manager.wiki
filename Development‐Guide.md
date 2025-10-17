# Development Guide

This guide covers environment setup, commands, code style, branching, commits, reviews, and everyday workflows for the **User Manager (Flask)** project.

---

## Environment Variables

| Name           | Meaning                                     | Default       | Example                                                |
|----------------|---------------------------------------------|---------------|--------------------------------------------------------|
| `FLASK_ENV`    | Flask environment (`development`/`production`) | `development` | `export FLASK_ENV=development`                         |
| `FLASK_APP`    | Flask entrypoint                            | `app.py`      | `export FLASK_APP=app.py`                              |
| `DATABASE_URL` | SQLAlchemy URI (overrides local SQLite)     | *(empty)*     | `export DATABASE_URL=sqlite:///users.db`               |

> When `DATABASE_URL` is empty, a local SQLite file (e.g., `users.db`) is created on first run.

---

## Common Commands

> Run these from the repository root.

### Virtual Environment
```bash
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```
