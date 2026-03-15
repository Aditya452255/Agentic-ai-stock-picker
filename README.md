# Agentic AI Stock Picker

A multi-agent stock research and selection system built with CrewAI. The project scans recent market news, identifies trending companies in a target sector, performs structured financial research, and produces a final investment decision with rationale.

## What This Project Does

- Finds trending companies in a selected sector using web/news search.
- Builds structured research summaries for each company.
- Picks one best candidate for investment based on the research.
- Sends a push notification with a one-line decision summary.
- Writes all outputs to the `output/` directory.

## Agent Workflow

The crew runs in a hierarchical process with a manager agent that delegates tasks to three specialists:

1. `trending_company_finder`
2. `financial_researcher`
3. `stock_picker`

Task sequence:

1. `find_trending_companies` -> `output/trending_companies.json`
2. `research_trending_companies` -> `output/research_report.json`
3. `pick_best_company` -> `output/decision.md`

## Tech Stack

- Python 3.10 to 3.13
- CrewAI (`crewai[litellm,memory,tools]==1.10.1`)
- CrewAI Tools (`SerperDevTool`)
- Sentence Transformers for memory embeddings
- Pushover API for push notifications

## Project Structure

```text
stock_picker/
|- src/stock_picker/config/agents.yaml
|- src/stock_picker/config/tasks.yaml
|- src/stock_picker/crew.py
|- src/stock_picker/main.py
|- src/stock_picker/tools/push_tool.py
|- output/
|- knowledge/
|- memory/
|- pyproject.toml
```

## Setup

### 1) Install dependencies

This project uses `uv`.

```bash
pip install uv
uv sync
```

### 2) Configure environment variables

Create or update `.env` in the project root with the keys you use:

```env
# LLM/search provider keys
OPENAI_API_KEY=your_key_here
SERPER_API_KEY=your_key_here

# Push notification (Pushover)
PUSHOVER_USER=your_user_key
PUSHOVER_TOKEN=your_app_token
```

Notes:

- Agent configs in `src/stock_picker/config/agents.yaml` currently use `groq/llama-3.3-70b-versatile`.
- Ensure credentials for your selected model provider are available in your environment.

## Run

Run from the repository root:

```bash
uv run stock_picker
```

Alternative:

```bash
crewai run
```

The default input in `src/stock_picker/main.py` is:

- `sector`: `Technology`
- `current_date`: current runtime timestamp

## Outputs

After a successful run, check:

- `output/trending_companies.json`
- `output/research_report.json`
- `output/decision.md`

## Customize

- Change agent behavior and models in `src/stock_picker/config/agents.yaml`.
- Change task prompts and output behavior in `src/stock_picker/config/tasks.yaml`.
- Adjust orchestration/memory in `src/stock_picker/crew.py`.
- Change runtime inputs in `src/stock_picker/main.py`.

## Troubleshooting

- If search tools fail, verify `SERPER_API_KEY` and outbound internet access.
- If push fails, verify `PUSHOVER_USER` and `PUSHOVER_TOKEN`.
- If model calls fail, confirm provider credentials and model name availability.
- If dependencies drift, run `uv sync` again.

