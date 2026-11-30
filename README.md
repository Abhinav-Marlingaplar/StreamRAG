# StreamRAG

**Real-time Temporal RAG for incident operations data.**

StreamRAG is a full-stack system that ingests continuously streaming operational incidents through Kafka, preserves how each incident evolves over time with deterministic temporal versioning in PostgreSQL, and answers natural-language questions — both "what is true now" and "what was true at a given time" — using semantic + temporal-aware evidence retrieval (TAR) and citation-grounded LLM generation.

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?logo=apachekafka&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-vector%20search-4169E1)
![Docker](https://img.shields.io/badge/Docker%20Compose-local%20infra-2496ED?logo=docker&logoColor=white)

---

## Overview

Traditional RAG systems treat knowledge as a static snapshot. In operations environments, incident state changes continuously — an alert evolves from "investigating" to "root cause identified" to "resolved" within minutes. StreamRAG is built to answer questions correctly against that evolving timeline, not just the latest snapshot.

The project runs entirely locally (frontend, backend API, Kafka, PostgreSQL, and the ingestion worker) and is paired with a separate, deployable marketing landing page that explains the concept, architecture, and setup for visitors.

---

## Key Features

- **Event-driven ingestion** — incidents are published to Kafka and consumed asynchronously by a dedicated worker.
- **Deterministic temporal versioning** — every incident update is stored as a new `knowledge_versions` row with an explicit validity window (`valid_from` / `valid_to`), so current and historical truth never get conflated.
- **Idempotent, fault-tolerant processing** — duplicate events are skipped by `event_id`, malformed events are logged and skipped without stopping the consumer, and transient DB/embedding failures are retried with backoff.
- **Temporal-Aware Adaptive Retrieval (TAR)** — ranks evidence using a blended score of semantic similarity and recency decay (`score = α · cosine_similarity + (1-α) · e^(-λΔt)`), with dynamic gating that adjusts retrieval depth (`K`) and the similarity/recency weighting (`α`) based on how time-sensitive a query appears to be.
- **Causally-correct historical queries** — "as-of" queries only ever consider evidence with `event_time <= query_time`.
- **Evidence-grounded answers with citations** — every generated answer links back to the specific incident versions used to produce it, including semantic score, recency score, and final TAR score per citation.
- **LLM generation with graceful fallback** — uses Groq for answer composition when configured; falls back to a deterministic status summary (never a fabricated answer) if no API key is set or the call fails.
- **CSV-driven event simulator** — a producer script and in-app controls stream a 100-incident realistic dataset into Kafka at a configurable interval, with start/stop/replay controls, for live demonstration.
- **JWT authentication** protecting all application API routes.

---

## Architecture & Data Flow

```
                          ┌─────────────────────────┐
  CSV dataset  ─────────▶ │   Event Simulator        │
  (or custom event)       │ (producer / API route)   │
                          └────────────┬────────────┘
                                       │ publish
                                       ▼
                          ┌─────────────────────────┐
                          │   Kafka                  │
                          │   topic: operations-events│
                          └────────────┬────────────┘
                                       │ consume
                                       ▼
                          ┌─────────────────────────┐
                          │  Ingestion Worker         │
                          │  (aiokafka consumer)      │
                          │  • idempotency check      │
                          │  • temporal versioning     │
                          │  • embedding generation    │
                          └────────────┬────────────┘
                                       │ write
                                       ▼
                          ┌─────────────────────────┐
                          │ PostgreSQL + pgvector     │
                          │ • raw_events (append-only)│
                          │ • knowledge_versions      │
                          │   (temporal truth table)  │
                          └────────────┬────────────┘
                                       │ read
                                       ▼
                          ┌─────────────────────────┐
                          │ FastAPI Query Pipeline    │
                          │ • embed query             │
                          │ • semantic candidate search│
                          │ • TAR scoring + dynamic   │
                          │   gating                  │
                          │ • causal filter (≤ as_of) │
                          │ • LLM answer generation   │
                          └────────────┬────────────┘
                                       │ JSON (answer + citations)
                                       ▼
                          ┌─────────────────────────┐
                          │ React Frontend            │
                          │ Overview · Event Stream ·  │
                          │ Intelligence · Simulator   │
                          └─────────────────────────┘
```

A separate, statically deployable **landing page** (same frontend codebase, public route) explains this architecture and links to the GitHub repository — it does not run or depend on the live pipeline.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, Tailwind CSS, React Router, Axios, GSAP (scroll/interaction animation) |
| Backend API | FastAPI, Pydantic, Uvicorn |
| Authentication | JWT (PyJWT) + bcrypt password hashing |
| Streaming | Apache Kafka, aiokafka (async producer/consumer) |
| Database | PostgreSQL, SQLAlchemy ORM, Alembic migrations |
| Vector search | pgvector |
| Embeddings | Sentence Transformers (`all-MiniLM-L6-v2`) |
| LLM generation | Groq API (optional, with deterministic fallback) |
| Local infrastructure | Docker Compose (Kafka + PostgreSQL/pgvector) |
| Testing | Pytest, FastAPI `TestClient` (httpx) |

---

## Prerequisites

- Python 3.11+
- Node.js 20+
- Docker Desktop (for Kafka and PostgreSQL via Docker Compose)

## Installation

```bash
git clone https://github.com/Abhinav-Marlingaplar/StreamRAG.git
cd StreamRAG
```

**1. Start infrastructure**

```bash
docker compose -f infrastructure/docker-compose.yml up -d
```

**2. Backend API**

```bash
cd backend
cp .env.example .env   # Windows: Copy-Item .env.example .env
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload
```

**3. Ingestion worker** (separate terminal)

```bash
cd backend
python -m app.kafka.consumer
```

**4. Frontend** (separate terminal)

```bash
cd frontend
npm install
npm run dev
```

**5. Stream sample incidents** (separate terminal, optional — or use the in-app Simulator)

```bash
cd simulator
python producer.py --mode csv --interval-seconds 2.5 --csv-path operational_events.csv
```

The frontend runs at `http://localhost:5173`, the API at `http://localhost:8000`.

Run the test suite from the repository root with:

```bash
pytest tests/test_api_contracts.py tests/test_temporal.py
```

---

## Screenshots

> Screenshots have not yet been added to this repository. Once available, they will be placed here to showcase the Overview, Intelligence query workspace, and Event Simulator views.

---

## License & Author

This repository does not currently include a `LICENSE` file; all rights are reserved by the author until one is added.

**Author:** [Abhinav Marlingaplar](https://github.com/Abhinav-Marlingaplar)
