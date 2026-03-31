# Backend Architecture — ClinicCare V2

## Overview

The backend is a Python FastAPI application. It is not just a simple API server. It is a layered system where each layer has a single responsibility and does not bleed into another layer's job.

The layers from outermost to innermost:

```
Request → Middleware → Routes → Services → Database
                                         → External (OpenAI, ChromaDB, Redis)
                            ↓
                        Agents (LangGraph) → Tools → Services → Database
```

Every request travels through this chain. This document explains each layer in full detail.

---

## Layer 0 — Application Entry Point (`main.py`)

This is where the FastAPI application is created and where everything is initialized.

### What happens at startup (Lifespan)

FastAPI has a `lifespan` function — code that runs once when the server starts and once when it stops. It is not a route. It is a setup/teardown sequence.

The startup sequence in order:

**Step 1 — MongoDB (required, fatal if fails)**
MongoDB is the primary database. If it cannot connect, the server refuses to start. There is no point serving requests if there is no database. Uses a retry mechanism — tries 3 times with exponential backoff. This handles MongoDB Atlas cold starts (Atlas free tier pauses after 60 minutes of inactivity, first reconnect takes 3-5 seconds).

**Step 2 — ChromaDB (non-fatal)**
ChromaDB is the vector store for RAG. If it fails to initialize, the server still starts. Only RAG queries will fail, not the entire system. This is called graceful degradation.

**Step 3 — Redis (non-fatal)**
Redis is for caching. If unreachable or if the URL in `.env` is still a placeholder, it is skipped. The code checks for placeholder values like `"redis://..."` or `"change-me"` before even trying to connect. Without Redis, the system works — just without caching.

**Step 4 — LangGraph Agent Graph (non-fatal)**
The full multi-agent graph (Receptionist, RAG, Scheduling, Notification, Calendar) is built once at startup and stored in `app.state.agent_graph`. If Supabase URL is a placeholder or unreachable, `agent_graph` is set to `None` and `/api/agents/*` endpoints return 503. Other endpoints still work.

**Step 5 — Patient Booking Graph (non-fatal)**
A separate, simpler LangGraph graph for the public-facing patient chatbot on the frontpage. Uses MemorySaver (in-RAM) since frontpage sessions don't need persistence across restarts.

**Why build graphs at startup and not per-request?**
Building a LangGraph graph requires connecting to the database, setting up tools, compiling the graph, and connecting to PostgreSQL for checkpointing. This takes ~1-2 seconds. Doing that on every request would be catastrophic for latency. Building once, reusing forever is the correct pattern.

### Request ID Middleware

Every request gets a random 8-character ID attached to it. This ID is injected into all log entries that happen during that request and is returned in the response header as `X-Request-ID`.

Why: If an error happens, you can grep logs for `request_id=abc12345` and see every single operation that happened during that specific request, in order.

### CORS Middleware

Cross-Origin Resource Sharing — the browser's security mechanism that blocks frontend JavaScript from calling a different domain's API unless the API explicitly allows it. The allowed origins come from `CORS_ORIGINS` in `.env`. In development: `http://localhost:3000`.

### Exception Handlers

`ValueError` → HTTP 400 (Bad Request)
`PermissionError` → HTTP 403 (Forbidden)

These are raised by service-layer code. Instead of catching them in every route, they are caught globally once here and converted to proper HTTP responses.

---

## Layer 1 — Configuration (`core/config.py`)

All configuration lives in a single Pydantic `Settings` class. Pydantic reads values from environment variables and the `.env` file, validates types, and raises clear errors if required values are missing.

**Why Pydantic for config?**
- Type safety: if `APP_PORT` is set to `"abc"`, it fails at startup with a clear error instead of crashing later with a cryptic `int()` error
- Validation: `secret_key` must be at least 32 characters. If not, startup fails with a clear message
- Single source of truth: every part of the codebase calls `get_settings()` and gets the same validated object

**The `@lru_cache` on `get_settings()`:**
`lru_cache(maxsize=1)` means the function is called only once — the first time. Every subsequent call returns the cached object. This matters because `get_settings()` is called on every request (from middleware, from routes, from services). Without caching, it would re-read and re-parse `.env` on every single call.

---

## Layer 2 — Database Connection (`db/mongodb/connection.py`)

### Motor (Async MongoDB Driver)

FastAPI is an async framework. MongoDB queries on Atlas take 50–200ms over the network. If you use the synchronous `pymongo` driver, the thread is blocked for those 200ms — no other requests can be processed.

