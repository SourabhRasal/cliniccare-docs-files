# Business Requirements Document — Architecture
## ClinicCare V2 — Technical Architecture and System Design

---

**Document Version:** 3.0  
**Type:** Architecture Decision Record + Technical BRD  
**Status:** Active  
**Phase:** Phase 3 — LangGraph Agents  
**Last Updated:** April 2026  
**Author:** SourabhR23

---

## 1. Architecture Overview

ClinicCare V2 is a layered, async, cloud-native system. Every architectural decision was made to balance three constraints simultaneously: production-grade quality, free-tier operational cost, and speed of development.

### 1.1 System Topology

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                                │
│                                                                     │
│   Next.js 14 Frontend         Public Patient Chatbot                │
│   (Staff: Doctor / Recept / Admin)     (No Auth)                    │
└─────────────────────┬───────────────────────┬───────────────────────┘
                      │ HTTPS                 │ HTTPS
                      ▼                       ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      API LAYER (FastAPI)                            │
│                                                                     │
│   Middleware: CORS, Request ID, Exception Handling                  │
│   Auth: JWT Decode → RBAC Dependencies                              │
│                                                                     │
│   /auth    /patients    /rag    /agents    /appointments             │
│   /admin   /pdf         /patient (public)                           │
└───────────┬──────────────────┬──────────────────┬───────────────────┘
            │                  │                  │
            ▼                  ▼                  ▼
┌──────────────────┐  ┌──────────────┐  ┌────────────────────────────┐
│  SERVICE LAYER   │  │  RAG LAYER   │  │      AGENT LAYER           │
│                  │  │              │  │                            │
│ PatientService   │  │ RAGService   │  │ LangGraph Graph            │
│ AuthService      │  │ VisitChunker │  │ Supervisor                 │
│                  │  │ HybridRetriever  │ 5 Agents                  │
│                  │  │ Reranker     │  │ PostgresSaver              │
└────────┬─────────┘  └──────┬───────┘  └────────────┬───────────────┘
         │                   │                        │
         ▼                   ▼                        ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       DATA + EXTERNAL LAYER                         │
│                                                                     │
│  MongoDB (Motor)    ChromaDB Cloud    Redis       Supabase/Postgres  │
│  patients, visits   Vector Store      RAG Cache   Agent State        │
│  users, appts                                                        │
│  agent_logs                                                          │
│  audit_logs                                                          │
│                                                                     │
│  OpenAI / EURI     Cohere API        OpenFDA     SMTP               │
│  LLM + Embeddings  Reranker          Drug Data   Email Delivery      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Technology Stack

### 2.1 Backend

| Technology | Version | Purpose | Why Chosen |
|---|---|---|---|
| Python | 3.11 | Language | Async support, LLM ecosystem, type hints |
| FastAPI | Latest | REST API framework | Native async, automatic docs, Pydantic validation |
| Pydantic v2 | 2.x | Data validation and serialization | Type-safe models, fast validation |
| Motor | 3.x | Async MongoDB driver | Non-blocking MongoDB operations for FastAPI |
| LangGraph | Latest | Multi-agent orchestration | State machines for complex agent workflows |
| LangChain Core | Latest | LLM abstraction | Tool binding, message types |
| structlog | Latest | Structured logging | JSON logs, context binding, request tracing |
| python-jose | Latest | JWT encoding/decoding | Standard JWT library |
| passlib + bcrypt | Latest | Password hashing | Industry-standard bcrypt |
| aioredis | Latest | Async Redis client | Non-blocking cache operations |
| psycopg3 | Latest | Async PostgreSQL driver | LangGraph PostgresSaver requirement |
| cohere | Latest | Reranker API client | Cohere Rerank API |
| openai | Latest | OpenAI API client | Embeddings + LLM (supports custom base_url for EURI) |
| reportlab | Latest | PDF generation | Pure Python, no system dependencies |
| aiosmtplib | Latest | Async SMTP | Non-blocking email delivery |
| tenacity | Latest | Retry logic | MongoDB Atlas cold-start handling |
| celery | Latest | Background tasks | Nightly embedding digest (infrastructure ready) |

