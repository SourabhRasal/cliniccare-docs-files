# ClinicCare V2 — API Routes Reference

All routes are prefixed with `/api`. Base URL: `http://localhost:8000/api`

Authentication: JWT Bearer token from `POST /api/auth/login`
Role abbreviations: **D** = Doctor · **R** = Receptionist · **A** = Admin

---

## Auth

| Method | Route | Access | Description |
|--------|-------|--------|-------------|
| `POST` | `/auth/login` | Public | Login with email + password. Returns `{ access_token, user }` |
| `GET` | `/auth/me` | D · R · A | Returns current user info from JWT |

**Login request (form-urlencoded):**
```
username=dr.anika@cliniccare.in&password=secret
```
**Login response:**
```json
{ "access_token": "eyJ...", "user": { "id": "doc_001", "name": "Dr. Anika Sharma", "role": "doctor" } }
```

---

## Patients

| Method | Route | Access | Description |
|--------|-------|--------|-------------|
| `POST` | `/patients/` | D · R · A | Register a new patient |
| `GET` | `/patients/` | D · R · A | List patients. Doctor → own patients only. Receptionist/Admin → all |
| `GET` | `/patients/search?q=` | D · R · A | Search by name or phone. Doctor → own patients. R/A → all |
| `GET` | `/patients/{id}` | D · R · A | Get patient personal record. Doctor → own patients only |
| `PATCH` | `/patients/{id}` | D · A | Update patient info. Doctor → own patients only |
| `DELETE` | `/patients/{id}` | D · A | Delete patient + visits + ChromaDB embeddings |
| `GET` | `/patients/doctors/list` | D · R · A | List all active doctors (id + name + specialization) |

**Create patient body:**
```json
{
  "personal": {
    "name": "Ravi Kumar",
    "date_of_birth": "1990-05-15",
    "sex": "M",
    "blood_group": "O+",
    "phone": "+919876543210",
    "email": "ravi@email.com",
    "address": "123 Main St, Mumbai",
    "known_allergies": ["Penicillin"],
    "chronic_conditions": ["Diabetes"],
    "assigned_doctor_id": "doc_001"
  }
}
```

**Notes:**
- Doctor creating a patient → `assigned_doctor_id` is auto-set to their own ID
- Receptionist/Admin must explicitly set `assigned_doctor_id` (validated against active doctors)
- Editing a patient clears ChromaDB embeddings if they exist (`re_embed_required: true` in response)

---

## Visits

| Method | Route | Access | Description |
|--------|-------|--------|-------------|
| `GET` | `/patients/{id}/visits` | D · A | Get all visits for a patient, newest first |
| `POST` | `/patients/{id}/visit` | D | Record a new visit. Doctor must own the patient |
| `PATCH` | `/patients/{id}/visits/{visit_id}` | D · A | Update a visit. Resets embedding status to `pending` |
| `DELETE` | `/patients/{id}/visits/{visit_id}` | D · A | Delete a visit + its ChromaDB embedding |

**Add visit body:**
```json
{
  "visit_type": "Follow-up",
  "chief_complaint": "Persistent headache",
  "symptoms": "Headache for 3 days, mild fever",
  "diagnosis": "Tension headache",
  "weight_kg": 72,
  "bp": "120/80",
  "medications": [
    { "name": "Paracetamol", "dose": "500mg", "frequency": "Twice daily", "duration": "3 days" }
  ],
  "notes": "Patient advised rest",
  "followup_required": true,
  "followup_date": "2026-04-10"
}
```

**Notes:**
- `weight_kg` is **required**, must be integer
- `email` is **required** on patient creation
- `doctor_id` and `doctor_name` come from JWT — not from request body
- If `followup_required=true`, `metadata.pending_followup_date` is updated on the patient document

---

## RAG (Clinical AI — Doctor + Admin)

| Method | Route | Access | Description |
|--------|-------|--------|-------------|
| `POST` | `/rag/query` | D · A | One-shot clinical query against ChromaDB |
| `POST` | `/rag/chat` | D · A | Multi-turn RAG chat with conversation history |
| `GET` | `/rag/previsit-brief/{patient_id}` | D · A | Pre-visit summary for a patient |

