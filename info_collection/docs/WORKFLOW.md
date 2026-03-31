# ClinicCare Phase 3 — Agent Workflow Reference

> Graph structure · Node explanations · State flow · Code walkthrough

---

## 1. Core Concepts

### StateGraph
Every agent is a `StateGraph`. A graph has:
- **Nodes** — Python async functions that receive state and return partial updates
- **Edges** — define which node runs next (fixed or conditional)
- **State** — a shared `TypedDict` that all nodes read from and write to
- **Checkpointer** — serialises state to Postgres after every node

```python
# How a graph is built (simplified):
graph = StateGraph(AgentState)
graph.add_node("supervisor", supervisor_node)
graph.add_node("rag_agent", think_and_act)
graph.add_edge(START, "supervisor")
graph.add_conditional_edges("supervisor", route_fn, {"rag_agent": "rag_agent"})
compiled = graph.compile(checkpointer=PostgresSaver(conn))
```

### Reducers
```python
# messages uses add_messages reducer — APPENDS, never replaces:
messages: Annotated[list, add_messages]

# All other fields use last-write-wins:
patient_id: Optional[str]   # node writes → overwrites previous value
```

### Node Signature
```python
# Every node must have this signature:
async def my_node(state: AgentState) -> dict:
    # Read from state
    value = state["some_key"]
    # Return ONLY changed keys (partial update)
    return {"another_key": new_value}
```

---

## 2. Agent State — All Fields

```python
class AgentState(TypedDict):
    # Conversation
    messages: Annotated[list, add_messages]   # append-only

    # Routing (set by supervisor)
    current_agent: str        # RECEPTIONIST | RAG_AGENT | SCHEDULING | NOTIFICATION
    intent: str               # classified intent
    confidence: float         # 0.0-1.0 — below 0.70 → fallback
    fallback_reason: Optional[str]

    # Staff context
    staff_id: str             # JWT user_id
    staff_name: str
    staff_role: str           # receptionist | admin

    # Patient context
    patient_id: Optional[str]
    patient_name: Optional[str]
    patient_email: Optional[str]
    patient_phone: Optional[str]
    is_new_patient: Optional[bool]
    assigned_doctor_id: Optional[str]
    assigned_doctor_name: Optional[str]

    # Receptionist
    collected_fields: Optional[dict]     # partial registration data
    registration_attempts: int

    # RAG Agent
    rag_query: Optional[str]
    rag_answer: Optional[str]
    rag_sources: List[dict]
    tool_calls_made: int                 # loop guard, max 5

    # Scheduling
    appointment_date: Optional[str]      # "2026-04-15"
    appointment_slot: Optional[str]      # "10:30 AM"
    confirmation_status: Optional[str]   # confirmed|declined|unclear|timeout
    reminder_sent: bool
    scheduling_retry_count: int          # max 3

    # Notification
    email_type: Optional[str]            # reminder|confirmation|cancellation
    email_body: Optional[str]
    email_sent: bool
    email_attempt: int                   # retry counter

    # Error tracking
    error: Optional[str]
    error_count: int

    # Thread metadata
    thread_id: str                       # PostgresSaver key
```

---

## 3. Supervisor — How It Works

### What it does
The supervisor is always the first node. It classifies the incoming message and sets `current_agent` + `confidence` in state.

### Code Flow
```python
async def supervisor_node(state: AgentState) -> dict:
    last_message = state["messages"][-1].content

    # LLM call with routing prompt (temperature=0 for deterministic routing)
    response = await _llm.ainvoke([
        SystemMessage(content=SUPERVISOR_SYSTEM_PROMPT),
        HumanMessage(content=last_message),
    ])

    # Parse JSON response
    try:
        parsed = json.loads(response.content)
        # → {"agent": "RECEPTIONIST", "intent": "new_patient_checkin", "confidence": 0.95}
    except json.JSONDecodeError:
        return {"current_agent": "UNKNOWN", "confidence": 0.0, "fallback_reason": "parse_error"}

    return {
        "current_agent": parsed["agent"],
        "intent": parsed["intent"],
        "confidence": parsed["confidence"],
    }
```

