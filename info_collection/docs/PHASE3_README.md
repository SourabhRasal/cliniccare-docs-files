# ClinicCare — Phase 3: LangGraph Agents
## Complete Interview & Technical Reference Guide

> **Status:** ✅ Phase 3 Complete
> **Stack:** LangGraph · FastAPI · MongoDB · ChromaDB · Redis · Supabase · OpenAI · aiosmtplib

---

## Table of Contents

1. [Phase Overview](#1-phase-overview)
2. [What Phase 3 Delivers](#2-what-phase-3-delivers)
3. [Architecture Summary](#3-architecture-summary)
4. [LangGraph Concepts](#4-langgraph-concepts)
5. [Agent Deep Dives](#5-agent-deep-dives)
6. [State & Memory](#6-state--memory)
7. [Fallbacks & Guardrails](#7-fallbacks--guardrails)
8. [API Endpoints](#8-api-endpoints)
9. [Setup Summary](#9-setup-summary)
10. [Interview Script](#10-interview-script)
11. [Scenario Q&A](#11-scenario-qa)
12. [Design Decisions](#12-design-decisions)
13. [Test Credentials](#13-test-credentials)

---

## 1. Phase Overview

| Phase | Status | What Was Built |
|---|---|---|
| Phase 1 | ✅ | MongoDB, FastAPI, JWT auth, RBAC, patient/visit CRUD |
| Phase 2 | ✅ | RAG pipeline — ChromaDB, BM25, hybrid search, CrossEncoder, GPT-4o-mini |
| Frontend | ✅ | Next.js 14, React Query, Zustand, all pages |
| **Phase 3** | ✅ | **LangGraph agents — supervisor, receptionist, RAG, scheduling, notification** |

**What changed:** Phase 2 answered questions. Phase 3 acts — it registers patients, books appointments, sends emails, and pauses for human confirmation.

---

## 2. What Phase 3 Delivers

```
Receptionist types: "Check in Rahul Verma, phone 9876543210"
System does:        searches MongoDB, finds returning patient, fetches full record
Staff gets:         "Returning patient: Rahul Verma, last visit Nov 3, allergy: Penicillin"
Time:               ~2 seconds

Visit saved with followup_required=True
System does:        auto-books appointment, sends confirmation email,
                    waits 24h, sends reminder, pauses for patient reply,
                    confirms or reschedules based on reply
Staff does:         nothing — it's all automated
```

---

## 3. Architecture Summary

```
POST /agents/chat (receptionist or admin)
         │
         ▼
    SUPERVISOR ─── intent classification ─── confidence check
         │
    route_to_agent (conditional edge)
         │
    ┌────┴────┬──────────────┬─────────────────┐
    │         │              │                 │
RECEPTIONIST  RAG AGENT  SCHEDULING      NOTIFICATION
    │         │              │                 │
search +    ReAct loop    interrupt()      aiosmtplib
register    Phase 2 tools  PostgresSaver    + retry
    │         │              │                 │
   END      format       send email         log_result
            answer       wait → resume      END
```

**New infrastructure added:**
- Supabase PostgreSQL — LangGraph agent state (PostgresSaver)
- Gmail SMTP — notification emails
- Celery — D-1 cron, timeout checker

---

## 4. LangGraph Concepts

### StateGraph
A directed graph where nodes are async Python functions. Nodes read from and write to a shared `TypedDict` called `AgentState`. Edges define which node runs next.

### Reducers
`messages` uses `add_messages` — new messages append, never overwrite. All other fields use last-write-wins.

### interrupt()
Suspends graph execution. State is checkpointed to Postgres. Execution resumes only when `graph.ainvoke(Command(resume=value), config={"thread_id": ...})` is called.

### PostgresSaver
LangGraph's built-in Postgres checkpointer. Serialises entire `AgentState` after every node. Enables long-running workflows (scheduling agent can go dormant for 7 days).

### Graph Types Used
| Type | Agent | How |
|---|---|---|
| Sequential | Notification, Receptionist (within branches) | A → B → C → END |
| Conditional | Supervisor, Receptionist, Scheduling | Route based on state value |
| Cyclic (ReAct) | RAG Agent | think_and_act → run_tool → think_and_act |
| interrupt-based | Scheduling | Pause + resume on external event |

---

## 5. Agent Deep Dives

### Supervisor
- **Role:** Route incoming messages to correct agent
- **Graph:** Conditional — no domain work, only routing
- **Guardrails:** confidence < 0.70 → fallback; JSON parse error → fallback
- **LLM:** GPT-4o-mini, temperature=0 (deterministic)

### Receptionist Agent
- **Role:** Patient intake — new vs. returning
- **Graph:** Sequential with conditional branch at identify_patient
- **Tools:** search_patients, get_patient, get_doctors_list, create_patient
- **Fallback:** Duplicate phone → treat as returning; 3 validation failures → escalate

### RAG Agent
- **Role:** Answer clinical questions using visit history
- **Graph:** Cyclic ReAct — think_and_act ↔ run_tool (loop)
- **Tools:** rag_query, previsit_brief, get_patient (Phase 2 RAGService)
- **Guardrails:** Max 5 tool calls; no PHI fabrication; cite source visit IDs
- **Parallel:** Multiple tool calls dispatched with asyncio.gather

### Scheduling Agent
- **Role:** Book → confirm → remind → get confirmation → close
- **Graph:** Sequential + interrupt() + conditional
- **Persistence:** PostgresSaver — can wait 7 days between nodes
- **Retry:** Max 3 rescheduling attempts before notifying doctor
- **Timeout:** 48h without patient reply → notify doctor

### Notification Agent
- **Role:** Compose and send emails
- **Graph:** Sequential with retry loop on send_email node
- **PHI:** Explicitly excluded from email body by system prompt
- **Retry:** 3 attempts with exponential backoff (2s, 4s)

---

## 6. State & Memory

### Three Memory Layers

| Layer | What | How |
|---|---|---|
| In-turn | Conversation history (messages list) | add_messages reducer — append-only |
| Cross-turn | Full AgentState | PostgresSaver → Supabase after every node |
| Long-term | Patient records, visits | MongoDB — accessed via tools |

### Thread Lifecycle
```
New chat → generate thread_id UUID
         → graph.ainvoke(initial_state, config={"thread_id": tid})
         → PostgresSaver writes checkpoint after every node
         → Returns response + thread_id to client

Next message → client sends same thread_id
             → graph loads Postgres checkpoint
             → appends new HumanMessage to state["messages"]
             → continues execution

Scheduling dormancy → graph interrupts
                    → state stays in Postgres
                    → cron resumes: graph.ainvoke(Command(resume=...), thread_id=tid)
```

---

## 7. Fallbacks & Guardrails

| Failure Point | Detection | Response |
|---|---|---|
| confidence < 0.70 | route_to_agent() | Structured clarification prompt |
| LLM JSON parse error | json.JSONDecodeError | Re-prompt with "please rephrase" |
| Tool raises exception | try-except in run_tool | "System error, try again" |
| OpenAI timeout | asyncio.timeout(30) | "AI unavailable, try shortly" |
| ReAct loop > 5 calls | tool_calls_made >= 5 | Force format_answer |
| Duplicate phone on register | ValueError from PatientService | Treat as returning patient |
| 3 registration failures | registration_attempts >= 3 | Escalate to human |
| 3 scheduling declines | scheduling_retry_count >= 3 | Notify doctor |
| 48h no patient reply | cron timeout checker | Set timeout, notify doctor |
| No patient email | check before compose_email | "No email on file" |
| SMTP failure | SMTPException | 3 retries with 2s/4s backoff |
| Postgres down | CheckpointerError | HTTP 503, retry-after header |

---

## 8. API Endpoints

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| POST | /api/agents/chat | JWT (receptionist/admin) | Send message to agent |
| POST | /api/agents/webhook | X-Webhook-Secret | External event (patient reply, cron) |
| GET | /api/agents/thread/{id} | JWT (any staff) | Fetch conversation history |

---

## 9. Setup Summary

1. Create Supabase project → copy PostgreSQL connection string → `SUPABASE_DB_URL`
2. Create Gmail app password → `SMTP_PASSWORD`
3. Generate webhook secret → `WEBHOOK_SECRET`
4. `pip install -r requirements_phase3.txt`
5. Copy Phase 3 files into backend
6. Re-run `seed_database.py` to add receptionist account
7. `uvicorn backend.main:app --reload`
8. Verify `agents_ready: true` in `/health`

---

## 10. Interview Script

### Opening — Describe Phase 3
> "Phase 3 adds a LangGraph multi-agent system. We have four specialist agents — receptionist, RAG, scheduling, and notification — orchestrated by a supervisor. The supervisor classifies incoming messages using GPT-4o-mini and routes to the correct agent with a confidence threshold of 0.70. Each agent is a typed StateGraph backed by PostgresSaver on Supabase. The scheduling agent is the most interesting — it books appointments, goes dormant for up to 24 hours, sends a D-1 reminder, then waits indefinitely for patient confirmation via a webhook using LangGraph's interrupt(). Zero compute while dormant."

### Explain interrupt()
> "interrupt() pauses graph execution at a node boundary. LangGraph serialises the entire AgentState to Postgres via PostgresSaver. When the patient replies to our reminder email, the webhook handler calls graph.ainvoke with a Command(resume=reply) and the thread_id. LangGraph loads the Postgres checkpoint and resumes execution from the exact line after the interrupt() call — with the patient's reply as the return value."

### Explain ReAct loop
> "The RAG agent uses a ReAct loop — Reason, Act, Observe, repeat. The think_and_act node sends the full conversation history to GPT-4o-mini with tools bound. The LLM either returns a tool call (rag_query or previsit_brief) or a final answer. If tool call — run_tool dispatches it, result goes to state as a ToolMessage, LLM sees it next iteration. Loop guard: if tool_calls_made reaches 5, we force format_answer regardless. Multiple tool calls are dispatched with asyncio.gather — same wall-clock as one call."

### Why PostgresSaver not Redis
> "Redis is a cache — TTLs expire, no SQL queryability. The D-1 cron needs to find all threads where appointment_date is tomorrow and reminder_sent is false. That's a SQL query. With Postgres we do it natively. With Redis we'd need a separate scheduling index. Also, Postgres gives full durability — state never expires. The scheduling agent can wait 7 days between nodes without any data loss."

### Hallucination guardrails
> "Three layers. One: system prompt says only use information from tool results, never add clinical knowledge. Two: every answer must cite source visit IDs — if it can't cite, it hasn't retrieved it. Three: when rag_query returns no results, we return a fixed string 'No records found' — the LLM never sees an empty result and is asked to fill it in."

---

## 11. Scenario Q&A

### Postgres goes down mid-scheduling workflow
> "CheckpointerError propagates up to the route handler which catches it and returns HTTP 503 with Retry-After: 30. The state is never partially written — checkpoint either completes fully or fails before any node executes. On recovery, the client retries with the same thread_id and the workflow resumes from the last successful checkpoint."

### Patient never replies to reminder
> "A secondary Celery cron runs every 6 hours querying Postgres for threads where reminder_sent=True and no confirmation_status set for > 48 hours. It calls graph.ainvoke(Command(resume='timeout'), thread_id=...). classify_response sees 'timeout', route_after_classification sends to notify_doctor_of_decline. Doctor gets an email with patient name, phone, and original appointment date."

### Receptionist registers existing patient
> "create_patient calls PatientService.create_patient which hits the unique index on personal.phone. DuplicateKeyError becomes ValueError which the tool returns as {error_type: 'duplicate'}. register_patient node catches this, sets is_new_patient=False, and routes back to fetch_patient_record. Staff sees: 'A patient with this phone already exists. Here is their record.'"

### Low confidence routing
> "route_to_agent() checks confidence before the agent name. confidence=0.45 → return 'fallback' immediately. fallback_node runs with fallback_reason='low_confidence' and returns a structured menu: 'I wasn't sure what you need. Are you: 1. Checking in a patient, 2. Asking a clinical question, 3. Booking an appointment, 4. Sending a notification?'. User picks one → next message has high confidence → routes correctly."

---

## 12. Design Decisions

| Decision | Choice | Why |
|---|---|---|
| Supervisor pattern | Central router, specialist agents | Agents stay focused and testable; no context limit from monolith |
| PostgresSaver | Supabase Postgres | Durability + SQL queryability for cron. Redis TTLs expire; no natural query for 'appointments tomorrow' |
| interrupt() | LangGraph built-in | Zero compute while dormant. Polling would waste resources for 23h55m between booking and reminder |
| ReAct for RAG | Cyclic think-act-observe | Single-shot misses compound questions. ReAct lets agent call rag_query then get_patient in same request |
| Tools layer | @tool factory with db injection | Mock tool in tests, not MongoDB. Shared across agents without duplication |
| Role gate | receptionist or admin for /agents/chat | Doctors have /api/rag/* directly. Mixing adds complexity |
| confidence 0.70 | Routing threshold | 0.65 confidence might send 'check patient in' to RAG agent. Wrong agent + wrong answer worse than clarification prompt |
| asyncio.gather in run_tool | Parallel tool dispatch | Two tools needed = half the latency vs sequential |

---

## 13. Test Credentials

```
Doctor 1:      dr.anika.sharma@cliniccare.in  / Doctor@123  — cannot use /agents/chat
Doctor 2:      dr.rohan.mehta@cliniccare.in   / Doctor@123  — cannot use /agents/chat
Admin:         admin@cliniccare.in             / Admin@123   — full access
Receptionist:  receptionist@cliniccare.in      / Recept@123  — primary /agents/chat user
```

### Quick Test
```bash
# 1. Login as receptionist
TOKEN=$(curl -s -X POST http://localhost:8000/api/auth/login \
  -d "username=receptionist@cliniccare.in&password=Recept@123" \
  | python -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

# 2. Start a conversation
curl -X POST http://localhost:8000/api/agents/chat \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"message": "I need to check in Priya Sharma"}'

# 3. Continue conversation (use thread_id from response)
curl -X POST http://localhost:8000/api/agents/chat \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"message": "It is a returning patient", "thread_id": "<from-step-2>"}'
```
