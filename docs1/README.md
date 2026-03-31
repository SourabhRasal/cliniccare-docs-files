# ClinicCare V2

> Enterprise clinic management system with AI-powered patient intake, clinical history search, appointment scheduling, and automated notifications — all driven by natural language.

---

## What Is This?

ClinicCare V2 is a **full-stack clinic management backend** built for real clinical workflows. Staff interact with an AI agent through a chat interface instead of navigating complex forms. The system handles:

- **Patient check-in and registration** — receptionist types "check in Priya Sharma", agent searches the database, confirms the patient, or guides through registration
- **Clinical history queries** — doctor asks "what medications has this patient been on for the past year?", AI retrieves and synthesizes from visit records
- **Appointment scheduling** — agent books appointments, emails the patient, waits for confirmation, handles rescheduling
- **Automated notifications** — professionally composed emails sent via SMTP with retry logic

---

## Key Features

### Phase 1 — Patient & Visit Management
- Patient registration with deduplication (phone-based)
- Structured visit records (diagnosis, medications, symptoms, follow-ups)
- Two-collection MongoDB design for performance at scale
- Role-based access: doctors see only their patients, receptionists search all
- Drug allergy tracking with `$addToSet` atomic updates

### Phase 2 — RAG Clinical Assistant
- Visit records embedded with OpenAI `text-embedding-3-small`
- Hybrid retrieval: vector search + BM25 keyword search, fused with RRF
- CrossEncoder reranking (top 10 → top 4 most relevant chunks)
- GPT-4o-mini synthesis with clinical system prompt
- Redis caching (1hr TTL, keyed by `sha256(query + patient_id)`)
- Pre-visit brief generation: structured summary before appointments

### Phase 3 — LangGraph Multi-Agent System
- **Supervisor agent**: classifies intent, routes to correct specialist
- **Receptionist agent**: patient check-in/registration workflow
- **RAG agent**: ReAct loop for clinical queries (max 5 tool calls)
- **Scheduling agent**: full booking → reminder → confirmation → follow-up lifecycle
- **Notification agent**: LLM-composed emails with SMTP retry
- Conversation state persisted in PostgreSQL (Supabase) per `thread_id`
- Webhook endpoint for external events (patient email replies, cron triggers)

---

## Tech Stack

| Layer | Technology |
|---|---|
| API Framework | FastAPI 0.111, Python 3.11 |
| Primary Database | MongoDB Atlas (Motor async driver) |
| Vector Store | ChromaDB Cloud |
| Cache | Redis (Upstash) |
| Agent Persistence | Supabase (PostgreSQL via LangGraph checkpointer) |
| LLM / Embeddings | OpenAI / EURI (compatible API) |
| Agent Framework | LangGraph 1.x |
| Authentication | JWT (python-jose) + bcrypt (passlib) |
| Background Tasks | Celery + Redis |
| Email | aiosmtplib (async SMTP) |
| Logging | structlog (structured JSON logs) |

---

## User Roles

| Role | Access |
|---|---|
| **doctor** | Own patients only · Visit records · RAG queries · Pre-visit briefs · Read-only calendar |
| **receptionist** | All patients (search/register) · Agent chat (check-in, booking, notifications) · No clinical data |
| **admin** | Full system · User management · Embedding pipeline · All of the above |

---

## API Overview

```
Auth
  POST /api/auth/login                    → JWT token
  POST /api/auth/register                 → create user (admin only)

Patients
  POST /api/patients/                     → register patient
  GET  /api/patients/                     → list (doctor's own patients)
  GET  /api/patients/search?q=            → search by name/phone
  GET  /api/patients/{id}                 → full record (doctor/admin)
  POST /api/patients/{id}/visit           → add visit (doctor only)
  GET  /api/patients/doctors/list         → list active doctors

RAG
  POST /api/rag/query                     → clinical question → synthesized answer
  GET  /api/rag/previsit-brief/{id}       → pre-appointment patient summary

Admin
  POST /api/admin/embed-batch             → trigger embedding pipeline
  POST /api/admin/retry-failed            → reset failed embeddings to pending
  GET  /api/admin/queue                   → embedding queue status

Agents
  POST /api/agents/chat                   → send message to agent system
  POST /api/agents/webhook                → external event (patient reply, cron)
  GET  /api/agents/thread/{id}            → fetch conversation history

Utility
  GET  /health                            → system health check
  GET  /                                  → root info
  GET  /docs                              → Swagger UI (dev only)
```

---

## Project Structure

```
ClinicCare_V2/
├── backend/
│   ├── main.py                     # FastAPI app, lifespan, middleware
│   ├── core/
│   │   ├── config.py               # All settings (pydantic-settings + .env)
│   │   └── llm.py                  # ChatOpenAI factory with EURI compatibility fix
│   ├── models/
│   │   └── patient.py              # All Pydantic models: Patient, Visit, User, Auth
│   ├── db/mongodb/
│   │   ├── connection.py           # Motor connection + FastAPI dependency
│   │   └── indexes.py              # All collection indexes created at startup
│   ├── services/
│   │   ├── auth/auth_service.py    # JWT + bcrypt authentication
│   │   └── patient/patient_service.py  # CRUD with MongoDB transactions
│   ├── api/
│   │   ├── middleware/auth_middleware.py  # RBAC dependencies
│   │   └── routes/
│   │       ├── auth.py             # Login, register
│   │       ├── patients.py         # Patient + visit CRUD
│   │       ├── rag.py              # Clinical query, pre-visit brief
│   │       ├── admin.py            # Embedding pipeline
│   │       └── agents.py           # Agent chat, webhook, thread history
│   ├── rag/
│   │   ├── rag_service.py          # Ingestion + retrieval orchestrator
│   │   ├── chunking/visit_chunker.py
│   │   ├── embedding/openai_embedder.py
│   │   └── retrieval/
│   │       ├── chroma_client.py    # ChromaDB Cloud client
│   │       ├── hybrid_retriever.py # Vector + BM25 with RRF fusion
│   │       ├── bm25_retriever.py
│   │       └── reranker.py         # CrossEncoder reranker
│   ├── agents/
│   │   ├── state.py                # Shared AgentState TypedDict
│   │   ├── graph.py                # LangGraph graph builder
│   │   ├── supervisor.py           # Intent classifier + router
│   │   ├── receptionist_agent.py   # Patient intake workflow
│   │   ├── rag_agent.py            # ReAct clinical query loop
│   │   ├── scheduling_agent.py     # Appointment lifecycle
│   │   └── notification_agent.py   # Email composition + SMTP
│   └── tools/
│       ├── patient_tools.py        # LangChain tools: search, get, create patient
│       └── rag_tools.py            # LangChain tools: rag_query, previsit_brief
├── docs/                           # This folder
│   ├── README.md
│   ├── ARCHITECTURE.md
│   ├── PROJECT_SUMMARY.md
│   └── QUICKSTART.md
├── requirements.txt
├── run_windows.py                  # Windows-safe uvicorn launcher
├── seed_database.py                # Seed script for demo data
└── .env                            # Environment variables (not committed)
```

---

## Quick Links

- [QUICKSTART.md](QUICKSTART.md) — Get the server running in 10 minutes
- [ARCHITECTURE.md](ARCHITECTURE.md) — System design, data flow, component decisions
- [PROJECT_SUMMARY.md](PROJECT_SUMMARY.md) — High-level overview for stakeholders
- [agents/AGENTS.md](../backend/agents/AGENTS.md) — Detailed agent system documentation
- `/docs` — Swagger UI (available when server is running in dev mode)