### Routing Function (Conditional Edge)
```python
def route_to_agent(state: AgentState) -> str:
    # Confidence guard — below 0.70 always goes to fallback
    if state["confidence"] < 0.70:
        return "fallback"

    return {
        "RECEPTIONIST": "receptionist_agent",
        "RAG_AGENT":    "rag_agent",
        "SCHEDULING":   "scheduling_agent",
        "NOTIFICATION": "notification_agent",
        "UNKNOWN":      "fallback",
    }.get(state["current_agent"], "fallback")
```

### Graph Wiring
```python
graph.add_edge(START, "supervisor")
graph.add_conditional_edges(
    "supervisor",
    route_to_agent,
    {
        "receptionist_agent": "identify_patient",
        "rag_agent":          "think_and_act",
        "scheduling_agent":   "extract_appointment_details",
        "notification_agent": "compose_email",
        "fallback":           "fallback_node",
    }
)
```

---

## 4. Receptionist Agent — Sequential + Conditional

### Graph
```
identify_patient
  ├── [returning] → fetch_patient_record → END
  └── [new]       → collect_info → validate_info → register_patient → END
                                       ↑_________|  (loop if missing fields)
```

### Node 1 — identify_patient
Calls `search_patients` tool with extracted name/phone. Sets `is_new_patient`.
```python
# Returns:
{
    "is_new_patient": False,        # or True
    "patient_id": "PT92D3B32E",     # if found
    "patient_name": "Rahul Verma",
}
```

### Conditional Edge
```python
def route_after_identify(state: AgentState) -> str:
    return "collect_info" if state.get("is_new_patient") else "fetch_patient_record"
```

### Node 2a — fetch_patient_record (returning patient)
Calls `get_patient` tool. Returns formatted summary with allergies, last visit, conditions.

### Node 2b — collect_info (new patient)
Multi-turn conversation. LLM extracts fields one by one:
- `full_name`, `date_of_birth`, `sex`, `phone` (required)
- `assigned_doctor_id` (uses `get_doctors_list` tool to show options)

State key `collected_fields` accumulates fields across turns.

### Node 3 — validate_info
Checks all required fields present. Returns to `collect_info` if missing. After 3 failures → escalate.

### Node 4 — register_patient
Calls `create_patient` tool. On 409 duplicate phone → treats as returning patient.

---

## 5. RAG Agent — Cyclic ReAct Loop

### Graph
```
think_and_act ◄─────────────────────────────┐
    │                                        │
    ├── [tool_call]  → run_tool ─────────────┘  (cycle)
    └── [final_answer] → format_answer → END

# Loop guard: tool_calls_made >= 5 → force format_answer
```

### Node 1 — think_and_act
LLM with tools bound. Decides: call tool OR answer directly.
```python
async def think_and_act(state: AgentState, tools: list) -> dict:
    # Loop guard first
    if state.get("tool_calls_made", 0) >= MAX_TOOL_CALLS:
        return {"intent": "force_final_answer"}

    llm_with_tools = _llm.bind_tools(tools)
    response = await llm_with_tools.ainvoke([
        SystemMessage(content=RAG_AGENT_SYSTEM.format(patient_id=patient_id)),
        *state["messages"],   # Full conversation history
    ])

    if response.tool_calls:
        return {"messages": [response], "intent": "tool_call"}
    else:
        return {"messages": [response], "intent": "final_answer", "rag_answer": response.content}
```

### Node 2 — run_tool (parallel dispatch)
```python
async def run_tool(state: AgentState, tools: list) -> dict:
    tool_calls = state["messages"][-1].tool_calls
    tool_map = {t.name: t for t in tools}

    # ALL tool calls run in parallel
    async def dispatch(call):
        tool_fn = tool_map.get(call["name"])
        result = await tool_fn.ainvoke(call["args"])
        return ToolMessage(content=json.dumps(result), tool_call_id=call["id"])

    tool_results = await asyncio.gather(*[dispatch(c) for c in tool_calls])

    return {
        "messages": list(tool_results),
        "tool_calls_made": state["tool_calls_made"] + len(tool_calls),
    }
```

