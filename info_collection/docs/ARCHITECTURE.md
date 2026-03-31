# ClinicCare — Phase 3 Architecture

> **LangGraph Multi-Agent System** — Receptionist · RAG · Scheduling · Notification

---

## System Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         CLINICCARE v3.0 SYSTEM                               │
├──────────────────────┬──────────────────────────────────────────────────────┤
│   FRONTEND           │   BACKEND (FastAPI)                                   │
│   Next.js 14         │                                                        │
│   localhost:3000     │   Phase 1: /api/auth/*  /api/patients/*               │
│                      │   Phase 2: /api/rag/*   /api/admin/*                  │
│   /login             │   Phase 3: /api/agents/chat                           │
│   /dashboard         │            /api/agents/webhook                        │
│   /patients          │            /api/agents/thread/{id}                    │
│   /rag               │                                                        │
│   /admin             │                                                        │
│   /agents  ← NEW     │                                                        │
├──────────────────────┴──────────────────────────────────────────────────────┤
│                          AGENT LAYER (Phase 3)                                │
│                                                                               │
│   LangGraph StateGraph                                                        │
│   ├── Supervisor          ← classifies intent, routes                        │
│   ├── Receptionist Agent  ← patient intake, registration                     │
│   ├── RAG Agent           ← ReAct loop, Phase 2 RAG as tools                 │
│   ├── Scheduling Agent    ← interrupt(), dormant state, cron wake            │
│   └── Notification Agent  ← aiosmtplib email, retry logic                   │
│                                                                               │
│   Tools Layer                                                                 │
│   ├── patient_tools.py    ← search_patients, get_patient, create_patient     │
│   └── rag_tools.py        ← rag_query, previsit_brief                        │
├───────────────────────────────────────────────────────────────────────────── │
│                          DATA LAYER                                           │
│                                                                               │
│   MongoDB Atlas          ChromaDB          Redis (Upstash)  Supabase Postgres│
│   ├── patients           visit vectors     RAG cache 1h TTL agent state      │
│   ├── visits             1536-dim          drug cache 7d    thread checkpts  │
│   ├── users              clinic_visits     scheduling dedup PostgresSaver    │
│   └── appointments ← NEW collection                                          │
│                                                                               │
│   Celery + Redis (background tasks)                                           │
│   ├── D-1 reminder cron     ← wakes scheduling threads                       │
│   ├── Timeout checker cron  ← marks stale threads                            │
│   └── Auto-embedder         ← replaces manual admin embed step               │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Complete Folder Structure (Phase 3 additions)

```
cliniccare/
│
├── backend/
│   │
│   ├── main.py                          ← Phase 3: agent graph init, agents router
│   │
│   ├── core/
│   │   └── config.py                    ← Phase 3: webhook_secret, agent settings
│   │
│   ├── agents/                          ← NEW — entire agents package
│   │   ├── state.py                     ← AgentState TypedDict (shared by all agents)
│   │   ├── supervisor.py                ← Intent classification + route_to_agent()
│   │   ├── receptionist_agent.py        ← identify_patient, collect_info, register
│   │   ├── rag_agent.py                 ← think_and_act, run_tool, format_answer
│   │   ├── scheduling_agent.py          ← interrupt(), dormancy, classify_response
│   │   ├── notification_agent.py        ← compose_email, send_email, retry
│   │   └── graph.py                     ← build_graph() — wires all agents together
│   │
│   ├── tools/                           ← NEW — Phase 1+2 services as @tool functions
│   │   ├── patient_tools.py             ← search_patients, get_patient, create_patient
│   │   └── rag_tools.py                 ← rag_query, previsit_brief
│   │
│   ├── api/
│   │   └── routes/
│   │       └── agents.py                ← POST /agents/chat, POST /agents/webhook
│   │
│   ├── services/
│   │   └── notification/                ← (future) notification service layer
│   │
│   ├── db/
│   │   └── mongodb/
│   │       └── indexes.py               ← Phase 3: appointments collection indexes
│   │
│   ├── models/
│   │   └── patient.py                   ← Phase 3: AppointmentDocument model
│   │
│   └── [Phase 1 + 2 files unchanged]
│
├── requirements_phase3.txt              ← langgraph, psycopg, aiosmtplib, celery
│
└── docs/
    ├── ARCHITECTURE.md                  ← This file
    ├── PHASE3_README.md                 ← Phase 3 interview reference
    ├── HOW_TO_SETUP.md                  ← Step-by-step setup guide
    └── WORKFLOW.md                      ← Agent workflow, graph, code explanation
```

---

## Agent Graph Architecture

```
POST /agents/chat
       │
       ▼
   [START]
       │
       ▼
  supervisor ──────────────────────────────────────────────────────┐
       │                                                           │
  route_to_agent()                                                 │
  (conditional edge)                                               │
       │                                                           │
       ├──[RECEPTIONIST]──► identify_patient                       │
       │                         │                                 │
       │                   route_after_identify()                  │
       │                    ├──[returning]──► fetch_patient_record ─► END
       │                    └──[new]──────► collect_info           │
       │                                        │                  │
       │                                   validate_info           │
       │                                        │                  │
       │                                  route_after_validate()   │
       │                                   ├──► register_patient ──► END
       │                                   └──► collect_info (loop)│
       │                                                           │
       ├──[RAG_AGENT]──────► think_and_act ◄─────────────────┐    │
       │                          │                           │    │
       │                    route_after_think()               │    │
       │                     ├──[tool_call]──► run_tool ──────┘    │
       │                     └──[final_ans]─► format_answer ──► END│
       │                                                           │
       ├──[SCHEDULING]─────► extract_appointment_details           │
       │                          │                                │
       │                   check_slot_availability                 │
       │                          │                                │
       │                    confirm_booking ──────────────────────────► [DORMANT in Postgres]
       │                          │                                │    ▲
       │                    send_reminder ◄── D-1 cron resumes ───────┘
       │                          │
       │                   wait_for_confirmation ← interrupt() PAUSE
       │                          │                    ▲
       │                          │            webhook resumes
       │                   classify_response
       │                          │
       │               route_after_classification()
       │                ├──[confirmed]──► send_confirmation_email ──► END
       │                ├──[declined]───► offer_alternatives ──► [interrupt()] ──► loop
       │                ├──[unclear]────► ask_clarification ──► [interrupt()] ──► loop
       │                └──[timeout]────► notify_doctor_of_decline ──► END
       │
       ├──[NOTIFICATION]───► compose_email ──► send_email
       │                                            │
       │                                     route_after_send()
       │                                      ├──[retry]──► send_email (loop, max 3)
       │                                      └──[done]───► log_result ──► END
       │
       └──[fallback]───────► fallback_node ──► END
```

---

## Data Models — New in Phase 3

### AppointmentDocument (appointments collection)
```python
{
  "_id": "APT4A2F1B3C",          # APT + 8 hex
  "patient_id": "PT92D3B32E",
  "patient_name": "Rahul Verma",  # Denormalised
  "doctor_id": "doc_001",
  "doctor_name": "Dr. Anika Sharma",
  "appointment_date": "2026-04-15",
  "appointment_slot": "10:30 AM",
  "followup_reason": "BP review",
  "status": "scheduled",          # scheduled | confirmed | declined | cancelled
  "scheduling_thread_id": "uuid", # Links to LangGraph Postgres thread
  "created_at": "2026-03-18T..."
}
```

### AgentState (LangGraph state — stored in Supabase)
```python
# Full schema in backend/agents/state.py
# Key fields for scheduling:
{
  "thread_id": "uuid",
  "patient_id": "PT92D3B32E",
  "appointment_date": "2026-04-15",
  "confirmation_status": "confirmed | declined | unclear | timeout",
  "reminder_sent": True,
  "scheduling_retry_count": 0,
  "messages": [...],              # Full conversation history
}
```

---

## New MongoDB Indexes (appointments collection)

```python
# Add to indexes.py:
await db["appointments"].create_indexes([
    IndexModel([("patient_id", ASCENDING)], name="idx_apt_patient"),
    IndexModel([("doctor_id", ASCENDING)], name="idx_apt_doctor"),
    IndexModel([("appointment_date", ASCENDING)], name="idx_apt_date"),
    IndexModel([("status", ASCENDING)], name="idx_apt_status"),
    IndexModel([("scheduling_thread_id", ASCENDING)], name="idx_apt_thread",
               unique=True, sparse=True),
    # Compound: date + status — D-1 cron query
    IndexModel(
        [("appointment_date", ASCENDING), ("status", ASCENDING)],
        name="idx_apt_date_status",
    ),
])
```

---

## Tech Stack Summary

| Component | Version | Role |
|---|---|---|
| LangGraph | ≥0.2.0 | Agent orchestration — StateGraph, interrupt(), checkpointers |
| LangChain OpenAI | ≥0.2.0 | ChatOpenAI, tool binding, message types |
| PostgresSaver | ≥0.1.0 | LangGraph state persistence in Supabase |
| psycopg | ≥3.1 | Async Postgres driver for PostgresSaver |
| aiosmtplib | ≥3.0 | Async SMTP for notification agent |
| Celery | ≥5.3 | Background tasks: D-1 cron, timeout checker |
| Redis (async) | ≥5.0 | Celery broker + RAG cache |
| httpx | ≥0.27 | OpenFDA API calls in drug checker |
| FastAPI | existing | API layer — new /agents/* routes |
| MongoDB | existing | Patient data, visits, appointments |
| ChromaDB | existing | Visit embeddings (Phase 2) |
| Supabase | new | PostgreSQL for agent state |
| Gmail SMTP | new | Appointment notifications |

---

## Environment Variables — Complete List for Phase 3

```env
# Phase 1 (unchanged)
MONGODB_URL=
SECRET_KEY=
MONGODB_DB_NAME=cliniccare

# Phase 2 (unchanged)
OPENAI_API_KEY=
REDIS_URL=
CHROMA_PERSIST_DIR=./chroma_data

# Phase 3 (new — fill these in)
SUPABASE_DB_URL=postgresql://postgres:<password>@<host>:5432/postgres
SMTP_USERNAME=yourname@gmail.com
SMTP_PASSWORD=<16-char gmail app password>
SMTP_FROM_EMAIL=yourname@gmail.com
WEBHOOK_SECRET=<generate: python -c "import secrets; print(secrets.token_hex(32))">

# Phase 3 (optional)
OPENFDA_API_KEY=          # Works without key (240 req/min limit)
CELERY_BROKER_URL=        # Defaults to REDIS_URL if not set
AGENT_MAX_TOOL_CALLS=5    # ReAct loop guard
AGENT_CONFIDENCE_THRESHOLD=0.70
```
