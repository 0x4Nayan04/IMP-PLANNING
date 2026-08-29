# Getting Started Plan — Enterprise Intelligence Platform

> Based on your answers. Timeline: **2–3 months** | Capacity: **~5 hrs/week total** (you + friend combined) | ~**50–65 hours** total budget.

---

## What we know (your answers)

| Decision | Your choice |
|---|---|
| **Purpose** | Portfolio first → real company later |
| **Timeline** | 2–3 months |
| **Hours** | ~5 hrs/week combined (both of you) |
| **LLM** | OpenAI API (budget: under $20/month → use **GPT-4o-mini**) |
| **Auth** | Company email allowlist (e.g. only `@novapay.dev`) |
| **Deployment** | **Render** (Docker Compose locally first, deploy to Render in phase 4) |
| **Vector DB** | ChromaDB for weeks 1–2 → migrate to **pgvector** later |
| **Search** | Vector search first → BM25 → neural reranker (later phases) |
| **UI** | Chat first → search page later |
| **GitHub scope** | Full: code + READMEs + PRs + commit history |
| **GitHub sync** | Webhooks in MVP |
| **PDFs** | Manual upload via UI |
| **Eval system** | Later (manual testing for now) |
| **Seed data** | Fake company scenario (**NovaPay**) |
| **GitHub seed** | Single repo only (personal account — no org) |
| **OpenAI API key** | Manually pasted in `.env` (not committed to git) |
| **Repo** | Monorepo |

### Team split

| Person | Owns | Skills |
|---|---|---|
| **You** | Frontend (Next.js + shadcn/ui) + Node.js API | Frontend + backend |
| **Friend** | Python AI service (LangChain, embeddings, ingestion) | Python, ML, neural networks (new to LangChain) |

---

## Reality check

At **5 hours/week combined**, you cannot build everything in the architecture doc at once. This plan is ruthlessly scoped.

**MVP goal (end of month 2–3):**

> A fake company's employee logs in → uploads a PDF or connects a GitHub repo → asks a question in chat → gets an answer with source citations.

That's it. Everything else is phase 2+.

---

## Fake company seed data

We'll create a fictional company to demo the platform.

**Company:** `NovaPay` — a fintech startup with a payment processing service.

**Seed GitHub repo** (single repo under your personal GitHub account):

`https://github.com/<your-username>/novapay-payment-service`

No GitHub org needed — just one public or private repo with:
- `README.md` — service overview
- `src/payment_processor.py` — main logic
- `src/webhook_handler.py` — webhook code
- `docs/architecture.md` — system design
- `docs/runbook.md` — incident runbook
- 3–5 fake PRs (one titled "Fix timeout in payment retry logic")
- 10–15 commits with realistic messages

**Seed PDFs** (3–5 files):
- `NovaPay Architecture Overview.pdf`
- `Payment Service Runbook.pdf`
- `March 2026 Incident Report.pdf` (the "payment service failing after March deployment" scenario)
- `API Documentation v2.pdf`
- `Onboarding Guide.pdf`

**Demo questions** (for manual testing later):
- "Why did the payment service start failing after the March deployment?"
- "How does the webhook retry logic work?"
- "What is the architecture of the payment service?"

> **Week 1 task for you:** Create the fake GitHub repo and PDFs. I can help generate the content.

---

## Monorepo structure

```
aashu/
├── apps/
│   ├── web/                  # Next.js + shadcn/ui (YOU)
│   └── api/                  # Node.js + TypeScript API (YOU)
├── services/
│   └── ai/                   # Python + LangChain service (FRIEND)
├── packages/
│   └── shared/               # Shared types, constants (optional, later)
├── docker-compose.yml
├── .env.example
└── README.md
```

**Communication between services:**

```
Browser → Next.js (port 3000)
              ↓
         Node.js API (port 4000)  — auth, file upload, routing
              ↓
         Python AI service (port 5000)  — ingest, embed, search, RAG
              ↓
         ChromaDB → later pgvector
         Cloudflare R2 (PDF storage)
         PostgreSQL (users, metadata, jobs)
```

---

## Tech decisions (finalized for MVP)

| Layer | Choice | Why |
|---|---|---|
| **Frontend** | Next.js 14 + shadcn/ui | You know it, fast UI |
| **API** | Node.js + Express + TypeScript | Your strength |
| **AI service** | Python + FastAPI + LangChain | Friend's strength, LangChain is Python-first |
| **LLM** | OpenAI GPT-4o-mini | Cheapest, good enough for MVP, under $20/mo |
| **Embeddings** | OpenAI `text-embedding-3-small` | Cheap, good quality |
| **Vector DB (v1)** | ChromaDB | Friend can start fast, local, no setup |
| **Vector DB (v2)** | pgvector in PostgreSQL | One DB for everything, production path |
| **Database** | PostgreSQL | Users, metadata, job status |
| **File storage** | Cloudflare R2 | Cheap PDF storage |
| **Job queue** | BullMQ (Node.js) for API jobs, Celery (Python) for ingestion | Simple, no Kafka |
| **Auth** | Email allowlist + JWT sessions | Fast to build, upgrade to SSO later |
| **Deployment** | Docker Compose locally → **Render** (web, API, AI as separate Render services) |
| **Monitoring** | `console.log` + Python `logging` | Prometheus/Grafana in future phase |

