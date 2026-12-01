# StreamRAG

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?logo=apachekafka&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

Real-time temporal RAG for incident operations data. Incidents stream in through Kafka, every update is versioned in PostgreSQL with an explicit validity window, and queries are answered with evidence-backed citations — for both "what's true now" and "what was true at a given time."

## Features

- Kafka-based ingestion with an idempotent, retrying consumer
- Deterministic temporal versioning (`valid_from` / `valid_to`) instead of overwriting state
- Temporal-Aware Adaptive Retrieval (TAR): blends semantic similarity with recency decay, with dynamic gating on `K` and `α`
- Causally-correct "as-of" queries — only evidence with `event_time <= query_time` is considered
- LLM answer generation (Groq) with a deterministic fallback when no API key is set
- CSV-driven event simulator for live demos (start/stop/replay from the UI or CLI)

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, Tailwind CSS |
| Backend | FastAPI, SQLAlchemy, Alembic |
| Streaming | Apache Kafka, aiokafka |
| Database | PostgreSQL + pgvector |
| Embeddings | Sentence Transformers |
| LLM | Groq API (optional) |
| Infra | Docker Compose |
| Tests | Pytest |

## Prerequisites

Python 3.11+, Node.js 20+, Docker Desktop.

## Installation

```bash
git clone https://github.com/Abhinav-Marlingaplar/StreamRAG.git
cd StreamRAG
docker compose -f infrastructure/docker-compose.yml up -d

cd backend
cp .env.example .env   # Windows: Copy-Item .env.example .env
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload
```

In a second terminal, start the ingestion worker:

```bash
cd backend
python -m app.kafka.consumer
```

In a third terminal, start the frontend:

```bash
cd frontend
npm install
npm run dev
```

Frontend: `http://localhost:5173` · API: `http://localhost:8000`

Optionally stream sample incidents:

```bash
cd simulator
python producer.py --mode csv --interval-seconds 2.5 --csv-path operational_events.csv
```

Run tests from the repository root:

```bash
pytest tests/test_api_contracts.py tests/test_temporal.py
```

## Screenshots

_Not added yet._

## License & Author

`MIT License` — see LICENSE for details.

**Author:** [Abhinav Marlingaplar](https://github.com/Abhinav-Marlingaplar)