### 2.2 Frontend

| Technology | Version | Purpose |
|---|---|---|
| Next.js | 14 | React framework with App Router |
| TypeScript | 5.x | Type-safe frontend |
| TanStack Query | v5 | Server state management, caching, refetch |
| Zustand | Latest | Client auth state (JWT, user object) |
| Axios | Latest | HTTP client with interceptors |
| Recharts | Latest | Analytics charts |
| Sonner | Latest | Toast notifications |
| Tailwind CSS | 3.x | Utility-first styling |

### 2.3 Infrastructure and Cloud

| Service | Tier | Purpose |
|---|---|---|
| MongoDB Atlas | M0 (free) | Primary database |
| ChromaDB Cloud | Free tier | Vector store |
| Redis Cloud / Upstash | Free tier | Caching |
| Supabase | Free tier | PostgreSQL for agent checkpoints |
| Render | Free/Starter | Backend hosting |
| Vercel | Hobby | Frontend hosting |
| OpenAI / EURI | Pay-as-you-go | LLM and embeddings |
| Cohere | Free (1000 reranks/month) | Reranker |

---

## 3. Application Startup Sequence

The application starts in a strict sequence. MongoDB is the only fatal dependency — everything else degrades gracefully.

```
Server starts
    │
    ▼
1. Windows event loop policy set (dev environment fix)
    │
    ▼
2. MongoDB connect + ping (FATAL if fails after 3 retries)
   Create all indexes (idempotent — skips if already exist)
    │
    ▼
3. ChromaDB init (NON-FATAL — log warning and continue)
    │
    ▼
4. Redis connect + ping (NON-FATAL — skip if placeholder URL)
    │
    ▼
5. LangGraph agent graph build (NON-FATAL — None if Supabase unavailable)
   - Connects to Supabase PostgreSQL
   - Creates checkpointer tables
   - Compiles full graph with all 5 agents
    │
    ▼
6. Patient booking graph build (NON-FATAL — uses MemorySaver always)
    │
    ▼
Application ready — serving requests
```

**Graceful degradation table:**

