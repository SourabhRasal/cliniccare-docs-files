# ClinicCare — Phase 2: RAG Pipeline
## Complete Interview & Technical Reference Guide

> **Status:** ✅ Phase 2 Complete & Verified — 156 visits embedded, RAG queries returning accurate clinical answers.
> **Last verified:** March 2026

---

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Architecture Overview](#2-architecture-overview)
3. [Models Used & Why](#3-models-used--why)
4. [RAG Pipeline — Full Technical Walkthrough](#4-rag-pipeline--full-technical-walkthrough)
5. [Project Setup & Run Guide](#5-project-setup--run-guide)
6. [API Endpoints Reference](#6-api-endpoints-reference)
7. [ChromaDB Cloud Setup](#7-chromadb-cloud-setup)
8. [Interview Script — Step by Step](#8-interview-script--step-by-step)
9. [Scenario-Based Q&A](#9-scenario-based-qa)
10. [Key Design Decisions](#10-key-design-decisions)
11. [Debugging Reference](#11-debugging-reference)
12. [Phase 3 Preview](#12-phase-3-preview)

---

## 1. Project Overview

**ClinicCare** is an enterprise clinic management system with an AI-powered clinical assistant that helps doctors query patient history using natural language.

### What Phase 2 Delivers
```
Doctor asks:  "Has this patient had any respiratory infections?"
System does:  searches 156 visit records using hybrid AI search
Doctor gets:  synthesized clinical answer with exact visit citations
Time taken:   ~2 seconds (first query), <5ms (cached query)
```

### Real Output from Our System
```
Answer: "Patient Priya Sharma has two chronic conditions:

Hypertension — diagnosed 2024-11-24
  Current medication: Telmisartan 80mg OD
  BP readings show variability (148/92 on visit date)

Type 2 Diabetes Mellitus — diagnosed 2024-11-15
  Current medications: Metformin 500mg BD + Voglibose 0.3mg TDS
  FBS readings: 186 mg/dL (2024-11-15) and 198 mg/dL (2025-02-21)
  Weight fluctuated 56.3kg → 93.9kg — possible weight gain from medications

Known allergies: Penicillin, Sulfa drugs (noted in all records)"

Sources: [VS093A6241, VS8634A007, VSE774B5C3]  ← exact visit IDs cited
```

---

## 2. Architecture Overview

```
cliniccare/
├── backend/
│   ├── main.py                          ← FastAPI entry + lifespan
│   ├── core/config.py                   ← pydantic-settings (all env vars)
│   ├── models/patient.py                ← All Pydantic models
│   ├── db/mongodb/
│   │   ├── connection.py                ← Motor async connection pool
│   │   └── indexes.py                   ← MongoDB indexes incl. BM25 text index
│   ├── services/
│   │   ├── patient/patient_service.py   ← Patient CRUD + $addToSet
│   │   └── auth/auth_service.py         ← JWT + bcrypt
│   ├── api/
│   │   ├── middleware/auth_middleware.py ← JWT verify + RBAC
│   │   └── routes/
│   │       ├── patients.py              ← Patient CRUD endpoints
│   │       ├── auth.py                  ← Login / token endpoints
│   │       ├── admin.py     [Phase 2]   ← Embedding pipeline management
│   │       └── rag.py       [Phase 2]   ← Clinical query endpoints
│   └── rag/               [Phase 2]
│       ├── chunking/visit_chunker.py    ← Visit → chunk text + metadata
│       ├── embedding/openai_embedder.py ← EURI/OpenAI text-embedding-3-small
│       ├── retrieval/
│       │   ├── chroma_client.py         ← ChromaDB Cloud wrapper
│       │   ├── bm25_retriever.py        ← MongoDB $text keyword search
│       │   ├── hybrid_retriever.py      ← RRF fusion
│       │   └── reranker.py              ← CrossEncoder reranking
│       └── rag_service.py               ← Full pipeline orchestrator
├── scripts/seed_database.py             ← Seeds MongoDB
├── clinic_synthetic_data.json           ← 43 patients, 156 visits
├── requirements.txt
└── .env
```

---

## 3. Models Used & Why

### Model 1 — text-embedding-3-small (EURI/OpenAI)
```
What it does : converts visit text → 1536-dimensional float vector
Where used   : openai_embedder.py — ingestion + query embedding
Provider     : EURI platform (OpenAI-compatible API)
Base URL     : https://api.euron.one/api/v1/euri
```

**Why text-embedding-3-small specifically:**
- 1536 dimensions — enough resolution for clinical text distinction
- Cheapest OpenAI embedding model — $0.02 per 1M tokens
- Outperforms the older ada-002 on MTEB benchmarks
- Supports Matryoshka: can truncate to 256d for speed (we use full 1536d for clinical precision)

**What a vector looks like:**
```python
"Patient has fever, cough, diagnosed URTI"
→ [0.0234, -0.1823, 0.0041, ..., 0.9821]  # 1536 numbers
# Semantically similar text → similar vector direction (cosine similarity)
```

---

### Model 2 — cross-encoder/ms-marco-MiniLM-L-6-v2 (Local)
```
What it does : scores (query, document) pairs for relevance
Where used   : reranker.py — after hybrid retrieval
Provider     : sentence-transformers (runs locally, free, no API)
Size         : ~22M parameters, ~50MB download
```

**Why CrossEncoder over just using embedding similarity:**
```
Bi-encoder (embedding search):
  query → vector A
  document → vector B
  similarity = cosine(A, B)
  ❌ They never "see" each other — semantic approximation only

CrossEncoder:
  input = [query + document] together
  output = single relevance score
  ✅ Model attends to both simultaneously — much more accurate
```

**Why MiniLM-L6 specifically:**
- 22M params = tiny, fast on CPU (~10ms per pair)
- 10 candidates × 10ms = 100ms total reranking
- Free, local, no API cost or latency
- Trained on MS MARCO (350M search relevance pairs)

**Understanding rerank scores:**
```
Scores are raw logits — no fixed range
Negative scores are NORMAL for clinical text
(model trained on web search, not clinical)

-7.44  >  -7.84  →  first document is MORE relevant
Higher score = always more relevant (relative, not absolute)

sigmoid(-7.44) = 0.08%   ← normalized if needed for display
sigmoid(0.0)   = 50%
sigmoid(3.0)   = 95%
```

---

### Model 3 — GPT-4o-mini (EURI/OpenAI)
```
What it does : synthesizes top 4 visit chunks into a clinical answer
Where used   : rag_service.py — final synthesis step
Provider     : EURI platform
Parameters   : temperature=0.1, top_p=0.3, max_tokens=600
```

**Why these parameters for clinical use:**
```python
temperature = 0.1
# Low randomness — doctor needs consistent, factual answers
# Same query → same answer (deterministic)
# ❌ High temp would produce creative but potentially wrong answers

top_p = 0.3
# Only consider tokens in top 30% probability mass
# Forces model to use high-confidence, exact words
# "Azithromycin 500mg" NOT "some antibiotic"
# ❌ High top_p → vague, hedged clinical language

max_tokens = 600
# Enough for thorough clinical summary
# Not so long that it buries key findings
```

**Why GPT-4o-mini not GPT-4o:**
- 15x cheaper — acceptable for a clinic budget
- Strong enough reasoning for synthesis (not generation)
- 128k context window — can handle all 4 chunks easily
- ~1s latency vs ~3s for GPT-4o

---

### Model 4 — MongoDB $text Index (BM25-style)
```
What it does : keyword search on visits collection
Where used   : bm25_retriever.py
Provider     : MongoDB Atlas built-in
Fields indexed: diagnosis(3) + medication_names(2) + chief_complaint(2) + symptoms(1) + notes(1)
```

**Why keyword search alongside vector search:**
```
Vector search FAILS on:
  ❌ Exact drug names: "Azithromycin" → might return "Amoxicillin"
     (both are antibiotics → similar embeddings → clustered together)
  ❌ Rare terms with few training examples
  ❌ ICD codes: "J18.9" → no semantic signal

BM25 EXCELS on:
  ✅ Exact drug name matching
  ✅ Specific medical codes
  ✅ Patient names
  ✅ Any exact keyword the doctor uses
```

---

## 4. RAG Pipeline — Full Technical Walkthrough

### Pipeline 1: Ingestion (Admin-Triggered, One-Time Setup)

```
TRIGGER: POST /api/admin/embed-batch

Step 1: Fetch pending visits from MongoDB
        db.visits.find({ embedding_status: "pending" })
        → 156 visits returned

Step 2: For each visit → VisitChunker.chunk()
        Converts structured data into natural language prose:

        "Patient: Priya Sharma
         Doctor: Dr. Anika Sharma
         Visit Date: 2024-11-15
         Visit Type: New complaint
         Chief Complaint: Increased thirst and urination
         Symptoms: Increased thirst and urination. FBS 186 mg/dL today.
         Diagnosis: Type 2 Diabetes Mellitus — review
         Medications Prescribed:
           - Metformin 500mg BD for 30 days
         Clinical Notes: Monitor renal function..."

        + metadata dict:
        {
          "patient_id": "PT92D3B32E",
          "visit_date": "2024-11-15",
          "diagnosis": "Type 2 Diabetes Mellitus",
          "medication_names": ["Metformin"],
          ...
        }

Step 3: OpenAIEmbedder.embed_texts(100 texts at once)
        → EURI API call → 100 vectors × 1536 dimensions
        Each vector represents the semantic meaning of one visit

Step 4: ChromaDB Cloud upsert_batch()
        Stores: chunk_id + vector + text + metadata
        chunk_id = "visit_chunk_VSE774B5C3"  (deterministic)
        Uses cosine similarity space

Step 5: MongoDB update
        embedding_status: "pending" → "embedded"
        embedded_at: datetime.utcnow()
        chroma_chunk_id: "visit_chunk_VSE774B5C3"

RESULT: 156 vectors in ChromaDB Cloud, all visits marked embedded
```

---

### Pipeline 2: Retrieval + Synthesis (Doctor Query, Real-Time)

```
TRIGGER: POST /api/rag/query
         { "query": "Has patient had respiratory infections?",
           "patient_id": "PT92D3B32E" }

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 1: Redis Cache Check (~1ms)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  cache_key = sha256("rag:Has patient had respiratory infections?:PT92D3B32E")
  → cache miss (first query) → proceed
  → cache hit (repeat query) → return immediately, "cached": true

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 2: Embed the Query (~200ms)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  "Has patient had respiratory infections?"
  → EURI text-embedding-3-small
  → [0.0234, -0.1823, ..., 0.9821]  (1536 numbers)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 3A: Vector Search — ChromaDB (~50ms) ┐ CONCURRENT
STEP 3B: BM25 Search — MongoDB (~30ms)   ┘ asyncio.gather
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  3A — ChromaDB cosine similarity:
       WHERE patient_id = "PT92D3B32E"
       ORDER BY cosine_similarity(query_vector, stored_vector) DESC
       LIMIT 20
       → returns [A=1st, B=2nd, C=3rd, ... 20 results]

  3B — MongoDB $text search:
       { $text: { $search: "respiratory infections" }, patient_id: "PT92D3B32E" }
       → returns [B=1st, D=2nd, E=3rd, ... 20 results]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 4: RRF Fusion (~instant, CPU)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  RRF formula: score = Σ 1 / (60 + rank)

  Document B appeared in BOTH lists:
    Vector rank 2:  1/(60+2) = 0.0161
    BM25 rank 1:    1/(60+1) = 0.0164
    Combined:       0.0325  ← WINNER (agreement between methods)

  Document A appeared only in vector:
    Vector rank 1:  1/(60+1) = 0.0164
    Combined:       0.0164  ← lower than B

  Final ranked list → top 10 candidates

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 5: CrossEncoder Reranking (~100ms, local CPU)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  For each of 10 candidates:
    input = [query + chunk_text] together as one string
    output = relevance score (raw logit)

  Scores (example):
    Visit URTI 2025-02-04:        -7.44  ← highest → INCLUDED
    Visit Hypertension 2024-11-24: -7.84  ← INCLUDED
    Visit Diabetes 2024-11-15:     -7.91  ← INCLUDED
    Visit Checkup 2024-12-10:      -8.12  ← INCLUDED
    Visit Migraine 2025-01-20:     -9.33  ← dropped
    ... (6 more dropped)

  Top 4 chunks → sent to LLM

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 6: GPT-4o-mini Synthesis (~1s, EURI API)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  System prompt: "You are a clinical assistant. Only use info from
                  provided records. Do not hallucinate. Be concise."

  User message:
    "RECORD 1 (Visit on 2025-02-04): Patient: Priya Sharma...
     RECORD 2 (Visit on 2024-11-24): ...
     RECORD 3 (Visit on 2024-11-15): ...
     RECORD 4 (Visit on 2024-12-10): ...

     Doctor's Query: Has patient had respiratory infections?"

  → GPT-4o-mini reads all 4 records together
  → Synthesizes a clinical answer citing specific dates and findings
  → temperature=0.1, top_p=0.3 → precise, factual, consistent

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 7: Cache & Return (~1ms)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Store in Redis:
    key = sha256(query + patient_id)
    value = { answer, sources, retrieval_count }
    TTL = 3600 seconds (1 hour)

  Return to doctor:
  {
    "answer": "...[clinical synthesis]...",
    "sources": [{ "visit_id", "visit_date", "diagnosis", "rerank_score" }],
    "cached": false,
    "retrieval_count": 6
  }

TOTAL LATENCY: ~1.5 seconds (first query)
               <5ms (cached, same query within 1hr)
```

---

## 5. Project Setup & Run Guide

### Prerequisites
```
Python 3.11+
MongoDB Atlas M0 (free tier)
ChromaDB Cloud account (free tier)
EURI platform account (OpenAI-compatible)
Upstash Redis (free tier)
```

### Step 1 — Clone & Install
```bash
cd cliniccare
pip install -r requirements.txt
```

### Step 2 — Configure .env
```env
# MongoDB
MONGODB_URL=mongodb+srv://user:pass@cluster.mongodb.net/
MONGODB_DB_NAME=cliniccare

# Security
SECRET_KEY=<run: python -c "import secrets; print(secrets.token_hex(32))">

# EURI (OpenAI-compatible)
OPENAI_API_KEY=your-euri-api-key
OPENAI_BASE_URL=https://api.euron.one/api/v1/euri

# ChromaDB Cloud
CHROMA_API_KEY=ck-xxxxxxxxxxxxxxxx
CHROMA_TENANT=your-tenant-name
CHROMA_DATABASE=your-database-name
CHROMA_COLLECTION_NAME=clinic_visits

# Redis (Upstash)
REDIS_URL=rediss://default:xxxxx@global-stable-xxxxx.upstash.io:6379

# Email
SMTP_USERNAME=your@gmail.com
SMTP_FROM_EMAIL=your@gmail.com
SMTP_PASSWORD=your-app-password
SUPABASE_DB_URL=postgresql://...
```

### Step 3 — Seed Database
```bash
python scripts/seed_database.py
```
Output:
```
Connected to MongoDB Atlas
Inserted: 43 patients
Doctor 1: dr.anika.sharma@cliniccare.in / Doctor@123
Admin:    admin@cliniccare.in / Admin@123
```

### Step 4 — Start Server
```bash
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```
Expected startup logs:
```
chromadb_cloud_initialized
chroma_collection_ready  name=clinic_visits  count=0
app_ready  host=0.0.0.0  port=8000
```

### Step 5 — Embed All Visits (One-Time)
```bash
# 1. Login as admin in Swagger: http://localhost:8000/docs
# 2. POST /api/admin/embed-batch?batch_size=50
# Wait 30-60 seconds
# Expected: { "embedded": 156, "failed": 0 }
```

### Step 6 — Verify Everything
```
GET /health                    → { "chroma_vectors": 156 }
GET /api/admin/queue           → { "embedded": 156, "chroma_total": 156 }
POST /api/rag/query            → clinical answer with sources
```

---

## 6. API Endpoints Reference

### Auth
| Method | URL | Auth | Description |
|---|---|---|---|
| POST | `/api/auth/login` | None | Get JWT token |

### Admin (Admin JWT only)
| Method | URL | Description |
|---|---|---|
| POST | `/api/admin/embed-batch?batch_size=50` | Trigger MongoDB → ChromaDB pipeline |
| GET | `/api/admin/queue` | Queue status + ChromaDB count |
| POST | `/api/admin/retry-failed` | Reset failed visits to pending |

### RAG (Doctor/Admin JWT)
| Method | URL | Description |
|---|---|---|
| POST | `/api/rag/query` | Clinical question → synthesized answer |
| GET | `/api/rag/previsit-brief/{patient_id}` | Pre-appointment structured brief |

### Patients (Phase 1)
| Method | URL | Auth | Description |
|---|---|---|---|
| POST | `/api/patients/` | Doctor | Register patient |
| GET | `/api/patients/` | Doctor | List own patients |
| GET | `/api/patients/{id}/full` | Doctor | Patient + all visits |
| POST | `/api/patients/{id}/visit` | Doctor | Save visit |

---

## 7. ChromaDB Cloud Setup

### Why Cloud over Local
```
Local PersistentClient:
  ❌ Vectors stored in ./chroma_data on your machine
  ❌ Path issues when uvicorn working directory changes
  ❌ Lost if server restarts or machine changes
  ❌ Can't share across deployments

ChromaDB Cloud:
  ✅ Vectors persist independently of your server
  ✅ No path issues — always the same API endpoint
  ✅ Works identically on local dev + Render deployment
  ✅ Free tier sufficient for clinic scale
```

### Collection Details
```
Collection name : clinic_visits
Similarity      : cosine (better than L2 for text)
Dimensions      : 1536 (text-embedding-3-small)
Documents       : 156 (one per visit)
Chunk ID format : "visit_chunk_<visit_id>"
```

### Metadata Stored per Vector
```json
{
  "patient_id": "PT92D3B32E",
  "patient_name": "Priya Sharma",
  "doctor_id": "doc_001",
  "doctor_name": "Dr. Anika Sharma",
  "visit_date": "2024-11-15",
  "visit_type": "New complaint",
  "diagnosis": "Type 2 Diabetes Mellitus",
  "medication_names": ["Metformin"],
  "followup_required": false,
  "has_allergies": false,
  "visit_id": "VSE774B5C3"
}
```

---

## 8. Interview Script — Step by Step

### Opening — Describe the Project
> "ClinicCare is an enterprise clinic management system I built for a multi-doctor
> practice. Phase 2 adds a RAG-powered clinical assistant where doctors can ask
> natural language questions about patient history and get AI-synthesized answers
> grounded in actual visit records — no hallucination, everything cited."

---

### Explain the RAG Pipeline
> "The pipeline has two sides — ingestion and retrieval.
>
> On the ingestion side, when an admin triggers the embed-batch endpoint, we fetch
> all pending visits from MongoDB, convert each visit into a structured prose chunk
> using our VisitChunker, batch them to the EURI embedding API to get 1536-dimensional
> vectors, store those vectors in ChromaDB Cloud, and mark the visits as embedded
> in MongoDB.
>
> On the retrieval side, when a doctor asks a question, we run hybrid search —
> vector search in ChromaDB for semantic similarity, and BM25 keyword search in
> MongoDB simultaneously using asyncio.gather. We fuse the results using Reciprocal
> Rank Fusion, which throws away raw scores and only uses rank positions, so we
> don't have to worry about score scale mismatch between vector and keyword results.
> Then we take the top 10 and run them through a local CrossEncoder reranker that
> sees the query and each document together for precise relevance scoring. The top
> 4 go to GPT-4o-mini which synthesizes a clinical answer."

---

### Why Hybrid Search?
> "Vector search alone fails on exact drug names. If a doctor asks about Azithromycin,
> the embedding model might return Amoxicillin results because both are antibiotics
> and cluster together in embedding space. BM25 keyword search catches exact matches
> that vector search misses. Together they cover both semantic meaning and exact
> terminology — which is critical in clinical contexts."

---

### Why RRF over Score Averaging?
> "Vector similarity scores are cosine values between 0 and 1. BM25 scores are
> TF-IDF based and can be any positive number depending on collection size. Averaging
> them directly gives BM25 disproportionate weight. RRF solves this by throwing away
> the raw scores entirely and only using rank positions. A document ranked 2nd by
> vector and 1st by BM25 gets a combined RRF score higher than one ranked 1st by
> only one method. The intuition is: if two independent retrieval systems both agree
> a document is relevant, it almost certainly is."

---

### Why CrossEncoder Reranking?
> "The embedding model encodes the query and each document independently, then
> measures similarity. It's fast but approximate because the model never sees them
> together. A CrossEncoder takes the query and document concatenated as one input,
> so the attention mechanism can directly model relationships between query terms
> and document terms. It's much more accurate but 100x slower — so we only apply
> it to the top 10 candidates from RRF, not to all 156 documents."

---

### Explain the Negative Rerank Scores
> "The CrossEncoder outputs raw logits — they're not probabilities or percentages.
> They have no fixed range. Negative scores are completely normal when using a model
> trained on web search relevance pairs applied to clinical text. The model hasn't
> seen many clinical question-answer pairs in training, so the absolute values are
> low. What matters is the relative ordering — -7.44 is more relevant than -7.84.
> If we needed to display these as percentages, we'd apply a sigmoid function."

---

### Redis Caching Design
> "Doctors frequently ask the same pre-visit brief before appointments — 'summarize
> this patient's history' before every consultation with a returning patient. Without
> caching, each request costs an OpenAI API call. With Redis caching using a SHA256
> key of the query plus patient ID, the first request is ~1.5 seconds and every
> subsequent identical request is under 5 milliseconds. TTL is 1 hour — if a new
> visit is added, the cache expires naturally. Redis is optional — if it's down,
> the system degrades gracefully and still returns correct answers, just uncached."

---

## 9. Scenario-Based Q&A

### Scenario 1 — "What if ChromaDB and MongoDB get out of sync?"

> "This can happen if ChromaDB upsert succeeds but the MongoDB update fails.
> We handle this by always writing to ChromaDB first, then updating MongoDB.
> ChromaDB upsert is idempotent — same chunk_id always overwrites. So if the
> MongoDB update fails, the visit stays 'pending' and gets re-embedded on the
> next embed-batch run. The vectors get overwritten with identical data — no
> duplicates, no orphans. We surface both counts in GET /admin/queue so the
> admin can spot sync gaps immediately."

---

### Scenario 2 — "What if OpenAI/EURI API is down during embedding?"

> "The ingestion pipeline processes visits in batches of 50-100. If one batch
> fails, we catch the exception, mark those visits as 'failed', and continue
> with the next batch. A partial run is better than all-or-nothing. The admin
> can then call POST /admin/retry-failed to reset failed visits back to pending,
> and re-trigger embed-batch once the API is back. The tenacity library handles
> transient failures with exponential backoff — 5 retries with 2^n second waits
> before giving up on a batch."

---

### Scenario 3 — "How do you prevent a doctor from seeing another doctor's patients?"

> "Authorization is enforced at two levels. First, the JWT token contains the
> doctor's ID and role — this is checked by auth middleware on every request.
> Second, when a doctor provides a patient_id in the RAG query, the route handler
> looks up that patient's assigned_doctor_id in MongoDB and compares it to the
> token's user_id. If they don't match, it returns 403 Forbidden. The RAG service
> itself has no authorization logic — it trusts that the route layer has already
> verified access. This separation makes the service testable without auth mocking."

---

### Scenario 4 — "Why not use pgvector instead of ChromaDB?"

> "Both are valid choices. ChromaDB gave us faster setup — no schema migrations,
> no separate Postgres instance to manage. It's Python-native and free. The trade-off
> is ChromaDB is single-node — if we scale to 1M+ visits or need distributed search,
> we'd migrate to Qdrant or Pinecone. For a clinic with 156 visits growing to maybe
> 10,000 over a year, ChromaDB is the right tool. We already have Supabase Postgres
> for LangGraph state in Phase 3 — adding pgvector there would be sensible if we
> need to consolidate."

---

### Scenario 5 — "What is the latency breakdown of a RAG query?"

> "About 200ms is the EURI embedding call for the query. ChromaDB vector search
> and MongoDB BM25 search run concurrently and take about 50-80ms total. CrossEncoder
> reranking is ~100ms on CPU. GPT-4o-mini synthesis is ~800ms-1s. Redis cache check
> is ~1ms. Total: about 1.2-1.5 seconds for a cold query, under 5ms for a cached
> query. The bottleneck is the LLM synthesis call — we could parallelize embedding
> + retrieval which we already do, but the synthesis must wait for retrieval to complete."

---

## 10. Key Design Decisions

| Decision | Choice | Rejected Alternative | Reason |
|---|---|---|---|
| Vector DB | ChromaDB Cloud | pgvector, Pinecone | Free, simple, Python-native, sufficient for clinic scale |
| Retrieval | Hybrid (vector + BM25) | Vector only | BM25 catches exact drug names vector misses |
| Fusion | RRF | Score averaging | Scores not on same scale — RRF is scale-independent |
| Reranker | CrossEncoder local | Cohere Rerank API | Free, low latency, no API cost |
| Embeddings | text-embedding-3-small | ada-002, sentence-transformers | Cheapest + best quality OpenAI model |
| Synthesis | GPT-4o-mini | GPT-4o, Claude | 15x cheaper than GPT-4o, sufficient quality |
| Caching | Redis TTL-based | No cache | Doctors repeat same queries — 1hr TTL acceptable staleness |
| Chunk size | 1 visit = 1 chunk | Sliding window | Clinical visit is a coherent semantic unit, splitting destroys signal |
| LLM temp | 0.1 | 0.7+ | Clinical answers must be factual, not creative |
| Ingestion | Admin-triggered | Auto on visit save | Avoids embedding cost on every write; batching is more efficient |

---

## 11. Debugging Reference

| Symptom | Cause | Fix |
|---|---|---|
| `visit_date: Field required` | MongoDB field named `date` not `visit_date` | Run MongoDB rename migration |
| `chroma_total: 0` after embedding | Wrong `chroma_persist_dir` path | Use absolute path in `.env` or switch to ChromaDB Cloud |
| `metadata list value non-empty` | `medication_names: []` rejected by ChromaDB | Change to `["none"]` when list is empty |
| `AuthenticationError 401` | Invalid/placeholder API key | Get real EURI/OpenAI API key |
| `embedded: X, failed: 0` but `chroma_total: 0` | MongoDB updated but ChromaDB not reached | Check ChromaDB Cloud credentials |
| `cached: false` always | Redis not connected | Check REDIS_URL in `.env`, restart server |
| Rerank scores all negative | Normal for clinical text with MS MARCO model | Not a bug — relative ranking is correct |
| `visit_parse_error` on many visits | Field name or type mismatch | Check MongoDB document structure vs VisitDocument model |

---

## 12. Phase 3 Preview — LangGraph Agents

**Goal:** 4 specialized AI agents orchestrated by a supervisor.

```
backend/agents/
├── supervisor.py              ← decides which agent handles the request
├── receptionist_agent.py      ← new vs returning patient flow, registration
├── rag_agent.py               ← ReAct loop using Phase 2 RAG as tools
├── scheduling_agent.py        ← LangGraph with interrupt() + dormant state
└── notification_agent.py      ← email dispatch with retry logic
```

### Scheduling Agent Graph
```
visit_saved
    ↓
schedule_followup
    ↓
[DORMANT in Postgres — waits until D-1 before appointment]
    ↓
send_reminder
    ↓
[INTERRUPT — waits for patient SMS/email reply webhook]
    ↓
check_confirmation
    ├── "confirmed" → send_appointment_timing → update_calendar → END
    ├── "declined"  → fetch_new_slots → offer_alternatives → [INTERRUPT again]
    └── "unclear"   → clarify_response → [INTERRUPT again]
```

### Key LangGraph Concepts for Phase 3
```python
# interrupt() — suspends graph execution, waits for external event
# PostgresSaver — persists graph state in Supabase between dormant periods
# Conditional edges — route based on patient response classification
# asyncio.gather — parallel tool calls within action nodes
```
