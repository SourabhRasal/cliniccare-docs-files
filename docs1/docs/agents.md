# Agent System — Complete Reference

> ClinicCare V2 · LangGraph multi-agent system

---

## Overview

The agent system is a **supervisor-routed LangGraph graph** of five specialised agents that work together through a shared conversation state. Each message from staff enters the graph at the Supervisor node, which classifies intent and dispatches to the correct agent. All agents share one `AgentState` TypedDict — fields written by one agent (e.g. `patient_id` set by the Receptionist) are immediately available to the next.

**Staff agent system (authenticated, role-gated):**
1. [Supervisor](#1-supervisor) — intent classifier and router
2. [Receptionist Agent](#2-receptionist-agent) — patient intake and registration
3. [RAG Agent](#3-rag-agent) — clinical history queries
4. [Scheduling Agent](#4-scheduling-agent) — appointment booking lifecycle
5. [Calendar Agent](#5-calendar-agent) — schedule queries and cancellations
6. [Notification Agent](#6-notification-agent) — email composition and delivery

**Public agent (no auth, frontpage):**

7. [Patient Booking Agent](#7-patient-booking-agent-frontpage-chatbot) — patient self-service booking chatbot on the login page

**Supporting infrastructure:**
- [History Compressor](#history-compressor) — rolling summary of long conversations
- [Notification Templates](#notification-templates) — pre-written email bypass
- [Complexity Classifier](#rag-complexity-classifier) — simple vs complex RAG routing

---

## Graph Architecture

```
          User Message
               │
               ▼
     ┌─────────────────┐
     │    Supervisor    │  ← entry point for every message
     └────────┬────────┘
              │ route_to_agent()
    ┌─────────┼──────────────────────────────────┐
    │         │         │           │             │
    ▼         ▼         ▼           ▼             ▼
┌───────┐ ┌──────┐ ┌─────────┐ ┌────────┐  ┌─────────┐
│  RAG  │ │Recep-│ │Schedule │ │Calendar│  │Notifi-  │
│ Agent │ │tionist│ │  Agent  │ │ Agent  │  │ cation  │
│       │ │Agent │ │         │ │        │  │  Agent  │
└───┬───┘ └──┬───┘ └────┬────┘ └───┬────┘  └────┬────┘
    │        │           │          │             │
    ▼        ▼           ▼          │             ▼
  END     END (or    (booking     END          send_email
         loop back)  lifecycle)               → log_result
                          │                      → END
                         END
              ┌──────────┴────────┐
              │                   │
           fallback           session_end
              │                   │
             END                 END
```

### Shared State: AgentState

Every node reads from and writes to a single `AgentState` TypedDict. Key field groups:

| Group | Fields | Purpose |
|---|---|---|
| Conversation | `messages` (add_messages reducer) | Full history — never overwritten, always appended |
| Routing | `current_agent`, `intent`, `confidence`, `fallback_reason` | Supervisor decisions |
| Staff | `staff_id`, `staff_name`, `staff_role` | Injected from JWT at API layer |
| Patient | `patient_id`, `patient_name`, `patient_email`, `is_new_patient` | Set by receptionist, read by scheduling |
| Registration | `collected_fields`, `registration_attempts` | Receptionist registration flow |
| RAG | `rag_query`, `rag_answer`, `rag_sources`, `tool_calls_made` | ReAct loop state |
| Scheduling | `appointment_date`, `appointment_slot`, `booking_done`, `confirmation_status` | Full booking context |
| Notification | `email_type`, `email_body`, `email_sent`, `email_attempt` | Email lifecycle |
| Error | `error`, `error_count` | Error tracking and fallback triggers |
| Thread | `thread_id` | PostgresSaver key — one UUID per conversation |

The `messages` field uses LangGraph's `add_messages` reducer — all agents append rather than overwrite, preserving full conversation history.

---

## Checkpointer and Persistence

```python
# graph.py — build_checkpointer()
1. Try AsyncPostgresSaver (Supabase) with IPv4-resolved hostname
2. Fallback to MemorySaver if Supabase unavailable
```

- Each conversation is identified by a `thread_id` (UUID)
- The entire `AgentState` is serialised to Postgres after every node execution
- If the server restarts mid-conversation, the next message resumes from the last checkpoint
- `MemorySaver` fallback loses state on restart — used only when Supabase is unreachable

---

## Role Access Controls

The Supervisor enforces role-based routing in `route_to_agent()`:

| Role | Permitted Agents | Blocked |
|---|---|---|
| **receptionist** | RECEPTIONIST · SCHEDULING · NOTIFICATION · CALENDAR | RAG_AGENT |
| **doctor** | RAG_AGENT · CALENDAR | RECEPTIONIST · SCHEDULING · NOTIFICATION |
| **admin** | CALENDAR only | everything else |

**Why these restrictions:**

- Receptionists cannot access clinical RAG — patient health data is clinically sensitive and intended only for treating doctors.
- Doctors cannot book appointments or send notifications — that is reception staff's operational responsibility.
- Admins use a separate admin panel for system management; their agent interface is calendar-only for a clean separation of concerns.
- A doctor who asks something that gets routed to RECEPTIONIST (e.g. "what's the patient's phone?") is automatically rerouted to RAG_AGENT, since doctors want clinical context, not admin intake records.

```python
# supervisor.py — route_to_agent()
if staff_role == "doctor" and agent == "RECEPTIONIST":
    return "rag_agent"   # admin query → clinical context for doctors

if staff_role == "receptionist" and agent == "RAG_AGENT":
    return "fallback"    # clinical data blocked for receptionists
```

---

## 1. Supervisor

**File:** [backend/agents/supervisor.py](../backend/agents/supervisor.py)

The Supervisor is the single entry point for every message. It classifies intent and routes to the correct agent. It never generates a patient-facing response directly (except via `fallback_node` and `session_end_node`).

### What it does

1. **History compression** — compresses long conversation history before routing (see [History Compressor](#history-compressor))
2. **Session-close detection** — if booking is done and staff says "no thanks", routes to `session_end` immediately, no LLM needed
3. **Keyword pre-check** — regex patterns that bypass LLM for unambiguous messages (e.g. "Yes, register", "Check in Riya")
4. **Correction detection** — if staff says "actually..." routes back to the last active agent
5. **Routing cache** — cache LLM routing decisions for 10 minutes per intent type (see [Routing Cache](#routing-cache))
6. **LLM classification** — for ambiguous messages, calls GPT-4o-mini with short context window
7. **Role enforcement** — `route_to_agent()` applies RBAC after classification

### System Prompt

```
Route clinic staff messages to the correct agent. Output JSON only.

RECEPTIONIST — patient check-in, name/phone search, new patient registration
RAG_AGENT    — medical history, diagnoses, medications, drug interactions
SCHEDULING   — book new appointment, reschedule/change/move an existing appointment
NOTIFICATION — only when staff explicitly says send/email/notify
CALENDAR     — view/count/query existing schedule, cancel a scheduled event
UNKNOWN      — nothing matches

{"agent": "CALENDAR", "intent": "query_schedule", "confidence": 0.95}
```

### Keyword Pre-check (no LLM)

```python
_RECEPTIONIST_PATTERNS = [
    r"^yes,?\s+register",       # "Yes, register Akshay Kumar"
    r"^check\s+in\s+",          # "Check in Riya Shah"
    r"^find\s+patient",         # "Find patient ..."
    r"^__register__:",           # Form submission from UI
]

_SCHEDULING_PATTERNS = [
    r"^yes,?\s+book",           # "Yes, book" after registration
]
```

These patterns fire before the LLM — zero latency, zero cost.

### Session-close Patterns (post-booking)

After a booking is confirmed (`booking_done=True`), these patterns trigger `session_end` immediately:

```
"no", "nope", "nothing", "that's all", "done",
"no, thank you", "I'm good", "not right now"
```

### Routing Cache

Messages are normalised (names and dates stripped) before hashing:

```
"Book Priya with Dr. Anika on March 5"
"Book Salman with Dr. Rohan on April 12"
    → same cache key → one LLM call serves both
```

- TTL: 600 seconds (10 min)
- Max entries: 500 (evicts oldest on overflow)
- Corrections are never cached — they depend on conversational context
- Low-confidence results (`< 0.70`) are not cached

### Fallback Node

When confidence is below 0.70 or intent is unclear, `fallback_node` returns a role-appropriate help prompt:

- **Receptionist:** lists check-in, booking, schedule, notification options
- **Doctor:** lists clinical query and schedule options
- **Admin:** lists calendar-only guidance

---

## 2. Receptionist Agent

**File:** [backend/agents/receptionist_agent.py](../backend/agents/receptionist_agent.py)

Handles patient intake — both identifying existing patients and registering new ones. This is the longest agent workflow: up to 4 sequential nodes.

### Graph Flow

```
identify_patient
    │
    ├─ [form_submitted]    → validate_info → register_patient → END
    ├─ [is_new=None]       → END (waiting for user input)
    ├─ [is_new=True]       → collect_info → validate_info → (loop or register)
    └─ [is_new=False]      → fetch_patient_record → END
```

### Node 1 — identify_patient

Searches MongoDB for the patient by name or phone number.

**Fast paths (no LLM):**
- `__REGISTER__:{json}` prefix — form submitted from registration UI card; parsed directly, skips LLM
- Patient already known in state (returning patient already confirmed) — returns immediately

**LLM path:** calls `search_patients` tool and interprets results:
- 1 match → confirms patient, sets `patient_id` and `patient_name` in state
- Multiple matches → lists top 3, asks staff to clarify
- No match → fetches doctor list, emits registration form UI card (`__AGENT_UI__:{...}`)

The `__AGENT_UI__:` protocol is how agents emit interactive frontend cards. The frontend parses this prefix and renders the appropriate React component (e.g. `RegistrationForm`, `SlotPicker`, `BookingConfirm`).

**Example — returning patient:**
```
Staff: "Check in Riya Shah"
→ search_patients("Riya Shah") → 1 result found
→ "Found Riya Shah — 3 visit(s), last visit: 2026-02-14. Shall I proceed?"
```

**Example — new patient:**
```
Staff: "Find patient John Doe"
→ search_patients("John Doe") → 0 results
→ fetches doctors list
→ emits __AGENT_UI__:{"type": "registration_form", "patient_name": "John Doe", ...}
```

### Node 2a — fetch_patient_record (returning)

For returning patients: fetches full record and presents a formatted summary to staff.

```
✓ Returning patient confirmed:
Riya Shah | Age: 28 | F
Phone: 9876543210
Doctor: Dr. Anika Sharma
Last visit: 2026-02-14 | Total visits: 3
Known allergies: Penicillin
Chronic conditions: None on record
```

Sets `patient_email`, `patient_phone`, `assigned_doctor_id`, and `pending_followup_date` in state so downstream agents (scheduling, notification) can use them without re-fetching.

### Node 2b — collect_info (new patient)

Multi-turn collection of registration fields, one at a time. Calls `get_doctors_list` tool before asking about doctor assignment.

Required fields: `full_name`, `date_of_birth`, `sex`, `phone`, `email`, `assigned_doctor_id`

Uses `_extract_fields_with_llm()` — an LLM call over recent conversation to extract fields from natural language (handles "DOB is 5th January 1990", corrections like "actually my phone is...").

### Node 3 — validate_info

Pure code check — no LLM. Validates all required fields are present. Routes back to `collect_info` on missing fields (max 3 attempts before escalation). For form submissions from the UI, validation failures are logged as warnings since the UI enforces required fields.

### Node 4 — register_patient

Calls `create_patient` tool to insert into MongoDB. Handles:
- Duplicate phone → treats as returning patient gracefully
- Post-registration scheduling: if `appointment_date` was remembered from a prior scheduling attempt (e.g. staff tried to book before patient was registered), immediately shows slot-picker UI after registration

**Example — successful registration with pending booking:**
```
[Registration form submitted with date: 2026-03-25]
→ create_patient()
→ _get_booked_slots(doctor_id, "2026-03-25")
→ emits __AGENT_UI__:{"type": "slot_picker", "registration_success": true, ...}
```

---

## 3. RAG Agent

**File:** [backend/agents/rag_agent.py](../backend/agents/rag_agent.py)

Answers clinical history questions about patients using the RAG pipeline. Implements a ReAct (Reason + Act) loop with a maximum of 5 tool calls to prevent runaway chains.

### Graph Flow

```
think_and_act
    │
    ├─ [tool_call]     → run_tool → think_and_act (loop, max 5)
    └─ [final_answer]  → format_answer → END
```

### Tools Available

| Tool | Purpose |
|---|---|
| `lookup_patient_by_name(name)` | Resolves patient name → `patient_id`. Called first when `patient_id` is unknown. |
| `rag_query(query, patient_id)` | Hybrid vector + BM25 retrieval over visit records, returns synthesised answer + sources |
| `previsit_brief(patient_id)` | Generates a structured pre-visit clinical summary |

### ReAct Loop

The agent reasons about what to do next before calling a tool. GPT-4o-mini with tools bound — it sees the full conversation and all tool results from previous iterations.

```
Think: "I need to find this patient's ID first"
Act: lookup_patient_by_name("Ajay Varma")
Observe: {"patient_id": "PT92D3B32E", "found": true}

Think: "Now I have the ID, I can query clinical history"
Act: rag_query("last prescribed medication", "PT92D3B32E")
Observe: {"answer": "Metformin 500mg prescribed on 2026-01-15", "sources": [...]}

Think: "I have the answer"
Final answer: "Based on the visit records, Ajay Varma was last prescribed..."
```

**Loop guard:** `tool_calls_made >= MAX_TOOL_CALLS (5)` forces format_answer with whatever data is accumulated.

### Critical Rules (System Prompt)

1. Never invent or guess a `patient_id` — always use `lookup_patient_by_name`
2. Never add clinical knowledge not present in tool results
3. If records don't contain the answer, say so — do not guess
4. If the answer is already in tool results, do not call more tools

### format_answer Node

Post-processes the final response:
- Adds source citation line if visit IDs are available: `*Sources: VISIT123, VISIT456*`
- On `force_final_answer` (loop guard triggered), assembles answer from accumulated tool results

### Why doctors only

Receptionists are blocked from RAG at `route_to_agent()`. Clinical queries — medications, diagnoses, medical history — are sensitive health data. Only treating doctors (or admins) have clinical access.

---

## 4. Scheduling Agent

**File:** [backend/agents/scheduling_agent.py](../backend/agents/scheduling_agent.py)

The most complex agent. Handles the full appointment lifecycle from detail extraction through to booking confirmation and patient email acknowledgement. Uses LangGraph `interrupt()` to pause execution mid-graph and wait for external events (patient replies via webhook).

### Graph Flow

```
extract_appointment_details
    │
    ├─ [abort / slot_selection] → END (waiting for user input)
    │
    └─ [continue] → check_slot_availability
                        │
                        ├─ [slot_conflict] → END (ask for different date)
                        │
                        └─ [proceed] → confirm_booking
                                           │
                                        send_reminder (email patient)
                                           │
                                    wait_for_confirmation ← interrupt()
                                           │ (webhook resumes here)
                                    classify_response
                                           │
                        ┌──────────────────┼───────────────┐
                        ▼                  ▼               ▼
                send_confirmation    offer_alternatives  ask_clarification
                     _email           (→ classify_response loop)
                        │
                       END
```

### Node 1 — extract_appointment_details

Extracts all booking information from the staff's natural language message.

**Fast path — slot-picker button (no LLM):**
```
Button sends: "Book 11:00 AM on 2026-04-05 for Priya Shah with Dr. Rohan Mehta"
→ regex match _SLOT_PICKER_RE
→ all fields parsed in code — no LLM call at all
```

**LLM path — natural language:**
```
"Book Ajay Varma on 25th March with Dr. Anika"
→ LLM extracts: appointment_date="2026-03-25", doctor_name_in_message="Dr. Anika"
→ patient searched in MongoDB by name
→ doctor resolved to full record
```

The node handles several sub-flows in sequence:
1. Rescheduling detection (`is_reschedule=true`) — finds existing appointment, updates date
2. Missing patient → emits registration form UI card (scheduling can trigger registration)
3. Missing date → asks for date and waits
4. No doctor named → emits doctor-picker UI card
5. No slot selected → fetches available slots from DB, emits slot-picker UI card

### UI Cards Emitted

```python
# Doctor picker
{"type": "doctor_picker", "patient_name": ..., "doctors": [...]}

# Slot picker (after doctor selected)
{"type": "slot_picker", "patient_name": ..., "doctor_name": ...,
 "appointment_date": ..., "slots": ["09:00 AM", "09:30 AM", ...]}

# Booking confirmation (after slot confirmed)
{"type": "booking_confirm", "appointment_id": "APT3F2A8B1C",
 "patient_name": ..., "appointment_date": ..., "appointment_slot": ...}
```

### Node 2 — check_slot_availability

Pure database check — queries `appointments` collection for the doctor+date combination.

- Validates slot is within clinic hours (`CLINIC_SLOTS` list)
- Checks specific slot is not already booked
- Checks daily capacity (`MAX_PATIENTS_PER_DAY = 10`)
- On conflict: finds and suggests next available day (up to 14 days ahead)
- If no slot specified: auto-assigns first available slot

### Node 3 — confirm_booking

Inserts the appointment into MongoDB `appointments` collection with a generated ID (`APT` + 8 hex chars). Then:
- Fires a background `asyncio.Task` to send a confirmation email (non-blocking)
- Emits the `booking_confirm` UI card
- Sets `booking_done=True` in state so the supervisor knows to watch for session-close signals

### Nodes 4–7 — Patient confirmation lifecycle

```
send_reminder    → emails patient a reminder email (non-blocking)
wait_for_confirmation → LangGraph interrupt() — graph pauses here
                        patient replies via webhook → graph resumes
classify_response → LLM classifies reply: "confirmed" | "declined" | "unclear"

confirmed  → send_confirmation_email + mark appointment "confirmed"
declined   → offer_alternatives (up to 3 retries) or notify_doctor_of_decline
unclear    → ask_clarification (interrupt again, wait for clearer reply)
```

### Reschedule Flow

```
Staff: "Reschedule Ajay Varma from 25 March to 30 March"
→ is_reschedule=True, old_appointment_date="2026-03-25", appointment_date="2026-03-30"
→ find existing appointment in DB with status != "cancelled"
→ update_one: set appointment_date, keep original slot
→ emit booking_confirm UI card with updated date
```

### Clinic Scheduling Rules

```python
CLINIC_SLOTS = [
    "09:00 AM", "09:30 AM", "10:00 AM", "10:30 AM", "11:00 AM", "11:30 AM",
    "02:00 PM", "02:30 PM", "03:00 PM", "03:30 PM", "04:00 PM", "04:30 PM",
]
MAX_PATIENTS_PER_DAY = 10
```

---

## 5. Calendar Agent

**File:** [backend/agents/calendar_agent.py](../backend/agents/calendar_agent.py)

Handles two types of calendar operations: **queries** (view schedules, count appointments, check availability) and **cancellations** (cancel appointment or clear follow-up).

### When it's used

**Supervisor routes here when:**
- "Are there any follow-ups today?"
- "What appointments does Dr. Anika have this week?"
- "Cancel appointment for Priya on 25 March"
- "How many slots are left tomorrow?"

**Scheduling Agent also delegates to Calendar for slot availability** during booking flows (internal).

### Doctor Scoping

When `staff_role == "doctor"`, all database queries are automatically filtered to `doctor_id = staff_id`. Doctors only see their own patients' appointments and follow-ups — never another doctor's schedule.

```python
is_doctor = state.get("staff_role") == "doctor"
doctor_scope_id = state.get("staff_id") if is_doctor else None

# Applied to every query:
if doctor_scope_id:
    appt_filter["doctor_id"] = doctor_scope_id
```

### Query Flow

```
1. LLM extracts parameters from message:
   {"date_start": "2026-03-25", "date_end": "2026-03-31",
    "patient_name": null, "doctor_name": "Dr. Anika",
    "event_type": "both", "show_slots": false}

2. MongoDB query — appointments collection + patients collection (for follow-ups)

3. Format as markdown table:
   | Type | Patient | Date | Time | Doctor | Status |
   | Appointment | Riya Shah | 2026-03-25 | 09:30 AM | Dr. Anika | Scheduled |
   | Follow-up | Ajay Varma | 2026-03-26 | — | Dr. Anika | Pending |
```

### Cancel Flow

Intent detection by keyword matching (no LLM needed):
```python
CANCEL_KEYWORDS = {"cancel", "delete", "remove", "clear", "drop", ...}
```

If cancel keywords detected → LLM extracts: `cancel_type`, `appointment_date`, `patient_name`, `appointment_id`

```
Staff: "Cancel appointment APT3F2A8B1C"
→ appointments.update_one(_id="APT3F2A8B1C", {$set: {status: "cancelled"}})
→ "✓ Appointment for Ajay Varma on 2026-03-25 at 09:30 AM — cancelled."
```

```
Staff: "Remove follow-up for Priya Shah"
→ patients.update_one({...}, {$set: {pending_followup_date: null, pending_followup_visit_id: null}})
→ "✓ Follow-up for Priya Shah — cleared."
```

### Capacity Display

When `show_slots=true` in the query parameters:
```
Capacity:
- 2026-03-25 — Dr. Anika Sharma: 7/10 booked, 3 slots remaining.
  Available: 09:00 AM, 10:30 AM, 02:00 PM…
```

---

## 6. Notification Agent

**File:** [backend/agents/notification_agent.py](../backend/agents/notification_agent.py)

Composes and sends patient emails. Two-node subgraph with SMTP retry logic (max 3 attempts, exponential backoff).

### Graph Flow

```
compose_email → send_email → route_after_send
                                 │
                    ┌────────────┴─────────────┐
                    ▼                          ▼
               send_email              log_result → END
              (retry, max 3)
```

### Email Types

| Type | Subject | When |
|---|---|---|
| `reminder` | Appointment Reminder — ClinicCare | Before appointment |
| `confirmation` | Appointment Confirmed — ClinicCare | Patient replies "yes" |
| `cancellation` | Appointment Update — ClinicCare | Appointment cancelled |
| `rescheduling` | Follow-up Rescheduled — ClinicCare | Appointment date changed |
| `followup` | Follow-up Appointment — ClinicCare | Follow-up reminder |
| `alert` | Important Update from ClinicCare | Ad hoc staff request |

### Template Path (no LLM, ~80% of emails)

See [Notification Templates](#notification-templates) below.

```
render_template(email_type, patient_name, doctor_name, appointment_date, ...)
    → (body: str, used_template: True)  → return body, skip LLM
    → (None, False)                     → fall through to LLM
```

### LLM Path (custom instructions)

When staff provides specific instructions (e.g. "send an email telling them to fast for 12 hours before the appointment"):

```python
prompt = EMAIL_COMPOSE_PROMPT.format(
    patient_name=..., email_type=..., appointment_date=...,
    doctor_name=..., staff_context=last_message,
)
→ GPT-4o-mini generates 4–6 sentence professional email
```

### SMTP Delivery

```python
# Port 465 → implicit TLS (use_tls=True, start_tls=False)
# Port 587 → STARTTLS     (use_tls=False, start_tls=True)

async with aiosmtplib.SMTP(...) as smtp:
    await smtp.login(username, password)
    await smtp.send_message(msg)
```

Retry strategy:
- Attempt 1 → immediate
- Attempt 2 → 2s delay
- Attempt 3 → 4s delay (exponential: `2^(attempt-1)`)
- After 3 failures → error logged, staff notified

---

---

## 7. Patient Booking Agent (Frontpage Chatbot)

**File:** [backend/agents/patient_booking_agent.py](../backend/agents/patient_booking_agent.py)

A **separate, standalone LangGraph graph** — completely independent from the staff agent system. It runs on the public-facing login page, allowing patients to self-serve appointment booking without staff involvement and without any authentication.

### Key Differences from the Staff Agent System

| | Staff Agent System | Patient Booking Agent |
|---|---|---|
| Auth | JWT required | None — public endpoint |
| Graph | Shared 5-agent supervisor graph | Independent single-agent graph |
| State | Full `AgentState` (all fields) | `PatientChatState` (messages only) |
| LLM calls | Multiple agents, multi-step | Minimised — most flows bypass LLM |
| Scope | All clinic operations | Book or view appointments only |
| Reschedule/cancel | Scheduling Agent handles | Redirected to reception staff |

### Graph Flow

```
agent_node
    │
    ├─ [tool_calls present] → tools_node
    │                              │
    │         ┌─────────────────────┘
    │         │
    │    [__AGENT_UI__ emitted] → END  (UI card goes to frontend)
    │    [no UI payload]        → agent (LLM synthesises response)
    │
    └─ [no tool calls] → END
```

### Fast-path Architecture (Zero LLM Calls)

The vast majority of patient interactions bypass the LLM entirely. Two special message prefixes are handled in pure code before the LLM is ever invoked:

**`__PATIENT_BOOK__:{json}`** — emitted when patient submits the slot-picker form:
```python
data = json.loads(last_content[len("__PATIENT_BOOK__:"):])
result = await _book_appointment(
    db, patient_id, doctor_id, appointment_date, appointment_slot, ...
)
→ collision check: is slot already taken by another booking?
→ insert into appointments collection with source="patient_chatbot"
→ emit __AGENT_UI__:{"type": "patient_booking_confirm", ...}
```

**`__PATIENT_REGISTER__:{json}`** — emitted when patient submits the registration form:
```python
data = json.loads(last_content[len("__PATIENT_REGISTER__:"):])
reg  = await _register_patient(db, name, phone, dob, sex, email, doctor_id)
→ if appointment_date + slot provided → book immediately after registration
→ else → emit slot-picker UI card so patient can choose
```

Both paths complete the entire operation (DB write + UI response) without a single LLM call.

### LLM Path (Two Cases Only)

The LLM is called only for:

1. **Identity parsing** — patient types their name and phone; LLM calls `find_patient` tool
2. **View appointments** — patient asks to see their bookings; LLM calls `view_my_appointments` tool

```python
system = SystemMessage(content=SYSTEM_PROMPT.format(today=date.today()))
response = await llm_with_tools.ainvoke([system, *state["messages"][-8:]])
```

The last 8 messages are sent (not full history) — keeps cost flat regardless of session length.

### Tools (LLM Path Only)

**`find_patient(name, phone)`**
- AND search first (name + phone together) for highest precision — avoids false matches
- Falls back to OR search if AND returns nothing
- 1 match → returns `patient_slot_picker` UI card (patient picks doctor + slot)
- 0 matches → returns `patient_registration_form` UI card (pre-filled with submitted details)
- Multiple matches → treats as new patient, shows registration form (privacy: never exposes other patients' names)

**`view_my_appointments(patient_id)`**
- Fetches upcoming + last 3 past appointments from `appointments` collection
- Separates future vs past by comparing `appointment_date` with today
- Returns structured list for LLM to format as readable text

### UI Cards Emitted

```python
{"type": "patient_slot_picker",
 "patient_id": "...", "patient_name": "...", "doctors": [...]}

{"type": "patient_registration_form",
 "name_hint": "...", "phone_hint": "...", "doctors": [...]}

{"type": "patient_booking_confirm",
 "appointment_id": "APT...", "patient_name": "...",
 "doctor_name": "...", "appointment_date": "...", "appointment_slot": "..."}
```

All three are parsed by the frontend and rendered as interactive React components. The `__AGENT_UI__:` prefix signals to the frontend to render the card instead of displaying plain text.

### Route Logic

```python
def route_tools(state) -> str:
    last = state["messages"][-1]
    if isinstance(last, AIMessage) and last.content.startswith("__AGENT_UI__:"):
        return END     # UI card ready — go straight to end, skip LLM synthesis
    return "agent"     # No UI — let LLM describe what happened in plain language
```

This prevents a redundant LLM call after tools when the tool result already contains a complete UI response.

### Reschedule / Cancel Policy

Patients cannot reschedule or cancel through the chatbot:
```
Rules (System Prompt):
  Reschedule / cancel → redirect: "Please call the clinic or speak to our receptionist."
```

This is intentional — rescheduling involves checking slot availability, notifying the doctor, and handling confirmation flow. That complexity belongs to the staff Scheduling Agent, not the public-facing chatbot.

### Full Conversation Example

```
Patient: "Hi, I'd like to book an appointment"
LLM: "Happy to help! Please share your Full Name and Phone number."

Patient: "Full Name: Priya Mehta | Phone: 9876543210"
LLM: calls find_patient("Priya Mehta", "9876543210")
  → AND search → 1 match → patient_id found
  → returns patient_slot_picker UI card with doctor list

[Patient picks Dr. Rohan Mehta and 10:30 AM on 2026-04-05 from the UI]
Frontend sends: __PATIENT_BOOK__:{"patient_id":"PT...", "doctor_id":"...",
                                   "appointment_date":"2026-04-05",
                                   "appointment_slot":"10:30 AM", ...}
→ Fast path: _book_appointment() — slot collision check passes
→ Insert APT3F2A8B1C into appointments collection
→ __AGENT_UI__:{"type":"patient_booking_confirm", "appointment_id":"APT3F2A8B1C", ...}

LLM calls in this flow: 1 (find_patient)
```

```
[New patient — not in DB]
Patient: "Full Name: Arun Singh | Phone: 9123456789"
LLM: calls find_patient("Arun Singh", "9123456789")
  → 0 matches → returns patient_registration_form UI with doctors list

[Patient fills registration form + picks doctor + slot, submits]
Frontend sends: __PATIENT_REGISTER__:{"name":"Arun Singh", "phone":"9123456789",
                                       "date_of_birth":"1992-05-15", "sex":"M",
                                       "doctor_id":"...", "appointment_date":"2026-04-05",
                                       "appointment_slot":"09:00 AM"}
→ Fast path: _register_patient() → insert patient record (source="patient_chatbot")
→ _book_appointment() → insert APT... → booking_confirm UI card

LLM calls in this flow: 1 (find_patient)
```

### Checkpointer

Uses the same `checkpointer` instance as the staff graph (passed in from `build_graph`). Each patient session gets a `thread_id` via the API, enabling multi-turn context (the patient can ask "show my appointments" after booking and the agent remembers the `patient_id`).

---

## Supporting Infrastructure

### History Compressor

**File:** [backend/agents/history_compressor.py](../backend/agents/history_compressor.py)

LangGraph checkpointer saves full message history. After ~10 conversational turns, every new message sends all prior turns to the LLM — ballooning token cost 5–8× vs a fresh session.

**Trigger:** Called at the top of `supervisor_node()` before any routing.

**Algorithm:**
```
If len(messages) > 12:
    to_compress = messages[:-4]    # oldest messages
    to_keep     = messages[-4:]    # most recent, verbatim

    LLM summarises to_compress into ≤6 bullet points
    → SystemMessage("[Session summary — earlier conversation compressed]\n• ...")

    Return [summary_msg] + list(to_keep)
```

**What is preserved in summary:** patient names, patient IDs, appointment IDs, decisions made (registered, booked, cancelled, sent email), key dates, doctor assignments.

**What is discarded:** exact wording of prior bot replies, greetings, filler phrases, repeated questions.

**Failure safety:** if the summary LLM call fails, `maybe_compress()` catches the exception and returns the original message list unchanged. Compression is never a blocking dependency.

**Savings:** a 20-turn session that would send ~8,000 input tokens per message sends ~1,200 tokens after compression — ~85% reduction.

---

### RAG Complexity Classifier

**File:** [backend/rag/complexity_classifier.py](../backend/rag/complexity_classifier.py)

Classifies RAG queries as `"simple"` or `"complex"` using pure regex — zero LLM calls, runs in microseconds.

| Path | Retrieval | Reranker | max_tokens | Avg cost |
|---|---|---|---|---|
| `simple` | top-4 chunks | skipped | 300 | ~1,800 tokens |
| `complex` | top-10 chunks | CrossEncoder | 600 | ~5,500 tokens |

**Complex patterns (checked first, always win):**
```
"over the last 6 months"     → trend/time-range query
"compare BP readings"        → comparison query
"how has HbA1c changed since..." → causal/progression query
"summarise history"          → multi-record overview
"pre-visit brief"            → always full pipeline
```

**Simple patterns:**
```
"last prescribed medication" → single fact lookup
"any allergies on file?"     → current-status lookup
"blood group"               → single attribute
"when was the last visit?"  → single record
```

**Unclassified:** queries < 7 words → simple; longer → complex (conservative default).

---

### Notification Templates

**File:** [backend/agents/notification_templates.py](../backend/agents/notification_templates.py)

Pre-written email templates that intercept `compose_email()` before the LLM is called — covering ~80% of all emails with zero LLM cost.

**Template registry:** `reminder`, `confirmation`, `cancellation`, `rescheduling`, `followup`

**LLM is still used when:**
- `staff_context` exceeds 80 characters (custom instructions present)
- `staff_context` contains keywords: `fast`, `bring`, `prepare`, `remind him/her`, `mention`, `make sure`, etc.
- Required fields missing (e.g. no `appointment_date` for a reminder)
- `email_type` not in registry (`alert`, custom)

**Variable substitution:**
```python
template.format(
    patient_name="Riya Shah",
    doctor_name="Dr. Anika Sharma",
    appointment_date="2026-03-25",
    appointment_slot="10:30 AM",
    followup_date="2026-04-10",
)
```

**Savings:** ~800 tokens saved per standard email. At 200 emails/month → ~160,000 tokens saved (~$0.10/month at gpt-4o-mini rates, significant at scale).

---

### Routing Cache

**Implemented in:** [backend/agents/supervisor.py](../backend/agents/supervisor.py)

In-memory TTL dict that caches supervisor LLM routing decisions per normalised message + role.

**Normalisation before hashing:**
```python
"Book Priya with Dr. Anika on March 5"
    → strip proper nouns → "Book [N] with [N] on [D]"
    → lowercase, strip spaces
    → md5("route:receptionist:book [n] with [n] on [d]")[:16]
    → same key as "Book Salman with Dr. Rohan on April 12"
```

**Cache placement:** after keyword pre-check and correction detection (those never hit the cache), before the LLM call.

**Not cached:**
- Correction messages ("actually...", "wait...") — context-dependent
- Low-confidence results (`< 0.70`) — uncertain, shouldn't be replayed
- Session-close signals — handled before cache check

**Eviction:** oldest entry deleted when size reaches 500.

---

## Full Conversation Example — Receptionist Flow

```
Staff:     "Check in Riya Shah"
Supervisor: keyword match → RECEPTIONIST (no LLM)

  [identify_patient]
  → search_patients("Riya Shah") → 1 result
  → "Found Riya Shah — 3 visit(s), last visit: 2026-02-14. Shall I proceed?"

Staff:     "Yes, book on 25 March"
Supervisor: keyword match "yes, book" → SCHEDULING (no LLM)

  [extract_appointment_details]
  → slot_picker fast path failed (no "Book X AM..." format)
  → LLM extracts: date="2026-03-25", patient_name="Riya Shah"
  → patient already in state → skip DB lookup
  → no doctor named, no slot → show doctor_picker UI

Staff:     [clicks Dr. Anika Sharma in doctor picker]
  → "Book 10:30 AM on 2026-03-25 for Riya Shah with Dr. Anika Sharma"
Supervisor: keyword match "book" → SCHEDULING

  [extract_appointment_details]
  → slot_picker regex match → fast path
  → all fields extracted: slot="10:30 AM", date="2026-03-25", doctor="Dr. Anika"
  [check_slot_availability] → slot is free
  [confirm_booking] → APT3F2A8B1C inserted
  → fires confirmation email in background
  → emits booking_confirm UI card
  → booking_done=True

Staff:     "No, that's all"
Supervisor: booking_done=True + session-close pattern → SESSION_END (no LLM)
  → "You're all set! Riya Shah's appointment is confirmed. Have a great day! 👋"
```

**LLM calls in this flow:** 1 (slot availability check in scheduling, for date extraction). The rest are keyword routing, fast-path parsing, and code-level checks.

---

## Full Conversation Example — Doctor Clinical Query

```
Doctor:    "What medications has Ajay Varma been on for the past year?"
Supervisor: RAG_AGENT routed (confidence 0.97)
  → staff_role="doctor" ✓ — allowed

  [think_and_act]
  → patient_id in state is "unknown"
  → Tool call: lookup_patient_by_name("Ajay Varma")
  [run_tool] → {"patient_id": "PT92D3B32E", "found": true}

  [think_and_act] — loop 2
  → complexity classifier: "past year" → complex
  → Tool call: rag_query("medications past year", "PT92D3B32E")
     → HybridRetriever: top-10 chunks (vector + BM25 + RRF)
     → CrossEncoder reranker
     → GPT synthesis (max 600 tokens)
  [run_tool] → {"answer": "Ajay Varma has been prescribed...", "sources": [...]}

  [think_and_act] — loop 3
  → answer is in tool results → final_answer, no more tools
  [format_answer] → appends source citations
  → "Based on the visit records, Ajay Varma has been prescribed:
     - Metformin 500mg (January 2026)
     - Lisinopril 10mg (October 2025)
     *Sources: VISIT_PT92_2026_01, VISIT_PT92_2025_10*"

LLM calls: 3 (lookup + query + synthesis inside rag_query)
```

---

## Configuration Reference

| Setting | Default | Description |
|---|---|---|
| `COMPRESSION_THRESHOLD` | 12 | Messages before compression triggers |
| `COMPRESS_WINDOW` | 8 | Oldest N messages to summarise |
| `KEEP_RECENT` | 4 | Messages always kept verbatim |
| `_CACHE_TTL_SECONDS` | 600 | Routing cache TTL (10 minutes) |
| `_CACHE_MAX_ENTRIES` | 500 | Max routing cache size |
| `MAX_TOOL_CALLS` | 5 | RAG agent ReAct loop guard |
| `MAX_RESCHEDULE_ATTEMPTS` | 3 | Scheduling decline retry limit |
| `MAX_EMAIL_RETRIES` | 3 | SMTP retry limit |
| `MAX_PATIENTS_PER_DAY` | 10 | Daily capacity per doctor |
| `_SHORT_QUERY_WORD_THRESHOLD` | 7 | RAG classifier: short = simple |
| `_CUSTOM_NOTE_CHAR_THRESHOLD` | 80 | Template: LLM if staff note > 80 chars |
| `confidence < 0.70` | — | Routes to fallback |

---

## Model Usage by Agent

All agents use `gpt-4o-mini` via the `make_chat_llm()` factory. Temperature is tuned per agent:

| Agent / Node | Temperature | Reason |
|---|---|---|
| Supervisor | 0 | Deterministic routing required |
| Receptionist (identify, validate) | 0 | Structured extraction, no creativity |
| Receptionist (collect_info) | 0 | Field collection, no paraphrasing |
| RAG Agent | 0.1 | Mostly factual, slight flexibility for synthesis |
| Scheduling | 0 | Date/slot extraction must be exact |
| Calendar | 0 | Query extraction and table formatting |
| Notification | 0.3 | Slight warmth in email tone |
| History Compressor | 0 | Summary must be accurate, not creative |
