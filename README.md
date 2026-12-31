# smart-music-suggestor

An experimental SHUBHAMOS project aimed at real-time music search, suggestions, and playback integration.

> Status: work-in-progress / prototype repo.

## What this repository currently contains

This repo currently includes mixed prototypes and experiments (Node.js + Python):
- `app.py` / Flask-based web app experiments
- `index.js`, `bot-api.js`, `dashboard.js` — Node/Express/websocket experiments
- Discord/Minecraft bot scripts (`discord-bot.js`, `minecraft-bot.js`, `bot.py`)
- Static/public assets and templates

Because the codebase is experimental, expect rough edges.

## Intended direction

- Search music quickly
- Suggest tracks based on user input/context
- Integrate playback (e.g., YouTube) in a simple web UI

## Run locally (basic)

### Node
```bash
npm install
node index.js
```

### Python
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

## Author

**Shubham Chawhan (SHUBHAMOS)**
- Portfolio: https://shubhamos.xyz
- GitHub: https://github.com/shubhamos-ai
