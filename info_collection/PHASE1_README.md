# ClinicCare — Phase 1: Foundation
## Complete Reference Document

> **Purpose of this file:** Self-contained reference to understand, run,
> and continue Phase 1 in a new session. If continuing with a new Claude
> account, paste this file and say *"Continue ClinicCare Phase 2 — RAG pipeline.
> Phase 1 is complete. Here is the reference document."*

---

## Project Summary

**ClinicCare** is an enterprise clinic management system with:
- Multi-doctor patient management
- AI receptionist and scheduling agents (LangGraph)
- Agentic RAG chatbot for clinical history (ChromaDB + OpenAI)
- Follow-up scheduling with WhatsApp/Email notifications
- Admin-controlled embedding pipeline

**Current status:** Phase 1 complete — data layer and API foundation.

---

## Architecture Overview

```
cliniccare/
├── backend/
│   ├── main.py                          ← FastAPI app entry point
│   ├── core/
│   │   └── config.py                    ← pydantic-settings config singleton
│   ├── models/
│   │   └── patient.py                   ← All Pydantic models (2 collections)
│   ├── db/
│   │   └── mongodb/
│   │       ├── connection.py            ← Motor async connection + pool
│   │       └── indexes.py               ← All MongoDB indexes
│   ├── services/
│   │   ├── patient/
│   │   │   └── patient_service.py       ← Patient CRUD + $addToSet reconciliation
│   │   └── auth/
│   │       └── auth_service.py          ← JWT + bcrypt authentication
│   ├── api/
│   │   ├── middleware/
│   │   │   └── auth_middleware.py       ← JWT verify + RBAC dependencies
│   │   └── routes/
│   │       └── patients.py              ← Patient API endpoints
│   └── agents/                          ← Phase 3 (LangGraph agents)
├── docs/
│   └── adr/
│       └── phase1_foundation.md         ← Architectural decisions
├── scripts/
│   └── seed_database.py                 ← Seeds MongoDB with synthetic data
├── clinic_synthetic_data.json           ← 43 patients, 156 visits
├── requirements.txt
└── .env.example
```

---

## MongoDB: Two-Collection Design

**Critical design decision made in Phase 1.**

### Collection 1: `patients`
Stores personal info and metadata only. NO visits embedded.

```json
{
  "_id": "PT92D3B32E",
  "personal": {
    "name": "Priya Sharma",
    "date_of_birth": "1970-09-10",
    "age": 54,
    "sex": "F",
    "blood_group": "B+",
    "phone": "+919812345601",
    "email": "priya.sharma@gmail.com",
    "address": "Koregaon Park, Pune",
    "emergency_contact": "+919876543210",
    "known_allergies": ["Penicillin", "Sulfa drugs"],
    "chronic_conditions": ["Type 2 Diabetes", "Hypertension"],
    "registered_date": "2024-11-20",
    "assigned_doctor_id": "doc_001"
  },
  "metadata": {
    "total_visits": 7,
    "last_visit_date": "2025-02-21",
    "last_visit_doctor_id": "doc_001",
    "pending_followup_date": null,
    "pending_followup_visit_id": null,
    "embedding_pending_count": 1
  },
  "created_at": "2024-11-20T09:00:00",
  "updated_at": "2025-02-21T09:00:00"
}
```

### Collection 2: `visits`
Every visit is its own document, linked to patient by `patient_id`.

```json
{
  "_id": "VSE774B5C3",
  "patient_id": "PT92D3B32E",
  "patient_name": "Priya Sharma",
  "doctor_id": "doc_001",
  "doctor_name": "Dr. Anika Sharma",
  "date": "2025-02-21",
  "weight_kg": 64.8,
  "bp": "134/88",
  "visit_type": "Follow-up",
  "chief_complaint": "Tingling in feet",
  "symptoms": "Tingling in feet — possible early neuropathy. FBS 198 mg/dL.",
  "diagnosis": "Type 2 Diabetes Mellitus — review",
  "diagnosis_code": "Type2Diabetes",
  "medications": [
    {"name": "Metformin", "dose": "500mg", "frequency": "BD", "duration": "30 days"}
  ],
  "notes": "Foot care counselled. HbA1c repeat in 3 months.",
  "new_allergies_discovered": [],
  "new_conditions_discovered": [],
  "followup_required": false,
  "followup_date": null,
  "medication_names": ["Metformin"],
  "embedding_status": "pending",
  "embedded_at": null,
  "chroma_chunk_id": null,
  "created_at": "2025-02-21T09:00:00"
}
```

