# CI/CD

This page describes how Continuous Integration and Continuous Delivery (CI/CD) are set up for the **User Manager (Flask)** project using **GitHub Actions**. It includes ready-to-use workflows for testing, linting, coverage, and building/pushing Docker images, plus recommendations for branch protection, versioning, and release automation.

---

## Goals

- Run **lint** and **tests** automatically on every **push** and **pull_request**.
- Enforce a **coverage threshold** (≥ 80% recommended).
- Cache dependencies to keep CI fast.
- build & publish a **Docker image** on merges/tags.
- Keep `main` protected (required checks must pass).

---

## Required Secrets (if publishing images)

If you plan to push images to a registry:

- **GitHub Container Registry (GHCR)**: uses `${{ secrets.GITHUB_TOKEN }}` by default.
- **Docker Hub**:  
  - `DOCKERHUB_USERNAME`  
  - `DOCKERHUB_TOKEN` (create a personal access token)

Add secrets in: **Repo Settings → Secrets and variables → Actions → New repository secret**.

---

## 1) CI (Lint + Tests + Coverage)

Create `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    permissions:
      contents: read
