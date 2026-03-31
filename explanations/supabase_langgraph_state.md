# Supabase + LangGraph State Storage in ClinicCare V2

## The Core Problem This Solves

The AI agent system in this project handles multi-turn conversations. A receptionist might have this exchange:

```
Turn 1: "Find patient Arjun Mehta"
         → Agent searches MongoDB, finds the patient, stores patient_id internally

Turn 2: "Book him an appointment with Dr. Sharma on Thursday"
         → Agent needs to remember: who is "him"? What is the patient_id?

Turn 3: "Actually make it Friday instead"
         → Agent needs the full context of the previous 2 turns to understand this
```

Without state persistence, every message is isolated. The agent forgets everything between turns. You would need to re-identify the patient on every single message.

LangGraph solves this with a **checkpointer** — a system that saves the entire conversation state after every step. Supabase (PostgreSQL) is where that state is stored.

---

## What is LangGraph?

LangGraph is a framework for building multi-agent AI systems as graphs. Instead of a single AI responding, you have:

- A **supervisor** that reads the message and decides which agent should handle it
- Specialized **agents** (Receptionist, RAG, Scheduling, Notification) that each handle one domain
- **Edges** that define which agent can hand off to which

Each agent can take multiple steps (nodes) to complete its task. For example, the Scheduling Agent goes through: extract details → check slot → confirm booking → send reminder → wait for reply → classify reply → send confirmation email.

All of this happens across multiple user messages. The state needs to persist between each one.

---

## What is AgentState?

`AgentState` is a Python TypedDict — a structured dictionary that holds everything the agent system needs to know at any point in the conversation.

It contains:

**Conversation history:**
- `messages` — the full list of all messages (user + AI + tool calls), never overwritten, always appended

**Routing and control:**
- `current_agent` — which agent is currently active (RECEPTIONIST, RAG_AGENT, SCHEDULING, etc.)
- `intent` — what the supervisor classified the user's message as
- `confidence` — 0.0 to 1.0, if below 0.70 the system falls back rather than guessing

**Staff context (who is using the system):**
- `staff_id`, `staff_name`, `staff_role` — from the JWT token, injected at the start of the conversation

**Patient context (built up during the conversation):**
- `patient_id` — MongoDB ID, set when the patient is identified
- `patient_name`, `patient_email`, `patient_phone`
- `is_new_patient` — controls whether the receptionist registers or looks up
- `assigned_doctor_id`, `assigned_doctor_name`

**Scheduling context:**
- `appointment_date`, `appointment_slot`
- `confirmation_status` — confirmed / declined / unclear / timeout
- `reminder_sent` — prevents sending the same reminder twice
- `booking_done` — prevents double-booking in a session

**Notification context:**
- `email_type`, `email_body`, `email_sent`, `email_attempt` — tracks the email sending with retry (max 3 attempts)

**Error tracking:**
- `error`, `error_count` — used for routing decisions, never shown to user

**Thread identity:**
- `thread_id` — UUID that links this entire conversation to its saved checkpoint in PostgreSQL

---

## How State Persistence Works — Step by Step

### Step 1: Conversation starts

The frontend sends a message to `POST /api/agents/chat`. If no `thread_id` is provided, a new UUID is generated.

```
thread_id = "a3f1-92bc-..."  ← UUID, new or from previous session
```

### Step 2: LangGraph loads the checkpoint

LangGraph calls the PostgresSaver checkpointer:
```
"Give me the saved state for thread_id = a3f1-92bc-..."
```

If this is a new thread → empty state is used, conversation starts fresh.
If this is an existing thread → the full state from last time is loaded from PostgreSQL, including all previous messages, patient context, booking status — everything.

### Step 3: Agent runs, state changes

The supervisor classifies the message. It routes to the appropriate agent. Each node (agent step) reads the current state, does work, and returns a dict of fields to update.

Example — Receptionist agent identifies a patient:
```
Node returns: {
    "patient_id": "PT92D3B32E",
    "patient_name": "Arjun Mehta",
    "patient_email": "arjun@email.com",
    "is_new_patient": False,
    "current_agent": "RECEPTIONIST"
}
```

These fields get merged into AgentState.

The `messages` field is special — it uses `add_messages` reducer, meaning new messages are **appended**, never replaced. This guarantees the full conversation history is always preserved.

### Step 4: Checkpoint saved

After every node completes, LangGraph automatically serializes the entire AgentState to JSON and writes it to PostgreSQL via `AsyncPostgresSaver`.