### Why two collections?
| Problem | Single collection | Two collections |
|---|---|---|
| Patient list query | Loads ALL visits for ALL patients | Loads patient info only — fast |
| Embedding pipeline | Complex aggregation with $unwind | `db.visits.find({status: "pending"})` |
| Admin analytics | Aggregation pipeline across nested arrays | Direct query on visits collection |
| 16MB doc limit | Risk with high-visit patients | No risk — each visit is small |
| Visit-level updates | Positional operator $ on nested array | Simple `updateOne` on visit doc |

---

## $addToSet Reconciliation — How It Works

When a doctor saves a visit with new allergies or conditions, the service
runs a **multi-collection, multi-operation atomic transaction**:

```
BEGIN TRANSACTION (spans both collections)
  visits collection:
    INSERT new visit document

  patients collection:
    $addToSet personal.known_allergies (if new allergies found)
    $addToSet personal.chronic_conditions (if new conditions found)
    $inc metadata.total_visits
    $inc metadata.embedding_pending_count
    $set metadata.last_visit_date, pending_followup_date

COMMIT — all succeed, or all roll back
```

`$addToSet` is MongoDB's atomic "add if not present" operator. It's safe
for concurrent requests — no read-modify-write race condition.
Normalization (`.strip().title()`) in Pydantic validators ensures
"Penicillin" and "penicillin" are treated as identical by `$addToSet`.

---

## Authentication & RBAC

**JWT flow:**
1. `POST /api/auth/login` → returns JWT token
2. Client sends `Authorization: Bearer <token>` on every request
3. `get_current_user()` dependency decodes and verifies token
4. Role-specific dependencies (`require_doctor`, `require_admin`) check role

**Roles:**
- `doctor` — sees only their assigned patients
- `admin` — full access + embedding management
- `receptionist` — patient registration and search

**Doctor scoping** is enforced in service layer, not just middleware.
`patient_service.save_visit()` explicitly checks `assigned_doctor_id`.

---

## Indexes Created

### `patients` collection
| Index | Fields | Purpose |
|---|---|---|
| idx_patient_name | personal.name ASC | Name search |
| idx_doctor_patients | personal.assigned_doctor_id ASC | Doctor's list |
| idx_doctor_patients_by_date | doctor_id ASC + last_visit_date DESC | Sorted list |
| idx_patient_phone | personal.phone ASC UNIQUE | Phone lookup |
| idx_patient_email | personal.email ASC | Email lookup |
| idx_pending_followup | metadata.pending_followup_date ASC | Scheduling agent |

### `visits` collection
| Index | Fields | Purpose |
|---|---|---|
| idx_visit_patient | patient_id ASC | Patient's visit history |
| idx_visit_doctor | doctor_id ASC | Doctor's visits |
| idx_visit_patient_date | patient_id + date DESC | Timeline, sorted |
| idx_visit_doctor_patient_date | doctor_id + patient_id + date | RAG scoped queries |
| idx_embedding_status | embedding_status ASC | Admin batch count |
| idx_embedding_status_doctor | status + doctor_id | Per-doctor pending |
| idx_followup_date | followup_date ASC SPARSE | Scheduling agent |
| idx_medication_names | medication_names ASC | Drug interaction history |
| **idx_visits_text_bm25** | diagnosis(3) + medication_names(2) + chief_complaint(2) + symptoms(1) + notes(1) TEXT | **BM25 hybrid search** |

---

## API Endpoints

| Method | URL | Auth | Description |
|---|---|---|---|
| GET | `/health` | None | Health check / keep-alive |
| POST | `/api/auth/login` | None | Get JWT token |
| POST | `/api/patients/` | Doctor/Receptionist | Register patient |
| GET | `/api/patients/` | Doctor | List own patients (paginated) |
| GET | `/api/patients/search?q=` | Any staff | Search by name/phone |
| GET | `/api/patients/{id}` | Doctor/Admin | Patient info (no visits) |
| GET | `/api/patients/{id}/full` | Doctor/Admin | Patient + all visits |
| POST | `/api/patients/{id}/visit` | Doctor | Save visit + reconcile |

---

## Synthetic Data Summary

**File:** `clinic_synthetic_data.json`

- **43 patients**, **156 visits**, **2 doctors**, **10 diagnosis types**
- Date range: Nov 2024 – Mar 2025
- Doctor 1 (doc_001): Dr. Anika Sharma — 23 patients, 79 visits
- Doctor 2 (doc_002): Dr. Rohan Mehta — 20 patients, 77 visits

**Distribution:**
- 8 patients: 1 visit (new/one-time)
- 8 patients: 2 visits (one acute + one follow-up)
- 7 patients: 3 visits
- 10 patients: 4–5 visits (moderate chronic)
- 10 patients: 6–8 visits (complex chronic, multiple comorbidities)

