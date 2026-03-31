# Product Requirements Document (PRD)
## ClinicCare V2 — AI-Powered Clinic Management System

---

**Document Version:** 3.0  
**Product Phase:** Phase 3 — LangGraph Agents Active  
**Status:** Active Development  
**Last Updated:** April 2026  
**Author:** SourabhR23

---

## 1. Product Overview

### 1.1 Product Vision

ClinicCare V2 is an enterprise-grade, AI-powered clinic management system designed to modernize and streamline day-to-day operations across every layer of a healthcare facility — from patient registration and appointment scheduling to clinical decision support and system intelligence.

The system is built for real clinic workflows, not demonstrations. Every feature addresses a concrete operational problem faced by doctors, receptionists, and clinic administrators.

### 1.2 Product Mission

> Give every clinic the capability of a hospital information system — without the complexity, cost, or maintenance burden.

### 1.3 Current Phase

Phase 3 introduces a full multi-agent AI system (LangGraph) on top of the Phase 1 (patient CRUD) and Phase 2 (RAG clinical assistant) foundation. The system now handles end-to-end workflows autonomously — from patient identification through appointment confirmation and email delivery.

---

## 2. Target Users

### 2.1 Primary Users

| User Type | Role in Clinic | Tech Comfort |
|---|---|---|
| Doctor | Consults patients, records diagnoses and treatments | Medium — comfortable with digital tools |
| Receptionist | Front-desk, registration, scheduling, notifications | Medium — daily software user |
| Clinic Admin | System management, staff management, data oversight | Medium-High |

### 2.2 Secondary Users (Indirect)

| User Type | Interaction |
|---|---|
| Patient | Receives email confirmations, books appointments via public chatbot |
| Clinic Owner | Reviews analytics, business performance |

### 2.3 User Personas

**Dr. Anika Sharma — General Physician**
- Sees 25–35 patients per day
- Needs quick access to patient history before consultations
- Frustrated by spending time searching through paper or fragmented digital records
- Wants: instant pre-visit brief, AI query for clinical history, structured visit notes, PDF export

**Riya — Front Desk Receptionist**
- Handles 50+ patient interactions daily via phone and walk-in
- Manages appointment books for 3 doctors
- Needs to quickly find patients, register new ones, confirm bookings
- Wants: fast patient search, conversational booking (no complex forms), automated email confirmations

**Vikram — Clinic Administrator**
- Manages 2 doctors, 1 receptionist, 200+ active patients
- Needs visibility into clinic performance and data health
- Wants: analytics dashboard, system health monitoring, staff management

---

## 3. Problem Statement

### 3.1 Current Pain Points in Clinic Operations

**For Doctors:**
- Patient medical history is fragmented across handwritten notes, spreadsheets, and disconnected software
- No quick way to query "has this patient ever had an adverse reaction to X?"
- Pre-consultation preparation requires manually reading through years of records
- Visit notes are unstructured, making future retrieval unreliable

**For Receptionists:**
- Appointment booking requires navigating multiple screens and filling multiple forms
- No automated confirmation system — receptionists call or WhatsApp patients manually
- Searching for a patient requires exact name match in most systems
- Registering a new patient and booking their first appointment are two separate, disconnected steps

**For Administrators:**
- No visibility into clinic performance (visit trends, top diagnoses, doctor utilization)
- Manual user management for staff accounts
- No audit trail for data changes
- No system health monitoring

### 3.2 What ClinicCare V2 Solves

| Problem | Solution |
|---|---|
| Fragmented patient history | Centralized MongoDB + AI-searchable RAG knowledge base |
| Manual history review | GPT-synthesized pre-visit brief in seconds |
| Complex appointment booking | Conversational AI agent — one natural language message |
| No automated notifications | Email confirmation auto-sent after booking |
| No clinic analytics | Real-time analytics dashboard with charts |
| Manual audit tracking | Automatic audit log on every data change |
| No system visibility | Health check endpoint + embedding pipeline monitoring |

---

## 4. Product Features

### 4.1 Authentication and Access Control

**FR-001: Role-Based Login**
- Staff log in with email and password
- System returns a JWT token valid for 8 hours
- Three roles: doctor, receptionist, admin — each with distinct UI and API access

**FR-002: Role-Based Route Protection**
- Every API endpoint enforces role-based access at the backend
- Unauthorized access attempts return 403 before any data is accessed
- Frontend adapts navigation and features based on the logged-in role

