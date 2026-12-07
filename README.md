# FastAPI AWS DevOps Cloud Platform

A FastAPI-based ML workflow/orchestration platform codebase with database migrations, Docker support, and tests.

## What it does

- Runs a FastAPI application (`src/main.py`) with:
  - lifespan startup hooks for DB initialization/connection checks
  - CORS and audit logging middleware
  - structured logging and centralized error handling
- Includes database migration setup (`alembic/`, `alembic_cockroach/`) and SQL initialization scripts.
- Includes Docker Compose files, tests, and project tooling for local development.

## Tech stack

- Python, FastAPI
- SQLAlchemy / Alembic
- PostgreSQL (docker-compose) / CockroachDB-related migration config present
- Redis (docker-compose)
- Docker / Docker Compose
- Pytest

## Project layout

- `src/` – application code (`src/main.py`, shared modules, middleware, schemas)
- `tests/` – tests
- `alembic/`, `alembic_cockroach/` – migration configs
- `scripts/` – setup/helper scripts
- `docker-compose.yml` – local app + Postgres + Redis
- `Makefile` – development commands

## Setup

### Prerequisites

- Python 3.11+
- Docker and Docker Compose

### Install

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Or use the project setup script (referenced in repo):

```bash
python scripts/setup_dev_env.py
```

### Configure

```bash
copy .env.example .env
```

## Run

### With Docker Compose

```bash
docker compose up --build
```

### Locally (after DB/Redis are available)

```bash
uvicorn src.main:app --reload
```

API docs (when running): `http://localhost:8000/docs`

## Usage example

```bash
curl http://localhost:8000/docs
```

## Tests

```bash
pytest
```
