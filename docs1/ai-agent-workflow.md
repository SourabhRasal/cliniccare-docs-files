# ClinicCare V2 — AI Agent Workflow

## Architecture Overview

```
Staff types a message
         ↓
   POST /api/agents/chat
         ↓
    [SUPERVISOR]  ← classifies intent, routes to agent
         ↓
  ┌──────┼──────────┬─────────────┬──────────┐
  ↓      ↓          ↓             ↓          ↓
RECEPT  RAG      SCHEDULING   NOTIFICATION CALENDAR
AGENT   AGENT      AGENT         AGENT      AGENT
```

The **Supervisor** is the brain — it reads the message, classifies it using an LLM, and routes to one of 5 agents. Every response goes back to the staff member in the chat UI.

Role-based routing restricts which agents each staff role can reach:

| Agent | Receptionist | Doctor | Admin |
|-------|-------------|--------|-------|
| **RECEPTIONIST** | ✅ | ❌ | ❌ |
| **RAG_AGENT** | ❌ | ✅ | ❌ |
| **SCHEDULING** | ✅ | ❌ | ❌ |
| **NOTIFICATION** | ✅ | ❌ | ❌ |
| **CALENDAR** | ✅ | ✅ (own patients only) | ✅ (all doctors) |

---

## The 5 Agents

### 1. RECEPTIONIST AGENT — Patient Intake

Triggered when the receptionist wants to check in or register a patient.

```
Receptionist: "Check in Siddharth Rasal"
                    ↓
        identify_patient (searches MongoDB)
             ↓ [short-circuit if patient already in state]
         ┌──────────┴──────────┐
    [returning]           [new patient]
         ↓                     ↓
  fetch_patient_record    collect_info
  (shows full summary)    (asks for DOB, sex,
         ↓                phone, doctor...)
        END               validate_info
                               ↓
                         register_patient
                               ↓
                              END
```

**`fetch_patient_record` also stores `pending_followup_date` in state** so subsequent Notification or Scheduling agents can use it without re-fetching.

**What receptionist sees after check-in:**
```
✓ Returning patient confirmed:

Siddharth Rasal | Age: 23 | M
Phone: +919373260936
Doctor: Dr. Anika Sharma
Last visit: 2026-03-20
Total visits: 1
Known allergies: None on record
Chronic conditions: Diabetes
```

---

### 2. RAG AGENT — Clinical History Lookup

Triggered for clinical questions. Uses ChromaDB vector search + BM25 hybrid retrieval.

```
"What were the findings from last visit?"
              ↓
         think_and_act (ReAct loop)
              ↓
          run_tool (searches ChromaDB)
              ↓
         think_and_act (has answer?)
              ↓
         format_answer
              ↓
             END
```

- Max **5 tool calls** — then forced to answer with what it has
- **Doctors** access this via the unified `/rag` page which calls `/agents/chat` — the supervisor routes clinical queries here and calendar queries to CALENDAR, all in one thread
- Results include `sources` (visit chunks used) and `retrieval_count` in the API response

---

### 3. SCHEDULING AGENT — Appointments

Triggered for booking, rescheduling, or follow-up appointments.

```
"Book follow-up for Siddharth on April 10, 10:30 AM"
                    ↓
     extract_appointment_details
     (parses date, time, reason from message)
                    ↓
     check_slot_availability (MongoDB lookup)
                    ↓
          ┌─────────┴─────────┐
      [slot free]         [slot taken]
          ↓                   ↓
    confirm_booking          END
          ↓             (suggest alternatives)
    send_reminder
          ↓
    wait_for_confirmation  ← INTERRUPT (waits for patient reply)
          ↓
    classify_response
          ↓
  ┌───────┼──────────┬──────────┐
  ↓       ↓          ↓          ↓
confirm  decline  unclear   timeout
  ↓       ↓
send_    notify_
confirm_ doctor_of_
email    decline
```

