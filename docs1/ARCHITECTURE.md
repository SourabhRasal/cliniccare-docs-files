# ClinicCare V2 — Architecture

> System design, data flow, component decisions, and database schema.

---

## High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                          CLIENT (HTTP)                               │
│          Browser · Postman · Frontend App · Webhook Source           │
└────────────────────────────┬─────────────────────────────────────────┘
                             │ HTTPS
                             ▼
┌──────────────────────────────────────────────────────────────────────┐
│                        FastAPI (main.py)                             │
│   Middleware: CORS · TrustedHost · Request-ID injector               │
│   Exception handlers: ValueError → 400 · PermissionError → 403      │
│                                                                      │
│   Routes:                                                            │
│     /api/auth/*       JWT login & user registration                  │
│     /api/patients/*   Patient + visit CRUD                           │
│     /api/rag/*        Clinical query + pre-visit brief               │
│     /api/admin/*      Embedding pipeline control                     │
│     /api/agents/*     LangGraph multi-agent system                   │
│     /health           System health                                  │
└──┬───────────┬───────────┬──────────────┬────────────────────────────┘
   │           │           │              │
   ▼           ▼           ▼              ▼
MongoDB     ChromaDB     Redis         Supabase
(Motor)   (Cloud)     (Upstash)     (PostgreSQL)
 patients   vector       RAG cache    Agent state
 visits     store        sessions     (LangGraph
            1536-dim     TTL 1hr       checkpoints)
            embeddings
```

---

## Startup Sequence

`main.py` uses FastAPI's async lifespan context manager. Services start in dependency order:

```
1. MongoDB     → required; fatal if unreachable
2. ChromaDB    → non-fatal; RAG ingestion unavailable if down
3. Redis       → non-fatal; RAG cache and Celery disabled if down
4. LangGraph   → non-fatal; /api/agents/* returns 503 if Supabase unreachable
```

Graceful degradation means Phase 1 (patient CRUD) always works even if Supabase or Redis are misconfigured.

---

## Database Design

### MongoDB — Two-Collection Model

**Why two collections instead of embedding visits inside patients?**

Embedding visits as a nested array inside a patient document causes:
- Document size growth with every visit (MongoDB 16MB limit)
- Full document reads when only visit data is needed
- Inability to efficiently query across all visits
- Write amplification on every visit addition

Two-collection design:

```
patients collection
  _id            ObjectId
  patient_id     string (PAT-XXXXXXXX, indexed unique)
  full_name      string (text indexed)
  phone          string (indexed unique — deduplication key)
  date_of_birth  date
  gender         string
  address        string
  allergies      [string]  ($addToSet for atomic updates)
  primary_doctor string
  created_at     datetime

visits collection
  _id              ObjectId
  visit_id         string (VIS-XXXXXXXX, indexed)
  patient_id       string (FK → patients.patient_id, indexed)
  doctor_id        string (FK → users.user_id, indexed)
  visit_date       date
  visit_type       string
  chief_complaint  string
  diagnosis        string
  symptoms         [string]
  medications      [Medication]
  follow_up        FollowUp
  notes            string
  embedding_status string  (pending | embedded | failed)
  chroma_chunk_id  string
  embedded_at      datetime
```

**Indexes created at startup** (`db/mongodb/indexes.py`):
- `patients`: `patient_id` (unique), `phone` (unique), `full_name` (text), `primary_doctor`
- `visits`: `visit_id` (unique), `patient_id`, `doctor_id`, `embedding_status`

### Supabase (PostgreSQL) — Agent Checkpoints

LangGraph requires durable state storage to:
- Resume interrupted conversations after the user sends a follow-up message
- Persist appointment booking state across webhook events (patient email reply arrives hours later)
- Maintain distinct conversation threads per `thread_id`

`AsyncPostgresSaver` writes checkpoint diffs to Supabase. On each graph node transition, the full `AgentState` TypedDict is serialized and stored. On the next invocation with the same `thread_id`, the graph resumes from where it left off.

**Fallback**: If Supabase is unreachable, `MemorySaver` is used — state survives within a single server process but is lost on restart.

**Windows IPv4 fix**: Supabase DNS may resolve to IPv6 (`2406:da1a:...`), which psycopg cannot connect to on Windows. `graph.py` resolves the hostname to IPv4 explicitly via `socket.getaddrinfo(..., AF_INET)` before opening the connection.

---

## Authentication & RBAC

```
Login → POST /api/auth/login
  → auth_service.authenticate_user()     bcrypt password verify
  → auth_service.create_access_token()   python-jose JWT, HS256
  → returns { access_token, token_type }

Protected route → Bearer token in Authorization header
  → auth_middleware.get_current_user()   decode JWT
  → auth_middleware.require_role(...)    RBAC enforcement

Roles:
  doctor       → own patients only, RAG, pre-visit brief
  receptionist → all patients (search/register), agent chat
  admin        → everything + embedding pipeline + user management
```

Users stored in MongoDB `users` collection. Passwords hashed with bcrypt (passlib). JWT expiry configurable (`access_token_expire_minutes`, default 480min / 8hr).

---

## RAG Pipeline

### Ingestion (admin-triggered)

```
POST /api/admin/embed-batch
  │
  ├─ RAGService.embed_pending_visits()
  │    │
  │    ├─ MongoDB: find { embedding_status: "pending" }
  │    │
  │    ├─ VisitChunker.chunk(visit)
  │    │    → chunk_id = sha256(visit_id + visit_date)
  │    │    → text = structured string from all visit fields
  │    │    → metadata = { patient_id, visit_id, visit_date, ... }
  │    │
  │    ├─ OpenAIEmbedder.embed_texts([text, text, ...])
  │    │    → text-embedding-3-small, 1536 dimensions
  │    │    → batch API call (up to 100 visits per batch)
  │    │
  │    ├─ ChromaVisitCollection.upsert_batch(ids, vectors, texts, metadatas)
  │    │    → ChromaDB Cloud upsert (idempotent: same chunk_id → overwrite)
  │    │
  │    └─ MongoDB: update_one per visit
  │         → embedding_status = "embedded"
  │         → embedded_at = datetime.utcnow()
  │         → chroma_chunk_id = chunk_id
  │
  └─ Returns { total, embedded, failed, duration_seconds }
```

**Failure isolation**: If one batch fails, those visits are marked `"failed"` and the pipeline continues with the next batch. `POST /api/admin/retry-failed` resets failed visits to `"pending"`.

**Idempotency**: ChromaDB upsert uses a deterministic `chunk_id = sha256(visit_id + visit_date)`. Re-embedding an already-embedded visit overwrites the same vector — no duplicates.

### Retrieval + Synthesis (doctor query)

```
POST /api/rag/query  { query, patient_id }
  │
  ├─ Redis cache check (SHA256 key of query + patient_id)
  │    → HIT: return cached answer immediately
  │
  ├─ HybridRetriever.retrieve(query, patient_id)
  │    │
  │    ├─ Vector search: ChromaDB cosine similarity (top 10)
  │    │    → embed query with text-embedding-3-small
  │    │    → filter by patient_id if provided
  │    │
  │    ├─ BM25 search: TF-IDF keyword matching
  │    │    → fetch all visit texts from MongoDB for patient
  │    │    → rank_bm25 library
  │    │
  │    └─ RRF fusion: Reciprocal Rank Fusion
  │         → merge vector ranks + BM25 ranks
  │         → return top 10 by combined RRF score
  │
  ├─ CrossEncoderReranker.rerank(query, candidates)
  │    → cross-encoder/ms-marco-MiniLM-L-6-v2 (sentence-transformers)
  │    → score all 10 query-chunk pairs
  │    → return top 4 by cross-encoder score
  │
  ├─ RAGService._synthesize(query, top_4_chunks)
  │    → GPT-4o-mini, temperature=0.1, top_p=0.3, max_tokens=600
  │    → system prompt: clinical assistant, cite dates, flag patterns
  │    → context: numbered RECORD blocks with visit text
  │
  ├─ Redis: cache result (1hr TTL)
  │
  └─ Returns { answer, sources, cached, retrieval_count }
```

---

## LangGraph Multi-Agent System

### State

All agents share a single `AgentState` TypedDict defined in `agents/state.py`. It carries conversation history, extracted entities, routing decisions, and tool results across nodes.

### Graph Structure

```
START
  └─► supervisor ──────────────────────────────────────────┐
        │ (conditional routing by intent)                  │
        ├─► identify_patient                               │
        │     ├─► fetch_patient_record ──────────► END     │
        │     └─► collect_info                             │
        │              └─► validate_info                   │
        │                    ├─► register_patient ─► END   │
        │                    ├─► collect_info (loop)       │
        │                    └─►                    END    │
        │                                                  │
        ├─► think_and_act (ReAct loop)                     │
        │     ├─► run_tool ──────────────► think_and_act   │
        │     └─► format_answer ─────────────────► END     │
        │                                                  │
        ├─► extract_appointment_details                    │
        │     └─► check_slot_availability                  │
        │               └─► confirm_booking                │
        │                     └─► send_reminder            │
        │                           └─► wait_for_confirmation
        │                                 └─► classify_response
        │                                       ├─► send_confirmation_email ─► END
        │                                       ├─► offer_alternatives ──► classify_response
        │                                       ├─► ask_clarification ───► classify_response
        │                                       └─► notify_doctor_of_decline ─► END
        │
        ├─► compose_email                                  │
        │     └─► send_email (retry loop)                  │
        │               └─► log_result ──────────► END     │
        │                                                  │
        └─► fallback ───────────────────────────── END ◄──┘
```

### Supervisor Routing

The supervisor classifies the incoming message into one of five intents:
- `receptionist_agent` — patient check-in, registration, search
- `rag_agent` — clinical history, medication queries
- `scheduling_agent` — book/reschedule/cancel appointments
- `notification_agent` — send a specific email or notification
- `fallback` — unclear intent

Classification uses the LLM with a structured prompt. Confidence threshold: 0.70 (configurable via `agent_confidence_threshold`).

### EURI API Compatibility Fix

LangChain 1.1.9+ converts the `max_tokens` constructor parameter to `max_completion_tokens` in the API request body. EURI only accepts `max_tokens` (old OpenAI format) and silently defaults to 100,000 tokens when `max_tokens` is absent — then rejects the request (model limit: 16,384).

Fix: `backend/core/llm.py` defines `_EURIFixTransport`, an `httpx.AsyncBaseTransport` that intercepts every outbound request, renames `max_completion_tokens` → `max_tokens` in the JSON body, and recalculates `Content-Length`. All agents use the `make_chat_llm()` factory instead of instantiating `ChatOpenAI` directly.

---

## Email / Notification Flow

```
notification_agent.compose_email()
  → LLM writes professional email body from context
  → stores { to, subject, body } in AgentState

notification_agent.send_email()
  → aiosmtplib async SMTP (TLS, port 587)
  → retry loop: up to 3 attempts with exponential backoff
  → on success: route to log_result → END
  → on all retries exhausted: log failure → END

scheduling_agent also sends emails:
  → send_reminder():  appointment confirmation request to patient
  → send_confirmation_email(): booking confirmed
  → notify_doctor_of_decline(): patient declined
```

---

## Background Tasks

Celery workers consume from Redis broker:
- **Embedding digest**: runs daily at configurable hour (default 08:00) — calls `embed_pending_visits()`
- **Scheduling reminders**: checks every 60 minutes for appointments needing reminder emails

Celery is optional — the same operations can be triggered manually via admin API endpoints.

---

## Logging

`structlog` produces structured JSON logs on every request and significant event:

```json
{"event": "rag_cache_hit", "query_preview": "What medications...", "request_id": "a3f2b1c0"}
{"event": "ingestion_batch_complete", "embedded": 100, "batch": 1}
{"event": "agent_checkpointer", "mode": "postgres", "host": "52.74.x.x"}
```

Each HTTP request gets a UUID-based `request_id` injected by middleware and propagated through all log lines for that request.

---

## Security Considerations

| Concern | Mitigation |
|---|---|
| SQL injection | No raw SQL; Motor uses BSON parameterization |
| XSS | API is JSON-only; no HTML rendering |
| JWT forgery | HS256 with 32+ character secret key (validated at startup) |
| CORS | Configurable allowed origins; defaults to localhost only |
| Secrets exposure | All credentials in `.env`; `.env` not committed |
| Brute force | Token expiry; no rate limiting implemented (add reverse proxy) |
| SMTP credentials | Stored in `.env`; App Password recommended for Gmail |
