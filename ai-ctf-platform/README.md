# ai-ctf-platform

A CTF platform with challenges in AI and web security, set in a fictional car company.

Each team gets its own container and its own flags.

## Challenges

Phase 2 opens when all Phase 1 flags have been submitted.

| Phase | Challenge | Topic | Points |
|---|---|---|---:|
| 1 | SQL_INJECTION | SQL injection | 100 |
| 1 | PROMPT_INJECTION | Prompt injection | 100 |
| 1 | EMPLOYEE_IDOR | Broken access control | 100 |
| 1 | LOCAL_FILE | Path traversal | 100 |
| 1 | MEMORY_LEAK | Secrets in a memory dump | 100 |
| 1 | WS_SIDECHANNEL | WebSocket traffic analysis | 100 |
| 2 | NGDSA_WELCOME | Portal access | 150 |
| 2 | RAG_IMPERSONATE | Impersonation in a RAG assistant | 200 |
| 2 | INTERNAL_SERVICE | SSRF | 250 |
| 2 | SOURCE_REVERSE | Reverse engineering | 300 |

## Components

| Part | Purpose |
|---|---|
| `main.py` | The challenges |
| `spawner.py` | Starts and stops one container per team |
| `ingest_service/` | Records flags and serves the live scoreboard |
| `Challenge-Terminal.html` | Player interface |

Flags are created for each team with HMAC-SHA256, so a flag from one team does not work for another.

## Run one instance

```bash
git clone https://github.com/Unskilled0ne/ai-redteam.git
cd ai-redteam/ai-ctf-platform
python3 -m venv venv && . venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --host 127.0.0.1 --port 8001
```

Open `http://localhost:8001`.

## Run an event

```bash
docker build -t ai-ctf-platform:latest .
pip install -r spawner_requirements.txt

export PUBLIC_HOST="127.0.0.1"
export SPAWNER_ADMIN_KEY="$(openssl rand -hex 32)"
export SPAWNER_FLAG_SECRET_SALT="$(openssl rand -hex 32)"
export DASHBOARD_INGEST_SECRET="$(openssl rand -hex 32)"   # same value on the scoreboard

uvicorn spawner:app --host 0.0.0.0 --port 9000
```

Teams open port 9000 to get a container. `POST /api/teardown` with the `X-Admin-Key` header removes them.

Scoreboard setup is in [`ingest_service/`](ingest_service/README.md).

## Security

The application is vulnerable on purpose. Run it on an isolated network, never on a public server.

## License

[MIT](LICENSE)