Motor is the async version. When a query is running, FastAPI suspends the coroutine and handles other requests. When MongoDB responds, the coroutine resumes. This is why the same server can handle many concurrent users efficiently.

### Connection Pooling

Opening a new MongoDB connection involves a TCP handshake, SSL/TLS negotiation, and authentication — roughly 100ms per connection. Doing this on every request would be extremely slow.

A connection pool keeps connections open and ready. When a request needs MongoDB, it borrows a connection from the pool, uses it, and returns it. The pool is configured with:
- `maxPoolSize=10` — at most 10 simultaneous MongoDB operations
- `minPoolSize=2` — always keep 2 connections warm so cold requests don't wait

### Singleton Pattern

The connection is stored in a module-level `_client` variable. The same `AsyncIOMotorClient` instance is reused for every request in the entire application lifetime. This is intentional. Creating a new client per request would open a new pool each time, quickly exhausting MongoDB Atlas's connection limit (500 on the free tier).

### `get_db()` as a FastAPI Dependency

Routes don't call `get_database()` directly. They declare `db: AsyncIOMotorDatabase = Depends(get_db)` as a parameter. FastAPI calls `get_db()` automatically and injects the result. This pattern enables testing — in tests, you override `get_db` to return a test database without touching any route code.

---

## Layer 3 — Database Indexes (`db/mongodb/indexes.py`)

Indexes are created at startup, once, and MongoDB skips them if they already exist (idempotent).

### Why Indexes Matter

Without an index, MongoDB reads every document to find a match (collection scan). With 10,000 patients, a scan takes 2–3 seconds. With an index, it takes under 5ms.

### Index Types Used

**Single Field Index:**
`personal.name` — used when a receptionist types a name in the search bar.

**Compound Index:**
`assigned_doctor_id + last_visit_date (descending)` — used when a doctor loads their patient list sorted by most recent visit. A compound index covers both the filter and the sort in one index lookup.

**Rule for compound indexes:** put equality filter fields first, range/sort fields last. This is because MongoDB uses the index left-to-right — an index on (A, B) can satisfy a query filtering on A alone, or A and B together, but not B alone.

**Text Index (BM25 — Keyword Search):**
The `visits` collection has a text index across `diagnosis`, `medication_names`, `chief_complaint`, `symptoms`, and `notes`. This enables MongoDB's `$text` search — a BM25 keyword search used as the keyword half of the hybrid RAG retrieval pipeline.

Weights are assigned: `diagnosis:3`, `medication_names:2`, `symptoms:1`. A match in `diagnosis` scores 3x higher than a match in `symptoms` because a diagnosis is a more authoritative clinical term than a descriptive symptom.

**Only one text index is allowed per collection.** All text-searchable fields must be declared upfront.

**Unique Index:**
`users.email` — enforced at the database level. Even if application code has a bug that lets a duplicate email through, the database will reject it.

**Sparse Index:**
`pending_followup_date` and `followup_date` are sparse — they only index documents where the field exists. Most visits don't have a follow-up date. A regular index would store a null entry for every such document, wasting space. A sparse index skips nulls entirely.

---

## Layer 4 — Authentication (`services/auth/auth_service.py`)

### Password Storage with bcrypt

Passwords are never stored in plain text. They are hashed using `bcrypt` before being stored in MongoDB.

bcrypt is a one-way hashing algorithm. You cannot reverse a bcrypt hash to get the original password. To verify a login, you hash the submitted password with the same algorithm and compare the hashes.

bcrypt is intentionally slow — designed to take ~300ms per hash. This makes brute-force attacks impractical. An attacker trying millions of passwords at 300ms each would need decades.

The salt (random data mixed into the hash to prevent rainbow table attacks) is automatically embedded in the bcrypt hash string itself. No separate salt storage is needed.

### JWT — JSON Web Token

After a successful login, the server creates a JWT and returns it to the client. The client stores it and sends it with every subsequent request in the `Authorization: Bearer <token>` header.

A JWT has three parts separated by dots: `Header.Payload.Signature`.

The payload contains:
```json
{
  "sub": "doc_001",
  "email": "dr@clinic.in",
  "role": "doctor",
  "exp": 1234567890,
  "iat": 1234567800
}
```

The signature is `HMAC-SHA256(Header + "." + Payload, SECRET_KEY)`. If anyone modifies the payload, the signature check fails. The server knows the token was tampered with.