### Conditional Edge
```python
def route_after_think(state: AgentState) -> str:
    return "format_answer" if state["intent"] in ("final_answer", "force_final_answer") else "run_tool"

# The cycle: run_tool always goes back to think_and_act
graph.add_edge("run_tool", "think_and_act")
```

### Available RAG Tools
```
rag_query(query, patient_id)    → calls Phase 2 RAGService.query()
previsit_brief(patient_id)      → calls Phase 2 RAGService.get_previsit_brief()
get_patient(patient_id)         → calls Phase 1 PatientService.get_patient_by_id()
```

---

## 6. Scheduling Agent — Sequential + interrupt()

### Graph
```
extract_appointment_details
  └──► check_slot_availability
         └──► confirm_booking ─────────────────────────────────► [DORMANT]
                                                                      │
                                                        D-1 cron resumes here
                                                                      │
               send_reminder ◄────────────────────────────────────────┘
                    │
              wait_for_confirmation  ← interrupt() PAUSE
                    │
                    │  webhook resumes here
                    │
              classify_response
                    │
         ┌──────────┼──────────┐──────────────┐
         │          │          │               │
    confirmed    declined   unclear         timeout
         │          │          │               │
send_confirmation  offer_  ask_            notify_
    _email      alternatives clarification  doctor
         │          │          │               │
        END       [interrupt] [interrupt]     END
                    │          │
               loop back to classify_response
```

### interrupt() Explained
```python
async def wait_for_confirmation(state: AgentState) -> dict:
    # THIS LINE PAUSES THE GRAPH:
    # 1. State is checkpointed to Postgres
    # 2. Function returns — FastAPI response goes back to caller
    # 3. Graph is suspended — zero compute, can wait for days
    patient_reply = interrupt("Waiting for patient reply")

    # EXECUTION RESUMES HERE when webhook calls:
    # graph.ainvoke(Command(resume=patient_reply), config={"thread_id": tid})
    return {"messages": [HumanMessage(content=str(patient_reply))]}
```

### How D-1 Cron Resumes the Graph
```python
# In Celery task (backend/tasks.py):
async def send_d1_reminders():
    # Find appointments scheduled for tomorrow
    tomorrow = date.today() + timedelta(days=1)
    appointments = await db["appointments"].find({
        "appointment_date": str(tomorrow),
        "status": "scheduled",
    }).to_list(None)

    for apt in appointments:
        thread_id = apt["scheduling_thread_id"]
        # Resume the dormant graph
        await agent_graph.ainvoke(
            Command(resume="cron_d1_trigger"),
            config={"configurable": {"thread_id": thread_id}},
        )
```

### Classify Response Logic
```python
CLASSIFY_PROMPT = """Classify the patient reply as: confirmed | declined | unclear"""

async def classify_response(state: AgentState) -> dict:
    reply = state["messages"][-1].content
    response = await _llm.ainvoke([SystemMessage(CLASSIFY_PROMPT.format(reply=reply))])
    classification = response.content.strip().lower()
    return {"confirmation_status": classification}
```

### Retry Guard
```python
def route_after_classification(state: AgentState) -> str:
    status = state["confirmation_status"]
    retries = state.get("scheduling_retry_count", 0)

    if status == "confirmed":               return "send_confirmation_email"
    if status == "declined" and retries < 3: return "offer_alternatives"
    if status == "declined":                return "notify_doctor_of_decline"
    if status == "unclear":                 return "ask_clarification"
    return "notify_doctor_of_decline"   # timeout or error
```

---

## 7. Notification Agent — Sequential with Retry

