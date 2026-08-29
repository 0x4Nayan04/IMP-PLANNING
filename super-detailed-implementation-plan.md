# Super Detailed Implementation Plan — NovaPay Intelligence Platform

This plan expands [getting-started-plan.md](getting-started-plan.md) into a buildable spec.

**Constraints (locked):** 2–3 months, ~5 hrs/week combined, you = Next.js + Node API, friend = Python + LangChain, OpenAI GPT-4o-mini, `@novapay.dev` allowlist, Chroma then pgvector, vector search only in MVP, chat first, GitHub webhooks in MVP, PDFs via UI upload, single seed repo (no org), OpenAI key pasted in `.env`, deploy on **Render**.

**MVP definition of done:** `@novapay.dev` login → upload PDF + connect GitHub repo → chat with citations → webhook re-indexes changed files → works on a Render URL, under $20/month.

---

## 1. System architecture

```mermaid
flowchart LR
  Browser --> Web
  Web["Next.js :3000"] --> API["Node.js API :4000"]
  API --> Postgres[(PostgreSQL)]
  API --> R2[(Cloudflare R2)]
  API --> AI["Python FastAPI :5000"]
  AI --> Chroma[(ChromaDB v1)]
  AI --> Postgres
  GitHub -->|webhook| API
  API -->|re-ingest| AI
```

**Request flow for chat:**

1. Browser sends `POST /chat` with JWT cookie/header to Node API.
2. Node verifies JWT, checks email domain, forwards `{ question, user_id }` to Python `POST /chat`.
3. Python embeds the question, queries Chroma (later pgvector), builds a prompt with top-k chunks, calls GPT-4o-mini, returns `{ answer, sources }`.
4. Node returns that JSON to the UI. UI renders answer + citation cards.

**Request flow for PDF upload:**

1. UI `POST /upload/pdf` (multipart) to Node.
2. Node stores file in R2 (local disk in weeks 1–2 if R2 is not ready).
3. Node inserts a `documents` row (`status=pending`).
4. Node calls Python `POST /ingest/pdf` with `file_url` + `doc_id`.
5. Python downloads, extracts text, chunks, embeds, upserts into vector store, updates `documents.status=ready`.

**Do not use in MVP:** Kafka, Kubernetes, OpenSearch, Redis cache, BM25, neural reranker, SSO, Prometheus/Grafana/OpenTelemetry, LangChain multi-tool agents, graph UI.

**Simplify queues:** Skip BullMQ + Celery in v1. Python FastAPI `BackgroundTasks` (or a single in-process worker) is enough for 5 PDFs + 1 repo. Add Celery only if ingest regularly exceeds ~30s.

---

## 2. Monorepo layout (exact files)

```
aashu/
├── apps/
│   ├── web/                          # YOU — Next.js App Router + shadcn/ui
│   │   ├── app/
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx              # redirect to /login or /chat
│   │   │   ├── login/page.tsx
│   │   │   ├── register/page.tsx
│   │   │   ├── chat/page.tsx
│   │   │   └── upload/page.tsx
│   │   ├── components/               # ChatMessage, SourceCard, UploadForm
│   │   ├── lib/api.ts                # fetch wrapper with JWT
│   │   └── .env.local                # NEXT_PUBLIC_API_URL
│   └── api/                          # YOU — Express + TypeScript
│       ├── src/
│       │   ├── index.ts
│       │   ├── env.ts
│       │   ├── db.ts                 # pg Pool
│       │   ├── middleware/auth.ts
│       │   ├── routes/auth.ts
│       │   ├── routes/upload.ts
│       │   ├── routes/repos.ts
│       │   ├── routes/chat.ts
│       │   ├── routes/webhooks.ts
│       │   └── services/aiClient.ts  # HTTP client to Python
│       └── package.json
├── services/
│   └── ai/                           # FRIEND — FastAPI + LangChain
│       ├── app/
│       │   ├── main.py
│       │   ├── config.py
│       │   ├── db.py
│       │   ├── routers/health.py
│       │   ├── routers/ingest.py
│       │   ├── routers/chat.py
│       │   ├── ingest/pdf.py
│       │   ├── ingest/github.py
│       │   ├── ingest/chunking.py
│       │   ├── ingest/embed.py
│       │   ├── rag/retriever.py
│       │   ├── rag/chain.py
│       │   └── rag/citations.py
│       ├── requirements.txt
│       └── Dockerfile
├── seed/
│   ├── novapay-payment-service/      # contents to push to GitHub
│   └── pdfs/                         # markdown sources; export to PDF
├── docker-compose.yml
├── .env.example
└── README.md
```

