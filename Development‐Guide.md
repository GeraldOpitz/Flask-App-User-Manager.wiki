# Development Guide

This guide covers environment setup, commands, code style, branching, commits, reviews, and everyday workflows for the **User Manager (Flask)** project.

---

## Environment Variables

| Name           | Meaning                                     | Default       | Example                                                |
|----------------|---------------------------------------------|---------------|--------------------------------------------------------|
| `FLASK_APP`    | Flask entrypoint                            | `app.py`      | `export FLASK_APP=app.py`                              |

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