**FR-003: Doctor Patient Scoping**
- Doctors see only their own assigned patients
- Scoping is enforced at the database query level, not just UI
- Admin can view all patients across all doctors

---

### 4.2 Patient Management

**FR-010: Patient Registration**
- Collect: name, date of birth, sex, phone, email, blood group, address
- Record known allergies and chronic conditions at registration
- Assign to a doctor (auto-assigned if registering doctor, manually selected if receptionist)
- Generate unique patient ID (e.g., PT92D3B32E)

**FR-011: Patient List**
- Doctor view: own patients only, sorted by most recent visit
- Admin view: all patients across all doctors
- Receptionist: full-text search across all patients

**FR-012: Patient Search**
- Search by name (partial match supported) or phone number
- Returns matching patients across all doctors (receptionist/admin)
- Returns only own patients (doctor)

**FR-013: Patient Detail View**
- Personal information panel
- Complete visit history with dates, diagnoses, medications
- Allergy and chronic condition summary
- Metadata: total visits, last visit date, pending follow-up

**FR-014: Patient Update**
- Update personal information, contact details, allergies, conditions

**FR-015: Patient Delete**
- Admin only
- Removes patient and associated visits

---

### 4.3 Visit Records

**FR-020: Save Visit Record**
- Doctor only
- Fields: visit type, chief complaint, symptoms, diagnosis, ICD code, medications (structured), vitals (BP, weight), clinical notes
- Auto-updates patient metadata: total_visits, last_visit_date, allergy/condition accumulation
- Transactional: visit insert + patient update happen atomically

**FR-021: Medication Structure**
- Medications are stored as structured objects: name, dose, frequency, duration, notes
- Not free text — enables drug interaction checking and AI retrieval

**FR-022: Visit Embedding Status**
- Every new visit starts as `embedding_status = "pending"`
- Admin embedding pipeline processes pending visits into AI-searchable vectors
- Status transitions: pending → embedded (or failed)

**FR-023: Edit and Delete Visits**
- Doctor can edit or delete their own visit records
- Re-embedding updates the existing ChromaDB vector (deterministic chunk ID)

---

### 4.4 AI Clinical Assistant (RAG)

**FR-030: Clinical Query**
- Doctor types a free-form clinical question in natural language
- System retrieves relevant visit records using hybrid AI search
- GPT-4o-mini synthesizes a clinical answer based only on actual records
- Answer includes source citations (which visits informed the answer)

**FR-031: Pre-Visit Brief**
- Doctor opens a patient profile before an appointment
- System generates a structured summary: chronic conditions, current medications, recurring patterns, pending follow-ups, allergy alerts
- Cached for 1 hour — instant on repeat access

**FR-032: Multi-Turn RAG Chat**
- Doctor can have a conversational exchange with the clinical assistant
- Follow-up questions resolve based on prior conversation context
- History capped at 20 messages to control cost

**FR-033: Query Scoping**
- Doctor RAG queries are automatically scoped to their own patients
- Admin can query across all patients (for audit/diagnostic purposes)
- Receptionist cannot access clinical RAG (HIPAA-style role restriction)

**FR-034: Answer Reliability**
- System is instructed never to hallucinate or add information not in records
- If records are insufficient, system explicitly states it cannot answer
- Clinical tone and terminology appropriate for doctor audience

---

### 4.5 Appointment and Calendar

**FR-040: Calendar View**
- Monthly calendar showing appointments and pending follow-ups
- Doctor: own appointments only
- Receptionist/Admin: all doctors' appointments
- Two event types: booked appointments and pending follow-up dates from visit records

**FR-041: Appointment Booking via Agent**
- Receptionist types a natural language instruction: "Book Arjun Mehta with Dr. Sharma on Thursday at 11am"
- Agent extracts details, checks slot availability, confirms booking, sends reminder, waits for confirmation, sends email
- End-to-end automated — no form filling

**FR-042: Appointment Cancellation**
- Cancel from calendar view
- Status updated in database
- Future: automated cancellation email to patient

**FR-043: Appointment Notification**
- Manually trigger email reminder from calendar view
- Agent also auto-triggers during booking flow

---

### 4.6 AI Agent System

**FR-050: Multi-Agent Chat Interface**
- Natural language chat for receptionist workflows
- Single input handles any task: patient lookup, registration, booking, notifications
- Conversation persists across messages (multi-turn memory via PostgreSQL)

