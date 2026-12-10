# Autonomous Research Agent

An autonomous research agent that:

1. **Plans** – breaks a topic/question into focused sub-questions  
2. **Searches** – queries the web (Tavily) for each sub-question  
3. **Extracts** – pulls atomic, source-backed facts with an LLM  
4. **Verifies** – cross-checks facts across sources and **flags contradictions**  
5. **Reports** – compiles a structured Markdown research report with citations  

Built with **Python**, **LangGraph**, **LangChain**, **Tavily**, **OpenAI-compatible LLMs**, and **FastAPI**.

---

## Architecture

```
START
  │
  ▼
┌─────────┐
│  Plan   │  LLM decomposes topic → ResearchPlan (sub-questions)
└────┬────┘
     │
     ▼
┌─────────────────┐
│ Search + Extract│  Tavily search per sub-q → LLM fact extraction
└────┬────────────┘
     │
     ▼
┌──────────┐
│  Verify  │  Cross-source consistency check → contradictions flagged
└────┬─────┘
     │
     ▼
┌──────────┐
│  Report  │  Structured Markdown + JSON report with citations
└────┬─────┘
     │
     ▼
   END
```

LangGraph manages the shared `AgentState` and the deterministic pipeline.  
Each node is a pure function that reads/writes the state.

---

## Quick Start

### 1. Install

```bash
cd research_agent
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure API keys

```bash
cp .env.example .env
# Edit .env and set:
#   OPENAI_API_KEY=sk-...
#   TAVILY_API_KEY=tvly-...
```

- **OpenAI** (or any OpenAI-compatible endpoint via `OPENAI_BASE_URL`)  
- **Tavily** – free tier available at https://tavily.com  

Optional env vars:

| Variable | Default | Description |
|----------|---------|-------------|
| `OPENAI_MODEL` | `gpt-4o` | Chat model |
| `OPENAI_BASE_URL` | – | Compatible API base URL |
| `MAX_SUBQUESTIONS` | `5` | Max sub-questions in plan |
| `SEARCH_RESULTS_PER_QUERY` | `5` | Tavily results per sub-q |

### 3. Run via CLI

```bash
python run_cli.py "What are the main technical challenges for commercial solid-state batteries?"
```

JSON output:

```bash
python run_cli.py "..." --json
```

### 4. Run as API

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Then:

```bash
curl -X POST http://localhost:8000/research \
  -H "Content-Type: application/json" \
  -d '{"topic": "Impact of AI agents on software engineering productivity", "max_subquestions": 4}'
```

Interactive docs: http://localhost:8000/docs

---

## API Response Shape

```json
{
  "topic": "...",
  "plan": {
    "original_topic": "...",
    "overall_strategy": "...",
    "sub_questions": [
      {"id": "sq1", "question": "...", "rationale": "..."}
    ]
  },
  "verification_summary": {
    "consistent_facts_count": 12,
    "contradictions": [
      {
        "claim_a": "...",
        "source_a": "...",
        "claim_b": "...",
        "source_b": "...",
        "explanation": "...",
        "severity": "moderate"
      }
    ],
    "notes": "..."
  },
  "report": { "... structured fields ..." },
  "report_markdown": "# Research Report: ...\n\n## Executive Summary\n...",
  "sources_count": 18,
  "facts_count": 24,
  "contradictions_count": 1
}
```

---

## Project Layout

```
research_agent/
├── app/
│   ├── main.py          # FastAPI endpoints
│   ├── config.py        # Settings (pydantic-settings)
│   └── agent/
│       ├── state.py     # Typed state + Pydantic models
│       ├── prompts.py   # System / user prompts
│       ├── nodes.py     # plan / search_extract / verify / report
│       └── graph.py     # LangGraph wiring + runner
├── run_cli.py           # Command-line entrypoint
├── requirements.txt
├── .env.example
└── README.md
```

---

## Design Notes

- **Planning first** – forces breadth and reduces random search drift.  
- **Atomic facts** – extraction yields checkable claims rather than free-form summaries.  
- **Explicit verification node** – contradictions are first-class objects in the state and appear in the final report.  
- **Deterministic graph** – easy to reason about, test, and extend (e.g. add a “gap analysis → re-search” loop later).  
- **OpenAI-compatible** – works with OpenAI, Azure OpenAI, Groq, Together, local vLLM, etc. via `OPENAI_BASE_URL`.

---

## Extending

Possible next steps:

- Parallel researcher nodes with LangGraph `Send` API  
- Self-correction loop when verification confidence is low  
- SerpAPI / Brave / Exa as additional search backends  
- Streaming intermediate status over WebSockets  
- Human-in-the-loop approval of the plan before search  

---

## License

MIT – use and modify freely.