Ports: web `3000`, API `4000`, AI `5000`, Postgres `5432`, Chroma `8000`.

---

## 3. Data model (PostgreSQL)

Single company. No tenant_id.

**`users`**

- `id` UUID PK
- `email` TEXT UNIQUE (must end with `@novapay.dev`)
- `password_hash` TEXT
- `created_at` TIMESTAMPTZ

**`documents`** (PDFs)

- `id` UUID PK
- `filename` TEXT
- `r2_key` TEXT
- `status` TEXT (`pending` | `indexing` | `ready` | `failed`)
- `uploaded_by` UUID FK users
- `error` TEXT nullable
- `created_at` TIMESTAMPTZ

**`repos`**

- `id` UUID PK
- `repo_url` TEXT
- `default_branch` TEXT
- `webhook_secret` TEXT
- `last_indexed_sha` TEXT nullable
- `status` TEXT (`pending` | `indexing` | `ready` | `failed`)
- `connected_by` UUID FK users
- `created_at` TIMESTAMPTZ

**`jobs`**

- `id` UUID PK
- `kind` TEXT (`pdf` | `github` | `github_delta`)
- `target_id` UUID
- `status` TEXT
- `started_at` / `finished_at` / `error`

**Vector chunks (Chroma metadata, later a `chunks` table with pgvector):**

| Field | Example |
|---|---|
| `source_type` | `pdf` \| `code` \| `readme` \| `pr` \| `commit` |
| `source_id` | document or repo UUID |
| `title` | filename or PR title |
| `path` | `src/payment_processor.py` |
| `page` | PDF page number |
| `start_line` / `end_line` | code range |
| `url` | GitHub blob/PR URL |
| `content_hash` | sha256 of chunk text (dedupe + skip re-embed) |

---

## 4. Auth (MVP)

- Register/login with email + password. **No email verification.**
- Reject if `email.split('@')[1] !== 'novapay.dev'`.
- Hash with bcrypt. Issue JWT (7-day expiry) in `Authorization: Bearer`.
- Middleware on every API route except `/auth/*`, `/health`, `/webhooks/github`.
- Frontend: store token in `localStorage` for MVP (httpOnly cookie later).
- For demo, register `alex@novapay.dev` / `priya@novapay.dev` locally. GitHub does not need to own that domain.

---

## 5. API contracts

### Node.js (`apps/api`) — what the UI calls

| Method | Path | Auth | Body / notes |
|---|---|---|---|
| GET | `/health` | no | `{ status: "ok" }` |
| POST | `/auth/register` | no | `{ email, password }` — 403 if domain wrong |
| POST | `/auth/login` | no | `{ email, password }` → `{ token, user }` |
| POST | `/upload/pdf` | yes | multipart `file` → `{ doc_id, status }` |
| GET | `/documents` | yes | list with status |
| POST | `/repos/connect` | yes | `{ repo_url }` → `{ repo_id, status }` |
| GET | `/repos` | yes | list with status |
| POST | `/chat` | yes | `{ question }` → `{ answer, sources[] }` |
| POST | `/webhooks/github` | HMAC secret | GitHub JSON → trigger delta ingest |

**Source object (shared):**

```ts
{
  type: "pdf" | "code" | "readme" | "pr" | "commit";
  title: string;
  snippet: string;
  url?: string;
  page?: number;
  path?: string;
  startLine?: number;
  endLine?: number;
}
```

### Python (`services/ai`) — what Node calls internally

| Method | Path | Body |
|---|---|---|
| GET | `/health` | — |
| POST | `/ingest/pdf` | `{ file_url, doc_id }` → `{ job_id, status: "queued" }` |
| POST | `/ingest/github` | `{ repo_url, repo_id }` → `{ job_id, status: "queued" }` |
| POST | `/ingest/github/delta` | `{ repo_id, before_sha, after_sha }` |
| POST | `/chat` | `{ question, user_id }` → `{ answer, sources }` |

Node `aiClient.ts` uses `AI_SERVICE_URL` + 120s timeout on ingest, 60s on chat.

Internal Python service is **not** exposed to the internet on Render except via Node (private networking or `x-internal-secret` header).

---

## 6. RAG pipeline (friend — keep it simple)