**FR-051: Receptionist Agent**
- Identifies or registers patients by name, phone, date of birth
- Routes to fetch existing records or collect new patient info
- Validates collected information before saving

**FR-052: Scheduling Agent**
- Extracts appointment details from natural language
- Checks slot availability in the appointments database
- Books appointment, sends reminder message, waits for confirmation
- Handles confirmed, declined, unclear, and timeout responses
- Sends confirmation email or doctor decline notification

**FR-053: Notification Agent**
- Composes email content using LLM based on context
- Sends email via SMTP with up to 3 retry attempts
- Logs send result

**FR-054: Calendar Agent**
- Answers questions about the schedule: "How many appointments does Dr. Sharma have this week?"
- Views follow-up list, appointment counts by doctor
- Cancels appointments by agent instruction

**FR-055: RAG Agent (inside agent system)**
- ReAct loop: reason → use tool → reason → answer
- Looks up patient by name if patient_id unknown
- Queries clinical history, generates pre-visit briefs
- Checks drug interactions via OpenFDA
- Maximum 5 tool calls per session (loop guard)

**FR-056: Thread Persistence**
- Each conversation has a UUID thread_id
- State persists in PostgreSQL (Supabase) via LangGraph checkpointer
- Conversation can continue across page refreshes or sessions

---

### 4.7 Public Patient Booking Chatbot

**FR-060: Frontpage Chatbot**
- Public-facing, no authentication required
- Patient types name and phone → system finds their record
- Shows appointment booking UI card (doctor selection + slot picker)
- New patients get registration form + booking UI card
- Cannot reschedule or cancel — redirected to call the clinic

**FR-061: Appointment Slots**
- Patient selects from available slots per doctor per date
- Booking confirmed directly from the UI card (no conversational back-and-forth)

---

### 4.8 PDF Export

**FR-070: Patient History PDF**
- Doctor exports complete patient history as formatted A4 PDF
- Includes: personal info, all visit records with medications and notes
- Download directly or email to patient

**FR-071: Single Visit PDF**
- Export one specific visit as a prescription/record document
- Download or email to patient

---

### 4.9 Admin Panel

**FR-080: Embedding Pipeline Control**
- "Run Pipeline" button triggers embedding of all pending visits
- Shows real-time progress: total, embedded, failed, duration
- Queue status panel: pending / embedded / failed counts + ChromaDB vector count
- Retry failed visits

**FR-081: Pipeline Lock**
- Pipeline is protected by an access key (PIPELINE_LOCK_KEY env var)
- Run Pipeline button visible to all admins but requires key entry
- Unauthorized attempts blocked at backend with 403

**FR-082: MongoDB-ChromaDB Sync Diagnostic**
- Sync check: identifies visits marked pending in MongoDB but already in ChromaDB
- Sync fix: corrects mismatches without re-embedding (no API cost)

**FR-083: Staff User Management**
- Create staff users: name, email, password, role, specialization
- Update user details and role
- Deactivate/reactivate accounts
- View all staff with role and status

**FR-084: Analytics Dashboard**
- Monthly patient registration trend (line chart)
- Monthly visit count trend (line chart)
- Top 8 diagnoses by frequency (horizontal bar chart)
- Doctor utilization by visit count (bar chart)
- Summary totals: total patients, total visits, staff users

**FR-085: Agent Observability**
- Agent metrics: total calls, average latency, error rate, fallback rate, token usage
- Per-agent breakdown (Receptionist, RAG, Scheduling, Notification, Calendar)
- Automated warnings: high latency, high error rate, SMTP failures
- Day range selector: 1 day / 7 days / 30 days
- Raw agent logs with filter by agent name and staff role

**FR-086: Audit Logs**
- Every data change event logged: patient create/update/delete, visit save, user management, pipeline trigger
- Fields: timestamp, actor (who), action, resource type, resource ID, metadata
- Filterable by action, resource type, actor

**FR-087: System Health Panel**
- Real-time service status: MongoDB, ChromaDB, Redis, agent graph
- Health indicator: Healthy / Degraded
- API version and configuration summary

---

### 4.10 Non-Functional Requirements

**NFR-001: Performance**
- API response time: under 200ms for CRUD operations
- RAG query: under 3 seconds (cache hit: under 5ms)
- Agent chat response: under 5 seconds

