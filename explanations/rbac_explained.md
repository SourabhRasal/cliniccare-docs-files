# RBAC Explained — ClinicCare V2
## Role-Based Access Control: Who Can Do What, How and Why

---

## What is RBAC?

RBAC stands for Role-Based Access Control. Instead of giving permissions to individual users, you assign a **role** to each user, and the role determines what they can access.

In this system there are 3 roles:
- **doctor**
- **receptionist**
- **admin**

Every user in the database has exactly one of these roles. Every API endpoint checks the role before doing anything. If the role doesn't match, the request is rejected with a 403 Forbidden.

---

## The Three Roles — Purpose and Design Reasoning

### Doctor

A doctor's job is clinical — examining patients, recording findings, querying medical history, making diagnoses.

**Why restricted to own patients only?**

If Dr. Sharma could see Dr. Patel's patients, that violates clinical privacy. Each doctor has their own patient list. When they log in, they only see their patients. When they run a RAG query, it only searches their patients' records. This is not just a UI restriction — the backend enforces it at the database query level.

**Access summary:**
- View and manage only their own patients
- Save visit records for their own patients
- Run RAG clinical queries (scoped to their own patients)
- Generate pre-visit briefs
- Multi-turn RAG chat
- View calendar (own appointments)
- Download/email PDF reports for their own patients

---

### Receptionist

A receptionist's job is front-desk operations — checking patients in, registering new patients, booking appointments, sending notifications.

**Why can't a receptionist see clinical data?**

HIPAA-style principle: clinical records (diagnoses, medications, notes) are confidential medical information. A receptionist does not need to know a patient's diagnosis to book their appointment. They need name, phone, date, time — administrative data only.