**Important:** JWT payload is base64-encoded, NOT encrypted. Anyone can decode and read it. Never put passwords or sensitive clinical data in a JWT.

**Why role is stored in the token:**
Alternative: look up the user's role in MongoDB on every request. That's 50ms × every API call. Storing role in the JWT means zero DB calls for authorization — just cryptographic verification. Trade-off: if an admin changes someone's role, the old token still carries the old role until it expires (8 hours in this app). Acceptable for a clinic context where role changes are rare.

### Timing Attack Prevention

The login function uses two techniques to prevent attackers from learning information from response timing:

1. Same error message whether email doesn't exist OR password is wrong. This prevents "email enumeration" — an attacker can't tell which emails are registered by trying different ones and seeing different messages.

2. Even when the email doesn't exist, the code still runs `verify_password()` on a dummy hash. This prevents timing attacks — if the code returned immediately when email was not found, it would respond faster than when the email exists (where bcrypt takes 300ms). The time difference would leak whether the email is registered.

---

## Layer 5 — Auth Middleware (`api/middleware/auth_middleware.py`)

This layer sits between the HTTP request and the route handler. It extracts the JWT from the `Authorization` header, verifies it, and returns a `TokenData` object containing `user_id`, `email`, and `role`.

### How FastAPI Dependencies Work

Routes don't call the middleware manually. They declare it as a parameter:

```python
async def get_patients(current_user: TokenData = Depends(require_doctor)):
```

FastAPI sees `Depends(require_doctor)` and calls `require_doctor()` before calling the route handler. If `require_doctor()` raises an `HTTPException`, the route never runs. The 403 is returned immediately.

### Role-Based Access Control (RBAC)

Different dependency functions enforce different role requirements:

| Dependency | Who can access |
|---|---|
| `require_doctor` | Doctor only |
| `require_admin` | Admin only |
| `require_receptionist` | Receptionist only |
| `require_any_staff` | Doctor, Admin, or Receptionist |
| `require_doctor_or_admin` | Doctor or Admin |
| `require_receptionist_or_doctor` | Receptionist or Doctor |

Each route uses exactly one of these. The authorization logic is separated from the business logic completely. Route handlers never check `if user.role == "doctor"` — that is the middleware's job.

---

## Layer 6 — Routes (`api/routes/`)

Routes are thin. Their job is:
1. Accept and validate the HTTP request
2. Call the service layer
3. Return the HTTP response

Routes do not contain business logic. They do not query MongoDB directly (except for admin routes with simple aggregations). They call a service or a RAG service which does the real work.

### Route Files

| File | Endpoints | Who can use |
|---|---|---|
| `auth.py` | `POST /auth/login` | Anyone (public) |
| `patients.py` | `GET/POST /patients`, `GET /patients/{id}`, `POST /patients/{id}/visit` | Doctor, Admin |
| `rag.py` | `POST /rag/query`, `GET /rag/previsit-brief/{id}`, `POST /rag/chat` | Doctor, Admin |
| `admin.py` | `POST /admin/embed-batch`, `GET /admin/queue`, `GET /admin/analytics`, etc. | Admin only |
| `agents.py` | `POST /agents/chat`, `GET /agents/thread/{id}` | Receptionist, Doctor |
| `appointments.py` | `GET/PATCH/DELETE /appointments/` | Any staff |
| `pdf.py` | `GET /pdf/patient/{id}`, `GET /pdf/visit/{id}` | Doctor |
| `patient_chat.py` | `POST /patient/chat` | Public (no auth) |

### Request Validation with Pydantic

Routes accept Pydantic models as request bodies. FastAPI validates the incoming JSON against the model before the route handler even runs. If a required field is missing or the wrong type, FastAPI returns a 422 Unprocessable Entity automatically, with a detailed error message showing exactly which field failed and why.

---

## Layer 7 — Services (`services/`)

Services contain the actual business logic. They know about the database structure but not about HTTP. They raise Python exceptions (`ValueError`, `PermissionError`) — not HTTP exceptions. The route or exception handler converts these to HTTP responses.

### PatientService — The Two-Collection Design

MongoDB has two collections for patient data:

**`patients` collection** — personal information and metadata
```json
{
  "_id": "PT92D3B32E",
  "personal": {
    "name": "Arjun Mehta",
    "assigned_doctor_id": "doc_001",
    "known_allergies": ["Penicillin"],
    "chronic_conditions": ["Hypertension"]
  },
  "metadata": {
    "total_visits": 5,
    "last_visit_date": "2025-11-08",
    "embedding_pending_count": 1
  }
}
```

