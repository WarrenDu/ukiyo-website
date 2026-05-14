# Ukiyo

Ukiyo eliminates the hop between LLM provider websites by automatically routing each user prompt to the best-matched model, with manual override always available to the user.

Currently we categorize the user's prompts intent into three buckets for the initial scope. Three buckets, one model each:

* coding → claude-sonnet-4-6
* design → gpt-4o
* research → gemini-2.5-pro

Routing is embedding k-NN over hand-curated bucket exemplars, with hysteresis to avoid mid-conversation thrash. A side-drawer design canvas turns the design bucket into an HTML + Tailwind builder with sandboxed iframe preview, click-to-edit, and one-way export to Figma via a companion plugin.

---

# Project Structure

```bash
ukiyo/
├── app.py                      # uvicorn entry; re-exports the FastAPI app
├── pyproject.toml              # backend deps (Python 3.12)
├── Dockerfile                  # builds the backend service image
├── docker-compose.yml          # Postgres with pgvector extension + backend service
├── alembic/                    # DB migrations
├── backend/
│   └── ukiyo_service/src/ukiyo_service/
│       ├── application/        # FastAPI: main, routes, deps
│       ├── domain/             # business logic, no I/O (routing classifier, etc.)
│       └── infrastructure/     # all I/O lives here
│           ├── db/             # SQLAlchemy async engine, models, session
│           ├── llm/            # provider-agnostic streaming (OpenAI / Anthropic / Google)
│           └── embeddings/     # OpenAI text-embedding-3-small wrapper
├── frontend/                   # Next.js 16 + React 19 chat UI
├── data/
│   └── bucket_exemplars.json   # hand-curated prompts used to define each bucket's region in embedding space
└── scripts/
    └── seed_buckets.py         # script to embed exemplars and insert them into bucket_exemplars
```

---

# Major Components

## Backend Service (`backend/ukiyo_service/`)

FastAPI monolith using async SQLAlchemy + Postgres + pgvector.

### application/

Handles:

* FastAPI routes
* dependencies
* lifespan management
* HTTP request handling

### domain/

Pure business logic:

* routing classifier
* model selector
* prompt categorization
* no HTTP or database dependencies

### infrastructure/

Handles all external I/O:

* database session management
* embeddings
* provider SDK integrations
* streaming abstraction layer

The LLM layer normalizes providers so:

```python
get_provider(model).stream(...)
```

returns normalized `Chunk` objects regardless of whether the provider is OpenAI, Anthropic, or Google.

---

# Frontend

Built with:

* Next.js 16
* React 19
* Tailwind CSS 4
* Vercel AI SDK
* Streamdown
* Radix UI
* Motion
* GSAP
* Lenis

Features:

* streaming chat interface
* markdown rendering
* responsive UI
* animated marketing surface
* live design canvas workflow

---

# Database

Postgres 16 with the pgvector extension.

The `bucket_exemplars` table acts as the vector store powering semantic routing.

Uses:

* HNSW indexing
* cosine similarity search

---

# Tech Stack

## Backend (Python 3.12)

* FastAPI
* Uvicorn
* SQLAlchemy 2.x async
* asyncpg
* Alembic
* pgvector
* pydantic-settings
* openai SDK
* anthropic SDK
* google-genai SDK

## Frontend (Node 20+)

* Next.js 16
* React 19
* Tailwind CSS 4
* Vercel AI SDK
* Streamdown
* Radix UI
* Lucide
* cmdk
* Motion
* GSAP
* Lenis

## Infrastructure

* Docker
* Docker Compose
* PostgreSQL 16
* pgvector

---

# Configuration

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Required API keys:

```env
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
GOOGLE_API_KEY=
```

Additional settings:

* JWT_SECRET
* DAILY_TOKEN_CAP
* GENERALIST_MODEL
* BUCKET_MODEL_MAP

Compose injects `DATABASE_URL` automatically when running through Docker Compose.

---

# Running the Backend

## With Docker (Recommended)

```bash
docker compose up
```

This starts:

* Postgres with pgvector
* FastAPI backend service

Migrations run automatically at startup:

```bash
alembic upgrade head
```

Backend runs at:

```bash
http://localhost:8000
```

Health check:

```bash
GET /health
```

Populate routing exemplars:

```bash
docker compose exec ukiyo_service python scripts/seed_buckets.py
```

---

# Running Locally Without Docker

Start only Postgres:

```bash
docker compose up postgres
```

Install dependencies:

```bash
pip install -e ".[dev]"
```

Run migrations:

```bash
alembic upgrade head
```

Start backend:

```bash
uvicorn app:app --reload
```

Seed embeddings:

```bash
python scripts/seed_buckets.py
```

---

# Running the Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at:

```bash
http://localhost:3000
```

Both frontend and backend must be running for the full chat flow.

---

# Future Improvements

* Multi-bucket routing
* Personalized routing preferences
* Conversation memory
* Multi-agent workflows
* Expanded design tooling
* Advanced analytics
* Cloud scaling improvements
* Multi-modal generation

---

# Author

Warren Du
Computer Science Student — University of Oklahoma

---
