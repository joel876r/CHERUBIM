<!-- Premium GitHub landing page for CHERUBIM -->
<p align="center"><img src="assets/readme/hero.svg" width="100%" alt="CHERUBIM — airfare intelligence: collect, trust, index, explain"></p>

<p align="center"><a href="#overview">Overview</a> · <a href="#capabilities">Capabilities</a> · <a href="#architecture">Architecture</a> · <a href="#methodology">Methodology</a> · <a href="#quick-start">Quick start</a> · <a href="#api">API</a> · <a href="#scope">Scope</a></p>

<p align="center">
<img alt="React 18" src="https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=white">
<img alt="TypeScript 5.6" src="https://img.shields.io/badge/TypeScript-5.6-3178C6?logo=typescript&logoColor=white">
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.142%2B-009688?logo=fastapi&logoColor=white">
<img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white">
<img alt="Prototype demo data" src="https://img.shields.io/badge/Status-Research%20prototype-8B7CFF">
</p>

<h1 align="center">A more explainable airfare index</h1>
<p align="center"><strong>CHERUBIM</strong> explores how airfare observations can be quality-scored, aggregated into an index, and traced back to their inputs.</p>

> [!IMPORTANT]
> This repository is a research prototype. The checked-in app uses deterministic demonstration data and mock source adapters. It is not an official MoSPI/CPI system, live airfare collection service, or production-validated index. Dashboard values are demo outputs.

## Overview

Airfares change across routes, booking windows, and sellers. CHERUBIM models a workflow for comparing fare observations, recording quality signals, calculating an Airfare Price Index (APIx), and exposing the calculations through a dashboard and API.

The repository contains a React/TypeScript client, a FastAPI backend, and SQLite persistence. On startup, the backend initializes the database, seeds demo observations if the table is empty, and recalculates index values. The repository also includes a checked-in SQLite database.

**Audience:** engineers exploring statistical data products, researchers reviewing an index prototype, and teams interested in auditable fare comparisons.

## Capabilities

| Implemented capability | What the source does | Code |
|---|---|---|
| Observation search and pagination | Filters observations by route, airline, source, booking window, status and search text. | [API routes](backend/app/api_routes.py) · [Fare explorer](frontend/src/components/FareExplorerView.tsx) |
| Quality scoring summary | Returns freshness, completeness, consistency, source-agreement and anomaly dimensions with equal default weights. | [Trust engine](backend/app/trust_engine.py) |
| Cross-source consensus | Uses the median fare among valid observations and reports the share within 8% of the median. | [Trust engine](backend/app/trust_engine.py) |
| APIx and route analytics | Builds a weighted geometric index from median fares by date, route and booking window; exposes route and lead-time summaries. | [Index engine](backend/app/apix_engine.py) |
| Contributions and audit exports | Persists contribution records and exposes CSV/JSON export routes. | [API routes](backend/app/api_routes.py) |
| Dashboard views | Provides overview, fares, trust, consensus, routes, index, pipeline, API and ledger views. | [Frontend](frontend/src/components/) |

<details><summary>Collection status: what the adapter code actually does</summary>

The adapter registry contains 11 airline/OTA objects, but the classes registered are `MockAirlineAdapter` and `MockOTAAdapter`. Their `collect()` functions return demonstration status data rather than querying those commercial sites. The `POST /api/pipeline/run` route explicitly simulates a run. Adapter status labels therefore do not establish live access or fare collection.

</details>

## How it works

1. **Initialize demo data:** [`main.py`](backend/app/main.py) initializes SQLite and calls the dataset generator if the fare-observation table is empty.
2. **Score and compare:** [`trust_engine.py`](backend/app/trust_engine.py) defines the five equally weighted quality dimensions, quality summaries, MAD helper, and median-based consensus.
3. **Calculate APIx:** [`apix_engine.py`](backend/app/apix_engine.py) groups valid fares by date, route, and booking window; uses stratum medians and weighted log relatives.
4. **Serve the client:** [`api_routes.py`](backend/app/api_routes.py) exposes data and analytics endpoints. The Vite client requests them via [`services/api.ts`](frontend/src/services/api.ts).

## Architecture

<p align="center"><img src="assets/readme/architecture.svg" width="100%" alt="Implemented architecture: React and TypeScript call FastAPI; analytics engines use SQLite; source adapter flow is marked as mock/demo."></p>