**`visits` collection** — individual visit records linked by `patient_id`
```json
{
  "_id": "VS4A2F1B3C",
  "patient_id": "PT92D3B32E",
  "doctor_id": "doc_001",
  "visit_date": "2025-11-08",
  "diagnosis": "Hypertensive crisis",
  "symptoms": "Severe headache, blurred vision",
  "medications": [{"name": "Amlodipine", "dosage": "5mg"}],
  "medication_names": ["Amlodipine"],
  "embedding_status": "pending"
}
```

Why two collections instead of embedding visits inside the patient document? MongoDB documents have a 16MB limit. A patient with 200 visits could approach this. More importantly, embedding visits made the text index on visits impossible to tune separately. Separate collections give each its own indexes.

### The MongoDB Transaction on `save_visit()`

Saving a visit requires changes to two collections simultaneously:
- Insert a new document into `visits`
- Update `patients` with new allergies, conditions, metadata counters

Without a transaction, a server crash between these two operations would leave the data in an inconsistent state — a visit exists in `visits` but the patient's `total_visits` counter was never incremented.

MongoDB multi-document, multi-collection transactions (available on Atlas replica sets) solve this:

```
BEGIN TRANSACTION
  Operation 1: INSERT into visits collection
  Operation 2: $addToSet known_allergies on patients collection
  Operation 3: $addToSet chronic_conditions on patients collection
  Operation 4: $inc total_visits + embedding_pending_count
  Operation 5: $set last_visit_date, pending_followup_date
END TRANSACTION (commit all 5 at once)

If anything fails → rollback all 5 operations atomically
```

**`$addToSet` instead of array append:**
Naive approach: read the allergies array, append the new allergy, write back. Problem: if two concurrent requests both read the old array and both write back, one overwrites the other. `$addToSet` is a single atomic MongoDB operation — no read needed. MongoDB locks the document for the operation duration, serializing concurrent calls automatically. It also deduplicates — running it twice with the same allergy will not create a duplicate.

---

## Layer 8 — RAG Service (`rag/rag_service.py`)

The RAG (Retrieval-Augmented Generation) service orchestrates clinical queries. It has two pipelines.

### Pipeline 1: Ingestion (Admin-triggered)

This runs when the admin clicks "Run Pipeline" in the admin panel. It processes all visits with `embedding_status = "pending"`.

```
MongoDB (pending visits)
  → VisitChunker (convert visit to text + metadata)
  → OpenAIEmbedder (batch call to text-embedding-3-small)
  → ChromaDB (store vectors)
  → MongoDB (mark as "embedded")
```

The chunker converts a structured visit document into a single text string optimized for embedding. The embedder sends all texts in one batched OpenAI call (cheaper and faster than one call per visit). ChromaDB upsert is idempotent — running it twice for the same visit_id overwrites without error.

### Pipeline 2: Retrieval + Synthesis (Doctor query)

When a doctor asks a clinical question:

```
Doctor query
  → Redis cache check (return immediately if hit)
  → Complexity classifier (simple or complex query?)
  → HybridRetriever
      ├── ChromaDB vector search (semantic similarity)
      └── MongoDB $text search (BM25 keyword match)
      → RRF fusion (merge and re-rank both result sets)
  → CrossEncoderReranker (Cohere API, top 10 → top 4)  [complex only]
  → GPT-4o-mini synthesis (clinical answer from top chunks)
  → Redis cache store (TTL 1 hour)
  → Return answer + sources to doctor
```

**Complexity classifier:** A simple query ("what was the last medication?") uses the top 4 results from retrieval without reranking and gets a 300-token answer. A complex query ("describe this patient's hypertension progression over 2 years") uses full reranking and 600 tokens. This saves API cost on simple questions.

**Hybrid retrieval:** Vector search (ChromaDB) finds semantically similar records — "hypertensive crisis" and "high blood pressure" match even though the words are different. BM25 keyword search (MongoDB text index) finds exact term matches — "Amlodipine" will always match "Amlodipine" regardless of semantic distance. RRF (Reciprocal Rank Fusion) merges both ranked lists into a single list, giving credit to documents that appear in both.

