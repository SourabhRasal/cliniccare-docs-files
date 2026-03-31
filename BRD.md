# Business Requirements Document (BRD)
## ClinicCare V2 — AI-Powered Clinic Management System

---

**Document Version:** 3.0  
**Status:** Active  
**Phase:** Phase 3 — LangGraph Agents  
**Last Updated:** April 2026  
**Author:** SourabhR23

---

## 1. Executive Summary

ClinicCare V2 is an enterprise clinic management platform that integrates AI-powered clinical decision support, autonomous workflow agents, and administrative intelligence into a single cohesive system. The platform is designed to serve small-to-medium healthcare facilities that currently rely on fragmented software, paper records, or outdated systems.

The core business proposition is this: a clinic that adopts ClinicCare V2 can reduce the time a doctor spends on administrative and record-review tasks, eliminate manual appointment coordination, and gain real-time operational visibility — all without hiring additional staff or procuring expensive enterprise software.

The current phase (Phase 3) represents a complete, production-ready system with a clear roadmap toward a multi-tenant SaaS model serving multiple clinic clients on a single deployment.

---

## 2. Business Objectives

### 2.1 Primary Objectives

**BO-01: Reduce Doctor Time on Non-Clinical Tasks**
Doctors in high-volume clinics spend 15–30 minutes per day reviewing records manually before appointments. The RAG-powered pre-visit brief reduces this to under 30 seconds. Across 30 patients per day, this reclaims approximately 2 hours of clinical time.

**BO-02: Eliminate Manual Appointment Coordination**
The current standard in small clinics is: receptionist calls patient → patient confirms → receptionist updates a book or spreadsheet → manually sends WhatsApp reminder. ClinicCare's scheduling agent collapses this into one natural language instruction that handles booking, confirmation, and email automatically.

**BO-03: Enable Data-Driven Clinic Management**
Most small clinics have no visibility into trends — which diagnoses are increasing, which doctors are overbooked, how patient registration has grown month-over-month. The analytics dashboard makes this visible without custom reporting.

**BO-04: Establish a Scalable Technology Foundation**
Phase 3 is intentionally architected for future multi-tenancy. The current single-clinic deployment proves the system works in production. Phase 4 will add tenant isolation, subdomain routing, and per-tenant billing — transforming this into a SaaS product.

**BO-05: Demonstrate AI Engineering Capability**
As a portfolio and career development asset, ClinicCare V2 demonstrates production-level AI systems engineering: multi-agent orchestration, hybrid RAG, vector databases, async Python, and enterprise-grade security — deployed and working, not just designed.

### 2.2 Secondary Objectives

- Reduce receptionist error rate in appointment booking through structured agent workflows
- Provide a complete audit trail for regulatory/compliance purposes
- Create a reusable agent architecture that can be adapted to other healthcare verticals
- Build toward HIPAA-aligned access control patterns for future compliance

---

## 3. Business Context

### 3.1 Industry Context

Healthcare IT in the small clinic segment is characterized by:

- **High fragmentation:** Clinics use different tools for records, scheduling, billing, and communication — none integrated.
- **Low digitization:** Many clinics in tier-2 and tier-3 markets still use paper records or Excel spreadsheets.
- **Rising AI adoption:** Large hospital systems are deploying AI for clinical decision support; small clinics have no accessible equivalent.
- **Appointment no-shows:** Industry average no-show rate is 15–20%; automated reminders demonstrably reduce this by 30–40%.
- **Doctor burnout:** Administrative burden is a leading cause — record-keeping, referrals, prescription tracking.

### 3.2 Competitive Positioning

| Category | Existing Solutions | ClinicCare V2 |
|---|---|---|
| AI Clinical Query | Requires expensive hospital-grade EHR | Built-in, RAG-powered, free tier capable |
| Agent-based Booking | Not available in SMB clinic software | Multi-agent LangGraph system |
| Setup Complexity | Weeks of onboarding, vendor training | Single deployment, role-based access |
| Cost Model | Per-seat licensing, $50–500/month | Self-hosted or SaaS, scalable pricing |
| Data Ownership | Vendor-controlled | Clinic controls their MongoDB + ChromaDB |

### 3.3 Strategic Roadmap

```
Phase 1 (Complete): Patient CRUD, Authentication, Visit Records
Phase 2 (Complete): RAG Pipeline, Clinical Query, Pre-Visit Brief
Phase 3 (Current):  LangGraph Agents, Calendar, PDF Export, Analytics, Audit
Phase 4 (Planned):  Multi-Tenant SaaS, Celery Scheduler, Patient Mobile App
Phase 5 (Future):   Billing Module, Insurance Integration, Advanced Analytics
```

---

## 4. Stakeholders