The diagram reflects code imports and API calls. The source-adapter connection is dashed because those adapters are mock implementations. Backend startup is in [`backend/app/main.py`](backend/app/main.py); frontend entry is [`frontend/src/main.tsx`](frontend/src/main.tsx).

## Methodology

The methodology document describes a weighted geometric aggregation:

```text
APIxₜ = 100 × exp( Σₛ wₛ × ln(Pₛ,ₜ / Pₛ,₀) )
```

The implementation uses valid observations, medians for observed route/window strata, and normalizes by the weights available for the date. See the [index methodology](docs/index-methodology.md), [data model](docs/data-model.md), and [architecture](docs/architecture.md).

> [!NOTE]
> The methodology documentation identifies this as a prototype requiring calibration and validation against official data. Route weights, sample counts, and example movements in the README and docs are not official statistics.

## Technology

| Layer | Repository configuration |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, Lucide React |
| Backend | Python `>=3.11`, FastAPI, NumPy, Pandas, Pydantic, Uvicorn |
| Storage | SQLite |
| Dependency management | `frontend/package-lock.json`; `backend/uv.lock` and `pyproject.toml` |
| Deployment configuration | Root `vercel.json` |

See [frontend/package.json](frontend/package.json) and [backend/pyproject.toml](backend/pyproject.toml) for declared versions and scripts.

## Quick start

### Prerequisites
- Node.js with npm
- Python 3.11+
- [uv](https://docs.astral.sh/uv/) for the locked Python environment

### Backend

From the repository root:

```sh
cd backend
uv sync --locked
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

The API docs are at [http://127.0.0.1:8000/api/docs](http://127.0.0.1:8000/api/docs).

### Frontend

In another terminal, from the repository root:

```sh
cd frontend
npm ci
npm run dev -- --host 127.0.0.1 --port 3000
```

Open [http://127.0.0.1:3000](http://127.0.0.1:3000).

The commands follow the checked-in lockfiles and package scripts but were not executed during this README edit. If `uv sync --locked` reports a lock mismatch, reconcile the lockfile based on its diagnostic before proceeding.

### Frontend production build

```sh
cd frontend
npm ci
npm run build
```

The declared build script runs `tsc && vite build`.

## API

The router is mounted at `/api`; use the generated OpenAPI docs at `/api/docs` for parameter and response schemas.

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/apiX/current`, `/api/apiX/history` | Headline and time series |
| GET | `/api/routes`, `/api/routes/{route}`, `/api/routes/{route}/dna` | Route basket and analytics |
| GET | `/api/lead-time/pressure` | Booking-window fare curve |
| GET | `/api/observations`, `/api/observations/{obs_id}` | Filtered list and observation detail |
| GET | `/api/quality/summary`, `/api/consensus/{route}/{window}` | Trust summary and consensus |
| GET | `/api/contributions` | Index contributions |
| GET | `/api/pipeline/status`, `/api/adapters` | Run and adapter status metadata |
| GET | `/api/export/{fmt}` | CSV or JSON audit export |
| GET | `/api/health` | Health response |
| POST | `/api/pipeline/run` | Simulated collection run |
| POST | `/api/index/recalculate` | Recalculate stored index values |

## Scope and verification

**Source inspected:** README and repository tree; backend startup, route, adapter, trust and index code; frontend package configuration, app/API client structure; architecture, data-model and methodology documents.

**Confirmed in source:** FastAPI + React/TypeScript architecture; SQLite startup; conditional demo-data generation; mock adapter classes; simulated pipeline run; calculation code and listed API routes.

**Not verified in this edit:** dependency installation, application startup, browser behavior, numeric demo outputs, live external collection, deployment behavior, or GitHub's rendered preview. No passing tests are claimed. The reviewed file tree did not show a dedicated test suite.

## Repository map

```text
backend/app/       FastAPI app, routes, storage, trust/index engines and adapters
frontend/src/      React views, API client and types
docs/              Architecture, schema and methodology
assets/readme/     README illustrations
vercel.json        Vercel service and rewrite configuration
```

## Further reading

- [System architecture](docs/architecture.md)
- [Data model and schema](docs/data-model.md)
- [APIx methodology](docs/index-methodology.md)
- [Backend configuration](backend/pyproject.toml)
- [Frontend dependencies and scripts](frontend/package.json)

<p align="center"><sub>CHERUBIM · A reproducible airfare-index research prototype · COLLECT → TRUST → INDEX → EXPLAIN</sub></p>
