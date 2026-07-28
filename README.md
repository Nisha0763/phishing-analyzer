# Phishing Email Analyzer

A full-stack web app that analyzes emails for phishing indicators.

## Live Demo
- Frontend:https://phishing-email-analyzer.netifly.app
- Backend API:https://phishing-analyzer-v714.onrender.com

## Tech Stack
- Backend: Python, Flask, SQLAlchemy, PostgreSQL
- Frontend: React, axios
- Hosting: Render (backend + database), Netlify (frontend)

## How it works
The React frontend uploads an email to the Flask backend, which parses the
message, runs phishing-detection checks (sender spoofing, dangerous URLs,
urgency language, dangerous attachments, failed SPF/DKIM/DMARC), scores it
0–100, saves the result to PostgreSQL, and returns a detailed report.

## Run locally
Backend:
    cd backend
    python -m venv venv && source venv/bin/activate
    pip install -r requirements.txt
    export FLASK_APP=wsgi.py FLASK_ENV=development
    flask run
Frontend:
    cd frontend
    npm install
    npm start

## Author
[Nisha]