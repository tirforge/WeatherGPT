# Development — WeatherGPT

SIH 2026 conversational weather & disaster-intelligence dashboard: chat assistant, IMD-style alerts, Leaflet hazard map, city pages, Telegram bot server, and an optional FastAPI/MQTT backend. Live demo via GitHub Pages.

## Commands (from this repo's manifests)

- Python deps (backend/requirements.txt): `pip install -r backend/requirements.txt`
- Docker Compose: `docker compose up --build`

## Editing

- Keep changes scoped; read the nearest README/manifest before editing a subsystem.
- Regenerate this docs folder when layout or run commands change (it mirrors the committed tree at generation time).
- Published site: this repo is served via GitHub Pages — pushes to the default branch publish automatically.
- Docker: Docker/compose files are present — prefer `docker compose up --build` where a compose file exists.
