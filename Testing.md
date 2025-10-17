# Testing

This page explains how to set up, write, run, and extend unit tests for the **User Manager (Flask)** app. We use **pytest** 

---

## Goals

- Fast, isolated, repeatable tests
- Clear failure messages
- ≥ 80% coverage target (course goal)
- CI-friendly (non-interactive, deterministic)

---

## Test Stack

- **pytest** — test runner
- **pytest-cov** — coverage
- **Flask test client** — request/response testing
- **Temporary SQLite DB** — data isolation per test session/case

---

## Installation

```bash
# From the project root
pip install -r requirements.txt           # if tests deps are listed there
# or explicitly:
pip install pytest pytest-cov
