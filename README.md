# Local AI-Powered CRUD API
Name: Mangaleswari M

A FastAPI backend that stores notes in SQLite, answers questions with a local
Llama model through Ollama, and runs as a Linux systemd service.

## Install and run (Ubuntu / WSL)
    curl -fsSL https://ollama.com/install.sh | sh
    ollama pull llama3.2:1b
    python3 -m venv venv
    source venv/bin/activate
    pip install -r requirements.txt
    uvicorn app.main:app --port 8000

Open http://localhost:8000/docs

To run as a service, change the username in local-ai-api.service, copy it to
/etc/systemd/system/, then run:

    sudo systemctl daemon-reload
    sudo systemctl enable --now local-ai-api

## Endpoints
- GET /health
- GET /notes
- POST /notes
- GET /notes/{note_id}
- PUT /notes/{note_id}
- DELETE /notes/{note_id}
- POST /ai/ask
- GET /ai/history

## Model
llama3.2:1b, because it is small (1.3 GB) and runs on my laptop.

## Problem I faced
pip install failed because my internet timed out. I solved it by using
longer timeout and retry options.

## Screenshots
![1](screenshots/screenshot1.png)
![2a](screenshots/screenshot2a.png)
![2b](screenshots/screenshot2b.png)
![3a](screenshots/screenshot3a.png)
![3b](screenshots/screenshot3b.png)
![4](screenshots/screenshot4.png)
![5](screenshots/screenshot5.png)
