# ClinicCare — Agent System Documentation

## Table of Contents
1. [Overview](#overview)
2. [Why LangGraph?](#why-langgraph)
3. [Why Supabase (PostgreSQL)?](#why-supabase-postgresql)
4. [Shared State — AgentState](#shared-state--agentstate)
5. [Graph Architecture](#graph-architecture)
6. [Agent 0 — Supervisor](#agent-0--supervisor)
7. [Agent 1 — Receptionist Agent](#agent-1--receptionist-agent)
8. [Agent 2 — RAG Agent](#agent-2--rag-agent)
9. [Agent 3 — Scheduling Agent](#agent-3--scheduling-agent)
10. [Agent 4 — Notification Agent](#agent-4--notification-agent)
11. [Agent 5 — Calendar Agent](#agent-5--calendar-agent)
12. [Tools](#tools)
13. [API Endpoints](#api-endpoints)
14. [Code Flow — Request to Response](#code-flow--request-to-response)
15. [EURI Compatibility Fix](#euri-compatibility-fix)

---

## Overview

The ClinicCare agent system is a **multi-agent AI workflow** built with **LangGraph**. It powers chat interfaces used by **receptionists, doctors, and admins** to manage clinic operations conversationally — checking in patients, answering clinical questions, booking appointments, sending emails, and querying the clinic schedule — all through natural language.

```
Staff message → Supervisor (classifies intent + enforces role) → Routes to correct agent → Response
```

There are **5 specialist agents** plus a **Supervisor** that decides which agent handles each message:

| Agent | Receptionist | Doctor | Admin | What it does |
|---|---|---|---|---|
| Supervisor | (internal router) | (internal router) | (internal router) | Classifies intent, enforces role restrictions, routes to correct agent |
| Receptionist | ✅ | ❌ | ❌ | Patient check-in and new patient registration |
| RAG Agent | ❌ | ✅ | ❌ | Clinical history queries from visit records |
| Scheduling Agent | ✅ | ❌ | ❌ | Appointment booking with patient confirmation |
| Notification Agent | ✅ | ❌ | ❌ | Email composition and delivery |
| Calendar Agent | ✅ | ✅ (own patients) | ✅ (all doctors) | Query / cancel appointments and follow-ups |

---

## Why LangGraph?

LangGraph was chosen over a simple LLM call because clinic workflows are **multi-step, stateful, and long-running**.

### Problems with a plain LLM call:

```
User: "Book Priya for a follow-up"
Simple LLM: Generates a response → done. No booking actually happens.
```

### What LangGraph enables:

1. **Real tool execution** — LangGraph runs actual Python functions (search DB, insert appointment, send email). The LLM decides what to do; LangGraph does it.

2. **Multi-turn state** — A scheduling conversation spans multiple exchanges (book → send reminder → wait for patient reply → confirm). LangGraph holds all state across turns via `thread_id`.

3. **Conditional routing** — Different paths based on data (new vs returning patient, confirmed vs declined appointment). LangGraph's conditional edges make this explicit and testable.

4. **Interrupt/resume** — The Scheduling Agent **pauses** at `wait_for_confirmation` and resumes when the patient replies (via webhook). This is not possible with a plain async function.

5. **Loop guard** — The RAG Agent's ReAct loop is bounded to max 5 tool calls. LangGraph makes this trivial with state counters.

6. **Auditable** — Every node execution, state transition, and tool call is logged and persisted. You can replay any conversation.

---

## Why Supabase (PostgreSQL)?

### The Problem: Agent State Across Restarts

LangGraph agents are stateful. Every conversation has a `thread_id`. When the staff member sends message 2 in a conversation, LangGraph needs to reload the state from message 1 (who the patient is, what was said, what step we're at).

Without persistence, **state is lost on every server restart**.

### Why Not Just Use MongoDB?

MongoDB already stores patient data. But LangGraph's checkpointer uses a specific PostgreSQL schema with tables for:
- `checkpoints` — serialized state snapshots at each node
- `checkpoint_writes` — write operations for state updates
- `checkpoint_migrations` — schema versioning

LangGraph's `AsyncPostgresSaver` creates and manages these tables automatically. Reimplementing this schema in MongoDB would require maintaining a custom LangGraph checkpoint adapter.

### Why Supabase Specifically?

Supabase provides **managed PostgreSQL** with:
- Free tier with enough capacity for development
- No server management required
- Connection pooler (the URL in `.env` uses Supabase's connection pooler at port 5432)
- Accessible from any deployment environment

### The Fallback Strategy

```python
# graph.py — _build_checkpointer()
try:
    checkpointer = AsyncPostgresSaver(conn)  # Supabase
    await checkpointer.setup()               # Creates tables if missing
    return checkpointer, "postgres"
except:
    return MemorySaver(), "memory"           # In-process fallback
```

If Supabase is unreachable:
- `MemorySaver` is used — state lives in Python memory
- Agent still works, but state is **lost on server restart**
- Startup log shows: `agent_checkpointer mode=memory`

### Windows IPv6 Issue

Supabase's DNS sometimes resolves to IPv6 on Windows networks. psycopg on Windows cannot connect to PostgreSQL over IPv6 on port 5432. The code resolves the hostname to IPv4 explicitly before connecting:

```python
# graph.py — _resolve_ipv4()
results = socket.getaddrinfo(hostname, 5432, socket.AF_INET)
ipv4 = results[0][4][0]  # Use IPv4 directly
```

---

## Shared State — AgentState

**File:** `backend/agents/state.py`

All agents share a single `TypedDict`. This is the complete picture of what is known at any point in the conversation.

```python
class AgentState(TypedDict):
    # Conversation history (append-only via add_messages reducer)
    messages: Annotated[list, add_messages]

    # Routing
    current_agent: str        # RECEPTIONIST | RAG_AGENT | SCHEDULING | NOTIFICATION | CALENDAR
    intent: str               # Classified intent string
    confidence: float         # 0.0–1.0, below 0.70 triggers fallback
    fallback_reason: str      # low_confidence | tool_error | llm_timeout | parse_error

    # Staff (from JWT)
    staff_id: str
    staff_name: str
    staff_role: str           # receptionist | doctor | admin

    # Patient context (populated as conversation progresses)
    patient_id: str           # e.g. PT92D3B32E
    patient_name: str
    patient_email: str
    patient_phone: str
    is_new_patient: bool
    assigned_doctor_id: str
    assigned_doctor_name: str
    pending_followup_date: str  # ISO date — set by fetch_patient_record for email context

    # Receptionist — registration
    collected_fields: dict    # Fields gathered so far
    registration_attempts: int

    # RAG Agent
    rag_query: str
    rag_answer: str
    rag_sources: List[dict]
    tool_calls_made: int      # Loop guard: max 5

    # Scheduling
    appointment_date: str     # "2026-04-15"
    appointment_slot: str     # "10:30 AM"
    followup_reason: str
    confirmation_status: str  # confirmed | declined | unclear | timeout
    reminder_sent: bool
    scheduling_retry_count: int

    # Notification
    email_type: str           # reminder | confirmation | cancellation | alert | followup
    email_body: str
    email_sent: bool
    email_attempt: int        # Retry counter (max 3)
    notification_thread_id: str

    # Drug checker
    medications_to_check: List[str]
    drug_alerts: List[dict]

    # Error tracking
    error: str
    error_count: int
    thread_id: str            # UUID — key for PostgresSaver
```

**Why a single shared state?**
Any agent can read context set by any other. The receptionist sets `patient_id` and `pending_followup_date` → notification agent reads them without re-fetching. No message passing between agents is needed.

---

## Graph Architecture

**File:** `backend/agents/graph.py`

```
START
  │
  ▼
supervisor ──────────────────────────────────────────────────┐
  │                                                          │
  ├─ confidence ≥ 0.70 + role allowed                        │ confidence < 0.70
  │                                                          │  OR role restricted
  ├─ RECEPTIONIST ──► identify_patient                       ▼
  ├─ RAG_AGENT ─────► think_and_act               fallback ──► END
  ├─ SCHEDULING ────► extract_appointment_details
  ├─ NOTIFICATION ──► compose_email
  └─ CALENDAR ──────► calendar_agent
```

**Role restrictions enforced in `route_to_agent()`:**
```python
# Doctors: RAG + Calendar only
if staff_role == "doctor" and agent not in ("RAG_AGENT", "CALENDAR"):
    return "fallback"

# Admins: Calendar only (unscoped — all doctors)
if staff_role == "admin" and agent != "CALENDAR":
    return "fallback"
```

**Node wrapping with `_wrap()`:**

Tool-dependent nodes (those needing `db` or `tools`) are wrapped at graph build time:

```python
def _wrap(node_fn, **kwargs):
    @functools.wraps(node_fn)
    async def wrapped(state: AgentState) -> dict:
        return await node_fn(state, **kwargs)
    return wrapped

# Usage:
graph.add_node("identify_patient", _wrap(identify_patient, tools=patient_tools))
graph.add_node("confirm_booking",  _wrap(confirm_booking,  db=db))
```

This injects dependencies without coupling agents to FastAPI's `Depends()` system.

---

## Agent 0 — Supervisor

**File:** `backend/agents/supervisor.py`

### Purpose
Classifies every incoming message and routes it to the correct agent. Enforces role-based restrictions. Does NOT answer questions — only routes.

### How It Works

```python
# Single LLM call with structured JSON output
response = await _llm.ainvoke([
    SystemMessage(content=SUPERVISOR_SYSTEM_PROMPT),
    HumanMessage(content=last_message),
])
parsed = json.loads(response.content)
# → {"agent": "CALENDAR", "intent": "query_followups", "confidence": 0.95}
```

### Routing Rules

| Agent classified | Condition | Routes to |
|---|---|---|
| RECEPTIONIST | check-in, register, search patient, display patient info | `identify_patient` |
| RAG_AGENT | clinical questions, patient history | `think_and_act` |
| SCHEDULING | book, reschedule, cancel appointment | `extract_appointment_details` |
| NOTIFICATION | **explicitly** send email or message | `compose_email` |
| CALENDAR | query existing schedule, appointments, follow-ups, cancel events | `calendar_agent` |
| UNKNOWN | doesn't fit any category | `fallback` |
| Any | confidence < 0.70 | `fallback` |
| Any | role restriction violated | `fallback` |

### Critical Classification Distinction

**RECEPTIONIST vs NOTIFICATION:**
```
"What is this patient's email?"   → RECEPTIONIST (info query — display it)
"Send email to this patient"      → NOTIFICATION (action — send it)
```

**SCHEDULING vs CALENDAR:**
```
SCHEDULING = creating / changing a booking
CALENDAR   = reading / querying existing bookings and follow-up dates
```

### Role Restrictions

```
Doctor  → only RAG_AGENT or CALENDAR allowed
Admin   → only CALENDAR allowed
Receptionist → all 5 agents
```

### Fallback Messages (role-aware)

```python
# Admin
"I can only help with clinic schedule queries. Try: 'How many bookings for Dr. Anika today?'"

# Doctor
"I can help with:\n**Clinical questions:** ...\n**Schedule & follow-ups:** ..."

# Receptionist
"I wasn't sure how to handle that. Could you clarify?\n1. Check in...\n2. Book...\n3. Send..."
```

### Code Flow

```
supervisor_node()
  → _llm.ainvoke([SYSTEM_PROMPT, last_message])
  → json.loads(response.content)
  → return {current_agent, intent, confidence}

route_to_agent()
  → if confidence < 0.70 → "fallback"
  → if staff_role == "doctor" and agent not in (RAG_AGENT, CALENDAR) → "fallback"
  → if staff_role == "admin" and agent != "CALENDAR" → "fallback"
  → else map agent name → graph node name
```

---

## Agent 1 — Receptionist Agent

**File:** `backend/agents/receptionist_agent.py`

### Purpose
Handles patient intake at the front desk: identify returning patients or collect information to register new ones. Also displays patient info (email, phone, doctor, allergies) when staff ask.

### Graph Flow

```
identify_patient
    │ [short-circuit: if patient_id already in state, skip search]
    │
    ├─ returning (is_new_patient = False) ──► fetch_patient_record ──► END
    │
    └─ new (is_new_patient = True)
         │
         ▼
       collect_info ◄──────────────────────┐
         │                                 │ (loop back if fields missing)
         ▼                                 │
       validate_info ── needs_more_info ───┘
         │
         ├─ ready_to_register ──► register_patient ──► END
         └─ escalate (3 failures) ──────────────────► END
```

### Node Details

#### `identify_patient`
- **Short-circuit:** if `patient_id` is already in state and `is_new_patient is False`, returns immediately without searching (avoids re-identifying during same thread)
- Calls `search_patients` tool with name/phone extracted from the message
- LLM interprets search results: 1 match = returning, 0 matches = new, multiple = ask staff to pick
- Sets `is_new_patient`, `patient_id`, `patient_name` in state

#### `fetch_patient_record`
- Calls `get_patient` tool with the `patient_id` from state
- Formats a summary card for the receptionist: name, age, phone, doctor, allergies, conditions
- **Also stores `pending_followup_date` in state** for downstream Notification / Scheduling agents

#### `collect_info`
- Multi-turn conversation to collect required fields:
  - `full_name`, `date_of_birth`, `sex`, `phone`, `assigned_doctor_id`
- Uses `get_doctors_list` tool to show available doctors
- Extracts phone and date via regex from message history

#### `validate_info`
- Checks all required fields are present
- If missing: returns which fields are needed, increments `registration_attempts`
- After 3 failures: escalates to human

#### `register_patient`
- Calls `create_patient` tool
- Handles duplicate phone (patient already exists → treat as returning)
- Returns patient ID and confirmation message

### Tools Used
- `search_patients` — search by name or phone
- `get_patient` — fetch full record by ID
- `get_doctors_list` — list active doctors for assignment
- `create_patient` — register new patient in MongoDB

---

## Agent 2 — RAG Agent

**File:** `backend/agents/rag_agent.py`

### Purpose
Answers clinical questions about patient history using a **ReAct (Reason + Act) loop**. It can call multiple tools in sequence, reasoning about what it knows before answering.

### Graph Flow

```
think_and_act
    │
    ├─ tool_call ──► run_tool ──────────────► think_and_act (loop)
    │                                               │
    └─ final_answer ──────────────────────────────► format_answer ──► END

    (loop guard: max 5 tool calls)
```

### ReAct Loop Explained

```
Iteration 1: "What medications has Priya been on?"
  think_and_act → LLM decides to call rag_query("medications", "PT92D3B32E")
  run_tool → executes rag_query → returns answer + sources

Iteration 2:
  think_and_act → LLM has answer, no more tool calls needed
  → route_after_think returns "format_answer"

format_answer → appends source citations to response
```

### Node Details

#### `think_and_act`
- Binds tools to LLM: `llm_with_tools = _llm.bind_tools(tools)`
- Sends full message history to LLM
- If LLM returns tool calls → intent = "tool_call"
- If LLM returns text answer → intent = "final_answer"
- Loop guard: if `tool_calls_made >= 5` → force "final_answer"

#### `run_tool`
- Dispatches all tool calls in parallel using `asyncio.gather`
- Returns `ToolMessage` for each call (LangChain format)
- Collects `rag_sources` from tool results for citation

#### `format_answer`
- If forced answer (loop guard hit): assembles answer from tool results
- If normal answer: appends source visit IDs as citations

### API Response for RAG queries
When `current_agent == "RAGAgent"`, the `/agents/chat` response includes:
```json
{
  "sources": [{"visit_id": "...", "visit_date": "...", "diagnosis": "...", "rerank_score": 0.92}],
  "cached": false,
  "retrieval_count": 8
}
```

### Tools Used
- `rag_query(query, patient_id)` — hybrid search (vector + BM25) + CrossEncoder reranking + GPT synthesis
- `previsit_brief(patient_id)` — structured pre-visit summary covering conditions, meds, alerts

### Rules (System Prompt)
```
1. NEVER add clinical knowledge not present in tool results
2. If records don't contain the answer, say so — do NOT guess
3. Always cite source visit IDs
4. Use clinical terminology for a medical audience
5. If answer is in tool results, do NOT call more tools
```

---

## Agent 3 — Scheduling Agent

**File:** `backend/agents/scheduling_agent.py`

### Purpose
Manages the complete appointment booking lifecycle — from slot checking to patient confirmation — including a **pause-and-resume** pattern where the graph waits for the patient to reply.

### Graph Flow

```
extract_appointment_details
    │
    ├─ abort (missing data) ──────────────────────────────────────────► END
    │
    ▼
check_slot_availability
    │
    ├─ slot_conflict ─────────────────────────────────────────────────► END
    │
    ▼
confirm_booking (insert into `appointments` collection + send confirmation email)
    │
    ▼
send_reminder (send reminder email to patient)
    │
    ▼
wait_for_confirmation ◄─── INTERRUPT: graph pauses here ───────────────┐
    │                                                                   │
    ▼                        (webhook resumes with patient reply)       │
classify_response                                                       │
    │                                                                   │
    ├─ "confirmed" ──────────────► send_confirmation_email ──────────► END
    │
    ├─ "declined" + retries left ► offer_alternatives ──► classify_response (loop)
    │
    ├─ "declined" + no retries ──► notify_doctor_of_decline ──────────► END
    │
    └─ "unclear" ────────────────► ask_clarification ──► classify_response (loop)
```

### The Interrupt/Resume Pattern

This is the most important aspect of the Scheduling Agent. It uses LangGraph's `interrupt()` to **pause the graph** and wait for an external event (patient reply):

```python
async def wait_for_confirmation(state: AgentState) -> dict:
    patient_reply = interrupt("Waiting for patient confirmation via webhook")
    # Execution pauses here. State is saved to Supabase.
    # When the webhook fires, execution resumes from this line.
    return {"messages": [HumanMessage(content=str(patient_reply))]}
```

**Without Supabase:** The graph cannot resume because the state is gone. The interrupt is only possible with a persistent checkpointer.

**How the webhook resumes:**

```python
# api/routes/agents.py — POST /agents/webhook
result = await graph.ainvoke(
    Command(resume=request.payload),  # Patient's reply text
    config={"configurable": {"thread_id": request.thread_id}}
)
```

### Node Details

#### `extract_appointment_details`
- Validates that `appointment_date` is in state
- If missing: sets intent = "abort"

#### `check_slot_availability`
- Queries `appointments` collection for conflicts on same doctor/date/slot

#### `confirm_booking`
- Inserts appointment document into `appointments` collection
- Sends confirmation email via Notification Agent's `compose_email` + `send_email`
- Returns booking confirmation to staff

#### `classify_response`
- Single LLM call to classify patient's reply as: `confirmed` | `declined` | `unclear`

#### `offer_alternatives`
- Sends rescheduling email to patient
- Pauses again with `interrupt()` for new patient reply
- Increments `scheduling_retry_count` (max 3)

#### `notify_doctor_of_decline`
- Updates appointment status to "declined" in MongoDB
- Sends plain-text email to the assigned doctor

---

## Agent 4 — Notification Agent

**File:** `backend/agents/notification_agent.py`

### Purpose
Composes professional clinic emails using an LLM and delivers them via SMTP with automatic retry (max 3 attempts). Triggered **only when staff explicitly asks to send** a notification.

### Graph Flow

```
compose_email (LLM writes the email body)
    │
    ▼
send_email ──────────────────────────────────────────────────────► log_result ──► END
    │
    └─ SMTP failure + retries remaining ──► send_email (retry loop, max 3)
```

### Node Details

#### `compose_email`
- LLM writes a 3-5 sentence professional email
- Context includes: `patient_name`, `appointment_date`, `doctor_name`, `staff_name`, `pending_followup_date`
- `pending_followup_date` is sourced from state (set by `fetch_patient_record`) — ensures accurate dates without re-fetching
- Strictly no clinical data in emails (allergies, diagnoses, medications forbidden)
- Email closes with: "Warm regards, ClinicCare Team"

```python
EMAIL_SUBJECTS = {
    "reminder":      "Appointment Reminder — ClinicCare",
    "confirmation":  "Appointment Confirmed — ClinicCare",
    "cancellation":  "Appointment Update — ClinicCare",
    "alert":         "Important Update from ClinicCare",
    "rescheduling":  "New Appointment Slot — ClinicCare",
    "followup":      "Follow-up Appointment — ClinicCare",
}
```

#### `send_email`
- Sends via SMTP (Gmail by default, configured in `.env`)
- Uses `aiosmtplib` for async SMTP
- Port 465 → `use_tls=True`; Port 587 → `start_tls=True`
- Exponential backoff between retries: `sleep(2 ** (attempt - 1))`
- After 3 failures: logs error, returns failure message to staff

#### `log_result`
- Structured log of success or failure
- No state changes — audit trail only

### Called by Other Agents
The Notification Agent's `compose_email` and `send_email` functions are **directly called** by the Scheduling Agent for confirmation and reminder emails. The Notification Agent node in the graph is for standalone notification requests from staff.

---

## Agent 5 — Calendar Agent

**File:** `backend/agents/calendar_agent.py`

### Purpose
Queries and manages the existing clinic schedule: appointments and pending follow-ups. Responds to questions like "Who comes in this week?", "Follow-ups for today", or "Cancel appointment X".

### Routing Triggers (Supervisor → CALENDAR)
- "Are there any follow-ups today?"
- "What appointments do we have this week?"
- "Show me the schedule for 25 March"
- "Does patient X have any upcoming appointments?"
- "Cancel/delete appointment on 25 March"
- Any question about **existing** bookings or scheduled dates

### Doctor Scoping

When `staff_role == "doctor"`, all queries are automatically scoped to that doctor's own patients:

```python
is_doctor = state.get("staff_role") == "doctor"
doctor_scope_id = state.get("staff_id") if is_doctor else None

# Applied to appointments query:
if doctor_scope_id:
    appt_filter["doctor_id"] = doctor_scope_id

# Applied to follow-ups query:
if doctor_scope_id:
    followup_filter["personal.assigned_doctor_id"] = doctor_scope_id
```

**Admin access is unscoped** — admins see all doctors' appointments and follow-ups.

### Query Capabilities

| Query type | How it works |
|---|---|
| Today's schedule | `appointment_date = today` or `pending_followup_date = today` |
| Week schedule | `appointment_date` in `[monday, sunday]` |
| By date | Exact date match |
| By patient | `patient_id` or `patient_name` regex match |
| By doctor (admin) | `doctor_id` exact match (no scope restriction for admin) |
| Cancel appointment | `appointments.update_one({_id}, {status: "cancelled"})` |
| Cancel follow-up | `patients.update_one({_id}, {$unset: {pending_followup_date}})` |

---

## Tools

### Patient Tools — `backend/tools/patient_tools.py`

Built at startup with `create_patient_tools(db)`. Injected into Receptionist Agent nodes.

| Tool | Args | Returns | Used by |
|---|---|---|---|
| `search_patients` | `query: str` | `{results, count}` | Receptionist |
| `get_patient` | `patient_id: str` | Full patient record dict | Receptionist |
| `get_doctors_list` | — | `{doctors: [{id, name, specialization}]}` | Receptionist |
| `create_patient` | name, dob, sex, phone, doctor_id, ... | `{patient_id, name}` or `{error}` | Receptionist |

### RAG Tools — `backend/tools/rag_tools.py`

Built at startup with `create_rag_tools(db, redis_client)`. Injected into RAG Agent nodes.

| Tool | Args | Returns | Used by |
|---|---|---|---|
| `rag_query` | `query: str, patient_id: str` | `{answer, sources, cached}` | RAG Agent |
| `previsit_brief` | `patient_id: str` | `{brief, sources, cached}` | RAG Agent |

Both tools wrap `RAGService` which runs:
```
HybridRetriever (vector + BM25, RRF fusion)
  → CrossEncoderReranker (top 10 → top 4)
  → GPT synthesis (clinical answer)
  → Redis cache (1hr TTL, key = sha256(query + patient_id))
```

---

## API Endpoints

**File:** `backend/api/routes/agents.py`

### `POST /api/agents/chat`

Main entry point for staff messages.

**Auth:** JWT — receptionist, doctor, or admin. Role determines which agents are reachable.

```json
Request:
{
  "message": "Are there any follow-ups today?",
  "thread_id": null,        // null = new conversation, UUID = continue existing
  "patient_id": null        // optional pre-populate patient context
}

Response:
{
  "thread_id": "316efeae-96b4-45f5-90ad-ef47aafc4cb0",
  "response": "Schedule on 2026-03-20 (2 events):\n\n• FOLLOW-UP — Ajay Varma...",
  "current_agent": "CalendarAgent",
  "patient_id": null,
  "sources": [],
  "cached": false,
  "retrieval_count": 0
}
```

When `current_agent` is `RAGAgent`, `sources`, `cached`, and `retrieval_count` are populated:
```json
{
  "sources": [{"visit_id": "...", "visit_date": "2026-03-20", "diagnosis": "...", "rerank_score": 0.91}],
  "cached": false,
  "retrieval_count": 8
}
```

**Thread resumption:** For existing threads, only the new message is sent to the graph. LangGraph loads the full state from Supabase using `thread_id`.

### `POST /api/agents/webhook`

Resumes a suspended Scheduling Agent graph with an external event (patient reply).

```json
Request headers:  X-Webhook-Secret: <secret>
Request body:
{
  "thread_id": "316efeae-...",
  "event_type": "patient_reply",   // patient_reply | cron_reminder | cron_timeout
  "payload": "Yes, I confirm the appointment"
}
```

**Auth:** Shared secret header (`X-Webhook-Secret`), not JWT. Called by cron jobs and patient reply handlers — not humans.

### `GET /api/agents/thread/{thread_id}`

Fetch conversation history for a thread. Used by frontend to display previous messages on page load.

```json
Response:
{
  "thread_id": "316efeae-...",
  "messages": [
    {"role": "human", "content": "Check in Priya Sharma"},
    {"role": "ai",    "content": "✓ Returning patient confirmed..."}
  ],
  "current_agent": "RECEPTIONIST"
}
```

**Auth:** Any staff JWT (receptionist, doctor, admin).

---

## Code Flow — Request to Response

### Example: Doctor queries calendar — "Are there any follow-ups today?"

```
1. POST /api/agents/chat
   │  message = "Are there any follow-ups today?"
   │  JWT role = "doctor", staff_id = "doc_001"
   │
2. agents.py — agent_chat()
   │  thread_id generated
   │  initial_state built with staff_role="doctor", staff_id="doc_001"
   │  graph.ainvoke(initial_state, config={thread_id})
   │
3. supervisor_node()
   │  LLM: classify "follow-ups today"
   │  → {agent: "CALENDAR", intent: "query_followups", confidence: 0.95}
   │
4. route_to_agent()
   │  staff_role = "doctor", agent = "CALENDAR" → allowed
   │  → "calendar_agent"
   │
5. calendar_agent(state, db=db)
   │  is_doctor = True → doctor_scope_id = "doc_001"
   │  followup_filter = {"personal.assigned_doctor_id": "doc_001",
   │                     "metadata.pending_followup_date": today}
   │  MongoDB query → returns Ajay Varma follow-up
   │
6. Response:
   {
     "thread_id": "...",
     "response": "Follow-ups today (1):\n\n• Ajay Varma | 2026-03-20 | Dr. Anika Sharma",
     "current_agent": "CALENDAR"
   }
```

### Example: "Check in patient Priya Sharma" (Receptionist)

```
1. POST /api/agents/chat
   │  message = "Check in Priya Sharma", role = "receptionist"
   │
2. supervisor → RECEPTIONIST (confidence: 0.97)
   │
3. route_to_agent() → "receptionist_agent" → identify_patient
   │
4. identify_patient
   │  search_patients("Priya Sharma") → 1 result found
   │  is_new_patient = False, patient_id = "PT92D3B32E"
   │
5. fetch_patient_record
   │  get_patient("PT92D3B32E") → full record
   │  state updated: patient_email, pending_followup_date, assigned_doctor_name
   │  formats summary card
   │
6. Response: "✓ Returning patient confirmed: Priya Sharma | Age: 55..."
```

### Example: Scheduling with patient confirmation

```
Turn 1 — Staff: "Book Priya PT92D3B32E for follow-up on 2026-04-15 at 10:30 AM"
  supervisor → SCHEDULING
  extract_appointment_details → validates date is set
  check_slot_availability → no conflict found
  confirm_booking → inserts appointment to MongoDB + sends confirmation email
  send_reminder → sends reminder email to patient
  wait_for_confirmation → graph PAUSES (interrupt)

  State saved to Supabase. Thread suspended.
  Response to staff: "Appointment booked. Waiting for patient confirmation."

[Patient receives email, clicks reply → webhook fires]

POST /api/agents/webhook
  thread_id = "316efeae-..."
  payload = "Yes I confirm"

  graph.ainvoke(Command(resume="Yes I confirm"), config={thread_id})
  wait_for_confirmation resumes with patient_reply = "Yes I confirm"
  classify_response → LLM → "confirmed"
  send_confirmation_email → updates MongoDB status, sends confirmation email
  → END
```

---

## EURI Compatibility Fix

**File:** `backend/core/llm.py`

### Problem

LangChain 1.x converts `max_tokens` → `max_completion_tokens` in the API request (new OpenAI format). EURI API only understands `max_tokens` (old format) and defaults the unset field to 100,000 — then rejects its own default (model limit: 16,384).

```
LangChain sends:  { max_completion_tokens: 4096 }   ← EURI ignores this
EURI defaults:    max_tokens = 100000               ← EURI rejects this
Error:            "400 max_tokens is too large: 100000"
```

### Fix

A custom `httpx` transport intercepts every outbound request before it reaches EURI:

```python
class _EURIFixTransport(httpx.AsyncBaseTransport):
    async def handle_async_request(self, request):
        body = json.loads(request.content)

        if "max_completion_tokens" in body:
            body["max_tokens"] = body.pop("max_completion_tokens")  # rename
        elif "max_tokens" not in body:
            body["max_tokens"] = 4096  # safe default

        # Recalculate Content-Length for modified body
        new_content = json.dumps(body).encode()
        headers = [(k,v) for k,v in request.headers.raw if k.lower() != b"content-length"]
        headers.append((b"content-length", str(len(new_content)).encode()))

        request = httpx.Request(method, url, headers=headers, content=new_content)
        return await self._wrapped.handle_async_request(request)
```

All agents use `make_chat_llm()` from `backend/core/llm.py` instead of constructing `ChatOpenAI` directly. The fix is applied once in the factory, not in each agent.