### 4.1 Internal Stakeholders

| Stakeholder | Role | Interest |
|---|---|---|
| Developer / Owner | Builder and architect | System correctness, scalability, portfolio value |
| Future Co-Founders | Product expansion | Business model, market fit |

### 4.2 End-User Stakeholders

| Stakeholder | Engagement Level | Key Need |
|---|---|---|
| Clinic Doctor | Daily active user | Speed, accuracy of clinical AI |
| Receptionist | Daily active user | Simplicity of booking workflow |
| Clinic Admin | Weekly active user | System control, analytics visibility |
| Clinic Owner | Monthly reviewer | Business metrics, ROI |

### 4.3 External Dependencies

| Dependency | Type | Criticality |
|---|---|---|
| OpenAI / EURI API | AI provider | High — all LLM + embedding |
| MongoDB Atlas | Database | Critical — primary data store |
| ChromaDB Cloud | Vector store | High — RAG retrieval |
| Redis | Cache | Medium — degrades gracefully |
| Supabase | PostgreSQL (agent state) | Medium — MemorySaver fallback |
| Cohere | Reranker API | Low — RRF fallback exists |
| SMTP Provider | Email | Medium — notifications |

---

## 5. Business Processes — Current vs. Future State

### 5.1 Patient Registration

**Current State (Before ClinicCare):**
1. Patient walks in or calls
2. Receptionist writes name, phone in a register
3. Receptionist creates a file folder with handwritten details
4. Doctor manually asks about history at each visit
5. No allergy or condition accumulation across visits

**Future State (With ClinicCare):**
1. Patient walks in or calls
2. Receptionist types: *"Register new patient — Arjun Mehta, DOB March 12 1989, phone 9876543210"*
3. Agent identifies it as a new patient, collects remaining details conversationally
4. Patient registered in MongoDB with generated ID
5. Allergies and conditions auto-accumulate across all future visits
6. Doctor sees complete history instantly on next visit

**Business Value:** Registration time reduced from 5–10 minutes to under 2 minutes. Zero paper files. Immediately searchable.

---

### 5.2 Appointment Booking

**Current State:**
1. Patient calls clinic
2. Receptionist checks doctor's availability in a diary or spreadsheet
3. Receptionist proposes a slot
4. If patient confirms, receptionist writes it down
5. Receptionist manually sends a WhatsApp reminder the day before
6. No automatic confirmation record

**Future State:**
1. Receptionist (or patient via website chatbot) initiates booking
2. Agent extracts: patient, doctor, date, time from natural language
3. Agent checks slot availability against appointments database
4. Appointment created, reminder sent immediately
5. Patient confirms or declines via reply
6. Confirmation email sent automatically upon confirmation
7. Appointment appears in calendar for all staff

**Business Value:** Booking time from 5 minutes to under 30 seconds. Automatic confirmation audit trail. No-show rate reduction from automated reminders.

---

### 5.3 Pre-Consultation Preparation

**Current State:**
1. Doctor retrieves patient's physical file
2. Skims handwritten notes from previous visits (2–15 minutes depending on history length)
3. Tries to recall which medications were prescribed
4. May miss important allergy or interaction information

**Future State:**
1. Doctor opens patient profile
2. Clicks "Pre-Visit Brief"
3. AI generates structured summary in under 3 seconds:
   - Current medications
   - Chronic conditions
   - Recurring patterns
   - Pending follow-ups
   - Allergy alerts
4. Doctor types: *"Has this patient had any issues with blood pressure medication?"*
5. AI returns cited answer from actual visit records

**Business Value:** 2+ hours per day reclaimed across a busy practice. Reduced clinical errors from missed allergy/interaction information.

---

### 5.4 Clinic Performance Monitoring

**Current State:**
- No data-driven insights available
- Owner estimates performance from gut feel or manual counting
- No way to identify which diagnoses are trending or which doctors are underutilized

**Future State:**
- Admin opens analytics dashboard
- Views: monthly patient registrations, visit trends, top diagnoses, doctor utilization
- All data pulled live from MongoDB aggregations
- Audit log shows all data changes with actor, timestamp, action

**Business Value:** Data-driven management decisions. Early identification of capacity issues. Compliance audit readiness.

---

## 6. Business Requirements

### 6.1 Operational Requirements

**BR-01: Zero-paper Patient Record Management**
The system must be the single source of truth for all patient records. No parallel paper system should be required for basic operations.

**BR-02: Multi-Role Workflow Support**
The system must support distinct workflows for doctors, receptionists, and administrators without requiring separate systems for each role.

**BR-03: Automated Appointment Confirmation**
Appointment bookings must generate automated email confirmations to patients without manual staff action.

