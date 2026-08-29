# AI-Powered Enterprise Intelligence Platform

Yes. If your friend already knows classical ML + neural networks + LangChain, then I would not give him another “build a chatbot / image classifier / sentiment analyzer” project.

He needs a project where the hard part is **system design + ML pipeline + production engineering**.

**My strongest recommendation:** AI-Powered Enterprise Intelligence Platform

Think of it as a mini Glean + GitHub Copilot + internal search system, but built from scratch — scoped to PDFs and GitHub as the only knowledge sources.

**Access model:** single company, private deployment. Only authenticated company employees can use the platform. No public signup, no external users, no shared/public access to indexed data.

---

## What it does

Companies have:

- PDFs (technical docs, design docs, runbooks, architecture notes)
- GitHub repositories (code, READMEs, PRs, commit history)

Your friend builds a platform that continuously ingests all of this and lets employees ask:

> "Why did the payment service start failing after the March deployment?"

The system should return:

- relevant documents
- relevant code
- related PRs / commits
- summarized answer
- citations for every claim
- confidence/relevance score

---

## Architecture

```
                 ┌──────────────────────┐
                 │   Data Sources       │
                 │ PDF / GitHub         │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │   Ingestion System   │
                 │                      │
                 │ GitHub crawler       │
                 │ PDF parsers          │
                 │ Chunking             │
                 │ Deduplication        │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Processing Pipeline  │
                 │                      │
                 │ Embeddings            │
                 │ Metadata extraction   │
                 │ Entity extraction     │
                 │ Classification        │
                 └──────────┬───────────┘
                            │
              ┌─────────────┴─────────────┐
              ▼                           ▼
      ┌──────────────┐            ┌──────────────┐
      │ Vector Store │            │ Search Index  │
      │              │            │              │
      │ embeddings   │            │ BM25         │
      │ metadata     │            │ filters      │
      └──────┬───────┘            └──────┬───────┘
             │                           │
             └─────────────┬─────────────┘
                           ▼
                  ┌───────────────────┐
                  │ Hybrid Retrieval  │
                  │                   │
                  │ BM25 + Vector     │
                  │ Reranking         │
                  │ Query expansion   │
                  └─────────┬─────────┘
                            ▼
                  ┌───────────────────┐
                  │ RAG / Agent Layer │
                  │ Python            │
                  │ LangChain         │
                  │ Tool calling      │
                  │ Citations         │
                  └─────────┬─────────┘
                            ▼
                  ┌───────────────────┐
                  │      API          │
                  │ Node.js           │
                  │ Company auth only │
                  │ (no public access)│
                  └─────────┬─────────┘
                            ▼
                  ┌───────────────────┐
                  │      UI           │
                  │ Next.js           │
                  │ shadcn/ui         │
                  │ Search + Chat     │
                  │ Sources           │
                  └───────────────────┘
```

**Request flow:** UI → Node.js API (auth, routing) → Python + LangChain (search, RAG, citations) → back to UI.

---

## Where his ML knowledge actually gets used

This is what makes the project much stronger than a normal LangChain project.

### Classical ML

He can build:

- document / file classification (PDF vs code vs README vs changelog)
- duplicate detection
- query classification (docs vs code vs mixed)
- relevance scoring
- learning-to-rank experiments

### Neural networks

Use them for:

- embeddings
- semantic similarity
- reranking
- entity extraction
- document and code understanding

### LangChain (Python)

Use it where it actually makes sense:

```
User Query
    ↓
Query Router
    ├── Search PDFs
    ├── Search code
    └── Search GitHub metadata (PRs / commits)
            ↓
       Reranking
            ↓
          LLM
            ↓
     Answer + Citations
```

---

## But here's the part that makes it "hard"

Don't stop at:

> "Upload PDF → ask question → get answer."

That's a tutorial project.

Add production-level requirements.

### 1. Incremental ingestion

When one PDF is replaced or one repo file changes:

**DO NOT reprocess everything.**

Build:

```
source (PDF upload / GitHub webhook)
 ↓
change detection
 ↓
background job queue
 ↓
only changed document or file
 ↓
re-embedding
 ↓
index update
```

Use a simple job queue (Celery or similar) — no distributed streaming needed for v1.

### 2. Hybrid search

Don't rely only on vector search.

Use:

```
                 Query
                   │
          ┌────────┴────────┐
          ▼                 ▼
       BM25              Vector
          │                 │
          └────────┬────────┘
                   ▼
             Candidate set
                   │
                   ▼
               Reranker
                   │
                   ▼
              Top results
```

This is much closer to how serious search systems are designed.

### 3. Evaluation system

This is extremely important.

Create a dataset:

- Question
- Expected documents / files
- Expected answer

Then measure:

- Recall@K
- Precision@K
- MRR
- NDCG
- answer faithfulness
- citation accuracy
- latency
- token consumption

Now he's demonstrating ML engineering, not just LLM API usage.

### 4. Private company-only access

This is a **single-company internal system**, not a public SaaS product.

Rules:

- Only company employees can log in and query data
- No public API, no anonymous access, no open signup
- Authentication via company SSO (Google Workspace / Microsoft Entra / Okta) or allowlisted company email domain
- GitHub ingestion limited to the company's GitHub org/repos only
- PDF uploads restricted to authenticated internal users
- All API routes require a valid session/token
- Deploy behind company VPN or private network when possible

```
External user
     ↓
  Blocked

Company employee
     ↓
SSO / company login
     ↓
Valid session
     ↓
Search / chat / upload
     ↓
Only company PDFs + GitHub data
```

This is **not** multi-tenant. There is one company, one data boundary, and one access policy: internal staff only.

### 5. Logging (v1) — monitoring in future phases

For now, use basic structured logging and request timing in the Node.js API. That is enough for MVP.

Track manually or via logs:

```
Query
 ↓
retrieval latency
 ↓
number of candidates
 ↓
reranking latency
 ↓
LLM latency
 ↓
token usage
 ↓
final response
```

**Future phases (not in v1):** Prometheus, Grafana, and OpenTelemetry for dashboards, alerts, and distributed tracing. All three belong together as the observability stack — add them only when the app is deployed with real users and you need proper monitoring.

---

## What's over-engineered (skip or defer these)

Not everything in this plan needs to be built on day one. These are the parts most likely to be overkill for an MVP or learning project:

| Area | Why it's over-engineered early |
|---|---|
| **OpenSearch + Qdrant + Redis + PostgreSQL all at once** | Start with PostgreSQL + one vector store, or even SQLite + local embeddings for the first version |
| **Hybrid BM25 + vector + reranker + query expansion** | Vector search alone (or BM25 alone) is enough to prove the product; add hybrid search only when quality plateaus |
| **Neural reranking model** | Cross-encoder reranking helps, but it's extra infra and latency before you have a baseline |
| **Entity extraction + document classification + anomaly detection** | Nice ML extras, but not required for useful search/chat |
| **ML recommendation / personalized ranking layer** | Needs lots of user interaction data; premature before real usage exists |
| **Prometheus + Grafana + OpenTelemetry** | Future phase — basic logging is enough for v1 |
| **LangChain agent with many tools** | A simple RAG pipeline (retrieve → prompt → cite) beats a complex agent loop for v1 |
| **Graph UI in the frontend** | Search + chat + source citations is the core UX; graph views are polish, not MVP |

**Practical MVP scope:**

1. Company login (SSO or email allowlist)
2. Ingest PDFs + one GitHub org
3. Chunk + embed + store
4. Search/chat with citations
5. GitHub webhook for incremental updates
6. Small evaluation set (20–50 questions)

Add hybrid search, reranking, and the observability stack only when the simple version works and you hit a real bottleneck.

---

## Even better: add an ML recommendation layer (future phase)

Once the platform has enough interactions:

```
User
 ↓
Search history
 ↓
Documents / files accessed
 ↓
Queries
 ↓
Feedback
 ↓
ML model
 ↓
Personalized ranking
```

Now his classical ML knowledge becomes useful again.

For example:

> Given user + query + document → probability that user finds document useful.

That can become a ranking model.

---

## Technology stack

| Category | Technologies |
|---|---|
| **API** | Node.js + TypeScript (Express / Fastify) |
| **AI / RAG** | Python + LangChain |
| **Auth** | Company SSO (Google / Microsoft / Okta) or email-domain allowlist |
| **Async processing** | BullMQ (Node.js) + Celery (Python ingestion/embedding jobs) |
| **Database** | PostgreSQL |
| **File storage** | Cloudflare R2 (S3-compatible) |
| **Search** | OpenSearch / Elasticsearch (or PostgreSQL full-text for MVP) |
| **Vector** | Qdrant / pgvector |
| **Cache** | Redis (optional, add when needed) |
| **ML** | PyTorch, Hugging Face, scikit-learn |
| **LLM** | OpenAI / Anthropic API or open-source model |
| **PDF parsing** | PyMuPDF / pdfplumber |
| **GitHub** | GitHub API + webhooks |
| **Deployment** | Docker Compose |
| **Monitoring** | Basic logging (v1) → Prometheus + Grafana + OpenTelemetry (future phase) |
| **Frontend** | Next.js + shadcn/ui |

Start with a single-machine MVP, then deliberately add complexity only when needed.

---

## What would make this resume-worthy?

Instead of saying:

> "Built an AI chatbot using LangChain."

He can eventually say something like:

> Built a private enterprise knowledge retrieval platform over PDFs and GitHub repositories for internal company use only, with SSO-based access control, hybrid BM25/vector retrieval, and RAG with citation-based answers. Node.js API for auth and routing, Python + LangChain for AI/retrieval, Next.js + shadcn/ui frontend. Designed incremental ingestion with GitHub webhooks and background job queues, stored files on Cloudflare R2, and implemented retrieval evaluation using Recall@K, MRR and NDCG.

That is a very different level of project.

And honestly, if he's targeting ML Engineer / AI Engineer / Backend + AI roles, I'd pick this over trying to cram classical ML, LangChain, and neural networks into separate projects.

**The key is:** don't build an ML demo. Build an ML-powered system that actually works end-to-end. That's where his existing knowledge becomes valuable.