---

## Phase plan (12 weeks)

### Phase 0 — Setup (Week 1) · ~5 hrs

**Goal:** Monorepo scaffolded, everyone can run `docker compose up`.

| Task | Owner | Hours |
|---|---|---|
| Create monorepo structure (`apps/web`, `apps/api`, `services/ai`) | You | 2 |
| Scaffold Next.js + shadcn/ui (empty shell) | You | 1 |
| Scaffold Node.js Express API (health check endpoint) | You | 1 |
| Scaffold Python FastAPI service (health check endpoint) | Friend | 1 |
| Create `docker-compose.yml` (Postgres, ChromaDB, all 3 services) | You | 1 |
| Create fake company seed data (GitHub repo + PDFs) | You + Friend | 2 |

**Done when:** `curl localhost:4000/health` and `curl localhost:5000/health` both return OK.

---

### Phase 1 — Ingestion (Weeks 2–3) · ~10 hrs

**Goal:** PDF upload and GitHub repo indexing works. Data is chunked and embedded in ChromaDB.

| Task | Owner | Hours |
|---|---|---|
| PDF upload endpoint (Node API → R2) | You | 2 |
| PDF parsing + chunking (Python) | Friend | 3 |
| Embedding + store in ChromaDB (Python) | Friend | 3 |
| GitHub repo clone + file extraction (Python) | Friend | 3 |
| GitHub PR + commit metadata extraction (Python) | Friend | 2 |
| Upload UI page (shadcn file input) | You | 2 |
| "Connect GitHub repo" UI (paste repo URL) | You | 1 |

**Done when:** Upload a PDF or paste a GitHub URL → chunks appear in ChromaDB.

---

### Phase 2 — Chat (Weeks 4–6) · ~15 hrs

**Goal:** User asks a question → gets an answer with citations.

| Task | Owner | Hours |
|---|---|---|
| Vector search endpoint (Python) | Friend | 2 |
| LangChain RAG chain: retrieve → prompt → answer + citations | Friend | 4 |
| Chat API endpoint (Node → Python) | You | 2 |
| Email allowlist auth (register/login, JWT) | You | 3 |
| Chat UI (shadcn chat component, message bubbles, source cards) | You | 4 |
| Wire frontend → API → AI service end-to-end | You + Friend | 2 |

**Done when:** Log in → ask "Why did payment service fail in March?" → get answer citing the incident PDF and relevant code.

---

### Phase 3 — GitHub webhooks + polish (Weeks 7–9) · ~15 hrs

**Goal:** Auto re-index on GitHub push. Basic error handling and loading states.

| Task | Owner | Hours |
|---|---|---|
| GitHub webhook receiver (Node API) | You | 2 |
| Webhook → trigger re-ingestion (Python) | Friend | 3 |
| Incremental re-embedding (only changed files) | Friend | 3 |
| Loading states, error messages in UI | You | 2 |
| Basic request logging (timing per step) | You + Friend | 1 |
| Test with NovaPay seed data end-to-end | Both | 2 |
| Fix bugs found during testing | Both | 4 |

**Done when:** Push to GitHub repo → webhook fires → only changed files re-indexed → new question reflects the change.

---

### Phase 4 — Migrate + deploy (Weeks 10–12) · ~15 hrs

**Goal:** Move from ChromaDB to pgvector. Deploy somewhere accessible.

| Task | Owner | Hours |
|---|---|---|
| Set up pgvector extension in PostgreSQL | Friend | 2 |
| Migrate embeddings from ChromaDB → pgvector | Friend | 3 |
| Update search/RAG to use pgvector | Friend | 2 |
| Docker Compose production config | You | 2 |
| Deploy to **Render** (web + API + AI as separate services) | You | 3 |
| Cloudflare R2 production bucket setup | You | 1 |
| End-to-end test on deployed URL | Both | 2 |
| Write README with setup instructions | Both | 2 |

**Done when:** Deployed URL → login → chat → citations work on production.

---

## What comes AFTER MVP (Phase 5+)

Do not start these until MVP is working end-to-end.

| Feature | When | Owner |
|---|---|---|
| BM25 / keyword search | After vector search quality plateaus | Friend |
| Hybrid search (BM25 + vector) | After BM25 works | Friend |
| Neural reranker | After hybrid search works | Friend |
| Search page in UI | After chat is stable | You |
| Evaluation dataset (20–50 questions) | After MVP deployed | Friend |
| SSO (Google / Microsoft) | When deploying for real company | You |
| Prometheus + Grafana | When real users exist | Both |
| ML recommendation layer | Much later | Friend |

---

## Cost estimate (monthly)

| Service | Cost | Notes |
|---|---|---|
| OpenAI API (GPT-4o-mini + embeddings) | $5–15/mo | Low usage during dev |
| Cloudflare R2 | Free tier (10 GB) | More than enough for PDFs |
| PostgreSQL | Free (Docker local) / Render managed Postgres (~$7/mo) | When deployed |
| Render hosting | $0–20/mo | Free tier for web services; paid for Postgres if needed |
| **Total** | **~$5–20/mo** | Within your budget |