**Not an agent.** One chain:

```
question → embed (text-embedding-3-small)
        → Chroma similarity search, k=6
        → prompt: "Answer using ONLY these sources. Cite them."
        → GPT-4o-mini
        → parse answer + map retrieved chunks to sources[]
```

**Chunking**

- PDF: PyMuPDF page text → recursive splitter, 800 tokens, 120 overlap. Keep `page`.
- Code: split on function/class boundaries when possible, else 40–80 lines. Skip `node_modules`, `.git`, binaries, lockfiles, images.
- README/docs: same as PDF text.
- PRs: title + body + files changed list as one or two chunks.
- Commits: message + files list; skip merge commits; cap at last 50 commits for MVP.

**Prompt rules**

- If retrieval is weak, say “I don’t know from the indexed sources” — do not invent.
- Every factual sentence should map to a source.
- Return sources even if the model is uncertain.

**Cost caps**

- Model: `gpt-4o-mini` only.
- Embeddings: `text-embedding-3-small`.
- Skip embed if `content_hash` already in store.
- Chat: no conversation history in v1 (stateless questions). Add history later.

LangChain learning path for friend (week 1): official RAG tutorial, then copy into `rag/chain.py` and swap Chroma.

---

## 7. GitHub ingestion and webhooks

**Full ingest (`/ingest/github`)**

1. Clone or zipball the default branch (GitHub API Contents / git trees).
2. Index allowed files.
3. List PRs via `GET /repos/{owner}/{repo}/pulls?state=all` (cap 20).
4. List commits via `GET /repos/{owner}/{repo}/commits` (cap 50).
5. Store `last_indexed_sha` on `repos`.

**Webhook (phase 3)**

- Node `POST /webhooks/github` verifies `X-Hub-Signature-256` with `webhook_secret`.
- Handle `push` only in MVP.
- Extract `before` / `after` SHAs, call Python `/ingest/github/delta`.
- Delta: changed files from compare API; delete chunks for removed paths; re-embed changed files only.

Need a GitHub PAT in `.env` (`GITHUB_TOKEN`) for private repo / rate limits. User pastes this manually too.

---

## 8. Frontend pages (shadcn/ui)

| Route | What it does |
|---|---|
| `/register`, `/login` | Email/password forms; domain hint `@novapay.dev` |
| `/upload` | PDF dropzone + “Connect repo” URL field + status list |
| `/chat` | Message list, input, streaming optional (MVP: wait for full JSON), source cards under each assistant message |

Components from shadcn: Button, Input, Card, Textarea, Badge, Separator, Toast (for errors), Skeleton (loading).

No search page, no knowledge graph.

---

## 9. NovaPay seed data (week 1)

Repo name: `novapay-payment-service` on **your personal GitHub account**.

Files to author (realistic but small):

- `README.md` — NovaPay payment service overview
- `src/payment_processor.py` — charge + **retry timeout bug** (30s timeout, March deploy)
- `src/webhook_handler.py` — webhook retries
- `docs/architecture.md` — services diagram in prose
- `docs/runbook.md` — how to debug payment failures
- 8–12 commits with messages like `Increase payment retry timeout to 30s` (the incident cause)
- Optional: 2–3 GitHub PRs created on the real repo after push

PDFs (write markdown in `seed/pdfs/`, export to PDF):

1. NovaPay Architecture Overview
2. Payment Service Runbook
3. **March 2026 Incident Report** (must mention timeout + March deploy — this is the demo question)
4. API Documentation v2
5. Onboarding Guide

Demo question that must work: *“Why did the payment service start failing after the March deployment?”* — citations should include the incident PDF and `payment_processor.py`.

---

## 10. Week-by-week work (owners + done-when)

Hours assume ~5/week combined. If a week slips, cut polish, not the done-when.

### Week 1 — Scaffold + seed (~5h)

**You**

- Create folders, Next.js app, `shadcn init`, Express health route.
- `docker-compose.yml`: `postgres:16`, `chromadb/chroma`, api, ai, web (web can run on host first).
- `.env.example` (no secrets). `.gitignore` includes `.env`.
- Health pages or just curl.

**Friend**

- venv, `requirements.txt`: `fastapi`, `uvicorn`, `langchain`, `langchain-openai`, `langchain-chroma`, `chromadb`, `pymupdf`, `httpx`, `psycopg`.
- FastAPI `/health`.
- 30 min LangChain RAG tutorial locally with OpenAI key.