### Graph
```
compose_email
    └──► send_email ◄──────────────────────────────────┐
              │                                          │
         route_after_send()                             │
          ├──[retry]──────────────────────────────────► ┘  (max 3)
          └──[done]──► log_result → END
```

### compose_email
LLM writes email body from state context. PHI explicitly forbidden by system prompt.
```python
async def compose_email(state: AgentState) -> dict:
    prompt = EMAIL_COMPOSE_PROMPT.format(
        patient_name=state["patient_name"],
        email_type=state["email_type"],       # reminder | confirmation | cancellation
        appointment_date=state["appointment_date"],
        doctor_name=state["assigned_doctor_name"],
    )
    response = await _llm.ainvoke([SystemMessage(prompt), HumanMessage("Compose.")])
    return {"email_body": response.content, "email_attempt": 1}
```

### send_email with Retry
```python
async def send_email(state: AgentState) -> dict:
    attempt = state.get("email_attempt", 1)

    if attempt > 1:
        await asyncio.sleep(2 ** (attempt - 1))  # 2s, 4s backoff

    try:
        async with aiosmtplib.SMTP(hostname=settings.smtp_host) as smtp:
            await smtp.starttls()
            await smtp.login(settings.smtp_username, settings.smtp_password)
            await smtp.send_message(msg)
        return {"email_sent": True}

    except aiosmtplib.SMTPException as e:
        if attempt < 3:
            return {"email_attempt": attempt + 1, "intent": "retry_email"}
        return {"email_sent": False, "error": str(e)}
```

---

## 8. Tools Layer — Dependency Injection Pattern

### Why a factory function (not module-level tools)
```python
# WRONG — can't inject db:
@tool
async def search_patients(query: str) -> dict:
    # No db available here at module import time

# CORRECT — closure captures db:
def create_patient_tools(db: AsyncIOMotorDatabase):
    @tool
    async def search_patients(query: str) -> dict:
        service = PatientService(db)   # db captured by closure
        return await service.search_patients(query, doctor_id=None)

    return [search_patients, ...]

# In graph.py (called once at startup):
patient_tools = create_patient_tools(db)
```

### Wrapping Nodes with Dependencies
```python
# Nodes need db, tools etc. — but LangGraph expects signature: fn(state) -> dict
# Solution: closure wrapper

def _wrap(node_fn, **kwargs):
    @functools.wraps(node_fn)
    async def wrapped(state: AgentState) -> dict:
        return await node_fn(state, **kwargs)
    return wrapped

# Usage in build_graph():
graph.add_node("identify_patient", _wrap(identify_patient, tools=patient_tools))
graph.add_node("confirm_booking",  _wrap(confirm_booking,  db=db))
```

---

## 9. API Layer

### POST /agents/chat
```
Request:  { message, thread_id?, patient_id? }
Auth:     JWT — receptionist or admin only

Flow:
  1. Generate thread_id if new conversation
  2. Build initial AgentState with staff context
  3. graph.ainvoke(state, config={"thread_id": thread_id})
  4. Extract last AIMessage from result
  5. Return { thread_id, response, current_agent, patient_id }

Thread resumption:
  - Client sends same thread_id in next message
  - LangGraph loads state from Postgres, appends new message
  - Conversation continues seamlessly
```

### POST /agents/webhook
```
Request:  { thread_id, event_type, payload }
Auth:     X-Webhook-Secret header (shared secret, not JWT)

Flow:
  1. Verify webhook secret matches WEBHOOK_SECRET env var
  2. graph.ainvoke(Command(resume=payload), config={"thread_id": thread_id})
  3. LangGraph loads suspended graph, resumes after interrupt()
  4. Return { status: "processed" }

Used by:
  - D-1 cron: event_type="cron_d1_trigger", payload="send_reminder"
  - Patient reply handler: event_type="patient_reply", payload="Yes, confirmed"
  - Timeout checker: event_type="cron_timeout", payload="timeout"
```

---

## 10. Complete Request Lifecycle — New Patient Check-In

