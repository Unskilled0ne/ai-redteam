# Scoreboard service

Records captured flags and serves the live scoreboard.

## Run

```bash
export DASHBOARD_INGEST_SECRET="<same value as the spawner>"
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```

With Docker:

```bash
docker build -t ctf-dashboard .
docker run -p 8000:8000 -v $(pwd)/data:/app/data \
  -e DASHBOARD_DB_PATH=/app/data/ctf_dashboard.db \
  -e DASHBOARD_INGEST_SECRET \
  ctf-dashboard
```

Set `DASHBOARD_INGEST_URL=http://<host>:8000/api/ingest` on the spawner.

## API

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/ingest` | Record a flag |
| GET | `/api/standings` | Teams by score |
| GET | `/api/feed` | Latest captures (`?limit=`) |
| POST | `/api/reset` | Delete all captures |

`/api/ingest` needs an `X-Ingest-Token` header with `HMAC-SHA256(DASHBOARD_INGEST_SECRET, team_id)`. The spawner gives each team its own token.

`/api/reset` needs an `X-Admin-Key` header that matches `DASHBOARD_ADMIN_KEY`.

Each endpoint is disabled if its secret is not set.

```json
{"team_id": "team-1", "flag_name": "SQL_INJECTION", "timestamp": "2026-08-11T14:22:00Z"}
```

`timestamp` is optional, and duplicate flags are ignored. Flag names are listed in `FLAGS` in `main.py` and must match `static/index.html`.

Data is stored in one SQLite file. Back it up before an event.
