# ClinicCare V2 — Agent System: Functions, State & Interview Guide

---

## Table of Contents
1. [System Architecture Overview](#1-system-architecture-overview)
2. [AgentState — Shared State TypedDict](#2-agentstate--shared-state-typedict)
3. [Graph Construction — graph.py](#3-graph-construction--graphpy)
4. [Supervisor Agent — supervisor.py](#4-supervisor-agent--supervisorpy)
5. [Receptionist Agent — receptionist_agent.py](#5-receptionist-agent--receptionist_agentpy)
6. [RAG Agent — rag_agent.py](#6-rag-agent--rag_agentpy)
7. [Scheduling Agent — scheduling_agent.py](#7-scheduling-agent--scheduling_agentpy)
8. [Notification Agent — notification_agent.py](#8-notification-agent--notification_agentpy)
9. [Calendar Agent — calendar_agent.py](#9-calendar-agent--calendar_agentpy)
10. [State Flow Diagrams](#10-state-flow-diagrams)
11. [Error Handling & State Recovery](#11-error-handling--state-recovery)
12. [Interview Questions & Answers](#12-interview-questions--answers)

---

## 1. System Architecture Overview

```
User message → POST /api/agents/chat
                       │
                       ▼
              supervisor_node            ← classifies intent
                       │
          ┌────────────┼─────────────────────────┐
          ▼            ▼            ▼             ▼
  receptionist_agent  rag_agent  scheduling_agent  calendar_agent
          │                            │
          │                     confirm_booking → notification_agent
          ▼
    register_patient
```

**4 specialized agents + 1 supervisor + 1 fallback**

All agents share one `AgentState` TypedDict. Every message turn runs:
`START → supervisor → [agent subgraph] → END`

State is persisted after every node via **PostgresSaver** (Supabase).
Falls back to **MemorySaver** (in-process dict) if Supabase is unavailable.

---

## 2. AgentState — Shared State TypedDict

**File:** `backend/agents/state.py`

Every field is accessible to every agent at every node. The state is the single source of truth for the entire conversation.

### Field Groups

#### Conversation
| Field | Type | Purpose |
|-------|------|---------|
| `messages` | `Annotated[list, add_messages]` | Full message history. Uses **add_messages reducer** — new messages APPEND, never overwrite. BaseMessage subclasses: HumanMessage, AIMessage, ToolMessage |

#### Routing & Control
| Field | Type | Purpose |
|-------|------|---------|
| `current_agent` | `str` | Which agent is active: RECEPTIONIST / RAG_AGENT / SCHEDULING / NOTIFICATION / CALENDAR / UNKNOWN |
| `intent` | `str` | Classified intent from supervisor: `book_appointment`, `query_schedule`, etc. |
| `confidence` | `float` | 0.0–1.0. Below 0.70 → fallback node triggers |
| `fallback_reason` | `Optional[str]` | Why fallback triggered: `low_confidence` / `tool_error` / `llm_timeout` / `parse_error` |

#### Staff Context
| Field | Type | Purpose |
|-------|------|---------|
| `staff_id` | `str` | JWT user ID — used for doctor scoping in calendar |
| `staff_role` | `str` | `receptionist` / `admin` / `doctor` — controls which agents they can access |

#### Patient Context
| Field | Type | Purpose |
|-------|------|---------|
| `patient_id` | `Optional[str]` | MongoDB _id (e.g. PT92D3B32E) — set by receptionist, read by all others |
| `patient_name` | `Optional[str]` | Human-readable name — used in email composition |
| `patient_email` | `Optional[str]` | For notification emails |
| `is_new_patient` | `Optional[bool]` | Controls receptionist branch: new → collect_info, returning → fetch_patient_record |
| `assigned_doctor_id` | `Optional[str]` | Linked doctor — used by scheduling to look up slots |

#### Registration Context
| Field | Type | Purpose |
|-------|------|---------|
| `collected_fields` | `Optional[dict]` | Partially collected info during new patient registration |
| `registration_attempts` | `int` | Validation failure counter — hits 3 → escalate to human |

#### RAG Context
| Field | Type | Purpose |
|-------|------|---------|
| `rag_query` | `Optional[str]` | The clinical question |
| `rag_answer` | `Optional[str]` | Final synthesized answer |
| `rag_sources` | `List[dict]` | Source visit IDs for citations |
| `tool_calls_made` | `int` | ReAct loop guard — max 5, then force final answer |

#### Scheduling Context
| Field | Type | Purpose |
|-------|------|---------|
| `appointment_date` | `Optional[str]` | ISO date: `"2026-04-15"` |
| `appointment_slot` | `Optional[str]` | Time slot: `"10:30 AM"` |
| `confirmation_status` | `Optional[str]` | `confirmed` / `declined` / `unclear` / `timeout` |
| `scheduling_retry_count` | `int` | Max 3 reschedule attempts before closing |

#### Notification Context
| Field | Type | Purpose |
|-------|------|---------|
| `email_type` | `Optional[str]` | `reminder` / `confirmation` / `cancellation` / `rescheduling` |
| `email_body` | `Optional[str]` | LLM-composed email content |
| `email_sent` | `bool` | Idempotency guard — prevents double-send |
| `email_attempt` | `int` | Retry counter (max 3, exponential backoff) |

#### Error Tracking
| Field | Type | Purpose |
|-------|------|---------|
| `error` | `Optional[str]` | Last error message — never shown to user, only used for routing decisions |
| `error_count` | `int` | Consecutive error count |

### Why add_messages reducer?
```python
messages: Annotated[list, add_messages]
```
Without this, each node's return dict would REPLACE the messages list. With `add_messages`, new messages are APPENDED. This is critical because:
- Multiple agents contribute messages across a conversation turn
- The LLM needs the full history to maintain context
- Message history is never lost between nodes

### State Persistence
After every node execution, LangGraph serialises the entire `AgentState` dict to Postgres (Supabase). All fields must be JSON-serialisable — no raw Python objects or datetime objects (must use ISO strings).

---

## 3. Graph Construction — graph.py

**File:** `backend/agents/graph.py`

### `build_graph(db, redis_client) → compiled_graph`
Main function called at FastAPI startup. Does three things:

1. **Creates tools** — `create_patient_tools(db)` and `create_rag_tools(db, redis_client)` return LangChain tool lists injected into agent nodes via `_wrap()`

2. **Registers all nodes** — `StateGraph(AgentState)` then `graph.add_node(name, fn)` for every node across all agents

3. **Defines edges** — both fixed edges (`add_edge`) and conditional edges (`add_conditional_edges`)

### `_wrap(node_fn, **kwargs)`
A factory function that injects dependencies (db, tools) into node functions:
```python
def _wrap(node_fn, **kwargs):
    async def wrapped(state: AgentState) -> dict:
        return await node_fn(state, **kwargs)
    return wrapped
```
This keeps node functions clean — they take `(state, db)` or `(state, tools)` as explicit args. LangGraph only calls `fn(state)`, so `_wrap` bridges the gap.

### `_build_checkpointer()`
Attempts PostgresSaver (Supabase) first:
- Resolves IPv4 explicitly (Supabase DNS returns IPv6 on some networks, psycopg on Windows can't connect via IPv6 on port 5432)
- If connection fails → auto-fallback to MemorySaver
- Logs checkpointer mode at startup: `mode=postgres` or `mode=memory`

### Edge Map (simplified)
```
START → supervisor
supervisor →(conditional)→ identify_patient | think_and_act | extract_appointment_details
                           | compose_email  | calendar_agent | fallback

identify_patient →(is_new)→ collect_info | fetch_patient_record
collect_info → validate_info →(missing)→ collect_info (loop)
                              →(ready)→ register_patient → END

think_and_act →(tool_call)→ run_tool → think_and_act (loop)
             →(final)→ format_answer → END

extract_appointment_details →(abort)→ END
                            →(continue)→ check_slot_availability
                                        →(proceed)→ confirm_booking → send_reminder
                                                  → wait_for_confirmation → classify_response
                                                    →(confirmed)→ send_confirmation_email → END
                                                    →(declined)→ notify_doctor_of_decline → END
                                                    →(unclear)→ ask_clarification → classify_response (loop)

compose_email → send_email →(retry)→ send_email (loop, max 3)
                           →(done)→ log_result → END
```

---

## 4. Supervisor Agent — supervisor.py

**File:** `backend/agents/supervisor.py`

The entry point for every message. Routes to the correct agent.

### `supervisor_node(state) → dict`
**What it does:**
1. Takes the last user message
2. Builds context block from last 4 messages (so short follow-ups like "for next month?" resolve correctly)
3. Calls `_llm.ainvoke()` with the `SUPERVISOR_SYSTEM_PROMPT` + context + current message
4. LLM returns JSON: `{"agent": "CALENDAR", "intent": "query_schedule", "confidence": 0.95}`
5. Returns `current_agent`, `intent`, `confidence` to state

**State updated:**
```python
{"current_agent": "SCHEDULING", "intent": "book_appointment", "confidence": 0.95}
```

**Error handling:**
- `JSONDecodeError` → returns `current_agent="UNKNOWN"`, `confidence=0.0`, `fallback_reason="parse_error"`
- Any other exception → `fallback_reason="llm_timeout"`

### `route_to_agent(state) → str`
**Conditional edge function** — maps `current_agent` to a graph node name. Also enforces role restrictions:

| Staff Role | Allowed Agents | Blocked Agents |
|-----------|----------------|----------------|
| `doctor` | RAG_AGENT, CALENDAR | RECEPTIONIST, SCHEDULING, NOTIFICATION |
| `receptionist` | RECEPTIONIST, SCHEDULING, NOTIFICATION, CALENDAR | RAG_AGENT |
| `admin` | CALENDAR only | Everything else |

Special case: if doctor routes to RECEPTIONIST, it's re-routed to RAG_AGENT (doctor wants clinical info, not admin intake).

Confidence below 0.70 → always routes to `fallback`.

### `fallback_node(state) → dict`
Returns a role-appropriate help message. Admins get calendar-specific suggestions. Doctors get clinical + schedule help. Others get a general menu.

**State updated:**
```python
{"messages": [AIMessage(content="...")], "current_agent": "fallback", "error_count": n+1}
```

### `SUPERVISOR_SYSTEM_PROMPT`
Defines all agent routing rules with examples. Key design decisions:
- "Yes, register [name]" → always RECEPTIONIST
- "Reschedule/change/move appointment" → always SCHEDULING
- Counting appointments → CALENDAR (not UNKNOWN)
- Short follow-ups ("for next month?") with prior schedule context → CALENDAR

---

## 5. Receptionist Agent — receptionist_agent.py

**File:** `backend/agents/receptionist_agent.py`

Handles patient intake — both returning and new patient registration.

**Graph flow:**
```
identify_patient → [new] → collect_info → validate_info → register_patient
                → [returning] → fetch_patient_record
```

### `identify_patient(state, tools) → dict`

**What it does:**
1. Checks if `patient_id` already exists in state — if yes, skip search (handles follow-up queries after check-in)
2. Binds `search_patients` tool to LLM
3. LLM calls `search_patients(query)` with the name/phone from message
4. Interprets tool result: 1 match → returning, multiple → lists top 3, 0 → new
5. Extracts `patient_id` and `patient_name` from tool result if exactly 1 match

**State updated:**
```python
{"messages": [...], "is_new_patient": True/False, "patient_id": "...", "patient_name": "..."}
```

**Error/edge cases:**
- No tool call from LLM → defaults `is_new_patient=True` (safe default: try registration)
- Tool result parsing fails → `patient_id` stays None, patient is treated as new

### `route_after_identify(state) → str`
```python
"collect_info" if is_new_patient else "fetch_patient_record"
```

### `fetch_patient_record(state, tools) → dict`

**What it does:**
Calls `get_patient(patient_id)` tool and formats a staff-facing summary with name, age, phone, doctor, last visit, allergies, chronic conditions.

**State updated:**
```python
{
    "messages": [AIMessage(content="✓ Returning patient confirmed:\n...")],
    "patient_email": "...", "patient_phone": "...",
    "assigned_doctor_id": "...", "assigned_doctor_name": "...",
    "pending_followup_date": "...",
}
```

**Error case:**
- `patient_id` is None in state → returns error message, sets `error="missing_patient_id"` in state
- Tool returns error → surfaces message to user, sets `error` field

### `collect_info(state, tools) → dict`

**What it does:**
Multi-turn LLM conversation to collect required registration fields **one at a time**.

The `COLLECT_INFO_PROMPT` instructs the LLM to:
1. Look at `collected_fields` dict passed in the prompt
2. Ask for exactly ONE missing field
3. When asking about doctor → call `get_doctors_list` tool first
4. When all fields collected → respond "All information collected. Ready to register."

After each turn, `_extract_fields_from_messages()` scans the conversation for:
- 10-digit phone numbers (regex: `\b(\d{10})\b`)
- Dates in YYYY-MM-DD format
- Sex keywords (male/female/other/M/F/O)

**State updated:**
```python
{"messages": [...], "collected_fields": {"phone": "9876543210", "date_of_birth": "1990-05-15", ...}}
```

### `validate_info(state, tools) → dict`

**What it does:**
Checks `collected_fields` against `REQUIRED_FIELDS = ["full_name", "date_of_birth", "sex", "phone", "assigned_doctor_id"]`.

Three outcomes:
- All present → `intent="ready_to_register"`
- Missing fields → lists them, increments `registration_attempts`, `intent="needs_more_info"`
- `registration_attempts >= 3` → escalate message, `intent="escalate"`

**State updated:**
```python
{"intent": "ready_to_register" | "needs_more_info" | "escalate", "registration_attempts": n}
```

### `route_after_validate(state) → str`
```python
"register_patient" if intent == "ready_to_register"
"__end__"          if intent == "escalate"
"collect_info"     otherwise  # loops back
```

### `register_patient(state, tools) → dict`

**What it does:**
Calls `create_patient` tool with all collected fields.

**Special case — duplicate phone:**
If `result["error_type"] == "duplicate"`, that phone already exists → patient is returning, not new. Sets `is_new_patient=False`, `intent="lookup_existing"`.

**Success:** Returns confirmation message + patient ID. Also offers to book appointment.

**State updated (success):**
```python
{"messages": [...], "patient_id": "PT92D3B32E", "patient_name": "Akshay Kumar", "is_new_patient": False}
```

---

## 6. RAG Agent — rag_agent.py

**File:** `backend/agents/rag_agent.py`

Implements a **ReAct loop** (Reason + Act) for clinical history queries.

**Tools available:**
- `lookup_patient_by_name(name)` → resolves name to `patient_id`
- `rag_query(query, patient_id)` → hybrid vector+BM25 retrieval + Cohere rerank + GPT synthesis
- `previsit_brief(patient_id)` → structured pre-visit clinical summary

### `think_and_act(state, tools) → dict`

**What it does:**
1. Checks `tool_calls_made >= MAX_TOOL_CALLS (5)` → if yes, forces final answer (loop guard)
2. Invokes LLM with full message history + RAG system prompt
3. If LLM returns tool calls → returns `intent="tool_call"` → routes to `run_tool`
4. If LLM returns text → returns `intent="final_answer"`, stores answer in `rag_answer`

**Why the loop guard?**
Without it, a confused LLM could repeatedly call tools without ever answering. After 5 calls, `format_answer` is forced to synthesize from whatever data was collected.

**State updated:**
```python
{"messages": [response], "intent": "tool_call" | "final_answer", "rag_answer": "..."}
```

### `route_after_think(state) → str`
```python
"format_answer" if intent in ("final_answer", "force_final_answer")
"run_tool"      otherwise
```

### `run_tool(state, tools) → dict`

**What it does:**
Executes all tool calls from the last LLM message **concurrently** using `asyncio.gather()`. Each tool runs in parallel for minimum latency.

For each tool call:
- Finds matching tool by name
- Calls `tool_fn.ainvoke(call["args"])`
- Wraps result in `ToolMessage`
- If tool not found or raises → returns `{"error": "..."}` as ToolMessage (never crashes the graph)

Also accumulates `rag_sources` from any tool result that contains a `"sources"` key.

**State updated:**
```python
{
    "messages": [ToolMessage(...), ...],
    "tool_calls_made": n + len(tool_calls),
    "rag_sources": [...],
    "intent": "continue",
}
```

### `format_answer(state) → dict`

**What it does:**
Post-processes the final answer. Two paths:

1. **`force_final_answer`** (loop guard triggered): Collects all `"answer"` keys from ToolMessage history and synthesizes a response
2. **Normal path**: Appends source citations if `rag_sources` contains IDs not already in the last message

**State updated:**
```python
{"messages": [AIMessage(content="...answer...\n\n*Sources: VIS001, VIS002*")]}
```

---

## 7. Scheduling Agent — scheduling_agent.py

**File:** `backend/agents/scheduling_agent.py`

The most complex agent. Manages full appointment booking and rescheduling lifecycle.

**Graph flow:**
```
extract_appointment_details
  → [abort/slot_selection] → END
  → [continue] → check_slot_availability
                   → [slot_conflict] → END
                   → [proceed] → confirm_booking → send_reminder → wait_for_confirmation
                                                  → classify_response
                                                    → send_confirmation_email / offer_alternatives
                                                      / ask_clarification / notify_doctor_of_decline
```

### `extract_appointment_details(state, db) → dict`

**The main entry function.** Multi-purpose — handles both new bookings and rescheduling.

**Step-by-step flow:**

**Step 1 — LLM extracts from message:**
```python
parsed = json.loads(llm_response)
# Fields: appointment_date, appointment_slot, followup_reason,
# patient_name_in_message, doctor_name_in_message,
# is_reschedule, old_appointment_date
```
Strips markdown fences from LLM response before JSON parsing (LLMs sometimes wrap in ```json).

**Step 2 — Patient resolution:**
- If `patient_id` already in state → skip DB lookup
- Otherwise: search `db["patients"]` by name regex
- Not found → returns `__AGENT_UI__:{"type":"register_prompt","patient_name":"..."}` → frontend shows Yes/No card
- Found → extracts patient_id, email, assigned_doctor_id
- If doctor mentioned by name (e.g. "with Dr. Rohan") → resolves doctor from `db["users"]`

**Step 3 — Reschedule branch:**
If `is_reschedule=True`:
- Queries `db["appointments"]` for existing appointment by patient_id (+ old_date if provided)
- If found + new date provided → `$set {appointment_date, appointment_slot, status: "scheduled"}` → returns updated booking confirm card
- If found + no new date → asks "What date to move it to?"
- If not found → "No existing appointment to reschedule"

**Step 4 — Require date:**
If no appointment_date → asks politely "What date works best?"
Returns patient_id/name to state for next turn.

**Step 5 — Slot picker:**
If date provided but no slot → queries `db["appointments"]` for booked slots on that day/doctor → returns available slots as `__AGENT_UI__:{"type":"slot_picker",...}` → frontend shows clickable time cards.

**State updated (slot picker):**
```python
{
    "messages": [AIMessage(content="__AGENT_UI__:...")],
    "patient_id": "...", "patient_name": "...",
    "appointment_date": "2026-03-25",
    "intent": "slot_selection",   # → routes to END (waits for slot pick)
}
```

### `check_slot_availability(state, db) → dict`

Validates the selected slot:
1. If `MAX_PATIENTS_PER_DAY (10)` already booked → suggests next available day
2. If no slot specified → auto-assigns first available
3. If slot outside clinic hours → lists valid options
4. If slot already taken → lists alternatives

**State updated:**
```python
{"intent": "proceed" | "slot_conflict", "appointment_slot": "10:30 AM"}
```

### `confirm_booking(state, db) → dict`

Inserts into `db["appointments"]`:
```python
{
    "_id": "APT" + uuid.hex[:8],
    "patient_id", "patient_name", "doctor_id", "doctor_name",
    "appointment_date", "appointment_slot", "followup_reason",
    "status": "scheduled",
    "scheduling_thread_id": thread_id,
    "created_at": datetime.utcnow().isoformat(),
}
```
Then immediately calls `compose_email` + `send_email` for confirmation.
Returns `__AGENT_UI__:{"type":"booking_confirm",...}` → frontend shows booking card.

### `send_reminder(state) → dict`
Sends a reminder email (called after `confirm_booking`). Uses `reminder_sent` flag for idempotency — will not re-send if already sent.

### `wait_for_confirmation(state) → dict`
Uses **LangGraph's `interrupt()`** mechanism. Pauses the graph and waits for an external event (patient response via webhook or next user message). Returns when resumed.

### `classify_response(state) → dict`
Sends the patient's reply to LLM with `CLASSIFY_PROMPT`. Returns `confirmed | declined | unclear`.

### `route_after_classification(state) → str`
```
confirmed → send_confirmation_email
declined (retries < 3) → offer_alternatives
declined (retries >= 3) → notify_doctor_of_decline
unclear → ask_clarification
```

### `offer_alternatives(state) → dict`
Sends rescheduling email, increments `scheduling_retry_count`, clears `appointment_date`, uses `interrupt()` to wait for new preference.

### `notify_doctor_of_decline(state, db) → dict`
Updates appointment `status="declined"` in DB. Emails doctor directly via SMTP with action required notice.

---

## 8. Notification Agent — notification_agent.py

**File:** `backend/agents/notification_agent.py`

Standalone email composition and dispatch pipeline.

### `compose_email(state) → dict`

**What it does:**
1. Checks `patient_email` — returns error if missing
2. Infers `email_type` from `intent` using `_INTENT_TO_EMAIL_TYPE` map (fallback: `"alert"`)
3. Extracts last HumanMessage as `staff_context` — LLM can use it to include specific dates/changes the receptionist mentioned
4. Calls LLM with `EMAIL_COMPOSE_PROMPT` to write a 4–6 sentence professional email
5. Returns `email_body` in state

**STRICT RULES enforced by prompt:**
- No clinical data (diagnosis, medications, test results)
- No placeholder brackets like `[Doctor's Name]`
- Warm, professional tone — specific dates/times when available

**State updated:**
```python
{"email_body": "Dear Ajay Kumar,\n\nThis is a reminder...", "email_attempt": 1, "email_type": "reminder"}
```

### `send_email(state) → dict`

**What it does:**
1. Validates `email_body` and `patient_email` exist
2. Builds MIME message with subject from `EMAIL_SUBJECTS` map
3. Sends via aiosmtplib (async SMTP)
4. Port 465 → implicit TLS (`use_tls=True`); Port 587 → STARTTLS (`start_tls=True`)
5. On `SMTPException` → increments `email_attempt`, returns `intent="retry_email"` (triggers retry edge)
6. After 3 failures → returns `intent="give_up"` → routes to `log_result`

**Exponential backoff:**
```python
await asyncio.sleep(2 ** (attempt - 1))
# Attempt 1: no wait, Attempt 2: 2s, Attempt 3: 4s
```

**State updated (success):**
```python
{"email_sent": True, "email_attempt": 1, "messages": [AIMessage(content="✓ Confirmation email sent...")]}
```

### `route_after_send(state) → str`
```python
"send_email" if intent == "retry_email" else "log_result"
```

### `log_result(state) → dict`
Final node. Logs success or failure via structlog. Returns empty dict (no state change).

---

## 9. Calendar Agent — calendar_agent.py

**File:** `backend/agents/calendar_agent.py`

Handles all schedule reads and appointment cancellations.

### `calendar_dispatch(state, db) → dict`

Single entry point. Routes internally:
```python
if _is_cancel_request(message):
    return await _handle_cancel(...)
return await _handle_query(...)
```

`_is_cancel_request()` checks if any cancel keyword (`cancel`, `delete`, `remove`, `clear`, `drop`) appears in the message.

### `_handle_query(state, db, message) → dict`

**Step 1 — LLM extracts parameters:**
```python
params = {
    "date_start": "2026-03-24",
    "date_end": "2026-03-30",
    "patient_name": None,
    "doctor_name": None,
    "event_type": "both",   # "appointment" | "followup" | "both"
    "show_slots": False,
}
```
On LLM/parse failure → defaults to today's date, event_type="both" (graceful degradation).

**Step 2 — Doctor scoping:**
If `staff_role == "doctor"`, all MongoDB queries add `doctor_id = staff_id` filter. Doctors never see other doctors' schedules.

**Step 3 — MongoDB queries:**
- `db["appointments"]` for appointment type events
- `db["patients"]` for follow-up type events (via `metadata.pending_followup_date`)

**Step 4 — Markdown table:**
Collects all results as structured row dicts, sorts by date+time, renders as markdown table:
```markdown
| Type | Patient | Date | Time | Doctor | Status |
|------|---------|------|------|--------|--------|
| Appointment | Ajay Kumar | 2026-03-25 | 10:30 AM | Dr. Anika Sharma | Scheduled |
```
Frontend (ReactMarkdown + remark-gfm) renders this as a proper HTML table.

### `_handle_cancel(state, db, message) → dict`

**Step 1 — LLM extracts cancel parameters:**
```python
params = {"cancel_type": "appointment", "appointment_date": "2026-03-25",
          "patient_name": None, "appointment_id": None}
```

**Step 2 — Cancel appointment:**
Finds in `db["appointments"]` matching filter (id / date / patient), calls `$set {status: "cancelled"}`.

**Step 3 — Clear follow-up:**
If cancel_type includes followup, finds patient in `db["patients"]`, sets `metadata.pending_followup_date = None`.

**Error case:**
- Parse error → returns guidance message ("Please say: 'Cancel appointment on 25 March'")
- Not found → informs user nothing matched the filter

---

## 10. State Flow Diagrams

### New Patient Registration Flow
```
Message: "Register Priya Sharma"
→ supervisor: current_agent="RECEPTIONIST"
→ identify_patient: is_new_patient=True (no DB match)
→ collect_info: collected_fields={}
  ← AI: "What's Priya's date of birth?"
→ collect_info: collected_fields={"date_of_birth":"1995-05-15"}
  ← AI: "Got it. What's her phone number?"
→ collect_info: collected_fields={"date_of_birth":"...","phone":"9876543210"}
  ... (loops until all fields)
→ validate_info: intent="ready_to_register"
→ register_patient: patient_id="PT92D3B32E"
  ← AI: "✓ Priya Sharma registered! Would you like to book an appointment?"
```

### Appointment Booking Flow
```
Message: "Book appointment for Ajay Kumar with Dr. Anika on 25 March"
→ supervisor: current_agent="SCHEDULING", intent="book_appointment"
→ extract_appointment_details:
    patient found in DB → patient_id set
    doctor resolved from name → assigned_doctor_id set
    appointment_date="2026-03-25"
    no slot → returns slot_picker UI
→ END (waits for frontend slot click)

Frontend click: "10:30 AM"
→ supervisor → extract_appointment_details:
    appointment_slot="10:30 AM" now in state
→ check_slot_availability: slot is free → intent="proceed"
→ confirm_booking: inserts into db["appointments"], returns booking_confirm UI
→ send_reminder: sends confirmation email
→ wait_for_confirmation: interrupt() — pauses graph
```

### RAG Query Flow
```
Message: "What medications has Ajay Kumar been on?"
→ supervisor: current_agent="RAG_AGENT"
→ think_and_act:
    patient_id="unknown" in state, name mentioned
    → tool_call: lookup_patient_by_name("Ajay Kumar")
    → intent="tool_call"
→ run_tool: calls lookup_patient_by_name → returns patient_id="PT123"
    tool_calls_made=1
→ think_and_act:
    patient_id="PT123" now available
    → tool_call: rag_query("medications history", "PT123")
    → intent="tool_call"
→ run_tool: calls rag_query → returns answer + sources
    tool_calls_made=2, rag_sources=[{"visit_id":"VIS001"}]
→ think_and_act:
    answer in tool results → intent="final_answer"
→ format_answer: appends "*Sources: VIS001*"
→ END
```

---

## 11. Error Handling & State Recovery

### Supervisor Parse Error
**Trigger:** LLM returns non-JSON
```python
except json.JSONDecodeError:
    return {"current_agent": "UNKNOWN", "confidence": 0.0, "fallback_reason": "parse_error"}
```
→ Routes to `fallback_node` → shows "I had a temporary issue. Please try rephrasing."
`error_count` incremented in state. Graph ends cleanly.

### RAG Tool Error
**Trigger:** ChromaDB/OpenAI unavailable
```python
except Exception as e:
    return ToolMessage(content=json.dumps({"error": str(e)}), ...)
```
Tool error is returned as a ToolMessage (not raised). LLM sees the error in tool results and responds "I couldn't retrieve the records at this time." Graph never crashes.

### Scheduling — Patient Not Found
**Trigger:** Patient name not in MongoDB
```python
ui_payload = json.dumps({"type": "register_prompt", "patient_name": lookup_name})
return {"messages": [AIMessage(content=f"__AGENT_UI__:{ui_payload}")], "intent": "abort"}
```
Frontend shows Yes/No registration card. Graph ends. Next message re-enters with "Yes, register [name]" → supervisor routes to RECEPTIONIST.

### Registration Max Attempts
**Trigger:** `registration_attempts >= 3`
```python
return {"intent": "escalate", "error": "max_validation_attempts"}
```
→ `route_after_validate` returns `"__end__"` → graph ends with escalation message to human staff.

### Email All Retries Failed
**Trigger:** SMTP errors on all 3 attempts
```python
return {"email_sent": False, "intent": "give_up", "error": "Email failed after 3 attempts"}
```
→ `route_after_send` returns `"log_result"` (not retry). Error logged. User notified. State records `email_sent=False` permanently.

### Checkpointer Fallback
**Trigger:** Supabase unreachable at startup
```python
except Exception as e:
    logger.warning("agent_checkpointer_postgres_failed", error=str(e))
# Falls through to:
return MemorySaver(), "memory"
```
System starts with in-memory state. Conversation history is lost on server restart but the API remains functional. Logged at startup as `mode=memory`.

---

## 12. Interview Questions & Answers

### Architecture

**Q1: Why use a single shared AgentState instead of separate state per agent?**
A: Because agents in a workflow hand off context to each other. When the receptionist sets `patient_id`, the scheduling agent needs it immediately without any explicit hand-off code. A shared state means any agent can read context set by any prior agent. It also simplifies persistence — one TypedDict → one Postgres row per thread.

**Q2: Why does `messages` use `add_messages` reducer while other fields use last-write-wins?**
A: Messages are append-only by design — you never want to lose conversation history. `add_messages` reducer ensures every node adds to the history rather than replacing it. Other fields like `patient_id` or `confidence` are single-value — last write is correct because only the latest value matters.

**Q3: What is the purpose of `thread_id` in the state?**
A: It's the PostgresSaver key. Every conversation gets a UUID `thread_id`. LangGraph uses it to load and save the serialized state. Passing the same `thread_id` in a new request resumes the exact conversation state — `patient_id`, partial `collected_fields`, `appointment_date` etc. are all preserved across HTTP requests.

**Q4: How does the supervisor decide which agent to call?**
A: An LLM call with a detailed system prompt containing examples for each agent. It receives the last 4 messages for context (so short follow-ups like "for next month?" are classified correctly). It returns JSON `{agent, intent, confidence}`. If confidence < 0.70, the fallback node triggers regardless of the classified agent.

**Q5: How are role restrictions enforced?**
A: In `route_to_agent()` — a Python function (not the LLM). After the supervisor classifies the agent, `route_to_agent` checks `staff_role` against a hardcoded allowlist. Doctors blocked from SCHEDULING/NOTIFICATION. Receptionists blocked from RAG_AGENT. Admins limited to CALENDAR. This is code-level enforcement, not prompt-level — it cannot be bypassed by jailbreaking the supervisor prompt.

---

### State Management

**Q6: What happens if the Supabase checkpointer fails mid-conversation?**
A: Supabase failure at startup → falls back to MemorySaver. The conversation continues normally but state is in-process RAM. If the server restarts, that thread's history is gone. The user would need to start a new thread. The system logs `mode=memory` at startup so ops teams know persistence is degraded.

**Q7: How does the registration loop work — how does the graph avoid getting stuck?**
A: `validate_info` increments `registration_attempts` on each failure. When it hits 3, `intent="escalate"` is set. `route_after_validate` maps `"escalate"` → `"__end__"`. The escalation message tells staff to complete registration manually. Without this counter, the `collect_info → validate_info` loop would run forever.

**Q8: How does state flow from receptionist to scheduling agent in a single conversation?**
A: When receptionist sets `patient_id`, `patient_name`, `patient_email`, `assigned_doctor_id` in state, those values persist in the thread's checkpoint. On the next message turn, supervisor routes to SCHEDULING. `extract_appointment_details` checks `state.get("patient_id")` — finds it already set — skips the DB lookup entirely and goes straight to date/slot collection.

**Q9: What is the purpose of `email_sent: bool` and `reminder_sent: bool` in state?**
A: Idempotency guards. If `send_reminder` is called twice for the same booking (e.g., due to retry logic or a bug), checking `reminder_sent=True` prevents double-sending. Same for `email_sent`. Since state is persisted in Postgres, these flags survive server restarts.

**Q10: How does the scheduling agent handle "for next month?" as a follow-up to "book appointment"?**
A: The supervisor builds a context block from the last 4 messages before classifying the new message. The system prompt explicitly instructs: if the prior assistant message was about scheduling/appointments and the user says a short time reference, classify as SCHEDULING. The context block makes the LLM "see" the conversation flow.

---

### Agent-Specific

**Q11: Why does the RAG agent have a `MAX_TOOL_CALLS = 5` guard?**
A: Without it, a ReAct loop can spiral — LLM calls a tool, gets a result, calls another tool, etc., never synthesizing an answer. The guard forces `format_answer` after 5 calls regardless. `format_answer` then synthesizes from whatever `ToolMessage` data was collected. This bounds cost (5 × LLM call + tool call) and prevents infinite loops.

**Q12: How does the RAG agent handle parallel tool calls?**
A: `run_tool` uses `asyncio.gather()` to execute all tool calls concurrently:
```python
tool_results = await asyncio.gather(*[dispatch(c) for c in tool_calls])
```
If LLM decides to call both `lookup_patient_by_name` and `rag_query` simultaneously, they run in parallel, not sequentially. This reduces latency from 2×latency to max(latency).

**Q13: How does the calendar agent scope results for doctors vs receptionists?**
A: `doctor_scope_id = state.get("staff_id") if is_doctor else None`. If set, every MongoDB query adds `"doctor_id": doctor_scope_id` or `"personal.assigned_doctor_id": doctor_scope_id`. This is applied at the query level — doctors physically cannot receive data about other doctors' patients regardless of what they type.

**Q14: How does rescheduling update both MongoDB and the calendar view?**
A: The `db["appointments"]` collection IS the calendar. When `extract_appointment_details` detects `is_reschedule=True`, it runs:
```python
await db["appointments"].update_one(
    {"_id": existing_appt["_id"]},
    {"$set": {"appointment_date": new_date, "appointment_slot": new_slot, "status": "scheduled"}}
)
```
The calendar agent queries this same collection. So the update is immediately reflected in calendar queries — no separate sync needed.

**Q15: What happens when a patient with the same phone number is registered twice?**
A: `register_patient` calls `create_patient` tool. If MongoDB raises a duplicate key error on the phone field, `result["error_type"] == "duplicate"` is set. The agent responds "A patient with this phone number already exists" and sets `is_new_patient=False, intent="lookup_existing"` — treating the person as returning rather than failing.

**Q16: How does the notification agent handle SMTP failures?**
A: Three-attempt retry with exponential backoff (0s, 2s, 4s). On each `SMTPException`, `email_attempt` is incremented and `intent="retry_email"` routes the graph back to `send_email`. On the 3rd failure, `intent="give_up"` routes to `log_result` instead. Error is logged, `email_sent=False` is written to state, and a clear message is returned to the UI.

**Q17: Why is the `_wrap()` function needed in graph.py?**
A: LangGraph calls node functions with only `fn(state)`. But our nodes need injected dependencies: `fn(state, db=db)` or `fn(state, tools=tools)`. `_wrap` creates a closure that captures `db` or `tools` and calls the real function with those kwargs. Without it, every node would need to import `get_database()` internally, breaking testability and dependency injection.

**Q18: How does `interrupt()` work in the scheduling agent?**
A: `interrupt("message")` is a LangGraph primitive that pauses graph execution and serializes state to the checkpointer. The graph "freezes" at that node. When a new request arrives with the same `thread_id`, LangGraph resumes from the interrupted node, passing the new message as the return value of `interrupt()`. This enables multi-turn workflows that span multiple HTTP requests.

**Q19: How do you prevent SQL/NoSQL injection in calendar queries?**
A: Patient name filters use `re.escape()` before building MongoDB regex:
```python
{"personal.name": {"$regex": re.escape(patient_name_filter), "$options": "i"}}
```
`re.escape()` escapes all regex special characters, preventing regex injection. MongoDB BSON queries are parameterized by design — string interpolation directly into query strings doesn't exist in the Motor driver.

**Q20: What is the `__AGENT_UI__:` prefix convention?**
A: A protocol between backend and frontend. Agent returns `AIMessage(content="__AGENT_UI__:{"type":"slot_picker",...}")`. The frontend's `parseAgentUI()` function checks if the response starts with this prefix, extracts the JSON payload, and renders the appropriate React component (`SlotPicker`, `BookingCard`, `RegisterPrompt`). Regular text messages pass through as markdown. This avoids a separate API endpoint per UI interaction type while keeping all agent logic in the graph.
