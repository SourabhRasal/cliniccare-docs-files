# ClinicCare V2 — Architecture

---

## System Overview

```
Browser (Next.js 14)
        │
        │ HTTPS / JSON
        ▼
FastAPI Backend  (port 8000)
        │
   ┌────┴──────────────────────────────────────┐
   │               │              │            │
   ▼               ▼              ▼            ▼
Patient API    RAG Engine    Agent System   Admin API
(CRUD)         (Pipeline)    (LangGraph)    (Pipeline +
                                            Analytics +
                                            Audit)
   │               │              │
   ▼               ▼              ▼
MongoDB         ChromaDB       Supabase
Atlas           (Vectors)    (LG State /
(patients,      + Redis        Postgres)
 visits,        (Cache)
 appointments,
 audit_logs)
```

---

## Component Breakdown

### 1. FastAPI Backend
- Single async app (`backend/main.py`)
- JWT middleware decodes token on every request, attaches `TokenData` (user_id, role) to request state
- Role guards are FastAPI dependencies: `require_doctor_or_admin`, `require_admin`, `require_receptionist_or_doctor_or_admin`, etc.
- Lifespan handler initialises all service connections (MongoDB, Redis, ChromaDB, Supabase) on startup

### 2. MongoDB — Two Collections
```
patients                          visits
────────────────────              ──────────────────────
_id (uuid)                        _id (uuid)
personal.name                     patient_id → patients._id
personal.dob                      doctor_id  → users._id
personal.assigned_doctor_id       visit_date
personal.known_allergies          bp, weight_kg
personal.chronic_conditions       chief_complaint
metadata.total_visits             diagnosis
metadata.last_visit_date          medications []
metadata.pending_followup_date    followup_date
metadata.embedding_pending_count  embedding_status (pending/embedded/failed)
                                  chroma_chunk_id
```
**Why separate?** Patient list queries never need visit data. Embedding pipeline queries only visits. Avoids MongoDB's 16MB document limit for high-visit patients.

### 3. RAG Pipeline

**Ingestion (write path):**
```
visits (embedding_status: pending)
  → VisitChunker       builds structured text: patient name + date + vitals + diagnosis + meds
  → OpenAIEmbedder     text-embedding-3-small → 1536-dim vector
  → ChromaDB upsert    stores vector + metadata (patient_id, doctor_id, visit_date, diagnosis)
  → MongoDB update     embedding_status = "embedded", chroma_chunk_id saved
```

**Retrieval (read path):**
```
Query + optional patient_id
  → Redis cache check  SHA256(query + patient_id) → 1hr TTL
  → Cache miss:
      ├── ChromaDB vector search   top-10 by cosine similarity
      └── BM25 keyword search      top-10 by term frequency
  → RRF fusion         score = Σ 1/(60 + rank_i)  — merges both lists
  → CrossEncoder       BERT reranker, precision pass over top-5
  → GPT-4o-mini        synthesises answer with inline citations
  → Redis set          cache result
```

### 4. LangGraph Multi-Agent System

**Graph structure:**
```
Supervisor (routes based on intent + role)
    │
    ├── ReceptionistAgent  patient lookup / registration
    ├── RAGAgent           clinical history queries (ReAct, max 5 tool calls)
    ├── SchedulingAgent    appointment booking, conflict resolution
    ├── CalendarAgent      slot availability checks (also called by SchedulingAgent)
    └── NotificationAgent  email composition + SMTP delivery
```

**State flow:**
- Every message goes through `AgentState` TypedDict (shared across all nodes)
- Supervisor reads `staff_role` to restrict routing — doctors can only reach RAGAgent + CalendarAgent
- Thread-based memory via `thread_id` (UUID per conversation)
- `PostgresSaver` (Supabase) checkpoints state after every node — survives server restarts
- Falls back to `MemorySaver` if Supabase is unavailable

### 5. Frontend Architecture

```
Next.js 14 App Router
├── (auth)/login/            public route — JWT-free
└── (dashboard)/             protected — layout checks auth
    ├── dashboard/            KPI cards (TanStack Query)
    ├── patients/             list + detail + visits (CRUD)
    ├── rag/                  clinical RAG chatbot
    ├── agent/                receptionist agent chat
    ├── calendar/             month-view appointments
    └── admin/                pipeline + analytics + audit
```

- **Zustand** — auth store, persisted in `sessionStorage` (tab-isolated)
- **TanStack Query** — server state, auto-refetch, cache
- **Axios** — single client in `lib/api.ts`, attaches Bearer token on every request
- **React Hook Form + Zod** — form validation with type-safe schemas

---

## Data Flow — Patient Visit

```
Doctor opens patient detail
  → GET /api/patients/{id}          MongoDB: patients collection
  → GET /api/patients/{id}/visits   MongoDB: visits collection

Doctor saves new visit
  → POST /api/patients/{id}/visit
      ├── Insert visit (embedding_status: pending)
      ├── Increment patients.metadata.total_visits
      ├── Update patients.metadata.last_visit_date
      └── Set patients.metadata.pending_followup_date (if followup_date provided)

Admin triggers embedding
  → POST /api/admin/embed-batch
      ├── Fetch all visits where embedding_status = "pending"
      ├── Chunk + embed via OpenAI
      ├── Upsert into ChromaDB
      └── Mark embedding_status = "embedded" in MongoDB
```

---

## Auth Flow

```
POST /api/auth/login
  → bcrypt.verify(password, stored_hash)
  → JWT signed: {user_id, role, name, exp}
  → Stored in sessionStorage (tab-scoped)

Every subsequent request:
  → Authorization: Bearer <token>
  → auth_middleware.py decodes JWT → TokenData
  → Route dependency (require_*) checks role → 403 if unauthorized
```

---

## Calendar — Two Event Sources

```
GET /api/appointments/
  ├── Source 1: appointments collection
  │     type: "appointment"
  │     fields: patient_name, doctor_name, appointment_date, slot, status
  │
  └── Source 2: patients.metadata.pending_followup_date
        type: "followup"
        fields: patient_name, doctor_name, followup_date
```

Both merged and returned as one list to the frontend calendar.
