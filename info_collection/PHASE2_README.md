# ClinicCare — Phase 2: RAG Pipeline

## What Was Built

Phase 2 adds a **Retrieval-Augmented Generation (RAG)** pipeline that lets doctors query patient history in natural language and receive synthesized clinical answers powered by GPT-4o-mini.

---

## Architecture

```
INGESTION PIPELINE (admin-triggered)
──────────────────────────────────────────────────────────────
MongoDB visits                   (embedding_status = "pending")
    │
    ▼
VisitChunker                     rag/chunking/visit_chunker.py
  • build_chunk_text() → natural language string
  • build_chroma_metadata() → filterable key-value dict
  • make_chunk_id() → deterministic "visit_chunk_<id>"
    │
    ▼
OpenAIEmbedder                   rag/embedding/openai_embedder.py
  • text-embedding-3-small (1536 dims)
  • Batch size: 100 texts per API call
  • Tenacity retry on RateLimitError (5 attempts, exponential backoff)
    │
    ▼
ChromaDB upsert                  rag/retrieval/chroma_client.py
  • PersistentClient (local, ./chroma_data)
  • Collection: clinic_visits, cosine similarity
  • Idempotent: same chunk_id = update, not duplicate
    │
    ▼
MongoDB update                   embedding_status = "embedded"
                                 chroma_chunk_id = "visit_chunk_<id>"


RETRIEVAL + SYNTHESIS PIPELINE (doctor query)
──────────────────────────────────────────────────────────────
Doctor query (+ optional patient_id)
    │
    ├──────────────────────────────────────────┐
    ▼                                          ▼
Vector Search (ChromaDB)              BM25 Search (MongoDB $text)
  • Embed query (OpenAI)                • Full-text on: chief_complaint,
  • WHERE patient_id = X (optional)       symptoms, diagnosis, notes,
  • Returns top 20 by cosine sim          medication_names
                                        • Returns top 20 by textScore
    │                                          │
    └──────────────┬───────────────────────────┘
                   ▼
         RRF Fusion                    rag/retrieval/hybrid_retriever.py
           • Reciprocal Rank Fusion (k=60)
           • Score = Σ 1/(60 + rank)
           • Documents in BOTH lists boosted
           • Returns top 10 candidates
                   │
                   ▼
         CrossEncoder Reranker         rag/retrieval/reranker.py
           • cross-encoder/ms-marco-MiniLM-L-6-v2
           • Scores all (query, document) pairs jointly
           • Returns top 4 chunks
                   │
                   ▼
         GPT-4o-mini Synthesis         rag/rag_service.py
           • temperature=0.1, top_p=0.3
           • Clinical system prompt
           • max_tokens=600
                   │
                   ▼
         Redis Cache (TTL=1hr)
                   │
                   ▼
         API Response
           { answer, sources, cached, retrieval_count }
```

---

## New Files (9 total)

| File | Purpose |
|------|---------|
| `rag/chunking/visit_chunker.py` | Converts `VisitDocument` → chunk text + ChromaDB metadata |
| `rag/embedding/openai_embedder.py` | OpenAI embeddings, batching, retries |
| `rag/retrieval/chroma_client.py` | ChromaDB connection, upsert, query |
| `rag/retrieval/bm25_retriever.py` | MongoDB `$text` keyword search |
| `rag/retrieval/hybrid_retriever.py` | RRF fusion of vector + BM25 |
| `rag/retrieval/reranker.py` | CrossEncoder top-4 selection |
| `rag/rag_service.py` | Orchestrates both pipelines + Redis cache |
| `api/routes/admin.py` | `POST /admin/embed-batch`, `GET /admin/queue`, `POST /admin/retry-failed` |
| `api/routes/rag.py` | `POST /rag/query`, `GET /rag/previsit-brief/{patient_id}` |

**Updated files:**
- `main.py` — registers Phase 2 routers, initializes ChromaDB at startup
- `requirements.txt` — adds chromadb, sentence-transformers

---

## API Endpoints

### Admin (admin role only)

```
POST /api/admin/embed-batch?batch_size=100
  Triggers ingestion pipeline. Embeds all pending visits.
  Returns: { total, embedded, failed, duration_seconds, triggered_by }

GET /api/admin/queue
  Returns: { pending, embedded, failed, chroma_total }

POST /api/admin/retry-failed
  Resets failed visits → pending for retry.
  Returns: { reset_count, message }
```

### RAG / Clinical Assistant (doctor + admin)

```
POST /api/rag/query
  Body: { "query": "...", "patient_id": "PAT001" (optional) }
  Returns: { answer, sources, cached, retrieval_count }

GET /api/rag/previsit-brief/{patient_id}
  Returns: { brief, sources, cached }
```

---

## Setup

### 1. Install new dependencies

```bash
pip install chromadb==0.5.0 sentence-transformers==2.7.0
# sentence-transformers will download the CrossEncoder model (~50MB) on first use
```

### 2. Add to `.env`

```env
# Already present from Phase 1 — verify these are set:
OPENAI_API_KEY=sk-...
REDIS_URL=redis://localhost:6379

# New (with defaults — no action needed unless customizing):
CHROMA_PERSIST_DIR=./chroma_data
CHROMA_COLLECTION_NAME=clinic_visits
OPENAI_EMBEDDING_MODEL=text-embedding-3-small
OPENAI_EMBEDDING_DIMENSIONS=1536
REDIS_TTL_RAG_QUERY=3600
```

### 3. Ensure MongoDB text index exists

The `visits` collection needs a `$text` index for BM25 search.  
This should be created automatically by `indexes.py` at startup. Verify:

```python
# In MongoDB shell or Compass:
db.visits.getIndexes()
# Should include a text index on: chief_complaint, symptoms, diagnosis, notes, medication_names
```

If missing, add to `indexes.py`:
```python
await db["visits"].create_index([
    ("chief_complaint", "text"),
    ("symptoms", "text"),
    ("diagnosis", "text"),
    ("notes", "text"),
    ("medication_names", "text"),
])
```

### 4. Run the app

```bash
uvicorn backend.main:app --reload
```

ChromaDB collection is initialized at startup (look for `chromadb_ready` in logs).

### 5. Trigger first embedding batch

```bash
curl -X POST http://localhost:8000/api/admin/embed-batch \
  -H "Authorization: Bearer <admin_token>"
```

---

## Key Design Decisions

| Decision | Choice | Reason |
|----------|--------|--------|
| Vector DB | ChromaDB (local) | Zero cost, no infra, sufficient for <100k visits |
| Embedding model | text-embedding-3-small | Cheapest OpenAI model, strong MTEB scores |
| Reranker | cross-encoder/ms-marco-MiniLM-L-6-v2 | Local, free, ~10ms/pair on CPU |
| Fusion strategy | RRF (k=60) | Score-independent, proven in research |
| k_retrieve | 10 → reranker | Over-fetch for recall, reranker for precision |
| k_final | 4 | ~1600 tokens of context; enough signal, not noise |
| LLM temp | 0.1 | Clinical precision, minimal hallucination |
| Cache TTL | 1 hour | Pre-visit briefs valid for a morning session |
| Embedding trigger | Synchronous admin POST | Celery deferred to Phase 4 |

---

## Phase 3 Preview

- Drug interaction checker (OpenFDA integration)
- Structured SOAP note generation
- Differential diagnosis suggestions

## Phase 4 Preview

- Celery + scheduled nightly embedding digest (8:00 AM)
- Multi-document PDF export
- Audit trail for RAG queries
