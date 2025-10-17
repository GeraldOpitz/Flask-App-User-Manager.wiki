# Troubleshooting & FAQ

Common problems and quick fixes for the **User Manager (Flask)** app.  
See also: [[Getting-Started]] · [[Development‐Guide]] · [[Architecture]] · [[Testing]] · [[Docker-and-Deployment]] · [[CI-CD]]


---

## Quick Diagnostics

```bash
# 1) Check Python env and packages
python --version
pip list

# 2) Run app in debug (local)
export FLASK_ENV=development; export FLASK_APP=app.py
flask run --port 5000

# 3) Run tests with coverage (shows missing lines)
pytest --cov=./ --cov-report=term-missing -q
