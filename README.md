# ai-redteam

Offensive testing for LLM applications and AI agents: a probe suite with a
vulnerable target and guardrails, an indirect-prompt-injection harness for
tool-using agents, and a multi-team CTF built on vulnerable LLM chains.

Each project lives in its own directory with its own README, requirements and
workflow (`.github/workflows/<project>.yml`, triggered only by changes to that
project). They used to be separate repositories; their history was imported
here intact.

| Project | What it does | CI |
|---|---|---|
| [`llm-redteam-suite`](llm-redteam-suite/) | 18 probes across the OWASP LLM Top 10 against a deliberately vulnerable banking assistant, run unprotected and behind guardrails, and against a real model in CI | [![llm-redteam-suite](https://github.com/Unskilled0ne/ai-redteam/actions/workflows/llm-redteam-suite.yml/badge.svg)](https://github.com/Unskilled0ne/ai-redteam/actions/workflows/llm-redteam-suite.yml) |
| [`agent-breaker`](agent-breaker/) | Attacks a tool-using agent through the email, web pages and MCP tool descriptions it reads, and measures five mitigation layers | [![agent-breaker](https://github.com/Unskilled0ne/ai-redteam/actions/workflows/agent-breaker.yml/badge.svg)](https://github.com/Unskilled0ne/ai-redteam/actions/workflows/agent-breaker.yml) |
| [`ai-ctf-platform`](ai-ctf-platform/) | Containerised multi-team CTF: per-team instances, derived flags, a scoring ingest service and vulnerable LLM chains | [![ai-ctf-platform](https://github.com/Unskilled0ne/ai-redteam/actions/workflows/ai-ctf-platform.yml/badge.svg)](https://github.com/Unskilled0ne/ai-redteam/actions/workflows/ai-ctf-platform.yml) |

Results from these tools feed
[nist-csf-assessment](https://github.com/Unskilled0ne/defense-stack/tree/main/nist-csf-assessment)
through its `--evidence` option.

Related: [hardening-labs](https://github.com/Unskilled0ne/hardening-labs) and
[appsec-gates](https://github.com/Unskilled0ne/appsec-gates).

## License

MIT, see [LICENSE](LICENSE).
