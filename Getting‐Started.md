# Requirements

* Python 3.10+ (3.12 recommended)

* pip, venv, git

* Docker & Docker Compose

## Installation and Setup

1. **Clone the repository**:

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

2. Run the setup script:
./setup.sh
if you are using WSL you may need to run:

```bash
sudo apt update && sudo apt install dos2unix -y 
dos2unix setup.sh
```

4. Open the container in Docker Desktop and visit http://127.0.0.1:5000
 in your browser.




# Database

* Default: SQLite local file (e.g., users.db) auto-created on first run.