**Diagnoses covered:**
URTI, Hypertension, Type 2 Diabetes, Migraine, GERD, Bronchitis,
Hypothyroidism, Routine Checkup, PCOS, Dyslipidemia

**Credentials after seeding:**
```
Doctor 1:  dr.anika.sharma@cliniccare.in  / Doctor@123
Doctor 2:  dr.rohan.mehta@cliniccare.in   / Doctor@123
Admin:     admin@cliniccare.in             / Admin@123
```

---

## Tech Stack — Phase 1

| Layer | Technology | Why |
|---|---|---|
| Framework | FastAPI 0.111 | Async, Pydantic, OpenAPI docs |
| ASGI server | Uvicorn | Production-grade async server |
| DB driver | Motor 3.4 | Async MongoDB (never blocks event loop) |
| Vector DB | ChromaDB 0.5 | Phase 2 — local, free |
| LLM | OpenAI gpt-4o-mini | Phase 2 — user has API key |
| Embeddings | text-embedding-3-small | Phase 2 |
| Agents | LangGraph 0.1.19 | Phase 3 |
| State persist | Supabase Postgres | Phase 3 — LangGraph checkpointer |
| Cache | Upstash Redis | Phase 2 — free tier |
| Auth | python-jose + passlib/bcrypt | JWT + secure hashing |
| Validation | Pydantic v2 | 5x faster than v1, Rust core |
| Config | pydantic-settings | Type-safe .env loading |
| Logging | structlog | JSON output, context binding |
| Retry | tenacity | Atlas cold-start handling |
| Queue | Celery + Redis | Phase 4 — background jobs |
| Email | aiosmtplib + Gmail | Phase 4 — notifications |

---

## How to Run Phase 1

### Step 1: Clone and install
```bash
cd cliniccare
pip install -r requirements.txt
```

### Step 2: Configure environment
```bash
cp .env.example .env
```
Edit `.env` and fill in:
```
MONGODB_URL=mongodb+srv://username:password@cluster.mongodb.net/
SECRET_KEY=<run: python -c "import secrets; print(secrets.token_hex(32))">
OPENAI_API_KEY=sk-...   (not needed for Phase 1 but set it now)
SMTP_USERNAME=yourclinic@gmail.com
SMTP_PASSWORD=<Gmail app password>
SUPABASE_DB_URL=postgresql://...
REDIS_URL=redis://...
```

### Step 3: Seed the database
```bash
python scripts/seed_database.py
```

### Step 4: Start the API
```bash
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

### Step 5: Verify
```
http://localhost:8000/health       → {"status": "healthy"}
http://localhost:8000/docs         → Swagger UI
```

### Step 6: Test login
```bash
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=dr.anika.sharma@cliniccare.in&password=Doctor@123"
```

---

## Known Issues & Mitigations

| Issue | Impact | Mitigation |
|---|---|---|
| Atlas M0 cold start (60min inactivity) | 3–5s connection delay | tenacity retry + UptimeRobot keep-alive |
| Transactions need replica set | Fails on local single-node MongoDB | Always develop against Atlas M0 |
| Pydantic date vs Motor datetime | Serialization mismatch | Use `str(date)` for storage |
| CORS in development | Browser blocks cross-origin | CORSMiddleware with localhost origins |
| bcrypt slow on Render free CPU | Login ~600ms | Acceptable; upgrade to argon2 later |
| Single text index per collection | Can't add fields later without rebuild | Plan all text fields upfront (done) |

---

## Phase 2 — What to Build Next

**Goal:** RAG pipeline — embeddings, ChromaDB, hybrid search, pre-visit brief.

### Files to create in Phase 2:
```
backend/rag/
├── chunking/
│   └── visit_chunker.py         ← Convert visit docs to chunk text + metadata
├── embedding/
│   └── openai_embedder.py       ← OpenAI text-embedding-3-small calls
└── retrieval/
    ├── chroma_client.py         ← ChromaDB connection + upsert + query
    ├── bm25_retriever.py        ← MongoDB text search wrapper
    ├── hybrid_retriever.py      ← RRF fusion of vector + BM25 results
    └── reranker.py              ← CrossEncoder reranking (sentence-transformers)

backend/rag/
└── rag_service.py               ← Orchestrates full pipeline

backend/workers/
└── embedding_worker.py          ← Celery task: batch embed pending visits

