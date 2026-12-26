# Math Professor Agent | Agentic RAG System

A full-stack educational question-answering prototype that uses agent routing to combine retrieval from a mathematical/science knowledge base with optional web search and LLM-generated explanations.

**Engineering focus:** Agentic RAG · LangGraph · Qdrant · FastAPI · React · LLM evaluation

## Architecture

```mermaid
flowchart TD
    A[Educational question] --> B[Input guardrails]
    B --> C[LangGraph routing]
    C --> D[Qdrant knowledge retrieval]
    C --> E[Tavily web search]
    D --> F[LLM solution generation]
    E --> F
    F --> G[Output validation]
    G --> H[React response with mathematical rendering]
    H --> I[Feedback and metrics]
```

- Backend: FastAPI with orchestration, retrieval, guardrails, feedback and evaluation modules.
- Knowledge base: the project documents a collection of 515 JEE-style questions; the dataset and ingestion script are included.
- Vector retrieval: Qdrant with sentence-transformer embeddings.
- External services: configurable OpenRouter models and Tavily web retrieval.
- Frontend: React with KaTeX mathematical rendering.
- Evaluation: benchmark and feedback endpoints and scripts. Recorded benchmark results have not been independently reproduced; prior expected accuracy/latency figures are not presented as measured outcomes.

## Quick start

**Prerequisites:** Python 3.11+, compatible Node.js/npm, Docker or a running Qdrant instance, and permitted API credentials for model access and web search.

```bash
git clone https://github.com/udaykiran1402/math_agent.git
cd math_agent
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` on Windows PowerShell or `source .venv/bin/activate` on macOS/Linux.

```bash
pip install -r requirements.txt
```

Copy [.env.example](.env.example) to `.env` and set your own OpenRouter and Tavily keys. Never commit a real credential. The example contains only placeholder values.

```bash
docker compose up -d qdrant
python scripts/setup_knowledge_base.py
uvicorn backend.main:app --reload --port 8000
```

In a new terminal:

```bash
cd frontend
npm install
npm start
```

The default React and backend development addresses are http://localhost:3000 and http://localhost:8000. See [INSTALLATION.md](INSTALLATION.md) for further setup guidance. Model access and response quality depend on configured services.

## API and evaluation

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Backend health |
| POST | `/api/query` | Submit an educational question |
| POST | `/api/feedback` | Record user feedback |
| GET | `/api/metrics` | Retrieve service metrics |
| POST | `/api/benchmark` | Launch an evaluation request |

Interactive API documentation: http://localhost:8000/docs.

```bash
python scripts/test_system.py
python scripts/run_benchmark.py
```

These scripts are included for reproducible testing; execution may consume external API credits. Report model configuration, sample size, evaluation criteria, latency and cost alongside results.

## Repository guide

| Path | Purpose |
|---|---|
| `backend/` | Agent, models, retrieval, guardrails and API |
| `frontend/` | React application |
| `data/` | Educational question data and few-shot examples |
| `scripts/` | Knowledge-base initialization and evaluation |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System design |
| [docs/TESTING_GUIDE.md](docs/TESTING_GUIDE.md) | Test approach |
| [COST_OPTIMIZATION.md](COST_OPTIMIZATION.md) | Cost considerations |
| [docker-compose.yml](docker-compose.yml) | Service configuration |

## Limitations

LLM explanations may be incorrect, even with retrieval and guardrails. Validate mathematical results independently. The prototype requires external API access for configured models, and it is not an offline inference system. Web-retrieved content needs source checks. Feedback and metrics do not establish continuous learning or improved results without a controlled evaluation.

**Repository provenance:** GitHub identifies this repository as a fork. The existing history and upstream relationship are retained; assess original contributions through the commit history.