**Both**

- Write seed repo + PDF markdown; you push the GitHub repo.
- Freeze the API contract above in README.

**Done when:** `curl :4000/health` and `curl :5000/health` succeed; Postgres up.

### Weeks 2–3 — Ingestion (~10h)

**You:** `POST /upload/pdf` (local `./data/uploads` if R2 not ready), `POST /repos/connect`, upload UI, list statuses. Call Python after DB insert.

**Friend:** PDF extract + chunk + embed into Chroma collection `novapay`. GitHub file crawl + PRs/commits. Idempotent `content_hash`. Update `documents`/`repos` status via Postgres.

**Done when:** one PDF + seed repo produce chunks you can inspect in Chroma (Python REPL `collection.count()` > 0).

### Weeks 4–6 — Auth + chat (~15h)

**You:** register/login JWT, protect routes, `POST /chat` proxy, chat UI + SourceCard.

**Friend:** `retriever.py` + `chain.py` + citation mapping. Log timings: retrieve_ms, llm_ms, tokens.

**Both:** E2E with demo question.

**Done when:** login as `alex@novapay.dev` → ask demo question → answer + ≥2 sources (PDF + code).

### Weeks 7–9 — Webhooks + polish (~15h)

**You:** webhook route + HMAC; GitHub UI instructions (paste callback URL); loading/error toasts; log request duration.

**Friend:** delta ingest by SHA compare; delete stale chunks by `path`.

**Both:** push a commit that fixes the timeout → ask again → answer updates. Bugfix buffer.

**Done when:** push → reindex changed files only → chat reflects new code.

### Weeks 10–12 — pgvector + Render (~15h)

**Friend:** `CREATE EXTENSION vector`; `chunks` table (`embedding vector(1536)`); copy from Chroma; swap retriever; keep Chroma code behind a flag until swap is proven.

**You:** Render: 3 Web Services (web, api, ai) + Render Postgres. Env vars pasted in dashboard (`OPENAI_API_KEY`, `DATABASE_URL`, `AI_SERVICE_URL`, `JWT_SECRET`, `GITHUB_TOKEN`, R2 keys). `ALLOWED_EMAIL_DOMAIN=novapay.dev`. CORS = Render web URL.

**Critical:** Do **not** deploy Chroma on Render as source of truth (ephemeral disk). Deploy **after** pgvector works locally.

**You:** R2 bucket `novapay-docs`; switch upload from local disk to R2.

**Both:** production E2E; README (clone, env, `docker compose up`, how to register `@novapay.dev`).

**Done when:** Render URL satisfies the success checklist.

---

## 11. Environment variables

```
OPENAI_API_KEY=          # paste manually
JWT_SECRET=
ALLOWED_EMAIL_DOMAIN=novapay.dev
DATABASE_URL=
AI_SERVICE_URL=http://localhost:5000
API_URL=http://localhost:4000
NEXT_PUBLIC_API_URL=http://localhost:4000
GITHUB_TOKEN=            # paste manually
GITHUB_WEBHOOK_SECRET=
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET_NAME=novapay-docs
INTERNAL_AI_SECRET=      # Node → Python
```

Never commit `.env`. Friend uses the same OpenAI key locally.

---

## 12. Render deploy map

| Render resource | Runs | Notes |
|---|---|---|
| Web Service `web` | Next.js | `NEXT_PUBLIC_API_URL` = public API URL |
| Web Service `api` | Node | public; webhook URL |
| Web Service `ai` | Python | private if possible; Node calls it |
| Postgres | managed | enable pgvector (`CREATE EXTENSION vector`) |

Local Docker Compose until week 10.

---

## 13. Testing (manual — no eval harness yet)

Checklist after phase 2:

- Wrong domain `gmail.com` → register rejected
- Unauthenticated `/chat` → 401
- Empty index `/chat` → honest “no sources” answer
- Demo question cites incident PDF + `payment_processor.py`
- Duplicate PDF upload does not double-embed (same hash)

After phase 3: push file change → only that path’s chunks change.

---

## 14. Explicitly out of this 12-week plan

BM25, hybrid search, neural reranker, search page, eval dataset, SSO, Prometheus/Grafana/OpenTelemetry, Celery/BullMQ (unless ingest is too slow), Kafka, K8s, OpenSearch, Redis, recommendation model, graph UI.

---

## 15. Next step

Do **not** scaffold code until you ask to start Week 1.