```
1. Receptionist types: "Check in Vikram Nair, phone 9876501234"
   POST /agents/chat  {message: "...", thread_id: null}

2. FastAPI route:
   - Verifies JWT → role=receptionist ✓
   - Generates thread_id = "550e8400-..."
   - Builds initial AgentState with staff context
   - Calls graph.ainvoke(state, config={"thread_id": "550e..."})

3. LangGraph starts execution:
   [START] → supervisor_node

4. supervisor_node:
   - Sends message to GPT-4o-mini with routing prompt
   - LLM returns: {"agent": "RECEPTIONIST", "confidence": 0.97}
   - State updated: current_agent="RECEPTIONIST", confidence=0.97
   - PostgresSaver writes checkpoint to Supabase

5. route_to_agent() returns "receptionist_agent"
   → LangGraph runs identify_patient node

6. identify_patient:
   - LLM extracts: name="Vikram Nair", phone="9876501234"
   - Calls search_patients tool with "Vikram Nair"
   - Tool calls PatientService.search_patients()
   - MongoDB regex query returns 0 results
   - is_new_patient=True written to state
   - Checkpoint written to Supabase

7. route_after_identify() returns "collect_info"

8. collect_info:
   - LLM sees is_new_patient=True, collected_fields={}
   - Calls get_doctors_list tool
   - Returns list of doctors to staff
   - Asks: "I'll need a few details. What is the patient's date of birth?"
   - Checkpoint written
   - LangGraph returns response to FastAPI

9. FastAPI returns to client:
   {thread_id: "550e...", response: "What is the patient's date of birth?", current_agent: "RECEPTIONIST"}

10. Receptionist replies: "15th March 1985"
    POST /agents/chat {message: "15th March 1985", thread_id: "550e..."}

11. LangGraph loads Supabase checkpoint for "550e..."
    Appends new HumanMessage to state["messages"]
    Resumes from collect_info

... [continues until all fields collected, then validate_info → register_patient]

Final response:
    {response: "✓ Patient Vikram Nair registered. Patient ID: PT7B3A2C1D", current_agent: "RECEPTIONIST"}
```

---

## 11. Fallback System

```python
async def fallback_node(state: AgentState) -> dict:
    reason = state.get("fallback_reason", "unknown")

    # Log everything for monitoring — never expose internals to user
    logger.warning("agent_fallback", reason=reason, error=state.get("error"))

    messages = {
        "low_confidence": "I wasn't sure how to handle that. Could you clarify:\n"
                          "1. Check in / register a patient\n"
                          "2. Ask a clinical question\n"
                          "3. Book an appointment\n"
                          "4. Send a notification",
        "parse_error":    "I had a temporary issue. Please try rephrasing.",
        "tool_error":     "System error. Please try again or contact IT support.",
        "llm_timeout":    "AI assistant temporarily unavailable. Try again shortly.",
        "unknown":        "Something went wrong. Please try again.",
    }

    return {
        "messages": [AIMessage(content=messages.get(reason, messages["unknown"]))],
        "current_agent": "fallback",
        "error_count": state.get("error_count", 0) + 1,
    }
```

### All Fallback Triggers

| Trigger | Detection | fallback_reason |
|---|---|---|
| Low supervisor confidence | `confidence < 0.70` | `low_confidence` |
| LLM returns bad JSON | `json.JSONDecodeError` | `parse_error` |
| Tool raises exception | `try-except` in run_tool | `tool_error` |
| OpenAI timeout | `asyncio.timeout(30)` | `llm_timeout` |
| ReAct loop guard | `tool_calls_made >= 5` | force `format_answer` |
| 3 registration failures | `registration_attempts >= 3` | escalates directly |
| 3 scheduling declines | `scheduling_retry_count >= 3` | → `notify_doctor` |
| 48h no patient reply | cron timeout checker | `timeout` → `notify_doctor` |
| Postgres unreachable | `CheckpointerError` | HTTP 503 from route |