backend/api/routes/
├── rag.py                       ← POST /api/rag/query, GET /api/rag/previsit-brief/{id}
└── admin.py                     ← POST /api/admin/embed-batch, GET /api/admin/queue
```

### Phase 2 key concepts to implement:
1. **Chunking:** 1 visit = 1 chunk. Text = structured prose from visit fields.
   Metadata = patient_id, doctor_id, visit_date, medication_names, visit_id.

2. **Embedding:** OpenAI `text-embedding-3-small`, 1536 dimensions.
   Admin-gated batch: visits with `embedding_status: "pending"` → embed → upsert ChromaDB.

3. **Hybrid search:**
   - Vector: ChromaDB cosine similarity, filter by `doctor_id` in metadata
   - BM25: MongoDB `$text` search on `visits` collection
   - Fusion: Reciprocal Rank Fusion (RRF) — combine two ranked lists
   - `k_retrieve = 10` candidates → reranker → `k_final = 4` to LLM

4. **Reranker:** `cross-encoder/ms-marco-MiniLM-L-6-v2` via sentence-transformers.
   Takes query + each of 10 chunks, scores them as pairs. Top 4 sent to LLM.

5. **Pre-visit brief:** Auto-generated when doctor opens patient record.
   Cached in Redis for session duration. Surfaces: allergy flags, last 3 visits,
   current medications, pending follow-up reason.

6. **RAG evaluation (RAGAS):**
   Metrics: faithfulness, answer_relevancy, context_recall, context_precision.
   Test dataset: 20 question-answer pairs built from synthetic data.
   Target: faithfulness > 0.90 (critical for clinical use).

### Phase 2 LLM params:
```python
# For RAG synthesis — clinical, precise, no creativity
temperature = 0.1
top_p = 0.3
model = "gpt-4o-mini"

# top_p = 0.3 means: only consider words whose cumulative
# probability reaches 30%. Forces factual, exact responses.
# Prevents "an antibiotic" instead of "Azithromycin 500mg".
```

---

## Phase 3 Preview — LangGraph Agents

**Goal:** 4 specialized agents + supervisor orchestration.

### Agents:
1. **Receptionist agent** — new vs returning patient flow, registration
2. **RAG agent** — agentic ReAct loop with tool calling (Phase 2 RAG as tools)
3. **Scheduling agent** — LangGraph graph with dormant state, D-1 reminder,
   confirm/decline/unclear branching, Postgres checkpointer
4. **Notification agent** — email dispatch, retry logic, delivery status

### LangGraph scheduling agent graph:
```
visit_saved → schedule_followup → [wait_for_reminder_window: dormant in Postgres]
           → send_reminder → [wait_for_patient_response: interrupt node]
           → check_confirmation
               ├── confirmed → send_appointment_timing → update_calendar_db → END
               ├── declined  → fetch_new_slots → offer_new_slots → [wait again]
               └── unclear   → clarify_response → [wait again]
```

**Key LangGraph concepts:**
- `interrupt()` node — suspends graph, waits for external event (patient reply webhook)
- `PostgresSaver` checkpointer — persists graph state between dormant periods
- Conditional edges — route based on confirmation status
- `asyncio.gather` in action nodes — parallel tool calls

---

## Phase 4 Preview — Notifications & Integration

- Email templates with Jinja2 (follow-up reminders, appointment confirmations)
- Celery beat scheduler for D-1 reminders
- Google Calendar API integration for doctor slot booking
- Frontend connection — React app consuming FastAPI endpoints

---

## Phase 5 Preview — Polish & Deployment

- Docker + Docker Compose (all services)
- Render deployment (FastAPI backend, free tier)
- Vercel deployment (React frontend, free tier)
- RAGAS evaluation suite with results documented
- Architectural Decision Records (ADR) complete for all phases
- Demo recording script

---

## Interview Reference — Concepts Used in Phase 1

| Concept | Where used | What to say |
|---|---|---|
| Async/await | Motor, FastAPI routes | "Non-blocking I/O — MongoDB queries don't freeze the event loop" |
| Connection pooling | Motor client maxPoolSize | "Reuse N open connections — creating one per request would hit Atlas's limit" |
| Atomic transactions | save_visit() | "Multi-collection, multi-op — either all commit or all roll back" |
| $addToSet | Allergy/condition reconciliation | "Atomic idempotent array update — no race condition, no duplicates" |
| Two-collection design | patients + visits | "Separation of concerns — list queries don't load visit data" |
| asyncio.gather | get_patient_with_visits() | "Parallel queries — same wall-clock time as single query" |
| RBAC | auth_middleware.py | "Role in JWT payload — no DB lookup per request" |
| Dependency injection | FastAPI Depends() | "Testable — override in test suite without touching real DB" |
| Pydantic validation | All models | "Type safety + normalization at boundary — wrong data fails at input, not at 2 AM" |
| BM25 text index | visits collection | "Keyword half of hybrid search — exact drug name matching" |
| Singleton + lru_cache | get_settings() | "Read .env once, validate once, reuse everywhere" |
| Retry + backoff | connect_to_mongodb() | "Atlas M0 cold start — fail gracefully, not immediately" |