| Service Unavailable | Affected Features | Unaffected Features |
|---|---|---|
| Redis | RAG caching | Everything else |
| ChromaDB | RAG queries, pre-visit brief | Auth, patient CRUD, appointments |
| Supabase | Agent state persistence | Agents work via MemorySaver |
| Agent graph | /api/agents/* (503) | Auth, patients, RAG, appointments, admin |
| OpenAI | RAG, agents | Auth, patient CRUD, appointments, PDF |

---

## 4. Database Architecture

### 4.1 MongoDB Collections

**`patients` — Personal information and metadata**
```json
{
  "_id": "PT92D3B32E",
  "personal": {
    "name": "Arjun Mehta",
    "dob": "1989-03-12",
    "sex": "M",
    "blood_group": "O+",
    "phone": "9876543210",
    "email": "arjun@email.com",
    "address": "Mumbai, Maharashtra",
    "known_allergies": ["Penicillin"],
    "chronic_conditions": ["Hypertension"],
    "assigned_doctor_id": "doc_001",
    "registered_date": "2024-01-15"
  },
  "metadata": {
    "total_visits": 5,
    "last_visit_date": "2025-11-08",
    "last_visit_doctor_id": "doc_001",
    "pending_followup_date": null,
    "embedding_pending_count": 0
  },
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2025-11-08T15:22:00Z"
}
```

**`visits` — Clinical visit records**
```json
{
  "_id": "VS4A2F1B3C",
  "patient_id": "PT92D3B32E",
  "patient_name": "Arjun Mehta",
  "doctor_id": "doc_001",
  "doctor_name": "Dr. Anika Sharma",
  "visit_date": "2025-11-08",
  "visit_type": "Follow-up",
  "chief_complaint": "Persistent cough and fever",
  "symptoms": "Cough, fever 38.5°C, mild sore throat",
  "diagnosis": "Upper Respiratory Tract Infection",
  "diagnosis_code": "J06.9",
  "medications": [
    {"name": "Azithromycin", "dose": "500mg", "frequency": "once daily", "duration": "5 days"}
  ],
  "medication_names": ["Azithromycin"],
  "bp": "120/80",
  "weight_kg": 74.5,
  "notes": "Patient reports full recovery from previous episode...",
  "new_allergies_discovered": [],
  "new_conditions_discovered": [],
  "followup_required": true,
  "followup_date": "2025-11-15",
  "followup_reason": "Review symptoms",
  "embedding_status": "embedded",
  "embedded_at": "2025-11-09T08:00:00Z",
  "chroma_chunk_id": "visit_chunk_VS4A2F1B3C"
}
```

**`users` — Staff accounts**
```json
{
  "_id": "USR001",
  "email": "dr.anika@clinic.com",
  "hashed_password": "$2b$12$...",
  "name": "Dr. Anika Sharma",
  "role": "doctor",
  "specialization": "General Medicine",
  "is_active": true,
  "created_at": "2024-01-01T00:00:00Z"
}
```

**`appointments` — Booked appointments**
```json
{
  "_id": "APT001",
  "patient_id": "PT92D3B32E",
  "patient_name": "Arjun Mehta",
  "doctor_id": "doc_001",
  "doctor_name": "Dr. Anika Sharma",
  "appointment_date": "2026-04-03",
  "appointment_slot": "11:00 AM",
  "status": "confirmed",
  "scheduling_thread_id": "a3f1-92bc-...",
  "created_at": "2026-03-31T19:07:00Z"
}
```

**`agent_logs` — AI agent observability**
```json
{
  "agent": "SCHEDULING",
  "staff_id": "USR002",
  "staff_role": "receptionist",
  "thread_id": "a3f1-92bc-...",
  "latency_ms": 1240,
  "input_tokens": 820,
  "output_tokens": 145,
  "fallback": false,
  "error": null,
  "timestamp": "2026-03-31T19:07:27Z"
}
```

**`audit_logs` — Data change audit trail**
```json
{
  "actor_id": "USR001",
  "actor_role": "admin",
  "actor_email": "admin@clinic.com",
  "action": "create_user",
  "resource_type": "user",
  "resource_id": "USR003",
  "metadata": {"name": "Dr. Patel", "role": "doctor"},
  "timestamp": "2026-03-31T10:00:00Z"
}
```

### 4.2 Index Strategy

**`patients` collection indexes:**
- `personal.name` (ASC) — name search
- `personal.assigned_doctor_id` (ASC) — doctor's patient list
- `personal.assigned_doctor_id` + `metadata.last_visit_date` (DESC) — sorted patient list
- `personal.phone` (ASC, sparse) — phone lookup
- `metadata.pending_followup_date` (ASC, sparse) — scheduling queries

**`visits` collection indexes:**
- `patient_id` (ASC) — patient visit history
- `patient_id` + `visit_date` (DESC) — sorted visit timeline
- `doctor_id` + `patient_id` + `visit_date` (DESC) — doctor's RAG scoping
- `embedding_status` (ASC) — pipeline queue
- `followup_date` (ASC, sparse) — scheduling follow-ups
- `medication_names` (ASC) — drug interaction lookup
- Text index on `diagnosis`, `medication_names`, `chief_complaint`, `symptoms`, `notes` (BM25)

**`users` collection indexes:**
- `email` (ASC, unique) — login lookup, enforced uniqueness

**`appointments` collection indexes:**
- `appointment_date` + `status` (compound) — calendar queries
- `scheduling_thread_id` (unique, sparse) — prevents double-booking per thread

### 4.3 Why Two Collections (patients + visits)

**Rejected alternative: embedded visits inside patient document**

Problems with embedding visits:
- MongoDB document size limit is 16MB. A patient with 300 visits (10KB each) = 3MB+ document. Approaching limit.
- Every patient list query loads all visits — massive bandwidth waste. Doctor's patient list doesn't need visit data.
- Text index on embedded arrays has limitations at scale (100+ visits per patient)
- `embedding_status` updates would require touching the patient document on every embedding run

**Two-collection benefits:**
- Patient list query: only `patients` collection, zero visit data loaded
- Visit history query: `patient_id` index on `visits`, instant retrieval
- Embedding pipeline: simple `visits.find({"embedding_status": "pending"})` — no patient join needed
- Analytics: aggregate `visits` collection directly without unpacking embedded arrays
- Cost: two parallel queries (`asyncio.gather`) = same wall-clock time as one embedded query

---

## 5. Authentication Architecture

### 5.1 Login Flow

```
Client sends: POST /api/auth/login
              username=email&password=password (form data)
    │
    ▼
AuthService.login()
    │
    ├── Find user by email (MongoDB indexed lookup, ~5ms)
    │
    ├── If not found: run dummy bcrypt verify (prevents timing attack)
    │   Return: "Invalid email or password"
    │
    ├── bcrypt.verify(submitted_password, stored_hash)  (~300ms intentional)
    │
    ├── If passwords don't match: "Invalid email or password"
    │
    ├── If is_active == False: "Account is deactivated"
    │
    └── jwt.encode({sub: user_id, email, role, exp: now+8h})
        Return Token { access_token, token_type, expires_in, user }
```

### 5.2 JWT Structure

```
Header:  {"alg": "HS256", "typ": "JWT"}
Payload: {
  "sub": "USR001",           ← user ID
  "email": "dr@clinic.com",
  "role": "doctor",
  "exp": 1743657600,         ← expiry (Unix timestamp)
  "iat": 1743628800          ← issued at
}
Signature: HMAC-SHA256(base64(header) + "." + base64(payload), SECRET_KEY)
```

Key property: role embedded in token → zero DB calls on every authenticated request.

### 5.3 Request Authentication Flow

```
Client sends: Authorization: Bearer <token>
    │
    ▼
oauth2_scheme extracts token
    │
    ▼
jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
    ├── Verifies HMAC signature (tamper detection)
    ├── Checks expiry timestamp
    └── Returns payload
    │
    ▼
TokenData { user_id, email, role }
    │
    ▼
Role-specific dependency (require_doctor / require_admin / etc.)
    ├── ✅ Role matches → route handler executes
    └── ❌ Role mismatch → HTTPException(403) → route never executes
```

---

## 6. RAG Architecture

### 6.1 Ingestion Pipeline

```
Admin triggers POST /admin/embed-batch
    │
    ▼
MongoDB: find all visits WHERE embedding_status = "pending"
    │
    ▼
For each visit (in batches of 100):
    │
    ├── VisitChunker.chunk(visit)
    │   → chunk_id = "visit_chunk_{visit_id}"  (deterministic)
    │   → text = structured prose (patient info + clinical data)
    │   → metadata = {patient_id, doctor_id, visit_date, medication_names, ...}
    │
    ├── OpenAIEmbedder.embed_texts([text1, text2, ...])
    │   → One batched API call → 1536-dim vectors
    │
    ├── ChromaDB.upsert_batch(chunk_ids, vectors, texts, metadatas)
    │   → Idempotent (same chunk_id → overwrite, not duplicate)
    │
    └── MongoDB.update_many → embedding_status = "embedded"
         (Only after ChromaDB success — safe ordering)
    │
    ▼
Return: {total, embedded, failed, duration_seconds}
```

### 6.2 Retrieval Pipeline

```
Doctor query arrives at POST /rag/query
    │
    ▼
Cache key = sha256(query + patient_id)
Redis.get(cache_key) → HIT: return immediately (<5ms)
    │ MISS
    ▼
ComplexityClassifier.classify(query)
    ├── simple: top-4 retrieval, skip reranker, 300 tokens
    └── complex: top-10 retrieval, reranker, 600 tokens
    │
    ▼
asyncio.gather([vector_search, bm25_search])  ← PARALLEL
    │
    ├── ChromaDB.query(embed(query), where={patient_id}, n=20)
    │   → Cosine similarity search, returns 20 candidates
    │
    └── MongoDB.$text({$search: query, patient_id: ...}, sort: textScore)
        → BM25 keyword search, returns 20 candidates
    │
    ▼
RRF_fusion(vector_results, bm25_results)
    → RRF_score = Σ 1/(60 + rank)
    → Documents in both lists score highest
    → Returns top 10 fused candidates
    │
    ▼  [complex only]
CohereReranker.rerank(query, candidates, k=4)
    → Joint relevance scoring (query + candidate together)
    → Returns top 4 most relevant chunks
    │
    ▼
GPT-4o-mini synthesis
    → temperature=0.1, top_p=0.3, max_tokens=300/600
    → System prompt: "only use provided records, never hallucinate"
    → Returns: answer + source citations
    │
    ▼
Redis.setex(cache_key, 3600, json(result))  ← Store for 1 hour
    │
    ▼
Return to doctor: {answer, sources, cached: false, retrieval_count}
```

---

## 7. Agent Architecture

### 7.1 LangGraph Graph Structure

```
START
  └── supervisor
        ├── receptionist_agent → identify_patient
        │                           ├── fetch_patient_record → END
        │                           ├── collect_info → validate_info
        │                           │                     ├── register_patient → END
        │                           │                     └── collect_info (loop)
        │                           └── validate_info → ...
        │
        ├── rag_agent → think_and_act
        │                  ├── run_tool → think_and_act (loop, max 5)
        │                  └── format_answer → END
        │
        ├── scheduling_agent → extract_appointment_details
        │                         └── check_slot_availability
        │                               └── confirm_booking
        │                                     └── send_reminder
        │                                           └── wait_for_confirmation
        │                                                 └── classify_response
        │                                                       ├── send_confirmation_email → END
        │                                                       ├── offer_alternatives → classify_response
        │                                                       ├── ask_clarification → classify_response
        │                                                       └── notify_doctor_of_decline → END
        │
        ├── notification_agent → compose_email → send_email (retry ≤3) → log_result → END
        │
        ├── calendar_agent → calendar_dispatch → END
        │
        ├── session_end → END
        └── fallback → END
```

### 7.2 AgentState — Shared Conversation State

The entire state dictionary is serialized to PostgreSQL (Supabase) after every node execution. On the next message, it is loaded from the same `thread_id`.

```
Key state fields and their lifecycle:

messages          → Appended on every turn (never overwritten, add_messages reducer)
current_agent     → Set by supervisor on every message
intent            → Supervisor's classification of user message
confidence        → 0.0-1.0 — below 0.70 triggers fallback

patient_id        → Set by receptionist agent, used by all other agents
patient_name      → Set alongside patient_id
patient_email     → Used by notification agent for email delivery

appointment_date  → Set by scheduling agent
appointment_slot  → Set by scheduling agent
confirmation_status → Set by classify_response node (confirmed/declined/unclear)
booking_done      → Prevents double-booking in one session

email_sent        → Prevents duplicate email sends
email_attempt     → Retry counter (max 3)

thread_id         → UUID — primary key for PostgreSQL checkpoint
tool_calls_made   → Loop guard (max 5 tool calls in RAG ReAct)
```

### 7.3 Supervisor Routing Cache

The supervisor routing decision (which agent to call) is cached in-memory for 10 minutes per normalized message pattern.

```
Normalization process:
  "Find patient John Smith for 12th March"
  → Strip proper nouns: "Find patient [N] for [D]"
  → Lowercase, collapse whitespace
  → Cache key = md5("route:receptionist:find patient [n] for [d]")[:16]

Cache TTL: 600 seconds
Cache max: 500 entries (evict oldest when full)

Result: Structurally identical messages skip the LLM routing call entirely.
"Find patient Priya Patel" and "Find patient Rahul Sharma" hit the same cache entry.
Saves ~200ms and ~200 tokens per cached routing hit.
```

---

## 8. Frontend Architecture

### 8.1 Application Structure

```
frontend/src/
├── app/
│   ├── (auth)/login/           ← Public route, JWT-gated redirect
│   ├── (dashboard)/
│   │   ├── layout.tsx          ← Sidebar + TopBar shell
│   │   ├── dashboard/          ← Role-aware main view (doctor/receptionist/admin)
│   │   ├── patients/           ← Patient list + detail pages
│   │   ├── rag/                ← Clinical query interface
│   │   ├── calendar/           ← Appointment calendar
│   │   ├── agent/              ← AI agent chat interface
│   │   └── admin/              ← Admin panel (pipeline, analytics, users, audit)
│   └── page.tsx                ← Frontpage with patient chatbot
├── components/
│   ├── layout/                 ← Sidebar, TopBar
│   └── ui/                     ← Button, Card, Modal, Input, Badge, Spinner
├── store/auth.ts               ← Zustand store (token, user, login/logout)
├── lib/api.ts                  ← All Axios API functions
└── types/index.ts              ← TypeScript interfaces for all API responses
```

### 8.2 State Management Pattern

```
Server state (API data):
  → TanStack Query (useQuery, useMutation)
  → Caches API responses, handles loading/error states
  → Auto-refetch on window focus or interval

Client state (auth):
  → Zustand store (useAuthStore)
  → Persisted to localStorage
  → token + user object

No Redux, no Context API for data — TanStack Query eliminates the need.
```

### 8.3 API Layer Pattern

All API calls go through a central Axios instance (`lib/api.ts`) with two interceptors:

```
Request interceptor:
  → Reads token from Zustand store
  → Attaches: Authorization: Bearer <token>

Response interceptor:
  → On 401: calls logout(), redirects to /login
  → Handles token expiry transparently
```

All API functions return the full Axios response. TanStack Query extracts `r.data` via `select`.

---

## 9. Security Architecture

### 9.1 Defense in Depth

| Layer | Mechanism | Threat Mitigated |
|---|---|---|
| Network | HTTPS (TLS) | Man-in-the-middle |
| Auth | bcrypt (cost=12) | Brute force password attack |
| Auth | JWT HMAC-SHA256 | Token forgery / tampering |
| Auth | Token expiry (8h) | Persistent session abuse |
| Authorization | RBAC middleware | Role escalation |
| Data | Doctor patient scoping | Cross-doctor data leak |
| Pipeline | Pipeline Lock Key | Unauthorized API cost |
| Input | Pydantic validation | Malformed request / injection |
| Audit | Audit log | Post-incident forensics |
| Timing | Constant-time compare | Timing attack on login |
| Enum | Username enumeration | Account discovery |

### 9.2 Sensitive Data Handling

- Passwords: bcrypt hash only — plain text never stored, logged, or returned
- JWT payload: contains user_id, email, role — no clinical data, no PII beyond email
- Patient PII: stored only in MongoDB, never in Redis cache keys (only hashed identifiers)
- ChromaDB: stores clinical text — production deployment should use Chroma authentication
- Audit log: records actor and action but not sensitive field values (e.g., logs "update_patient" not the updated data)

---

## 10. Integration Architecture

### 10.1 OpenAI / EURI Integration

The system supports two LLM providers transparently via the `openai_base_url` config field.

```
openai_base_url = None          → Real OpenAI (sk-... keys)
openai_base_url = "https://api.euron.one/api/v1/euri"  → EURI (EURI-... keys)
```

EURI uses the same API format as OpenAI. Zero code changes required to switch providers. This enables cost flexibility — EURI provides free credits for development.

All LLM calls go through `core/llm.py` (`make_chat_llm()`) which creates the appropriate client based on config. Both embedding and chat completion use the same configured provider.

### 10.2 Email (SMTP) Integration

Email delivery uses `aiosmtplib` — an async SMTP client. Configuration:

```
SMTP_HOST    = smtp.gmail.com
SMTP_PORT    = 587
SMTP_USERNAME = clinic@gmail.com
SMTP_PASSWORD = app-specific-password
SMTP_FROM_NAME = ClinicCare
```

Used in three places:
1. NotificationAgent (in LangGraph) — appointment confirmations and reminders
2. PDF export endpoint — sending patient history PDFs as email attachments
3. Scheduling agent — confirmation emails after booking

The scheduling agent retries email delivery up to 3 times before marking as failed.

### 10.3 OpenFDA Drug Interaction Integration

The drug interaction tool queries the FDA drug interaction database:

```
GET https://api.fda.gov/drug/...
```

Results are cached in Redis for 7 days (drug interaction data changes rarely). No API key required for basic access (OpenFDA is public). Optional `OPENFDA_API_KEY` for higher rate limits.

### 10.4 Cohere Reranker Integration

```python
cohere.AsyncClient(api_key).rerank(
    model="rerank-english-v3.0",
    query=doctor_query,
    documents=[chunk_text_1, ..., chunk_text_10],
    top_n=4
)
```

If `COHERE_API_KEY` is not set, the reranker returns the top 4 results in RRF order (graceful fallback).

---

## 11. Deployment Architecture

### 11.1 Current Deployment (Single Tenant)

```
Render (Backend)          Vercel (Frontend)
├── Python FastAPI         ├── Next.js 14
├── Gunicorn/Uvicorn       └── CDN edge delivery
└── Single clinic instance

MongoDB Atlas             ChromaDB Cloud
├── M0 free cluster        ├── Free tier
├── cliniccare database    └── clinic_visits collection
└── 6 collections

Redis Cloud               Supabase
├── Free tier              ├── Free tier PostgreSQL
└── RAG + session cache    └── LangGraph checkpoints
```

### 11.2 Planned Phase 4 Deployment (Multi-Tenant)

```
Clinic A: clinic-a.cliniccare.app  →  API (tenant_id: "clinic-a")
Clinic B: clinic-b.cliniccare.app  →  API (tenant_id: "clinic-b")
                    │
                    ▼
        Shared Backend (FastAPI)
        Tenant middleware extracts tenant from subdomain/header
                    │
          ┌─────────┴──────────┐
          ▼                    ▼
  MongoDB Atlas          ChromaDB
  cliniccare_a DB        tenant-scoped collections
  cliniccare_b DB        OR tenant_id metadata filter
```

**Tenant isolation strategy (planned):**
- Separate MongoDB databases per tenant (strongest isolation)
- Shared ChromaDB with `tenant_id` metadata filter (cost-effective)
- Tenant context injected at middleware level, passed through all layers
- Per-tenant Redis key namespacing

### 11.3 Environment Configuration

```
# Required
SECRET_KEY=<min 32 chars>
MONGODB_URL=mongodb+srv://...
OPENAI_API_KEY=sk-... (or EURI-...)
SUPABASE_DB_URL=postgresql://...
CHROMA_HOST=api.trychroma.com
CHROMA_API_KEY=...
CHROMA_TENANT=...
REDIS_URL=redis://...
SMTP_USERNAME=...
SMTP_PASSWORD=...
SMTP_FROM_EMAIL=...

# Optional
OPENAI_BASE_URL=https://api.euron.one/api/v1/euri  ← for EURI
COHERE_API_KEY=...                                   ← for reranker
PIPELINE_LOCK_KEY=...                                ← for demo lock
OPENFDA_API_KEY=...                                  ← for higher FDA rate limits
APP_ENV=production                                   ← enables TrustedHostMiddleware
```

---

## 12. Architecture Decision Records (ADRs)

### ADR-001: Two-Collection MongoDB Design
**Decision:** Separate `patients` and `visits` collections  
**Rationale:** Document size limit, query performance, embedding pipeline simplicity, analytics  
**Trade-off:** Two queries for full patient data (mitigated with asyncio.gather)

### ADR-002: Hybrid RAG (Vector + BM25) over Pure Vector
**Decision:** HybridRetriever with ChromaDB + MongoDB $text + RRF fusion  
**Rationale:** Vector search misses exact drug names; BM25 misses semantic matches; hybrid gets both  
**Trade-off:** More infrastructure (ChromaDB + MongoDB text index) vs single vector store

### ADR-003: Cohere Reranker API over Local Cross-Encoder
**Decision:** Cohere Rerank API  
**Rationale:** Zero RAM overhead, Render-compatible, no model download, quality equivalent  
**Trade-off:** API cost and latency vs local inference (200ms API vs 100ms local but 1-2GB RAM)

### ADR-004: LangGraph over Custom Agent Loop
**Decision:** LangGraph for multi-agent orchestration  
**Rationale:** Built-in state persistence, graph visualization, conditional edges, checkpointing  
**Trade-off:** Framework dependency vs custom solution

### ADR-005: PostgresSaver (Supabase) for Agent Checkpoints
**Decision:** Supabase PostgreSQL via LangGraph AsyncPostgresSaver  
**Rationale:** Official LangGraph checkpointer, production persistence, multi-turn conversation support  
**Trade-off:** Additional dependency vs MemorySaver (but MemorySaver loses state on restart)

### ADR-006: One Visit = One Chunk (No Sliding Window)
**Decision:** VisitChunker produces exactly one chunk per visit  
**Rationale:** Clinical visits are coherent semantic units; splitting destroys clinical signal  
**Trade-off:** Long notes truncated (only notes field, not clinical fields)

### ADR-007: JWT with Role Embedded (No DB Lookup per Request)
**Decision:** Role stored in JWT payload  
**Rationale:** Eliminates one MongoDB query (~50ms) per API call  
**Trade-off:** Role change doesn't propagate until token expiry (8h) — acceptable for clinic context

### ADR-008: Async Throughout (Motor, aioredis, aiosmtplib)
**Decision:** Use async drivers for all I/O  
**Rationale:** FastAPI is async; blocking drivers would nullify concurrency benefits  
**Trade-off:** Slightly more complex code than sync alternatives

---

## 13. Scalability Considerations

### Current Limits (Free Tier)
- MongoDB Atlas M0: 500 connections, 512MB storage, shared cluster
- Redis: 30MB cache, 30 connections
- ChromaDB: 1M vectors free tier
- Render: 512MB RAM, sleeps after 15 minutes inactivity

### Path to Scale
- MongoDB: Atlas M10+ ($57/month) — dedicated cluster, no connection limit, 10GB storage
- Redis: Upstash or Redis Cloud paid → unlimited connections, more memory
- ChromaDB: Paid tier → unlimited vectors, higher rate limits
- Render: Starter ($7/month) → always-on, no sleep, more RAM
- Backend: Horizontal scaling with multiple Uvicorn workers (stateless API, shared MongoDB)

### Bottlenecks Identified
1. **OpenAI API rate limits** — mitigated by Redis caching (1hr TTL), complexity routing
2. **MongoDB Atlas cold start** — mitigated by tenacity retry, optional keepalive ping job
3. **Synchronous embedding pipeline** — planned Celery migration in Phase 4 for background execution
4. **ChromaDB synchronous client** — wrapped in executor to prevent event loop blocking
