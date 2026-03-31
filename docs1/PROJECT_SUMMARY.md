# ClinicCare V2 — Project Summary

> High-level overview for stakeholders, portfolio reviewers, and technical evaluators.

---

## What Was Built

ClinicCare V2 is a production-grade clinic management backend that replaces traditional form-driven workflows with an AI agent interface. Clinic staff type natural language messages — the system figures out what to do.

A receptionist types: *"Check in Priya Sharma, she has an appointment at 3pm"*
The system searches the database, confirms the patient, updates their record, and prepares a check-in summary.

A doctor types: *"What antibiotics has this patient been on in the past year and did any cause adverse reactions?"*
The system retrieves relevant visit records, reranks them by relevance, and synthesizes a clinically structured answer.

---

## Technical Scope

### Phase 1 — Core Patient Management
- Patient registration with phone-based deduplication
- Structured visit records: diagnosis, medications, symptoms, follow-ups, allergies
- Two-collection MongoDB design for performance and query flexibility
- Role-based access control: doctors see only their own patients; receptionists search all
- Drug allergy tracking with atomic `$addToSet` updates
- Full JWT authentication with bcrypt password hashing

### Phase 2 — RAG Clinical Assistant
- Visit records embedded with OpenAI `text-embedding-3-small` (1536 dimensions)
- Hybrid retrieval: ChromaDB vector search + BM25 keyword search, fused with Reciprocal Rank Fusion (RRF)
- CrossEncoder reranking: top 10 candidates scored pair-wise against the query, top 4 selected
- GPT-4o-mini synthesis with clinical system prompt (temperature 0.1 for consistency)
- Redis caching with SHA256-keyed entries and 1hr TTL
- Pre-visit brief generation: structured patient summary before each appointment

### Phase 3 — LangGraph Multi-Agent System
- **5-agent architecture** built on LangGraph StateGraph
- Supervisor classifies intent and routes to the correct specialist agent
- Receptionist agent handles patient check-in and registration with interrupt/resume for missing info
- RAG agent runs a ReAct reasoning loop (up to 5 tool calls) for clinical queries
- Scheduling agent manages the full appointment lifecycle: booking → reminder → confirmation → follow-up
- Notification agent uses LLM to compose context-aware emails, then delivers via async SMTP with retry
- Conversation state persisted in Supabase (PostgreSQL) per `thread_id` for cross-session continuity
- Webhook endpoint for async events: patient email replies trigger scheduling agent resumption

---

## Architecture Decisions

**Why LangGraph instead of a single agent?**
Complex workflows like appointment scheduling require state machines with branching, loops, and interrupts — not just a linear tool-calling chain. LangGraph provides a typed state graph with conditional edges, which maps naturally to clinical decision flows (check availability → confirm → wait for patient reply → handle accept/decline).

**Why MongoDB for patients/visits?**
Clinic data is document-oriented: each visit has variable medications, symptom lists, and follow-up structures. MongoDB's flexible schema avoids JOIN complexity while Motor's async driver fits FastAPI's async model.

**Why Supabase for agent state?**
LangGraph requires a durable checkpointer to persist state between graph executions. A patient might reply to a confirmation email hours after the initial booking request. The scheduling agent must resume exactly where it paused. Supabase (PostgreSQL) provides ACID-compliant storage that survives server restarts, with no infrastructure to manage (hosted service).

**Why ChromaDB for vectors?**
ChromaDB Cloud provides a managed vector store with cosine similarity search, metadata filtering by `patient_id`, and idempotent upserts. This allows scoping retrieval to a specific patient's history.

**Why hybrid retrieval (vector + BM25)?**
Vector search excels at semantic similarity but can miss exact medication names or diagnosis codes. BM25 handles exact keyword matching. RRF fusion combines both rankings, giving better recall than either alone.

**Why Redis for RAG caching?**
Doctors frequently ask the same question before a batch of appointments ("summarize this patient's history"). Without caching, each query costs an OpenAI API call and full retrieval pipeline. With 1hr Redis TTL, the first query pays the cost; all subsequent identical queries are served in under 1ms.

---

## Key Engineering Challenges Solved

### LangChain–EURI API Incompatibility
LangChain 1.1.9+ converts `max_tokens` to `max_completion_tokens` in the API request body. EURI (an OpenAI-compatible proxy) only accepts the old `max_tokens` field and defaults to 100,000 tokens when it's absent — causing every request to be rejected.

**Solution**: A custom `httpx.AsyncBaseTransport` subclass (`_EURIFixTransport`) intercepts every outbound request, renames `max_completion_tokens` → `max_tokens` in the JSON body, and recalculates `Content-Length`. All agents use a `make_chat_llm()` factory that wraps this transport when EURI is configured.

### Windows IPv6 / PostgreSQL Connection
Supabase DNS resolves to IPv6 on some networks. Windows psycopg cannot connect to PostgreSQL via IPv6 on port 5432.

**Solution**: `graph.py` resolves the Supabase hostname to IPv4 explicitly via `socket.getaddrinfo(..., AF_INET)` before constructing the database connection string.

### Cross-Database Consistency (MongoDB + ChromaDB)
MongoDB and ChromaDB have no shared transaction mechanism. If a ChromaDB upsert succeeds but the subsequent MongoDB status update fails, the visit would be re-embedded on the next run.

**Solution**: ChromaDB upserts are idempotent (same deterministic `chunk_id` → overwrite). The MongoDB update only runs after ChromaDB succeeds. Re-embedding an already-embedded visit is always safe.

### Graceful Degradation
A misconfigured Supabase or Redis URL should not prevent the entire API from starting.

**Solution**: Each service initializes independently in the FastAPI lifespan. MongoDB is required (fatal). ChromaDB, Redis, and LangGraph agents degrade gracefully — the app starts and Phase 1/2 endpoints work normally even if Phase 3 agents are unavailable.

---

## Tech Stack Summary

| Category | Choice | Why |
|---|---|---|
| API Framework | FastAPI 0.111 | Async-native, automatic OpenAPI docs, Pydantic validation |
| Primary DB | MongoDB Atlas (Motor) | Document model for visit records, async driver |
| Vector Store | ChromaDB Cloud | Managed, cosine similarity, metadata filtering |
| Cache | Redis (Upstash) | Serverless Redis, low-latency response caching |
| Agent State | Supabase (PostgreSQL) | ACID persistence for LangGraph checkpoints |
| LLM | OpenAI GPT-4o-mini / EURI | Cost-effective synthesis; EURI for compatibility |
| Embeddings | text-embedding-3-small | 1536-dim, fast, low cost |
| Agent Framework | LangGraph 1.x | State machines, conditional routing, interrupt/resume |
| Auth | JWT + bcrypt | Standard stateless auth; role-based access |
| Email | aiosmtplib | Async SMTP, non-blocking |
| Logging | structlog | JSON-structured logs with request correlation |

---

## Project Stats

| Metric | Value |
|---|---|
| Backend files | ~25 Python modules |
| API endpoints | 16 endpoints across 5 routers |
| Agent nodes | 23 graph nodes across 5 agents |
| LangGraph edges | 30+ conditional and unconditional edges |
| MongoDB indexes | 8 indexes across 2 collections |
| Authentication | JWT HS256, bcrypt cost 12 |
| Test coverage | Manual via Swagger UI + seed data |