The table it writes to (auto-created by LangGraph's `checkpointer.setup()`):
```
langgraph_checkpoints
  - thread_id: "a3f1-92bc-..."
  - checkpoint_id: "step-007"
  - state_data: { ...entire AgentState as JSON... }
  - created_at: 2026-03-31T19:07:00Z
```

### Step 5: Next user message arrives

The receptionist sends a follow-up: "Book him for Thursday."

LangGraph loads the checkpoint again:
```
thread_id = "a3f1-92bc-..."
→ loads state from PostgreSQL
→ patient_id, patient_name are already there from Step 3
→ agent knows who "him" refers to without asking again
```

---

## Why PostgreSQL (Supabase) and Not MongoDB?

MongoDB is already used in this project for patient and visit data. Why not store agent state there too?

LangGraph's official checkpointers are built for SQL databases. The `AsyncPostgresSaver` is the production-grade implementation. It handles:

- Serialization and deserialization of complex state (nested dicts, lists, message objects)
- Versioning of checkpoints (multiple steps within one thread)
- Transactional writes (state is saved atomically, never partially)
- A specific table schema that LangGraph expects

Writing a custom MongoDB checkpointer would require replicating all of that. Using the official PostgresSaver with Supabase is the direct, supported path.

Supabase specifically was chosen because:
- It provides managed PostgreSQL — no server to maintain
- Free tier is sufficient for this scale
- Connection is straightforward via a `DATABASE_URL` string

---

## The IPv4 Fix — Why It Exists

There is a specific technical issue documented in `graph.py`:

Supabase's DNS sometimes returns an IPv6 address (e.g., `2406:da1a:...`). On Windows, the psycopg PostgreSQL driver often cannot connect to PostgreSQL over IPv6 on port 5432.

The fix: before connecting, resolve the Supabase hostname to its IPv4 address using `socket.getaddrinfo()`. Then connect directly to the IPv4 address, bypassing the IPv6 resolution entirely.

```
supabase-db-host.supabase.co  →  DNS lookup  →  IPv6: 2406:da1a:... (fails on Windows)
                                               →  IPv4: 13.215.43.x  (used instead)
```

This is a dev/Windows-specific issue. On Linux servers (production), it would not be needed.

---

## The Fallback: MemorySaver

If the Supabase connection fails for any reason, the system automatically falls back to `MemorySaver`.

```
[info]    agent_checkpointer  mode=postgres   ← Supabase is working
[warning] agent_checkpointer  mode=memory     ← using fallback
```

MemorySaver stores state in Python dictionaries in RAM. It works identically from the application's perspective — multi-turn conversations still work. The only difference: state is lost when the server restarts. This is acceptable for development and demos.

Indicators in the startup log tell you which mode is active.

---

## What Gets Serialized to PostgreSQL — Concrete Example

After a receptionist books an appointment, the state saved to PostgreSQL looks like this (simplified):

```json
{
  "thread_id": "a3f1-92bc-4d1e-8b3a",
  "messages": [
    {"role": "user", "content": "Find patient Arjun Mehta"},
    {"role": "assistant", "content": "Found Arjun Mehta (DOB: 12 Mar 1989). How can I help?"},
    {"role": "user", "content": "Book him with Dr. Sharma on Thursday at 11am"},
    {"role": "assistant", "content": "Appointment confirmed for Thursday 3 April at 11:00 AM with Dr. Sharma. Confirmation email sent."}
  ],
  "current_agent": "SCHEDULING",
  "intent": "book_appointment",
  "confidence": 0.92,
  "staff_id": "USR001",
  "staff_role": "receptionist",
  "patient_id": "PT92D3B32E",
  "patient_name": "Arjun Mehta",
  "patient_email": "arjun@email.com",
  "appointment_date": "2026-04-03",
  "appointment_slot": "11:00 AM",
  "assigned_doctor_id": "DR001",
  "assigned_doctor_name": "Dr. Sharma",
  "confirmation_status": "confirmed",
  "booking_done": true,
  "email_sent": true,
  "email_attempt": 1,
  "reminder_sent": true,
  "tool_calls_made": 2,
  "error": null,
  "error_count": 0
}
```

Every field of AgentState is there. If the receptionist continues this conversation tomorrow (same thread_id), all of this context is available instantly.

---

## Summary

| Concept | What it is | Why it is needed |
|---|---|---|
| AgentState | Shared dictionary all agents read/write | Single source of truth across agents and turns |
| thread_id | UUID per conversation | Links messages to their saved checkpoint |
| PostgresSaver | LangGraph's PostgreSQL checkpointer | Saves state after every node, loads it on next message |
| Supabase | Managed PostgreSQL | Hosts the checkpoint tables, no server management needed |
| MemorySaver | In-RAM fallback | Keeps the system running if Supabase is unreachable |
| add_messages reducer | Append-only messages field | Guarantees conversation history is never lost |
| IPv4 fix | Resolve hostname before connecting | Bypasses Windows IPv6 connection issue with Supabase DNS |

The one-line summary: **Supabase stores the agent's memory so it can continue a conversation where it left off, across multiple messages, without forgetting anything.**