**Temperature 0.1 and top_p 0.3 for synthesis:** Clinical answers must be consistent and factual. High temperature introduces randomness and creativity — exactly what you do not want in a clinical context. 0.1 temperature means the model almost always picks the most likely next word, minimizing hallucination risk.

---

## Layer 9 — Agent System (`agents/`)

The agent system handles multi-turn conversations — workflows that require multiple back-and-forth exchanges and multiple steps to complete.

### The Supervisor

Every message that arrives at `POST /agents/chat` goes to the supervisor first. The supervisor is an LLM call with a structured prompt that classifies the message into one of:

```
RECEPTIONIST  → patient search, registration
RAG_AGENT     → clinical history, medications, diagnoses
SCHEDULING    → book or change appointments
NOTIFICATION  → send emails to patients
CALENDAR      → view existing schedule
UNKNOWN       → fallback (cannot understand the request)
```

The supervisor outputs JSON: `{"agent": "SCHEDULING", "confidence": 0.92}`. If confidence is below 0.70, the system goes to `fallback` instead of guessing.

**Routing cache:** The supervisor caches its routing decisions for 10 minutes. Proper nouns (patient names, doctor names) and dates are stripped from the message before hashing, so structurally identical messages share the same cache entry. "Find patient John Smith" and "Find patient Priya Patel" hash to the same cache key because names are stripped to `[N]`. This saves LLM calls for repeated routing decisions.

### The Graph Structure

LangGraph builds the agent system as a directed graph. Nodes are async Python functions. Edges define which node can transition to which.

The main graph flow:

```
START → supervisor → [route_to_agent] → one of 5 agents
                                              ↓
                                            END
```

Within the Scheduling agent alone, there are 8 nodes:
```
extract_appointment_details
  → check_slot_availability
    → confirm_booking
      → send_reminder
        → wait_for_confirmation
          → classify_response
            ├── send_confirmation_email → END
            ├── offer_alternatives → classify_response (loop back)
            ├── ask_clarification → classify_response (loop back)
            └── notify_doctor_of_decline → END
```

This is a real workflow — not just a chatbot response. The agent waits for the user to confirm, handles rejections, handles unclear responses, and loops until resolution.

### Shared State Across Agents

All agents share one `AgentState` TypedDict. When the receptionist agent identifies a patient and sets `patient_id = "PT92D3B32E"`, the scheduling agent can read that value without any additional lookup or hand-off code.

After every node, LangGraph serializes the entire `AgentState` to PostgreSQL (Supabase). When the next user message arrives, LangGraph loads the state from the same `thread_id` and the conversation continues exactly where it left off.

### Tools

Agents use tools to interact with the real world:

**Patient tools** (used by ReceptionistAgent):
- `find_patient` — searches MongoDB by name or phone
- `register_patient` — creates a new patient document
- `get_patient_details` — fetches full patient record

**RAG tools** (used by RAGAgent):
- `query_patient_history` — runs the full RAG retrieval pipeline
- `get_previsit_brief` — generates the structured pre-visit summary
- `get_drug_interactions` — checks OpenFDA for known drug interactions

Tools are plain async Python functions wrapped with `@tool` decorator. The LLM decides which tool to call based on the conversation context. After the tool runs, its result is added to the message history and the agent decides the next step (ReAct pattern — Reason and Act in a loop, up to 5 iterations maximum).

---

## How a Request Flows End-to-End

### Example: Doctor asks a RAG query

```
1. Doctor sends: POST /api/rag/query
   Body: { "query": "What medications has this patient been on?", "patient_id": "PT92D3B32E" }

2. FastAPI runs add_request_id middleware
   → request_id = "a3f92bc1" attached to all logs

3. FastAPI calls require_doctor dependency
   → Extracts Bearer token from Authorization header
   → Calls AuthService.decode_token() — ~1ms crypto verification
   → Returns TokenData { user_id: "doc_001", role: "doctor" }

4. FastAPI calls the route handler (rag.py)
   → Injects: db (MongoDB), redis (cache), current_user (TokenData)

5. Route creates RAGService(db, redis) and calls .query()

6. RAGService checks Redis cache
   → cache_key = sha256("What medications...?" + "PT92D3B32E")
   → Cache miss (first time this query runs today)

7. Complexity classifier: "simple" query

8. HybridRetriever runs in parallel:
   → ChromaDB: vector search, returns top 10 semantically similar visits
   → MongoDB $text: BM25 keyword search, returns top 10 keyword-matching visits
   → RRF fusion: merges both lists into final ranked top 10

9. Simple path: skip reranker, take top 4

10. GPT-4o-mini synthesis
    → temperature=0.1, max_tokens=300
    → "Patient has been on Amlodipine 5mg since March 2024..."

11. Store result in Redis with 1hr TTL

12. Return to route handler

13. Route returns HTTP 200:
    {
      "answer": "Patient has been on Amlodipine 5mg since March 2024...",
      "sources": [{"visit_id": "VS001", "visit_date": "2024-03-12", ...}],
      "cached": false,
      "retrieval_count": 10
    }

Total time: ~1.5–2.5 seconds (mostly OpenAI synthesis)
Same query again within 1 hour: ~5ms (Redis cache hit)
```

