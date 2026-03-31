# ClinicCare V2 — Project Summary

---

## What Is It?

ClinicCare V2 is a full-stack clinic management platform that combines traditional patient record management with two AI layers:

1. **RAG (Retrieval-Augmented Generation)** — doctors can ask natural language questions about any patient's clinical history and get accurate, cited answers
2. **Multi-Agent System (LangGraph)** — a receptionist-style AI that handles patient identification, appointment booking, and email notifications through autonomous agent workflows

---

## Problem It Solves

Traditional clinic software is data-in / data-out. Doctors have to manually read through visit history to find patterns. Receptionists manually book appointments and send confirmation emails.

ClinicCare V2 adds an intelligence layer on top:
- **For doctors:** "What medications has this patient been on in the last year?" → instant answer with source citations
- **For receptionists:** Type naturally → agent handles patient lookup, slot availability, booking, and sends confirmation email automatically
- **For admins:** Full observability — embedding pipeline, agent performance metrics, audit trail of every data change

---

## Key Features

| Feature | Description |
|---|---|
| Patient Management | Registration, visit records, vitals, medications, diagnosis |
| RAG Clinical Queries | Hybrid vector + BM25 retrieval, CrossEncoder reranking, GPT synthesis |
| Pre-visit Brief | Auto-generated patient summary before a consultation |
| Multi-Agent Chat | Receptionist agent for booking, registration, notifications |
| Smart Calendar | Month-view combining appointments + follow-up dates |
| PDF Export + Email | Patient history and visit PDFs, delivered via SMTP |
| Admin Pipeline | Trigger embedding ingestion, monitor queue, sync ChromaDB ↔ MongoDB |
| Audit Logs | Every create/update/delete action attributed to the actor |
| Analytics | Monthly registrations, visit trends, top diagnoses, doctor utilisation |

---

## Tech Stack — Why Each Choice

| Technology | Why Chosen |
|---|---|
| **FastAPI** | Async Python, automatic OpenAPI docs, clean dependency injection for auth |
| **MongoDB** | Flexible schema for clinical records, two-collection design for query isolation |
| **ChromaDB** | Managed vector store with metadata filtering — filter by patient_id during retrieval |
| **Redis** | Sub-millisecond RAG cache — same query for same patient costs ~0ms on second call |
| **LangGraph** | Thread-based memory, graph-based agent routing, PostgresSaver for persistence |
| **Supabase** | Managed Postgres for LangGraph checkpoints — free tier, no infra to manage |
| **OpenAI** | Best-in-class embeddings (text-embedding-3-small) + GPT-4o-mini for synthesis |
| **Next.js 14** | App Router, server components, file-based routing — production-ready React |
| **Zustand** | Lightweight state management, sessionStorage persistence for tab-isolated auth |
| **TanStack Query** | Server state caching, background refetch, clean loading/error states |

---

## Architecture Decisions

### Two MongoDB Collections
`patients` and `visits` are stored separately. The patient list page loads zero visit data — fast. The embedding pipeline queries only visits. No risk of hitting MongoDB's 16MB document limit.

### Hybrid RAG Retrieval
Pure vector search misses exact drug names and diagnosis codes. Pure BM25 misses semantic variants. RRF fusion of both outperforms either alone. CrossEncoder reranker adds a precision pass at the end.

### LangGraph Over Plain Functions
Thread-based memory means the agent remembers patient context across multiple turns without re-asking. Supabase checkpointing means conversations survive backend restarts — critical for multi-step booking flows.

### sessionStorage for Auth
Each browser tab holds an independent session. A doctor and a receptionist can be logged in simultaneously in different tabs — important for demos and multi-role testing.

### Fire-and-Forget Audit Logging
Audit log writes never block the main request. Errors in audit logging are swallowed so they never fail a patient save or visit update.

---

## Role Access Model

| Role | What They Can Do |
|---|---|
| **Doctor** | Own patients only, add/edit visits, RAG queries, calendar read, PDF export |
| **Receptionist** | All patients search + registration, agent chatbot, appointment booking |
| **Admin** | Everything — plus embedding pipeline, analytics, audit logs, user management |

---

## Project Stats

- **Backend:** ~4,500 lines of Python across 30+ files
- **Frontend:** ~6,000 lines of TypeScript/TSX across 40+ files
- **Test Suite:** 195 tests, 192 passed, 98.5% pass rate
- **API Endpoints:** 40+ endpoints across 7 route groups
- **Agents:** 5 specialised LangGraph nodes + supervisor
