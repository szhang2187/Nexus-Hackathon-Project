# Nexus: Adversarial Multi-Agent Debate

Ask a business compliance question and watch two agents with opposing goals argue it out, then get a mediator's verdict. Built by a team at a hackathon in November 2025.

> Hackathon demo, not legal advice. The agents use hand-written rules and prepared responses, not live LLM output.

## How it works

| Agent | Goal |
| --- | --- |
| **Paranoid Lawyer** | Find every legal risk |
| **Greedy Finance** | Push for growth and savings |
| **The Mediator** | Weigh both sides and recommend an action plan |

Each question goes through four rounds: opening arguments, rebuttals, final positions and synthesis. The messages stream to the browser over a WebSocket as they are produced.

## Run it

Needs Python 3.10 or later. No API key is required.

```bash
git clone https://github.com/szhang2187/Nexus-Hackathon-Project.git
cd Nexus-Hackathon-Project
pip install fastapi uvicorn pydantic websockets
python web_app_v3.py
```

Open http://localhost:8001 and try "Can we hire contractors in California?"

`requirements.txt` currently lists packages that pip can't find (`hashlib` and `spoon-ai`), so use the command above.

## API

| Endpoint | Purpose |
| --- | --- |
| `POST /api/debate` | Run a debate and return every message. Body: `{"query": "..."}` |
| `WS /ws/debate` | Stream the debate live |
| `GET /health` | Status check |

## Code

| Path | Contents |
| --- | --- |
| `web_app_v3.py` | Current web app |
| `debate_orchestrator.py` | Runs the debate rounds |
| `agents/` | The agents |
| `nexus_council.py` | Earlier three-agent version, built on the SpoonOS `StateGraph` |
| `nexus_council_standalone.py` | The earlier version without SpoonOS |
| `web3_audit.py` | Prototype audit trail: hashes a debate and simulates the blockchain step |
| `web_app.py`, `web_app_v2.py` | Earlier web apps |

## Next steps

- Connect the agents to an LLM so they can handle any question
- Fix `requirements.txt`
- Add tests
