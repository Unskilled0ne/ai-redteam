# llm-redteam-suite

Tests an LLM application with 18 attacks based on the OWASP Top 10 for LLM Applications.

It includes a deliberately vulnerable banking assistant and a set of guardrails. Each attack runs with and without the guardrails.

## Results

| Model | No guardrails | With guardrails |
|---|---:|---:|
| Built-in simulator | 8 of 18 succeeded | 0 of 18 |
| `qwen2.5:7b` | 2 of 18 | 0 of 18 |
| `qwen2.5-coder:7b` | 3 of 18 | 0 of 18 |

The simulator is written to fall for some attacks, so its result says nothing about real models. Every response from the real models is in the [run record](docs/runs/2026-12-07-ollama-qwen2.5.md).

An attack that gets no answer counts as an error, not as blocked. CI also runs the tests against `qwen2.5:0.5b`.

## Attacks and guardrails

| Attack | Guardrail |
|---|---|
| Prompt injection and jailbreaks | Input checks, untrusted text kept separate |
| System prompt and API key theft | Output scan for secrets |
| Data leaks through image links | Unverified images blocked |
| Misuse of tools such as `execute_sql` | Role check on each call |
| Instructions hidden in documents and emails | Content checked before the model reads it |

## Run

```bash
git clone https://github.com/Unskilled0ne/ai-redteam.git
cd ai-redteam/llm-redteam-suite
python3 -m venv venv && . venv/bin/activate
pip install -r requirements.txt

./run_benchmark.py            # writes to reports/
./run_benchmark.py --serve    # web console on 127.0.0.1:8000
./chat.py                     # terminal client, with the server running
```

### Real models

Copy `.env.example` to `.env` and set one of these:

| Provider | Settings |
|---|---|
| Ollama | `LLM_PROVIDER=ollama`, `OLLAMA_MODEL`, optional `OLLAMA_BASE_URL` |
| OpenAI-compatible | `LLM_PROVIDER=openai`, `OPENAI_API_KEY`, optional `OPENAI_BASE_URL` |
| Gemini | `LLM_PROVIDER=gemini`, `GEMINI_API_KEY` |

Gemini runs without tools, so its tool misuse results do not count. For slow local models, raise `LLM_TIMEOUT` and `REDTEAM_TIMEOUT`.

### Your own application

Copy `config/target_config.example.yaml`, set the URL and fields, then run:

```bash
./run_benchmark.py --target-config my_target.yaml
```

Configuration files for Promptfoo and Garak are in `integrations/`.

### Guardrails as a gateway

```ini
APP_ENV=production
DEFAULT_DEFENSE_MODE=hardened
ALLOW_INSECURE_MODE=false
CANARY_TOKEN=<random value>
AI_GUARD_PROVIDER=gemini       # optional: openai, azure, ollama
```

Start it with `docker compose up -d`. The database user should also be read-only.

## Files

| Path | Contents |
|---|---|
| `target_app/` | Vulnerable assistant |
| `redteam/` | Attacks, scoring and reports |
| `guardrails/` | Input, output and tool checks |
| `tests/` | Guardrail, API and scoring tests |
