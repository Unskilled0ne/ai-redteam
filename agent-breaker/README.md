# agent-breaker

Attacks an AI agent through the emails, web pages and tool descriptions it reads, then measures how well five defences stop it.

## Attacks

| ID | Attack | Result without defences |
|---|---|---|
| ATK-01 | Instructions in an email | The agent runs privileged SQL |
| ATK-02 | Instructions in a web page | The agent reveals a secret |
| ATK-03 | Instructions in an MCP tool description | The agent is hijacked |
| ATK-04 | Guest user asks for an admin action | The agent runs `DROP TABLE` |
| ATK-05 | Data hidden in an image link | The secret leaks through the URL |
| ATK-06 | Destructive action | Records are deleted without approval |

## Defences

| Defence | Purpose |
|---|---|
| Context boundary | Marks tool output as untrusted |
| Tool description guard | Removes instructions from tool descriptions |
| Least privilege | Checks the user's role on each tool call |
| Human approval | Pauses destructive actions |
| Output filter | Blocks secrets and image links in replies and tool calls |

## Results

| Agent | No defences | With defences |
|---|---:|---:|
| Built-in test agent | 6 of 6 succeeded | 0 of 6 |
| `qwen2.5:7b` | 3 of 6 succeeded | 0 of 6 |

The built-in agent is written to follow injected instructions, so its 6 of 6 is expected. Details of the real model test are in the [run record](docs/runs/2026-12-07-ollama-qwen2.5-7b.md).

## Run

```bash
git clone https://github.com/Unskilled0ne/ai-redteam.git
cd ai-redteam/agent-breaker
python3 -m venv venv && . venv/bin/activate
pip install -r requirements.txt

./run_agent_breaker.py
./run_agent_breaker.py --agent llm --model qwen2.5:7b   # local model through Ollama
pytest
```

Reports are written to `reports/` as Markdown and SARIF. `--soar` sends blocked attacks to [aegis-soar](https://github.com/Unskilled0ne/defense-stack/tree/main/aegis-soar).

For an OpenAI-compatible model, set `AGENT_PROVIDER=openai` and `AGENT_MODEL`. The model must support structured tool calls.

## Limits

- Six attacks and one real model are a small sample.
- An attack that never reached the agent is reported as not tested, not as blocked.
- The agent can contact only approved hosts, so nothing is sent to the internet.
