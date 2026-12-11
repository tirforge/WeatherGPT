# Architecture — WeatherGPT

SIH 2026 conversational weather & disaster-intelligence dashboard: chat assistant, IMD-style alerts, Leaflet hazard map, city pages, Telegram bot server, and an optional FastAPI/MQTT backend. Live demo via GitHub Pages.

## Layout (top two levels, sensitive filenames omitted)

- `.gitignore`
- `AI-Model-Strategy.md`
- `Build-Plan.md`
- `DESIGN-HANDOFF.md`
- `DESIGN-MANIFEST.json`
- `README.md`
- `app.js`
- `backend/Dockerfile`
- `backend/main.py`
- `backend/mosquitto.conf`
- `backend/requirements.txt`
- `city.html`
- `config.example.js`
- `design.md`
- `docker-compose.yml`
- `index.html`
- `manifest.json`
- `plus.js`
- `service-worker.js`
- `telegram_bot_server.py`
- `weather-logo.svg`

## Entry points & shape

- Top-level entries: .gitignore, AI-Model-Strategy.md, Build-Plan.md, DESIGN-HANDOFF.md, DESIGN-MANIFEST.json, README.md, app.js, backend, city.html, config.example.js, design.md, docker-compose.yml, index.html, manifest.json, plus.js, service-worker.js, telegram_bot_server.py, weather-logo.svg
- Languages (GitHub): JavaScript, HTML, Python, Dockerfile
- Detected entry files: index.html
- Python deps: `backend/requirements.txt` (3 packages listed in docs/getting-started.md)

## Where to look next

- Repo root README for the project's own narrative/history.
- Manifests named in getting-started.md for exact dependencies/commands.