**RAG query body:**
```json
{ "query": "What medications has this patient been on?", "patient_id": "PT92D3B32E" }
```

**RAG chat body:**
```json
{
  "message": "Any drug interactions from the last visit?",
  "patient_id": "PT92D3B32E",
  "history": [
    { "role": "user", "content": "What did the patient visit for last time?" },
    { "role": "assistant", "content": "Last visit on 2026-03-20 for Tension headache..." }
  ]
}
```

**Response includes:**
- `answer` — synthesised clinical answer
- `sources` — list of visit chunks used (visit_date, diagnosis, visit_type, rerank_score)
- `cached` — true if served from Redis cache
- `retrieval_count` — number of chunks retrieved before reranking

---

## Agents (Unified AI — Doctor + Receptionist + Admin)

| Method | Route | Access | Description |
|--------|-------|--------|-------------|
| `POST` | `/agents/chat` | D · R · A | Unified multi-agent chat. Role determines which agents are reachable |
| `POST` | `/agents/webhook` | Webhook secret | Resume suspended scheduling graph (patient reply / cron) |
| `GET` | `/agents/thread/{thread_id}` | D · R · A | Fetch full conversation history for a thread |

**Chat request:**
```json
{
  "message": "Are there any follow-ups today?",
  "thread_id": "optional-uuid-to-resume",
  "patient_id": "optional-PT-id-to-pre-populate"
}
```

**Chat response:**
```json
{
  "thread_id": "550e8400-e29b-41d4-a716-446655440000",
  "response": "Schedule on 2026-03-20 (2 events):\n\n• FOLLOW-UP — Ajay Varma | 2026-03-20 | Dr: Anika Sharma",
  "current_agent": "CalendarAgent",
  "patient_id": null,
  "sources": [],
  "cached": false,
  "retrieval_count": 0
}
```

### Agent Routing by Role

| Agent | Receptionist | Doctor | Admin | Description |
|-------|-------------|--------|-------|-------------|
| **RECEPTIONIST** | ✅ | ❌ | ❌ | Patient check-in, registration |
| **RAG_AGENT** | ❌ | ✅ | ❌ | Clinical history queries |
| **SCHEDULING** | ✅ | ❌ | ❌ | Book / reschedule appointments |
| **NOTIFICATION** | ✅ | ❌ | ❌ | Send emails to patients |
| **CALENDAR** | ✅ | ✅ (own patients only) | ✅ (all doctors, unscoped) | Query schedule, follow-ups, cancel events |

### Doctor Calendar Scoping
When a doctor queries the calendar agent, all results are automatically filtered to their own patients:
- Appointments: `doctor_id = current_user.id`
- Follow-ups: `assigned_doctor_id = current_user.id`

Doctors never see other doctors' schedules.

### Webhook request (for scheduling confirmation flow):
```json
{
  "thread_id": "550e8400-...",
  "event_type": "patient_reply",
  "payload": "Yes, I confirm the appointment"
}
```
Auth: `X-Webhook-Secret: <secret>` header (not JWT).

---

## Appointments / Calendar

| Method | Route | Access | Description |
|--------|-------|--------|-------------|
| `GET` | `/appointments/` | D · R | List appointments + follow-ups. Doctor → own only. Receptionist → all |
| `PATCH` | `/appointments/{id}/cancel` | D · R | Cancel an appointment by ID |
| `GET` | `/appointments/available-slots` | D · R | Get booked/available time slots for a doctor+date |

**List appointments params:**
```
GET /appointments/?month=2026-03
```

**Available slots params:**
```
GET /appointments/available-slots?doctor_id=doc_001&date=2026-03-25
```

**Available slots response:**
```json
{
  "date": "2026-03-25",
  "doctor_id": "doc_001",
  "total_capacity": 10,
  "booked_count": 3,
  "remaining": 7,
  "booked_slots": ["09:00 AM", "10:00 AM", "02:00 PM"],
  "available_slots": ["09:30 AM", "10:30 AM", "11:00 AM", "..."]
}
```

**Clinic rules:**
- Hours: 09:00 AM – 04:30 PM
- Max 10 patients per doctor per day
- 12 fixed slots: 09:00, 09:30, 10:00, 10:30, 11:00, 11:30, 14:00, 14:30, 15:00, 15:30, 16:00, 16:30