**NFR-002: Security**
- Passwords hashed with bcrypt (cost factor 12)
- JWT token expiry: 8 hours
- All endpoints protected by role-based middleware
- SQL injection not applicable (MongoDB); prompt injection mitigated by system prompt constraints
- Pipeline access key separate from admin role (defense in depth)

**NFR-003: Reliability**
- Non-critical services (Redis, ChromaDB, Supabase) degrade gracefully — system stays up
- MongoDB Atlas cold-start handled with tenacity retry (3 attempts, exponential backoff)
- Agent checkpointer auto-falls back to MemorySaver if PostgreSQL unavailable

**NFR-004: Scalability (Current Phase)**
- Connection pool: 10 concurrent MongoDB connections
- Redis caching reduces repeated LLM calls
- Async throughout: FastAPI + Motor + aioredis

**NFR-005: Observability**
- Structured JSON logging via structlog
- Request ID on every request — trace any call through all layers
- Agent call logging in MongoDB for monitoring and debugging

**NFR-006: Data Integrity**
- Visit save is wrapped in a MongoDB multi-document transaction
- Embedding pipeline: ChromaDB write before MongoDB status update (safe ordering)
- Audit log on every destructive or administrative action

---

## 5. User Stories

### Doctor

- As a doctor, I want to see a pre-visit summary of my patient's history so that I can prepare in 2 minutes before an appointment.
- As a doctor, I want to ask "has this patient ever had an adverse drug reaction?" in plain language and get a cited answer from actual records.
- As a doctor, I want my patient list to only show my own patients so that I don't see sensitive records I should not access.
- As a doctor, I want to save a structured visit record with medications, symptoms, and notes after each consultation.
- As a doctor, I want to download or email a PDF of a patient's history directly from the system.

### Receptionist

- As a receptionist, I want to type "Book Arjun Mehta with Dr. Sharma on Thursday at 11am" and have the system handle everything — including sending a confirmation email.
- As a receptionist, I want to search for a patient by name or phone number without knowing which doctor they belong to.
- As a receptionist, I want to register a new patient and assign them to the appropriate doctor without filling 10 separate forms.
- As a receptionist, I want to see all upcoming appointments across all doctors in one calendar view.

### Admin

- As an admin, I want to trigger the AI embedding pipeline so that new visit records become searchable by the clinical AI.
- As an admin, I want to see how many patients were registered each month and which diagnoses are most common.
- As an admin, I want to create and deactivate staff accounts without touching the database directly.
- As an admin, I want to see which AI agents are performing well and which are generating errors.
- As an admin, I want a complete audit trail of who changed what data and when.

### Patient (public chatbot)

- As a patient visiting the clinic website, I want to check my upcoming appointments without creating an account.
- As a patient, I want to book an appointment by selecting a doctor and a time slot from the clinic's website.

---

## 6. Out of Scope (Current Phase)

The following are intentionally not included in Phase 3 and are planned for future phases:

- Billing and invoice generation
- Multi-tenant support (one deployment, multiple clinic clients)
- Patient mobile application
- Lab result upload and management
- Prescription printing with digital signature
- Insurance claim integration
- Video consultation / telemedicine
- WhatsApp notification (infrastructure ready, not implemented)
- Advanced drug interaction database beyond OpenFDA
- Celery nightly embedding scheduler (infrastructure exists, not activated)

---

## 7. Success Metrics

| Metric | Target |
|---|---|
| RAG query accuracy | Doctor finds answer without manual record search > 80% of the time |
| Booking completion rate via agent | > 90% of agent booking attempts complete without manual fallback |
| Pre-visit brief generation | Under 3 seconds (first load), under 5ms (cached) |
| Pipeline embedding success rate | > 97% of visits successfully embedded per run |
| System uptime | > 99% (graceful degradation for non-critical services) |

---

## 8. Assumptions and Constraints

**Assumptions:**
- Clinic operates with 1–10 doctors and up to 500 active patients per doctor
- Staff have basic digital literacy (smartphone/computer users)
- Clinic has internet connectivity for cloud service access
- OpenAI API access is available (or EURI as drop-in alternative)

**Constraints:**
- Free tier services (MongoDB Atlas M0, Redis, ChromaDB Cloud, Render) limit connection counts and compute
- OpenAI daily token quota limits heavy usage without paid tier
- Currently single-tenant (one clinic per deployment)
- Embedding pipeline runs synchronously (async/Celery in future phase)
