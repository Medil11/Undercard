# Undercard

![Undercard](frontend/logo.svg)

**Live:** https://undercard-ong3.onrender.com (free Render instance: the first load after a deploy can take a minute).

FlashScore-style live scores for esports: matches in progress, upcoming fixtures and results across the major games (League of Legends, CS2, Dota 2, Valorant, ...).

Personal project built to practice an end-to-end data product: ingestion, storage, migrations, API, deployment and CI.

## Features

- Ingestion from the [PandaScore](https://developers.pandascore.co) API (running, upcoming and past matches), idempotent upserts
- REST API: filter by status and game, match details
- Multi-game data model
- Tests (API and ingestion with a mocked provider), lint, GitHub Actions CI
- Match page: game-by-game results, team rosters, stream link
- Runs locally with a demo seed, Docker Compose available, deployed for free on Supabase + Render

## By the numbers

Measured on the live deployment on 2026-12-12:

| | |
|---|---|
| Sources | 2 APIs (PandaScore REST, start.gg GraphQL) |
| Games covered | 18 (CS2, Valorant, Dota 2, Street Fighter 6, Smash Ultimate, Tekken 8, ...) |
| Matches stored | 4,354 (rolling 30-day window, older matches purged) |
| Sync cadence | every minute (`pg_cron`), 1,440 cycles a day |
| Matches checked per cycle | ~310, unchanged rows skipped to save database egress |
| PandaScore budget | at most 6 requests per cycle, under the 1,000 requests/hour plan limit |
| API latency | ~0.26 s median for `GET /matches?limit=50` (10 calls from a home connection) |
| Freshness check | `GET /health/sync` returns 503 when the last successful sync is over 10 minutes old |

## Architecture

![Undercard architecture](docs/architecture.drawio.svg)

In production: Supabase (PostgreSQL + a `pg_cron` job that triggers ingestion every minute) and one free
Render web service (API + front + ingestion). Details in [docs/architecture.md](docs/architecture.md) and
[docs/deploy.md](docs/deploy.md). The diagram is editable in draw.io (`docs/architecture.drawio`).

Data model (entity-relationship diagram and design notes): [docs/data-model.md](docs/data-model.md).

## Run locally (no external service)

You only need Python 3.11+. No account, no token, no Docker.

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows PowerShell: .\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
alembic upgrade head             # creates the local SQLite schema
python -m ingestion.seed_demo    # fills a local SQLite file with fictional matches
uvicorn app.main:app --reload
```

Open http://localhost:8000: FastAPI serves the front (`frontend/index.html`) and the API.
Interactive API docs: http://localhost:8000/docs.

To reset the demo data, delete `backend/esport_live.db`, run `alembic upgrade head`, then the seed again.

### Real data (optional)

Create `backend/.env` with a free [PandaScore](https://developers.pandascore.co) token:

```
PANDASCORE_TOKEN=your_token_here
```

Then run `python -m ingestion.sync` (once) or `python -m ingestion.sync --loop --interval 60`.
This is the only call to an external service, and it is optional.

### Docker Compose (optional)

```bash
cp .env.example .env
docker compose up --build   # Postgres + API + ingestion worker
```

## API

| Endpoint | Description |
|---|---|
| `GET /health` | Health check |
| `GET /matches?status=running&videogame=cs-go&limit=50` | List matches |
| `GET /matches/{id}` | Match detail |
| `GET /videogames` | Games present in the database, with match counts |

## Project layout

```
backend/    FastAPI app, ingestion, Alembic migrations, tests
frontend/   Static front (index.html), fonts, logo
docs/       Architecture, deployment, data model, roadmap
render.yaml Render Blueprint
```

## Roadmap

See [docs/roadmap.md](docs/roadmap.md).

## Data and licence

Match data belongs to PandaScore and is subject to their terms. This project is for learning purposes. Code under the MIT licence.