---

## Admin

| Method | Route | Access | Description |
|--------|-------|--------|-------------|
| `POST` | `/admin/embed-batch` | A | Trigger embedding pipeline for all `pending` visits |
| `POST` | `/admin/retry-failed` | A | Re-queue `failed` embeddings |
| `GET` | `/admin/queue` | A | Show current embedding queue (pending / failed counts) |
| `GET` | `/admin/sync-check` | A | Check for MongoDB ↔ ChromaDB inconsistencies |
| `POST` | `/admin/sync-fix` | A | Fix detected sync inconsistencies |
| `GET` | `/admin/agent-stats` | A | Agent observability — aggregated metrics + warnings |
| `GET` | `/admin/agent-logs` | A | Agent observability — raw call log entries |
| `GET` | `/admin/users` | A | List all staff users |
| `POST` | `/admin/users` | A | Create a new staff user |
| `PATCH` | `/admin/users/{id}` | A | Update user (name, role, is_active) |

**Agent stats params:**
```
GET /admin/agent-stats?days=7
```

**Agent stats response:**
```json
{
  "days": 7,
  "since": "2026-03-13T10:00:00Z",
  "overall": {
    "total_calls": 248,
    "avg_latency_ms": 1240,
    "max_latency_ms": 14200,
    "total_input_tokens": 84200,
    "total_output_tokens": 31600,
    "fallback_count": 10,
    "error_count": 3,
    "fallback_rate": 0.0403,
    "error_rate": 0.0121
  },
  "by_agent": [
    { "agent": "CALENDAR", "call_count": 94, "avg_latency_ms": 820, "max_latency_ms": 2100, "total_input_tokens": 18000, "total_output_tokens": 8400, "error_count": 0, "fallback_count": 0 }
  ],
  "warnings": [
    { "level": "warning", "message": "Latency spike: 14200ms max in period" }
  ]
}
```

**Agent logs params:**
```
GET /admin/agent-logs?limit=50&agent=CALENDAR&role=doctor
```

Each log entry contains: `thread_id`, `timestamp`, `staff_id`, `staff_role`, `agent`, `latency_ms`, `input_tokens`, `output_tokens`, `supervisor_confidence`, `tool_calls_made`, `fallback`, `error`, `cache_hit`, `smtp_sent`

**Embed batch response:**
```json
{ "queued": 12, "already_embedded": 45, "failed": 0 }
```

---

## Health

| Method | Route | Access | Description |
|--------|-------|--------|-------------|
| `GET` | `/health` | Public | System health check |

**Health response:**
```json
{
  "status": "healthy",
  "mongodb": "connected",
  "chromadb": "connected",
  "redis": "connected"
}
```

---

## Error Responses

All errors follow FastAPI's standard format:
```json
{ "detail": "Patient PT92D3B32E not found" }
```

| HTTP Code | Meaning |
|-----------|---------|
| `400` | Bad request (invalid data, duplicate phone, invalid doctor_id) |
| `401` | Missing or invalid JWT |
| `403` | Insufficient role for this endpoint |
| `404` | Resource not found |
| `409` | Conflict (duplicate patient phone) |
| `500` | Server error (agent failure, DB error) |
| `503` | Agent system not initialised yet (retry in a moment) |

---

## Common Patterns

### Starting a new agent conversation
```bash
POST /api/agents/chat
{ "message": "Check in Ajay Varma" }
# → returns thread_id

POST /api/agents/chat
{ "message": "Book follow-up for April 10", "thread_id": "<from above>" }
# → scheduling agent reads patient context from thread state
```

### Patient scope for RAG (doctor)
```bash
# Without scope — searches all doctor's patients
POST /api/agents/chat
{ "message": "Which patients had high BP last month?" }

# With scope — restricts to one patient
POST /api/agents/chat
{ "message": "What medications was this patient on?", "patient_id": "PT92D3B32E" }
```

### Calendar queries (doctor — auto-scoped)
```bash
POST /api/agents/chat
{ "message": "Are there any follow-ups today?" }
# → Returns only THIS doctor's follow-ups for today

POST /api/agents/chat
{ "message": "Who comes in this week?" }
# → Returns appointments where doctor_id = current_user.id
```
