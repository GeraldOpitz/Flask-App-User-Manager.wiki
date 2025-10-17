# CI/CD Setup

This page explains how the continuous integration and deployment (CI/CD) setup works for this project using a Bash setup script, Python virtual environments, testing, and Docker.

## Overview

The project includes a `setup.sh` script that automates the development environment setup, dependency installation, running tests, and starting the Docker container. This ensures that all developers and CI/CD pipelines use a consistent environment.

---

## Setup Script: `setup.sh`

The `setup.sh` script performs the following steps:

```bash
#!/bin/bash
set -e
```

## 1. Create a Virtual Environment

If a virtual environment does not exist, the script creates one:

```bash
if [ ! -d ".venv" ]; then
    python3 -m venv .venv
else
    echo "Virtual environment already exists."
fi
```

Uses Python 3 to create a virtual environment in the .venv directory.

Ensures that dependencies are isolated from the system Python installation.

## 2. Activate the Virtual Environment

The script activates the virtual environment:

```bash
if [ -f ".venv/bin/activate" ]; then
    source .venv/bin/activate
elif [ -f ".venv/Scripts/activate" ]; then
    source .venv/Scripts/activate
else
    echo "Could not find virtual environment activation script."
    exit 1
fi
```

Works on both Linux/WSL (.venv/bin/activate) and Windows (.venv/Scripts/activate).

Activating the venv ensures that pip installs dependencies locally.

## 3. Install Dependencies

Dependencies are installed from requirements.txt:

`pip install --upgrade pip`

`pip install -r requirements.txt`

Ensures the latest version of pip is used.

Installs all required packages (e.g., Flask, Flask-SQLAlchemy, pytest).

## 4. Run Tests

The script runs automated tests to verify the setup:

`pytest tests/ --maxfail=1 --disable-warnings -q || echo "Some tests failed"`


Uses pytest to execute tests in the tests/ directory.

Stops after the first failure (--maxfail=1) to speed up feedback.

Ignores warnings for cleaner output.

If tests fail, the script continues, but logs a message.

## 5. Start Docker Container

Finally, the script builds and starts the Docker container:

`docker compose up --build -d`

Uses Docker Compose to build the application container.

Runs the container in detached mode (-d) for background execution.

Ensures the application environment is consistent for development and CI/CD pipelines.

## CI/CD Implications

This script can be used in CI/CD pipelines to prepare the environment automatically, run tests, and deploy the container.

### # ## Key advantages:

Consistency: All environments use the same Python packages and Docker configuration.

Automation: Reduces manual setup and human error.

Testing: Ensures tests are executed before deployment.

To integrate into a CI/CD pipeline, call ./setup.sh as part of your build workflow.