### Example: Receptionist books an appointment

```
1. Receptionist sends: POST /api/agents/chat
   Body: { "message": "Book Arjun Mehta with Dr. Sharma on Thursday at 11am", "thread_id": "a3f1-92bc" }

2. Middleware validates JWT → role = "receptionist" ✓

3. Route loads agent_graph from app.state.agent_graph

4. LangGraph loads checkpoint for thread_id "a3f1-92bc"
   → Loads prior state from PostgreSQL (Supabase)
   → patient_id already set from previous turn

5. Supervisor node runs
   → LLM classifies: SCHEDULING, confidence=0.91
   → Cache check: similar message seen before → instant routing

6. Graph routes to extract_appointment_details node
   → Parses: doctor=Dr. Sharma, date=Thursday, time=11am

7. check_slot_availability node
   → Queries appointments collection → slot is free

8. confirm_booking node
   → Creates appointment document in MongoDB

9. send_reminder node
   → Builds reminder message: "Thursday 3 April at 11:00 AM with Dr. Sharma. Confirm? (yes/no)"

10. LangGraph saves checkpoint to PostgreSQL
    → All state (patient_id, appointment_date, slot, reminder_sent=True) saved

11. API returns to receptionist:
    "Appointment for Arjun Mehta confirmed for Thursday at 11am with Dr. Sharma. Please confirm (yes/no)."

12. Receptionist replies: "yes"

13. New request arrives, thread_id same
    → LangGraph loads checkpoint → remembers full context
    → classify_response node: "confirmed"
    → send_confirmation_email node → SMTP email sent
    → END

Total across 2 messages: ~2-4 seconds each
State persisted between messages: appointment details, patient context, all prior messages
```

---

## Logging

Every significant operation logs a structured event using `structlog`. Log entries are JSON objects, not plain strings.

Example:
```json
{
  "event": "rag_cache_hit",
  "request_id": "a3f92bc1",
  "path": "/api/rag/query",
  "method": "POST",
  "query_preview": "What medications has th...",
  "timestamp": "2026-03-31T19:07:22Z"
}
```

Structured logs can be queried and filtered. If you need all requests that hit the RAG cache, you filter `event = "rag_cache_hit"`. With plain text logs, you'd need regex.

The `request_id` binds all logs from a single HTTP request together, letting you trace the entire lifecycle of one request through multiple service layers.

---

## Graceful Degradation Summary

The backend is designed to stay alive even when non-core services fail:

| Service Fails | Impact | What Still Works |
|---|---|---|
| Redis down | No caching | Everything — just slower and costlier |
| ChromaDB down | No RAG | Auth, patient CRUD, appointments |
| Supabase down | No agent state persistence | Everything — agents use MemorySaver fallback |
| Agents graph fails to build | No agent chat | Auth, patient CRUD, RAG, appointments |
| OpenAI rate limit | RAG fails | Auth, patient CRUD, appointments, agent routing |

Only MongoDB is truly required. Everything else degrades gracefully with appropriate warnings in the logs.

---

## Collections Summary

| Collection | Purpose | Key Fields |
|---|---|---|
| `patients` | Personal info + metadata | `personal.name`, `personal.assigned_doctor_id`, `metadata.total_visits` |
| `visits` | Clinical visit records | `patient_id`, `doctor_id`, `diagnosis`, `embedding_status` |
| `users` | Staff accounts | `email`, `role`, `hashed_password` |
| `appointments` | Scheduled appointments | `patient_id`, `doctor_id`, `appointment_date`, `status` |
| `agent_logs` | Agent observability | `agent`, `latency_ms`, `input_tokens`, `error` |
| `audit_logs` | Data change audit trail | `actor_id`, `action`, `resource_type`, `timestamp` |