> **The INTERRUPT is important** — the graph pauses at `wait_for_confirmation` and waits.
> When the patient replies (via webhook `POST /api/agents/webhook`), the graph resumes.

---

### 4. NOTIFICATION AGENT — Sending Emails

Triggered when staff explicitly asks to **send** a notification or email.

> **CRITICAL DISTINCTION**: "What is the patient's email?" → RECEPTIONIST (info query)
> "Send email to the patient" → NOTIFICATION (action)

```
"Send follow-up notification to this patient"
                    ↓
            compose_email
     (infers email_type from intent,
      reads staff message for specific dates,
      uses pending_followup_date from state,
      fetches doctor name from state,
      LLM writes the email body)
                    ↓
             send_email (SMTP)
                    ↓
      [success] → log_result → END
      [fail]    → retry (max 3×) → give_up → END
```

**Email content rules:**
- Includes: patient name, appointment/follow-up date, doctor name, clinic contact
- Closes with: "Warm regards, ClinicCare Team"
- Never includes: clinical data (diagnoses, medications, allergies)
- Uses `pending_followup_date` from state for accurate dates — so always check in the patient first

**Email types and subjects:**

| email_type | Subject line |
|---|---|
| `reminder` | Appointment Reminder — ClinicCare |
| `confirmation` | Appointment Confirmed — ClinicCare |
| `cancellation` | Appointment Update — ClinicCare |
| `rescheduling` | Follow-up Rescheduled — ClinicCare |
| `followup` | Follow-up Appointment — ClinicCare |
| `alert` | Important Update from ClinicCare |

---

### 5. CALENDAR AGENT — Schedule Queries

Triggered for reading and managing existing appointments and follow-up dates.

```
"Are there any follow-ups today?"
                    ↓
         _handle_query (or _handle_cancel)
                    ↓
         query appointments + followups
         from MongoDB
                    ↓
         format results → END
```

**Doctor scoping:** When a doctor queries the Calendar agent, results are automatically filtered to their own patients only:
- Appointments: `doctor_id = staff_id`
- Follow-ups: `assigned_doctor_id = staff_id`

**Admin access:** Admins see **all doctors** — no scope applied. Useful for clinic-wide oversight ("How many bookings for Dr. Anika today?", "Doctor 2 week plan").

**Use CALENDAR for:**
- Viewing appointments or follow-ups (today, this week, by date, by patient)
- Cancelling / deleting an appointment or follow-up by ID
- Checking available slots for a date

**Use SCHEDULING for:**
- Creating a new appointment or booking a follow-up

---

## Supervisor — Routing Logic

The supervisor classifies every message and enforces role-based restrictions:

```
1. LLM classifies message → {agent, intent, confidence}
2. confidence < 0.70 → fallback (with role-specific hint)
3. staff_role == "doctor" and agent not in (RAG_AGENT, CALENDAR) → fallback
4. staff_role == "admin" and agent != CALENDAR → fallback
5. Otherwise → route to agent node
```

**Fallback messages are role-aware:**

| Role | Fallback hint |
|------|---------------|
| **Doctor** | "Clinical questions: ... / Schedule & follow-ups: ..." |
| **Admin** | "I can only help with clinic schedule queries. Try: 'How many bookings for Dr. Anika today?'" |
| **Receptionist** | "Check in / register / book / send notification..." |

---

## Step-by-Step: How Each Role Uses the Agent

### Receptionist — Patient workflow

```
Step 1: "Check in Siddharth Rasal"
→ RECEPTIONIST: finds patient, shows full summary (allergies, last visit, doctor name)
  [pending_followup_date stored in state]

Step 2: "Book follow-up for April 10, 10:30 AM"
→ SCHEDULING: creates the appointment

Step 3: "Send follow-up notification to the patient"
→ NOTIFICATION: composes email using pending_followup_date from state, sends via SMTP
```

### Doctor — Unified clinical + calendar interface (`/rag` page)

