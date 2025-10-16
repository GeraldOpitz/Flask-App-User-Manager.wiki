# Requirements

* Python 3.10+ (3.12 recommended)

* pip, venv, git

* Docker & Docker Compose

# Local Setup

## 1) Clone
git clone https://github.com/GeraldOpitz/User-manager.git
cd User-manager

## 2) Create & activate virtual env
python -m venv .venv
### Linux/macOS:
source .venv/bin/activate
### Windows (PowerShell):
.venv\Scripts\Activate

## 3) Install dependencies
pip install -r requirements.txt

## 4) Set environment variables
### Linux/macOS:
export FLASK_ENV=development
export FLASK_APP=app.py
### Windows (PowerShell):
$env:FLASK_ENV="development"
$env:FLASK_APP="app.py"

## 5) Run the app
flask run --port 5000 
or
python app.py

## 6) Open in browser
http://localhost:5000



# Database

* Default: SQLite local file (e.g., users.db) auto-created on first run.