**BR-04: Clinical History Accessibility**
A doctor must be able to retrieve any fact from a patient's complete history in under 5 seconds using natural language.

**BR-05: Audit Trail Compliance**
Every data create, update, or delete action must be logged with the actor identity, timestamp, and action details — non-negotiable for healthcare compliance.

### 6.2 Financial Requirements

**BR-10: Operational Cost Minimization**
The system must operate within free-tier cloud service limits for a small clinic (1–5 doctors, up to 500 patients each) to minimize barrier to adoption.

**BR-11: Token Budget Awareness**
AI operations must be cost-conscious. Caching (Redis), query complexity routing, and provider flexibility (OpenAI / EURI) must keep per-clinic monthly AI costs under a defined budget threshold.

**BR-12: Self-Hostable Architecture**
The system must be deployable on any VPS or PaaS (Render, Railway, DigitalOcean) to enable clinics to retain data sovereignty and avoid SaaS pricing until multi-tenant is available.

### 6.3 Growth Requirements

**BR-20: Multi-Tenant Architecture Readiness**
The system must be architected in a way that tenant isolation (clinic-level data separation) can be added in Phase 4 without rewriting core services.

**BR-21: Horizontal Feature Extension**
New features (billing, lab results, insurance) must be addable as new route groups and agent nodes without restructuring existing components.

**BR-22: Role Extensibility**
The RBAC system must support adding new roles (e.g., lab technician, nurse) without changing the authentication system.

---

## 7. Key Business Rules

**KBR-01: Doctor Patient Isolation**
A doctor must never see another doctor's patient data — not even in search results or RAG queries. This is enforced at the database query level, not just the user interface.

**KBR-02: Receptionist Clinical Data Restriction**
Receptionists must not have access to clinical data (diagnoses, medications, visit notes). They can see patient administrative data (name, phone, appointment dates) only.

**KBR-03: Admin Cannot Self-Escalate**
An admin cannot create another admin account through the UI. Admin-level accounts require direct database intervention (deliberate friction against privilege escalation).

**KBR-04: Visit Records are Doctor-Owned**
Only the assigned doctor can create, edit, or delete a patient's visit records. Admins can view but not modify clinical data.

**KBR-05: Embedding Pipeline is Gated**
The embedding pipeline — which incurs real API cost (OpenAI embeddings) — must not be triggerable by unauthorized parties. Pipeline Lock Key provides a secondary access control layer beyond admin role.

**KBR-06: Drug Interactions are Advisory Only**
Drug interaction warnings from OpenFDA are informational only. The system does not block medication entry or override doctor judgment. Clinical responsibility remains with the doctor.

---

## 8. Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| OpenAI API outage | Low | High | EURI as drop-in alternative (same API format) |
| MongoDB Atlas cold start on free tier | Medium | Medium | Tenacity retry logic with 3 attempts |
| Redis unavailability | Medium | Low | Graceful degradation — RAG still works, uncached |
| Supabase connection failure | Low | Low | MemorySaver fallback for agent state |
| Token quota exceeded | Medium | Medium | Redis caching, complexity routing, daily limit tracking (planned) |
| Unauthorized pipeline execution (demo) | High | Medium | Pipeline Lock Key — backend 403 without correct key |
| Data loss on visit save failure | Low | High | MongoDB multi-collection transaction — all-or-nothing |

---

## 9. Business Acceptance Criteria

The system is accepted as meeting business requirements when:

1. A doctor can log in, view their patients, and retrieve a pre-visit brief for a patient in under 30 seconds
2. A receptionist can register a new patient and book their first appointment in one agent chat conversation (under 3 minutes)
3. The admin can trigger the embedding pipeline, view queue status, and see analytics without any backend intervention
4. A patient can visit the frontpage chatbot, find their record, and book an appointment without staff involvement
5. All data changes are reflected in the audit log with correct actor, timestamp, and action
6. System remains operational when Redis, Supabase, or ChromaDB is unavailable (graceful degradation)
7. A doctor cannot access another doctor's patients through any combination of UI or direct API calls

---

## 10. Future Business Directions

### Phase 4 — Multi-Tenant SaaS
Transform the current single-clinic deployment into a platform serving multiple clinic clients. Each clinic gets isolated data, its own subdomain, and an admin portal. Monetization via per-clinic monthly subscription.

### Patient Mobile Application
Allow patients to view their appointment history, receive digital prescriptions, and book future appointments via a mobile app — reducing front-desk load.

### Billing and Insurance Module
Add invoice generation, payment tracking, and insurance claim preparation to complete the clinic management workflow.

### Regulatory Compliance Package
HIPAA-aligned audit logging, data retention policies, and access controls marketed to clinics in regulated markets (US, EU, India with DISHA compliance).
