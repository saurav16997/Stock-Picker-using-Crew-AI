# Stock Picker using CrewAI

A multi-agent AI system built with [CrewAI](https://crewai.com) that discovers trending companies in a given sector, researches their investment potential, picks the best stock, and sends you a push notification with the decision.

## Overview

This project uses a **hierarchical crew** of specialized agents coordinated by a manager. The crew searches live news, produces structured research, makes an investment recommendation, and notifies you via [Pushover](https://pushover.net/).

```
┌─────────────────┐     ┌──────────────────────┐     ┌──────────────┐
│  Manager Agent  │────▶│ Trending Company     │────▶│  Financial   │
│  (delegates)    │     │ Finder               │     │  Researcher  │
└─────────────────┘     └──────────────────────┘     └──────┬───────┘
                                                            │
                                                            ▼
                                                   ┌──────────────┐
                                                   │ Stock Picker │
                                                   │ + Push Alert │
                                                   └──────────────┘
```

## Agents

| Agent | Role | Tools |
|-------|------|-------|
| **Manager** | Coordinates the crew and delegates tasks | — |
| **Trending Company Finder** | Finds 2–3 trending companies in the news for a sector | SerperDev (web search) |
| **Financial Researcher** | Produces detailed analysis of each company | SerperDev (web search) |
| **Stock Picker** | Selects the best investment and explains why | Push notification tool |

## Tasks

1. **Find Trending Companies** — Searches latest news and returns structured company data (`output/trending_companies.json`)
2. **Research Trending Companies** — Deep-dives into each company (`output/research_report.json`)
3. **Pick Best Company** — Chooses the top pick, sends a push notification, and writes a decision report (`output/decision.md`)

## Example Output

When run on the **Technology** sector (July 8, 2026), the crew identified Apple, Broadcom, Anthropic, TeraWulf, and OpenAI as trending companies, researched each one, and selected **Broadcom (AVGO)** as the best investment.

### Push Notification

The stock picker agent sends a concise decision directly to your phone:

![Push notification with Broadcom investment decision](docs/push_notification.png)

> **Decision:** Broadcom is the best investment choice right now because Apple's $30B+ long-term chip deal through 2031 provides highly visible revenue, strategic validation, and AI/custom-silicon upside while keeping risk lower than the more speculative AI names.

### Sample Decision Report

See [`output/decision.md`](output/decision.md) for the full rationale, including why Apple, Anthropic, TeraWulf, and OpenAI were not selected.

## Prerequisites

- Python **3.10 – 3.13**
- [uv](https://docs.astral.sh/uv/) package manager
- [CrewAI CLI](https://docs.crewai.com) (`uv tool install crewai`)

## API Keys

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=sk-...
SERPER_API_KEY=...
PUSHOVER_USER=...
PUSHOVER_TOKEN=...
```

| Key | Purpose | Get it from |
|-----|---------|-------------|
| `OPENAI_API_KEY` | Powers all agents (GPT models) | [OpenAI](https://platform.openai.com/api-keys) |
| `SERPER_API_KEY` | Web search for news and research | [Serper](https://serper.dev/) |
| `PUSHOVER_USER` | Push notification recipient | [Pushover](https://pushover.net/) |
| `PUSHOVER_TOKEN` | Push notification app token | [Pushover](https://pushover.net/) |

## Installation

```bash
git clone https://github.com/saurav16997/Stock-Picker-using-Crew-AI.git
cd Stock-Picker-using-Crew-AI
```

Add your API keys to `.env`, then install dependencies:

```bash
crewai install
```

## Usage

Run the crew from the project root:

```bash
crewai run
```

By default, `main.py` targets the **Technology** sector with today's date. To change the sector, edit the `inputs` dict in `src/stock_picker/main.py`:

```python
inputs = {
    'sector': 'Healthcare',  # change sector here
    "current_date": str(datetime.now().date())
}
```

### Other Commands

```bash
crewai test          # Test crew performance
crewai train         # Train the crew
crewai replay        # Replay from a specific task
```

## Project Structure

```
stock_picker/
├── docs/
│   └── push_notification.png   # Example push notification screenshot
├── knowledge/
│   └── user_preference.txt       # Optional knowledge source
├── output/                       # Generated reports (from last run)
│   ├── trending_companies.json
│   ├── research_report.json
│   └── decision.md
├── src/stock_picker/
│   ├── config/
│   │   ├── agents.yaml           # Agent roles, goals, backstories
│   │   └── tasks.yaml            # Task descriptions and dependencies
│   ├── tools/
│   │   └── push_tool.py          # Pushover notification tool
│   ├── crew.py                   # Crew orchestration
│   └── main.py                   # Entry point
├── .env                          # API keys (not committed)
├── pyproject.toml
└── uv.lock
```

## How It Works

1. The **manager** delegates work in hierarchical mode (`Process.hierarchical`).
2. The **trending company finder** uses SerperDev to search recent news and returns a Pydantic-validated list of companies.
3. The **financial researcher** builds on that list and produces structured research for each company.
4. The **stock picker** reviews all research, sends a push notification with the decision, and writes a detailed markdown report explaining the choice and why other companies were passed over.
5. **Memory** is enabled so the crew avoids recommending the same company twice across runs.

## Tech Stack

- [CrewAI](https://crewai.com) — Multi-agent orchestration
- [crewai-tools](https://github.com/crewAIInc/crewAI-tools) — SerperDev web search
- [Pushover](https://pushover.net/) — Mobile push notifications
- [Pydantic](https://docs.pydantic.dev/) — Structured task outputs
- [uv](https://docs.astral.sh/uv/) — Dependency management

## Disclaimer

This project is for **educational and research purposes only**. It does not constitute financial advice. Always do your own due diligence before making investment decisions.

## License

MIT