**Why can a receptionist access all patients (not just one doctor's)?**

A receptionist serves the whole clinic. If Dr. Sharma's patient calls to reschedule, the receptionist at the front desk needs to find that patient regardless of which doctor they belong to.

**Access summary:**
- Search all patients (name, phone)
- Register new patients (must assign a doctor from the dropdown)
- Use the AI agent chat (Receptionist, Scheduling, Notification, Calendar agents)
- Book appointments via the agent
- Send emails to patients via the agent
- View calendar (all doctors)
- Cannot see clinical visit details (diagnoses, medications, notes)
- Cannot run RAG queries
- Cannot trigger embedding pipeline

---

### Admin

An admin's job is system management — not patient care, not front-desk operations. They manage the infrastructure, staff accounts, and data quality.

**Why can't an admin use the agent chat?**

The agent chat is designed for clinical workflows. A receptionist uses it to book appointments and register patients. An admin doesn't book appointments — that's not their job. Letting an admin use the agent would be misusing a clinical workflow tool for system admin purposes.

**Why can an admin see all patients and records?**

For audit purposes. If a doctor reports a data issue, the admin needs to investigate. If the embedding pipeline fails, the admin needs to diagnose which visit records are affected.

**Access summary:**
- View all patients and all visit records (read-only for audit)
- Trigger embedding pipeline (Run Pipeline)
- Monitor embedding queue status
- MongoDB ↔ ChromaDB sync check and fix
- View agent performance metrics (call counts, latency, error rates)
- Read agent logs
- Create, update, deactivate staff accounts (doctors, receptionists)
- View analytics dashboard (patient registrations, visit trends, diagnoses, doctor utilization)
- View audit logs (all data change events)
- Cannot use agent chat for patient workflows

---

## The Complete Access Matrix

| Feature | Doctor | Receptionist | Admin |
|---|---|---|---|
| View own patients | ✅ | ❌ | ✅ (all) |
| View all patients | ❌ | ✅ (search only) | ✅ |
| Register new patient | ✅ (own) | ✅ (assign to doctor) | ❌ |
| Save visit record | ✅ (own patients only) | ❌ | ❌ |
| Delete patient | ❌ | ❌ | ✅ |
| RAG clinical query | ✅ (own patients) | ❌ | ✅ (all patients) |
| Pre-visit brief | ✅ (own patients) | ❌ | ✅ |
| RAG chat | ✅ (own patients) | ❌ | ✅ |
| Agent chat | ✅ (RAG + Calendar) | ✅ (all agents) | ✅ (Calendar only) |
| Book appointments | ❌ (via agent) | ✅ (via agent) | ❌ |
| Calendar view | ✅ (own) | ✅ (all) | ✅ (all) |
| Download PDF | ✅ (own patients) | ❌ | ❌ |
| Run embedding pipeline | ❌ | ❌ | ✅ |
| Manage staff users | ❌ | ❌ | ✅ |
| View analytics | ❌ | ❌ | ✅ |
| View audit logs | ❌ | ❌ | ✅ |
| View agent metrics | ❌ | ❌ | ✅ |

---

## How RBAC is Implemented in the Backend

### Step 1 — Role is stored in MongoDB

When a user is created, their role is stored in the `users` collection:

```json
{
  "_id": "USR001",
  "email": "dr.anika@clinic.com",
  "hashed_password": "$2b$12$...",
  "name": "Dr. Anika Sharma",
  "role": "doctor",
  "is_active": true
}
```

### Step 2 — Role is embedded in the JWT token at login

When the user logs in, a JWT is created containing their role:

```json
{
  "sub": "USR001",
  "email": "dr.anika@clinic.com",
  "role": "doctor",
  "exp": 1743628800
}
```

This JWT is sent to the frontend and stored there. The frontend sends it with every request in the `Authorization: Bearer <token>` header.

**Why store role in the JWT instead of looking it up in MongoDB each time?**

Looking up the user's role in MongoDB on every request = 1 extra database query per API call (~50ms × every request = significant overhead). The role is already in the token, so decoding it is ~1ms cryptographic operation with no DB call.

Trade-off: if an admin changes a user's role, the old token still carries the old role until it expires (8 hours). Acceptable for a clinic because role changes are rare.

### Step 3 — Middleware decodes and verifies the JWT

For every protected request, FastAPI calls `get_current_user()` automatically:

```python
async def get_current_user(token: str = Depends(oauth2_scheme), db = Depends(get_db)):
    auth_service = AuthService(db)
    token_data = auth_service.decode_token(token)  # ~1ms crypto verification
    return token_data  # contains: user_id, email, role
```

This returns a `TokenData` object with `user_id`, `email`, and `role`. If the token is expired, tampered with, or missing, a 401 Unauthorized is returned before the route handler ever runs.

### Step 4 — Role-specific dependency functions

On top of `get_current_user`, there are specific dependency functions for each access level:

```python
async def require_doctor(current_user = Depends(get_current_user)):
    if current_user.role != "doctor":
        raise HTTPException(403, "Access restricted to doctors only")
    return current_user

async def require_admin(current_user = Depends(get_current_user)):
    if current_user.role != "admin":
        raise HTTPException(403, "Access restricted to admins only")
    return current_user

async def require_any_staff(current_user = Depends(get_current_user)):
    if current_user.role not in {"doctor", "admin", "receptionist"}:
        raise HTTPException(403, "Staff access required")
    return current_user
```

### Step 5 — Routes declare their required role

Each route handler declares which dependency it needs:

```python
# Only doctors can save a visit
@router.post("/{patient_id}/visit")
async def save_visit(current_user = Depends(require_doctor), ...):
    ...

# Doctors and admins can query RAG
@router.post("/query")
async def rag_query(current_user = Depends(require_doctor_or_admin), ...):
    ...

# Only admins can trigger embedding
@router.post("/embed-batch")
async def trigger_embed_batch(current_user = Depends(require_admin), ...):
    ...

# Any staff can register a patient
@router.post("/")
async def create_patient(current_user = Depends(require_any_staff), ...):
    ...
```

FastAPI evaluates the `Depends()` before the route handler runs. If the check fails (wrong role), the route handler never executes. The 403 is returned immediately.

---

## The Second Layer — Data-Level Scoping

Role checking at the route level is the first layer. The second layer is data-level scoping — even within the same role, what data can you see?

### Doctor's Patient Scoping

A doctor can only access patients assigned to them (`personal.assigned_doctor_id == current_user.user_id`).

**How it's enforced:**

In `patients.py` (GET /patients):
```python
if current_user.role == "doctor":
    filter_query["personal.assigned_doctor_id"] = current_user.user_id
# Admin: no filter → sees all patients
```

In `patient_service.py` (save_visit):
```python
if patient_doc["personal"]["assigned_doctor_id"] != doctor_id:
    raise PermissionError("Doctor does not have access to this patient")
```

In `rag.py` (RAG query):
```python
# Doctor's RAG is scoped to their own patients only
doctor_id_scope = current_user.user_id if current_user.role == "doctor" else None
```

This means: even if a doctor somehow knows another patient's ID and sends it directly in an API call, the backend checks whether that patient is assigned to them. If not → 403.

**Example scenario:**

Dr. Sharma logs in. Her JWT contains `user_id = "doc_001"`.

She opens the patients list. The backend query is:
```python
{"personal.assigned_doctor_id": "doc_001"}
```

She only sees her 47 patients. Dr. Patel's 63 patients are invisible.

If Dr. Sharma manually calls `GET /patients/PT99X` where PT99X belongs to Dr. Patel:
→ MongoDB returns the patient
→ Code checks `assigned_doctor_id` → it's `"doc_002"`, not `"doc_001"`
→ 403 Forbidden — even though the patient exists

---

### RAG Query Scoping

When a doctor runs a RAG query, the retrieval pipeline is scoped:

**ChromaDB vector search:**
```python
chroma_where = {"doctor_id": {"$eq": "doc_001"}}
```
Only vectors from Dr. Sharma's visits are searched.

**MongoDB BM25 search:**
```python
match_filter["doctor_id"] = "doc_001"
```
Only visits belonging to Dr. Sharma's patients are keyword-searched.

This means a doctor cannot accidentally (or deliberately) see another doctor's patient records via RAG queries. The scoping is applied at the database query level, not just in the application response.

**Admin is unscoped:**
Admins pass `doctor_id=None` to both searches, allowing cross-patient, cross-doctor queries for audit purposes.

---

## The Dependency Chain — Visualized

Here is how a request flows through the RBAC layers:

```
Frontend sends:
  POST /api/patients/{id}/visit
  Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...

FastAPI receives request
  ↓
oauth2_scheme extracts token from Authorization header
  ↓
get_current_user() calls AuthService.decode_token()
  → validates HMAC signature
  → checks expiry
  → extracts: user_id="doc_001", role="doctor"
  ↓
require_doctor() checks role == "doctor"
  → ✅ passes (user is a doctor)
  ↓
Route handler: save_visit() executes
  ↓
PatientService.save_visit() checks:
  patient's assigned_doctor_id == current_user.user_id?
  → ✅ passes → save visit
  → ❌ fails → PermissionError → 403
```

If any step fails, the request stops there. The route handler never runs.

---

## All Dependency Functions and Where They Are Used

| Dependency | Allows | Used in |
|---|---|---|
| `require_doctor` | Doctor only | Save visit, get patient detail, download PDF |
| `require_admin` | Admin only | Embed batch, queue status, sync, analytics, audit logs, user management |
| `require_receptionist` | Receptionist only | (legacy, now mostly replaced) |
| `require_any_staff` | Doctor + Admin + Receptionist | Create patient, search patients |
| `require_doctor_or_admin` | Doctor + Admin | RAG query, RAG chat, pre-visit brief, view patient detail |
| `require_receptionist_or_admin` | Receptionist + Admin | (legacy agent routes) |
| `require_receptionist_or_doctor` | Receptionist + Doctor | Agent chat (both can use it) |
| `require_receptionist_or_doctor_or_admin` | All three | Agent chat (current active dependency) |

---

## Agent Chat — The Special Case

The agent chat (`POST /agents/chat`) is used by receptionists and doctors, but each role gets a different set of agents.

The route allows all three roles in. But the **supervisor inside the agent graph** restricts which agents each role can access:

**Receptionist gets:**
- ReceptionistAgent — patient search and registration
- SchedulingAgent — book and manage appointments
- NotificationAgent — send emails
- CalendarAgent — view schedule
- RAGAgent — (limited, can query but for admin purposes)

**Doctor gets:**
- RAGAgent — full clinical query access
- CalendarAgent — view own schedule

**Admin gets:**
- CalendarAgent — view system-wide schedule

This is enforced inside the supervisor prompt and routing logic. When a receptionist sends "summarize this patient's clinical history" — the supervisor routes to RAGAgent. But within the RAG pipeline, since `patient_id` comes from the conversation context (set by the receptionist agent), the query is scoped appropriately.

When a doctor sends the same message through the agent chat, it also hits RAGAgent, but the scoping uses the doctor's own `user_id` to filter.

---

## What Happens When Access is Denied — Concrete Examples

### Example 1: Receptionist tries to access clinical data

```
Request: GET /api/rag/query
Role: receptionist
Dependency: require_doctor_or_admin

→ require_doctor_or_admin checks: is role in {"doctor", "admin"}?
→ "receptionist" is NOT in that set
→ HTTPException(403, "Doctor or admin access required")
→ Request stops here — RAGService never called
→ Frontend shows: "Access restricted"
```

### Example 2: Doctor tries to view another doctor's patient

```
Request: GET /api/patients/PT99X
Role: doctor, user_id = "doc_001"
Patient PT99X assigned to: "doc_002"

→ require_doctor_or_admin passes (user is a doctor) ✅
→ PatientService.get_patient_by_id("PT99X") runs
→ Checks: patient["personal"]["assigned_doctor_id"] == "doc_001"?
→ "doc_002" != "doc_001"
→ PermissionError raised
→ Global exception handler converts to HTTP 403
→ Doctor sees: "Access denied"
```

### Example 3: Admin tries to use agent chat

```
Request: POST /api/agents/chat
Role: admin
Dependency: require_receptionist_or_doctor_or_admin

→ All three roles allowed ✅ (admin is included)
→ Supervisor receives message
→ Role "admin" → only CalendarAgent routes are available
→ If admin asks "book an appointment for patient X":
   Supervisor routes to "SCHEDULING"
   But scheduling is not permitted for admin role
   → Supervisor returns UNKNOWN intent
   → Fallback node triggered
   → "I'm unable to help with that. Please contact the receptionist."
```

### Example 4: Unauthenticated request

```
Request: POST /api/patients/
No Authorization header

→ oauth2_scheme: no token found
→ HTTPException(401, "Not authenticated")
→ Request stops here — nothing executes
```

---

## How Staff Users Are Created

Only an admin can create new staff users. The flow:

1. Admin opens the admin panel → Users tab
2. Fills in: name, email, password, role, specialization (for doctors)
3. Frontend calls `POST /api/admin/users`
4. `require_admin` dependency validates JWT — must be admin
5. `AuthService.create_user()` hashes the password with bcrypt
6. New user document inserted into MongoDB `users` collection
7. New user can immediately log in with their credentials

The admin cannot create another admin (the UI prevents it, and the role can only be set by directly editing the database — intentional friction).

To deactivate a user: `PATCH /api/admin/users/{id}` with `{"is_active": false}`.
On next login attempt, `AuthService.login()` checks `is_active` and returns: *"Account is deactivated. Contact admin."* Their existing JWT still works until it expires (8 hours max), but they cannot get a new one.

---

## RBAC Summary in Plain English

**Doctor:** Clinical expert. Can only see and work with their own patients. RAG queries are their primary tool. Cannot touch anything administrative.

**Receptionist:** Front-desk operator. Sees all patients for search/booking but never sees clinical details. Uses the agent chat to handle patient workflows — registration, appointments, notifications.

**Admin:** System operator. Can see everything for audit and management. Manages staff accounts and embedding pipeline. Does not participate in patient care or front-desk workflows.

**The rule that never breaks:** Authorization is enforced at the backend, not just the frontend. Even if someone bypasses the UI and calls the API directly with a valid token for the wrong role — the backend rejects it. Role checking happens in middleware before any business logic runs. Data-level scoping happens inside service calls. There is no way to get to the data without passing both checks.
