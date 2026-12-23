# AgriMent

AI-assisted decision platform for French farmers: analyse a plot, pick a crop, check the business case, follow regulations, monitor daily and sell harvest or waste on a community marketplace. A mobile app detects crop pests from a photo.

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![LangGraph](https://img.shields.io/badge/LangGraph-agents-1C3C3C)
![Mistral](https://img.shields.io/badge/Mistral-LLM-FF7000)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-PostGIS-4169E1?logo=postgresql&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-vector%20DB-DC244C)
![Expo](https://img.shields.io/badge/Expo-React%20Native-000020?logo=expo&logoColor=white)

> Team project. [Author name], [your role, fill in].

## Overview

AgriMent follows a farmer through one journey: sign up and draw a plot, get a ranked list of crops for that plot, compare three financial scenarios, confirm a decision, then receive daily advice and sell what is produced. Each step is handled by its own FastAPI service (an "agent"), and the web frontend ties them together.

The repository holds two applications:

| Folder | What it is |
|---|---|
| `backend/` + `frontend/` | AgriAdvisor web platform: six backend services, React frontend, PostgreSQL schema |
| `Mobile-AgriMent/` | Expo (React Native) mobile app with its own FastAPI backend for pest detection from photos |

## Demo

**Demo video:** [add the link here] (file location if small: `docs/demo/agriment-demo.mp4`, see [docs/demo/README.md](docs/demo/README.md)).

| | |
|---|---|
| ![Landing page](docs/screenshots/landing.png) | ![Marketplace](docs/screenshots/marketplace.png) |
| Landing page | Marketplace (sample listings stored in the frontend) |
| ![Regulation assistant](docs/screenshots/regulation.png) | ![Dashboard](docs/screenshots/dashboard.png) |
| Regulation assistant (chat interface, no backend connected in this capture) | Dashboard (hard-coded sample content) |

| | |
|---|---|
| ![Mobile home](docs/screenshots/mobile-home.png) | ![Mobile detect](docs/screenshots/mobile-detect.png) |
| Mobile app home | Mobile pest detection screen |

These captures were taken from a local run of the frontend with `VITE_SKIP_AUTH=true` and of the Expo app in its web mode. Results screens for the Agriculture, Business and Monitoring agents need the full backend, API keys and external services, so they are not shown yet. See [docs/screenshots/README.md](docs/screenshots/README.md).

## What it does

- **Sign up as farmer or buyer.** Farmers declare their equipment and draw plots on a map; buyers get read-only access to the marketplace. Passwords are hashed with bcrypt and sessions use JWT.
- **Plot analysis (Agriculture agent).** Resolves a point on the map to a cadastral parcel and RPG record, then queries Sentinel-2 (NDVI), SoilGrids and Open-Meteo in parallel and returns the top 5 crops with nitrogen and irrigation needs. A French report is generated with RAG over a corpus of 24 HAL/INRAE documents and checked in a second pass.
- **Business scenarios (Business agent).** Builds three scenarios with revenue, cost, profit, margin, ROI and break-even, using Agreste price trends, FranceAgriMer bulletins and FAOSTAT yields. The ranking score is a fixed formula, not an LLM estimate.
- **Regulation assistant.** Hybrid RAG (dense embeddings plus BM25) over agricultural regulation, with web search for new subsidies, form filling and document review.
- **Daily monitoring.** Fetches weather for the plot and asks Mistral for structured advice: irrigation, tasks and crop alerts.
- **Waste valorisation.** A knowledge base maps each crop to its residues and their uses, and suggests listings for the marketplace.
- **Marketplace screens.** Listing, detail, create and "my listings" pages in the frontend.
- **Mobile pest detection.** Take a photo, get an identification and recommendation from a vision model, browse history and a regional map, and send alerts to a region.

## Technical highlights

| Area | What was done | Where |
|---|---|---|
| Multi-agent backend | Six independent FastAPI services, each with its own README, tests and port | `backend/` |
| Explicit scoring | Business score is 35% profitability, 20% risk control, 20% budget fit, 25% agronomic fit | `backend/agent_business/` |
| Real data sources | Cadastre IGN, RPG, Sentinel-2, SoilGrids, Open-Meteo, Agreste, FranceAgriMer, FAOSTAT | `backend/agent_agriculture/app/services/`, `backend/agent_business/app/market_intelligence/` |
| Hybrid RAG | Dense Mistral embeddings plus BM25 on Qdrant | `backend/agent_regulation/app/services/` |
| Grounded reports | Two-step generation with an anti-hallucination audit, over a Chroma corpus | `backend/agent_agriculture/app/services/rag_service.py`, `synthesis_service.py` |
| Deep learning, capped | TempCNN land-cover classifier adds at most +0.06 to a crop score and a 25 to 40 kg N/ha credit when grassland is observed. It is off when confidence is low or the checkpoint is missing | `backend/agent_agriculture/app/services/dl_service.py`, `ml_service.py` |
| LangGraph | Monitoring agent runs a two-node graph: weather fetch, then Mistral reasoning | `backend/agent_monitoring/app/agent/graph.py` |
| Data model | 18 tables on PostgreSQL with PostGIS, plus idempotent migrations | `database/` |
| Shared dev tooling | One venv for all agents, `dev.sh` and `dev.ps1` start every service | `scripts/`, `dev.sh`, `dev.ps1` |
| Mobile | Expo app with web and native map components, bulk actions on history | `Mobile-AgriMent/frontend/src/` |

## Architecture

![Architecture](docs/diagrams/architecture.svg)

Source: [docs/diagrams/architecture.mmd](docs/diagrams/architecture.mmd). A longer description (in French) is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Farmer journey (state machine)

![State machine](docs/diagrams/state-machine.svg)

Source: [docs/diagrams/state-machine.mmd](docs/diagrams/state-machine.mmd). The state is stored in `farmer_decisions.statut` and inferred from which upstream rows exist.

## Communication

Services talk over HTTP and JSON. The frontend calls each agent directly; each URL is set with a `VITE_AGENT_*_URL` variable. Business and Auth-protected routes expect the JWT issued by Auth as a Bearer token.

| Service | Port | Main routes |
|---|---|---|
| Business | 8000 | `POST /business/scenarios`, `POST /business/decision`, `GET /business/decisions/{terrain_id}/latest` |
| Auth | 8001 | `POST /auth/signup`, `POST /auth/signin`, `GET /auth/me`, `POST /auth/me/terrains` |
| Agriculture | 8002 | `POST /agriculture/parcel/resolve`, `POST /agriculture/parcel/neighbors`, `POST /agriculture/analyze` |
| Monitoring | 8003 | `POST /monitoring/analyze` |
| Waste | 8004 | `POST /waste/for-crops`, `GET /waste/marketplace-suggestions` |
| Regulation | 8005 | `POST /chat`, `GET /subsidies`, `POST /subsidies/sync` |

Every service answers `GET /health`.

## Getting started

Requirements: Docker Desktop, Python 3.11+, Node.js 20+. Frontend dependencies can also be installed with bun (`frontend/bun.lock`).

### 1. Configure

```bash
cp .env.example .env
cp backend/agent_regulation/.env.example backend/agent_regulation/.env
cp backend/waste_agents/.env.example backend/waste_agents/.env
```

Set `MISTRAL_API_KEY` in `.env` (free key at console.mistral.ai). Sentinel Hub, Mapbox, Tavily and Qdrant values are optional for a first run, but the matching features are reduced without them. The Regulation agent needs `MISTRAL_API_KEY`, `QDRANT_URL` and `QDRANT_COLLECTION_NAME` to start.

### 2. Start the database

```bash
docker compose up -d db
```

On first start Postgres applies `database/schema.sql` automatically. Only the `db` service is meant to be started with Docker Compose for now: the compose file also lists `orchestrator`, `marketplace` and `agent_regulation`, which have no Dockerfile in this repository.

### 3. Run the backend agents

```powershell
.\scripts\setup_venv.ps1
.\dev.ps1
```

```bash
./scripts/setup_venv.sh
./dev.sh
```

Check a service: `curl http://localhost:8001/health`.

Optional heavy ML packages (RAG and TempCNN): `pip install -r requirements-ml.txt` in the shared venv.

### 4. Run the frontend

```bash
cd frontend
npm install
npm run dev
```

Open the `Local:` URL printed in the terminal and create an account. The database starts empty, there is no demo user. For a UI-only run without Auth and Postgres, set `VITE_SKIP_AUTH=true` in `.env`.

### 5. Run the mobile app

Follow [Mobile-AgriMent/README.md](Mobile-AgriMent/README.md) (Expo Go on a phone on the same network). Start the mobile backend from `Mobile-AgriMent/backend` and copy its `.env.example` to `.env`.

### Tests

```bash
cd backend/agent_agriculture && python -m app.tests.test_endpoints
cd backend/auth && python -m app.tests.test_endpoints
cd backend/agent_business && python -m app.tests.test_endpoints
```

The Agriculture test runs without network. Auth needs the database from step 2. Business can run without PostgreSQL with `BUSINESS_PERSISTENCE_MODE=memory` and `BUSINESS_AUTH_DISABLED=1`.

## Repository layout

```
README.md  .gitattributes  .gitignore  .env.example
backend/
  auth/                 sign up, sign in, roles, plots, JWT
  agent_agriculture/    plot analysis, scoring, RAG report, TempCNN
  agent_business/       market study, scenarios, decision
  agent_regulation/     hybrid RAG, subsidies, forms, review
  agent_monitoring/     daily briefing (LangGraph)
  waste_agents/         crop residues knowledge base and API
  orchestrator/         design notes only
  marketplace/          design notes only
frontend/               React 19, TanStack Router, Tailwind
database/               schema.sql and migrations
Mobile-AgriMent/        Expo app and FastAPI backend (pest detection)
scripts/                shared venv setup, run all agents
docs/                   architecture, team guide, screenshots, demo, diagrams
```

## Limits and next steps

- Crop scoring uses documented rules and weights, not a model trained on labelled RPG data. The code is shaped so a `RandomForestClassifier` can replace it without other changes.
- Fertiliser and irrigation figures are COMIFER and FAO-56 approximations, not a Nmin soil test or a full-season water balance.
- Pesticide needs and the phytosanitary bulletin (BSV) module are not implemented. Elevation is left empty in `land_profiles`.
- The orchestrator and marketplace backends have a README but no code yet; the frontend calls each agent directly and the marketplace screens use local data.
- Monitoring has no scheduled jobs, no stored alerts and no harvest-window trigger.
- Docker Compose runs the database only (see above).
- The repository tracks large files (about 25 MB of landing-page videos, a 13 MB model checkpoint and a PDF corpus), which makes cloning slow.

## What I learned

Splitting the product into one service per agent, each with its own README, port and tests, made it possible to build and test the pieces independently. I learned to keep numbers out of the LLM: the business ranking is a fixed formula, fertiliser and irrigation come from agronomic rules, and Mistral only writes the explanations, grounded by RAG over a corpus with an audit step. I also learned to cap and degrade optional models safely (the TempCNN classifier adds at most a small bonus and is ignored when its checkpoint or confidence is missing), and to document limits plainly as the project grew across a team codebase.

## Author

[Your name] · [LinkedIn](https://www.linkedin.com/in/your-profile) · [GitHub](https://github.com/Oussema-Profile) · [email]