**Cost saving tips:**
- Use GPT-4o-mini, not GPT-4o
- Use `text-embedding-3-small`, not `large`
- Cache embeddings — never re-embed the same chunk
- Limit chat history context window

---

## Week 1 — your exact first steps

### Day 1 (You — ~2 hrs)

1. Create the monorepo folder structure
2. `npx create-next-app@latest apps/web` with TypeScript + Tailwind
3. `npx shadcn@latest init` in `apps/web`
4. `npm init` in `apps/api` with Express + TypeScript

### Day 1 (Friend — ~1 hr)

1. `mkdir services/ai && cd services/ai`
2. `python -m venv venv && source venv/bin/activate`
3. `pip install fastapi uvicorn langchain langchain-openai chromadb`
4. Create `main.py` with a `/health` endpoint

### Day 2 (You — ~2 hrs)

1. Write `docker-compose.yml` with Postgres + ChromaDB
2. Connect Node API to Postgres
3. Verify all 3 services start with `docker compose up`

### Day 2 (Friend — ~1 hr)

1. Test ChromaDB connection from Python
2. Test a simple LangChain "hello world" chain with OpenAI
3. Read LangChain RAG tutorial (https://python.langchain.com/docs/tutorials/rag/)

### Day 3 (Both — ~1 hr)

1. Create the NovaPay fake company GitHub repo
2. Prepare 3–5 sample PDFs
3. Agree on API contract between Node API ↔ Python AI service

---

## API contract (Node ↔ Python)

Define this in week 1 so you can work in parallel.

### Python AI service endpoints

```
POST /ingest/pdf
  Body: { "file_url": "r2://bucket/path.pdf", "doc_id": "uuid" }
  Returns: { "status": "queued", "job_id": "uuid" }

POST /ingest/github
  Body: { "repo_url": "https://github.com/<your-username>/novapay-payment-service", "repo_id": "uuid" }
  Returns: { "status": "queued", "job_id": "uuid" }

POST /chat
  Body: { "question": "Why did payment fail?", "user_id": "uuid" }
  Returns: {
    "answer": "The payment service started failing...",
    "sources": [
      { "type": "pdf", "title": "March Incident Report", "page": 3, "snippet": "..." },
      { "type": "code", "file": "src/payment_processor.py", "lines": "45-60", "snippet": "..." }
    ]
  }

GET /health
  Returns: { "status": "ok" }
```

### Node.js API endpoints

```
POST /auth/register     { email, password }
POST /auth/login        { email, password } → JWT
POST /upload/pdf        (multipart) → stores in R2 → calls Python /ingest/pdf
POST /repos/connect     { repo_url } → calls Python /ingest/github
POST /chat              { question } → calls Python /chat
POST /webhooks/github   (GitHub webhook payload) → calls Python re-ingest
GET  /health
```

---

## Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Only 5 hrs/week | Project drags past 3 months | Strict scope — cut features, not quality |
| Friend is new to LangChain | Slow on RAG chain | Start with official LangChain RAG tutorial, copy-paste then customize |
| OpenAI costs spike | Over budget | GPT-4o-mini only, cache embeddings, set usage alerts |
| ChromaDB → pgvector migration breaks things | Lost time | Keep migration to phase 4, don't rush it |
| Two services to coordinate | Integration bugs | Define API contract in week 1, mock responses |
| Deployment confusion | Never ships | Stay on Docker Compose until phase 4 |

---

## Success criteria

**MVP is done when:**

- [ ] Employee with `@novapay.dev` email can register and log in
- [ ] Can upload a PDF and see it indexed
- [ ] Can connect a GitHub repo and see it indexed
- [ ] GitHub push triggers webhook → re-indexes changed files
- [ ] Chat returns an answer with at least 2 source citations
- [ ] Works on a deployed URL (not just localhost)
- [ ] Total monthly cost under $20

---

## Environment variables

Create a `.env` file locally (never commit to git). You will **manually paste** your keys here:

```env
# OpenAI — paste your key manually
OPENAI_API_KEY=sk-...

# Auth — NovaPay email allowlist
ALLOWED_EMAIL_DOMAIN=novapay.dev

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/novapay

# Cloudflare R2
R2_ACCOUNT_ID=...
R2_ACCESS_KEY_ID=...
R2_SECRET_ACCESS_KEY=...
R2_BUCKET_NAME=novapay-docs

# Service URLs (local dev)
AI_SERVICE_URL=http://localhost:5000
API_URL=http://localhost:4000
```

On **Render**, add the same keys in each service's Environment tab in the Render dashboard.

---

## Decisions finalized

| Item | Decision |
|---|---|
| **Deployment** | Render |
| **Company name** | NovaPay |
| **GitHub seed** | Single repo on personal account (`novapay-payment-service`) — no org |
| **OpenAI API key** | Manually pasted in `.env` / Render env vars |

---

*Next step: Start Phase 0, Week 1. Want me to scaffold the monorepo structure and generate the NovaPay seed data?*