```
"What medications has Priya been on?"
→ Supervisor routes to RAG_AGENT → searches ChromaDB → returns clinical answer with sources

"Are there any follow-ups today?"
→ Supervisor routes to CALENDAR → queries MongoDB → returns only THIS doctor's follow-ups

Both queries in the same thread — patient context carries across agents.
```

### Admin — Clinic oversight (`/admin` page calendar panel)

```
"How many bookings does Dr. Anika have today?"
→ CALENDAR (unscoped) → all appointments for that doctor on today's date

"Doctor 2 week plan"
→ CALENDAR → all appointments and follow-ups this week for doctor 2

Any non-calendar query → fallback with schedule-query hint
```

### Walk-in new patient (Receptionist)

```
Step 1: "Register new patient, name is Priya Shah"
→ Agent asks for DOB, Sex, Phone, Doctor assignment (turn by turn)

Step 2: (Receptionist fills in answers)
→ Agent validates all fields, calls create_patient

Step 3: "Assign her to Dr. Anika Sharma, send welcome email"
→ Patient registered + notification sent
```

---

## Thread Context — Critical Rule

The `thread_id` is the key to continuity. Every message in the same chat window reuses the same thread. State carries across agents:

- After **Step 1** (check-in) → `patient_id`, `patient_email`, `assigned_doctor_name`, `pending_followup_date` stored in state
- **Step 2** (scheduling) reads that state — receptionist doesn't need to repeat the patient name
- **Step 3** (notification) already has the email address and followup date — no need to provide them again

> **Always continue in the same chat window for one patient's workflow.**
> Starting a new chat = new thread = patient context is lost.

---

## Role Access Summary

| Feature | Receptionist | Doctor | Admin |
|---|---|---|---|
| AI Agent chat (`/agent` page) | ✅ | ❌ | ❌ |
| Doctor unified chat (`/rag` page → agents) | ❌ | ✅ | ❌ |
| Admin calendar chat (`/admin` page) | ❌ | ❌ | ✅ |
| Patient check-in / registration | ✅ | ❌ | ❌ |
| Scheduling & follow-ups | ✅ | ❌ | ❌ |
| Notification emails | ✅ | ❌ | ❌ |
| RAG clinical queries | ❌ | ✅ | ❌ |
| Calendar queries — own patients | ✅ | ✅ | — |
| Calendar queries — all doctors | ✅ | ❌ | ✅ |
| Embedding pipeline | ❌ | ❌ | ✅ |
| User management | ❌ | ❌ | ✅ |

---

## API Reference

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `/api/agents/chat` | POST | Receptionist / Doctor / Admin JWT | Send a message to the agent |
| `/api/agents/webhook` | POST | X-Webhook-Secret header | Resume suspended graph (patient reply, cron) |
| `/api/agents/thread/{id}` | GET | Any staff JWT | Fetch full conversation history |

### Chat request body
```json
{
  "message": "Check in Siddharth Rasal",
  "thread_id": "optional-uuid-to-resume",
  "patient_id": "optional-PT-id-to-pre-populate"
}
```

### Chat response body
```json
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

`sources`, `cached`, and `retrieval_count` are populated when `current_agent` is `RAGAgent`.

### Webhook request body (for resuming scheduling after patient reply)
```json
{
  "thread_id": "uuid-of-suspended-thread",
  "event_type": "patient_reply",
  "payload": "Yes, I confirm the appointment"
}
```

---

## Current Limitations

| Limitation | Impact |
|---|---|
| `wait_for_confirmation` requires patient reply via webhook | Patient email/SMS reply needs external integration (e.g. Twilio, SendGrid inbound) |
| `assigned_doctor_name` only available after check-in | Sending a notification without checking in the patient first = doctor shows as "not specified" in email |
| Doctor RAG queries without `patient_id` search all of that doctor's patients | May return results across multiple patients if not scoped |

> **Correct sequence is always: check in patient first → then schedule or notify**
> so patient context (name, email, doctor, pending_followup_date) is loaded into state before other agents run.
