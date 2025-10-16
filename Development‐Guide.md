# Architecture

This document explains the system design of the **User Manager (Flask)** app: layers, components, data model, request flow, configuration, and cross-cutting concerns (logging, errors, security).

---

## High-Level Overview

- **Framework:** Flask (lightweight WSGI micro-framework)
- **Views:** Jinja2 templates (server-side rendered HTML)
- **Data Access:** SQLAlchemy ORM
- **Database:** SQLite (default, file-based). Can be swapped via `DATABASE_URL`.
- **Assets:** `/static` (CSS/JS)
- **Tests:** `pytest` with Flask test client

### Component Diagram (Mermaid)

```mermaid
flowchart LR
  Browser[Browser] -->|HTTP| Flask[Flask App (app.py)]
  Flask --> Routes[Routes / Controllers]
  Routes --> Services[Service / Business Logic]
  Services --> ORM[(SQLAlchemy ORM)]
  ORM --> DB[(SQLite or other RDBMS)]
  Routes --> Templates[Jinja2 Templates]
  Templates --> Browser
