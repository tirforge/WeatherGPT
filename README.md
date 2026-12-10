# WeatherGPT — SIH26068

Multilingual conversational assistant for Indian weather and disaster information.
Built for Smart India Hackathon 2026, Ministry of Earth Sciences (IMD), Disaster Management, Software category.

- **Live demo:** https://tirforge.github.io/WeatherGPT-SIH26068/
- **Telegram bot:** [@Weathergpt_hackathon_bot](https://t.me/Weathergpt_hackathon_bot)

Ask in words, get a plan: color alert (Green / Yellow / Orange / Red), the rule behind it,
and what to do in the next three hours. English, Hindi, Tamil, Telugu, Bengali, Kannada,
with voice input and spoken replies.

## What is inside

**Web dashboard** (`index.html`)
Assistant chatbot, hazard map with city pins (Streets / Topo / Satellite, all keyless),
KPI cards, 7-day outlook, gauges, timeline, shelter map, IMD-style bulletins with QR codes,
cyclone VARUNA tracker, live disaster news ticker, light and dark themes, PWA with offline cache.

**City page** (`city.html?pin=695001&city=thiruvananthapuram`)
Per-pincode deep link: alert banner, 7-day alert levels, live Leaflet map, decision trace,
nearby relief shelters and hospitals, printable IMD bulletin.

**Telegram bot** (`telegram_bot_server.py`)
Commands: `/start /help /sos /report /reports /climate /cyclone /quake /space /nwp`.
Automatic place, role (farmer, fisherman, aviation, planner, researcher, citizen) and
language detection. Typing indicator while loading. USSD menu (`*99*68#`) for feature phones.

**Engine guarantees**
- Numeric guard rejects any AI reply whose figures differ from fetched telemetry.
- Prompt-injection shield ignores instructions embedded in user messages.
- Offline fallback serves clearly labeled cached advisories when live data or AI is down.

## Project structure

| File | Purpose |
|---|---|
| `index.html` | Home dashboard (entry page) |
| `city.html` | Pincode city page |
| `app.js` | Core engine: live feeds, chat, map, guards |
| `plus.js` | SOS, crowd reports, push, manager dashboard, USSD |
| `telegram_bot_server.py` | Telegram bot (polling, no webhook needed) |
| `config.example.js` | Key template — copy to `config.js` (gitignored) |
| `manifest.json` / `service-worker.js` | PWA install + offline shell (cache `weathergpt-doc-v4`) |
| `backend/` | Optional FastAPI + MQTT scaffold for self-hosting |

## Run locally

```bash
# Website (any static server)
python -m http.server 8815
# open http://localhost:8815/

# Telegram bot (needs keys in config.js)
pip install requests
python telegram_bot_server.py
```

## Configuration

```bash
cp config.example.js config.js
```

Fill in `config.js` (never commit it):
- `groqApiKey` — free key from https://console.groq.com (chat phrasing, model `openai/gpt-oss-20b`)
- `telegramBotToken` — from [@BotFather](https://t.me/BotFather)

`mapStyle` (`osm` / `esri-sat`) needs no key.

No `config.js` is fine: the dashboard falls back to deterministic advisories and the
keyless live feeds. `config.js` is loaded as an optional script, so a host that does not
ship it still serves a working (keyless) site.

## Deploy

**Static site (GitHub Pages).** There is no build step; every path is relative.

1. Push `index.html`, `city.html`, `app.js`, `plus.js`, `manifest.json`,
   `service-worker.js`, `weather-logo.svg`, and `config.example.js` to the deploy branch.
2. Repo **Settings → Pages → Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Open `https://<user>.github.io/WeatherGPT-SIH26068/`. `city.html` deep links work as-is,
   e.g. `.../city.html?pin=695001&city=thiruvananthapuram`.
4. PWA install and the service worker require **HTTPS** (Pages provides it) or `localhost`.

Because Pages serves the branch verbatim and `config.js` is gitignored, the public demo is
keyless by design — **never commit API keys**. For a keyed deployment, host from a build
artifact that injects `config.js` at deploy time (CI secret), or set `window.WG_CONFIG`
from a deploy-only script outside this repo.

**Shipping an update to returning PWA users.** Bump the shell cache and the query strings
together, otherwise installed clients keep the old app shell:

- `service-worker.js`: `CACHE = 'weathergpt-doc-vN'` (activate deletes older
  `weathergpt-doc-*` caches).
- `index.html` and `city.html`: `app.js?v=N` and `plus.js?v=N`.

**Optional backend** (FastAPI + WebSocket, PostGIS, MQTT scaffold):

```bash
docker compose up --build
# api      -> http://localhost:8000  (health: /api/health, docs: /docs)
# postgis  -> localhost:5432 (db weathergpt / user wg)
# mosquitto-> localhost:1883 (WIS2.0 topic plan: weathergpt/alerts/{city})
```

Environment: `GROQ_API_KEY` (optional), `GROQ_MODEL`, `GROQ_ENDPOINT`. The compose file
ships a **dev** Postgres password (`wgpass`); change it and the MQTT config before any
public host. Without Docker: `pip install -r backend/requirements.txt` then
`uvicorn main:app --port 8000` from `backend/`.

**Telegram bot** (long polling — no webhook, no inbound port needed):

```bash
export TELEGRAM_BOT_TOKEN="..."   # or set telegramBotToken in config.js
export GROQ_API_KEY="..."         # optional; bot works without it
python telegram_bot_server.py
```

Any host with outbound HTTPS works (VM, container, free worker). The bot writes its
polling offset to `.tg_offset` (gitignored); persist that file if you want restarts to
skip replayed updates. It also writes `.tg_chats.json` (seen-chat bridge list) and
`.crowd.json` (crowd reports) next to the script — both gitignored runtime state,
never commit them.

## Data sources

Open-Meteo (temperature, rain, wind, humidity, pressure), GloFAS river discharge,
CPCB air quality, Nominatim / Photon geocoding, Overpass shelters, GFS vs ECMWF via
Open-Meteo ensembles, USGS earthquakes, NASA EONET + GDACS disaster events, IMD bulletins.

## Verification

- Bot suite: 61 checks (`assess`, geocode routing, numeric guard, commands) — all green.
- Frontend: 116 automated checks; live feed verified 12/12 for Pathanamthitta 689107.
- Secret scan: no keys in the repo (`config.js` is gitignored).

## Team / SIH

Problem Statement SIH26068 · Ministry of Earth Sciences (IMD) · Disaster Management.
Same code runs on a laptop today and on government cloud tomorrow.
