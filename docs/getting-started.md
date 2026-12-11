# Getting started — WeatherGPT

SIH 2026 conversational weather & disaster-intelligence dashboard: chat assistant, IMD-style alerts, Leaflet hazard map, city pages, Telegram bot server, and an optional FastAPI/MQTT backend. Live demo via GitHub Pages.

## Prerequisites (detected from this repo)

- Languages: JavaScript, HTML, Python, Dockerfile
- Manifests present: /docker-compose.yml, backend/Dockerfile, backend/requirements.txt
- Python packages (backend/requirements.txt): fastapi, uvicorn, httpx

## Install & run

- Python deps (backend/requirements.txt): `pip install -r backend/requirements.txt`
- Docker Compose: `docker compose up --build`

## Configuration (variable names only, from the repo's own template)

- `groqApiKey`
- `groqEndpoint`
- `telegramBotToken`

Copy the template (e.g. `.env.example` → `.env.local`) and fill in your own
values locally. Never commit real secrets.
