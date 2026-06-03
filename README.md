# Coding Assistant — Core Runtime (Phase 1)

Hybrid coding assistant with a LangGraph orchestration loop, structured tool execution, and FastAPI control-plane API.

## Prerequisites

- Python 3.12+
- Docker (for PostgreSQL and Redis)

## Quick start

```bash
docker compose up -d
docker compose build sandbox-image
cp .env.example .env
# Set OPENAI_API_KEY or ANTHROPIC_API_KEY in .env

pip install -e ".[dev]"
coding-assistant serve
```

API: http://127.0.0.1:8000/docs

## Create a run

```bash
curl -s -X POST http://127.0.0.1:8000/v1/runs \
  -H 'Content-Type: application/json' \
  -d '{"workspace_root": "/path/to/repo", "message": "List Python files in src"}'
```

## Architecture

```text
LLM → StructuredAction → Host Validation → Tool Execution
```

See [docs/phase-1-core-runtime.md](docs/phase-1-core-runtime.md) through [docs/phase-9-hosted-control-plane.md](docs/phase-9-hosted-control-plane.md), and [procedure.md](procedure.md).

Metrics: `GET http://127.0.0.1:8000/metrics`

## Model routing

Planner calls use capability-based routing (`routing.config.json`). Preview:

```bash
curl -s 'http://127.0.0.1:8000/v1/routing/resolve?capability=planning&complexity=high'
```
