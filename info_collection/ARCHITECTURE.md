# ClinicCare — Complete Project Architecture

> Full-stack enterprise clinic management system with AI-powered RAG pipeline.
> **Phase 1** (data layer) + **Phase 2** (RAG pipeline) + **Frontend** (Next.js) — all wired together.

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Complete Folder Structure](#2-complete-folder-structure)
3. [How to Arrange the Files](#3-how-to-arrange-the-files)
4. [Backend Deep-Dive](#4-backend-deep-dive)
5. [Frontend Deep-Dive](#5-frontend-deep-dive)
6. [API Reference](#6-api-reference)
7. [Data Models](#7-data-models)
8. [Full Setup Guide](#8-full-setup-guide)
9. [Environment Variables](#9-environment-variables)
10. [How Everything Connects](#10-how-everything-connects)
11. [Phase Roadmap](#11-phase-roadmap)

---

## 1. System Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CLINICCARE SYSTEM                           │
├──────────────────────┬──────────────────────────────────────────────┤
│   FRONTEND           │   BACKEND                                    │
│   Next.js 14         │   FastAPI (Python)                          │
│   localhost:3000     │   localhost:8000                            │
│                      │                                              │
│   /login             │   /api/auth/*                               │
│   /dashboard         │   /api/patients/*                           │
│   /patients          │   /api/rag/*          ← Phase 2             │
│   /patients/[id]     │   /api/admin/*        ← Phase 2             │
│   /rag               │                                              │
│   /admin             │                                              │
├──────────────────────┴──────────────────────────────────────────────┤
│                        DATA LAYER                                   │
│                                                                     │
│   MongoDB Atlas          ChromaDB              Redis                │
│   ├── patients           (./chroma_data)       (Upstash / local)   │
│   └── visits             1536-dim vectors      RAG cache 1hr TTL   │
│       embedding_status   clinic_visits                              │
│       pending→embedded   collection                                 │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Complete Folder Structure

This is the **exact** layout after you combine all phases into one monorepo.

```
cliniccare/                                  ← root of the monorepo
│
├── backend/                                 ← Python FastAPI backend
│   │
│   ├── main.py                              ← FastAPI app, lifespan, routers
│   │
│   ├── core/
│   │   └── config.py                        ← pydantic-settings, all env vars
│   │
│   ├── models/
│   │   └── patient.py                       ← ALL Pydantic models
│   │       ├── PersonalInfo
│   │       ├── PatientDocument              ← MongoDB patients collection
│   │       ├── VisitDocument                ← MongoDB visits collection
│   │       ├── VisitCreateRequest
│   │       ├── EmbeddingStatusEnum          ← pending / embedded / failed
│   │       ├── UserDocument
│   │       └── Token, TokenData
│   │
│   ├── db/
│   │   └── mongodb/
│   │       ├── connection.py                ← Motor async client, pool, get_db()
│   │       └── indexes.py                   ← All 13 indexes incl. BM25 text index
│   │
│   ├── services/
│   │   ├── patient/
│   │   │   └── patient_service.py           ← CRUD, $addToSet, asyncio.gather
│   │   └── auth/
│   │       └── auth_service.py              ← JWT creation, bcrypt verify
│   │
│   ├── api/
│   │   ├── middleware/
│   │   │   └── auth_middleware.py           ← require_doctor / require_admin / require_any_staff
│   │   └── routes/
│   │       ├── auth.py                      ← POST /auth/login, POST /auth/register
│   │       ├── patients.py                  ← Patient + visit CRUD endpoints
│   │       ├── admin.py                     ← [Phase 2] embed-batch, queue, retry-failed
│   │       └── rag.py                       ← [Phase 2] /rag/query, /rag/previsit-brief/{id}
│   │
│   └── rag/                                 ← [Phase 2] entire RAG sub-package
│       ├── chunking/
│       │   └── visit_chunker.py             ← VisitDocument → chunk text + ChromaDB metadata
│       ├── embedding/
│       │   └── openai_embedder.py           ← text-embedding-3-small, batch 100, retries
│       ├── retrieval/
│       │   ├── chroma_client.py             ← ChromaDB PersistentClient, upsert, query
│       │   ├── bm25_retriever.py            ← MongoDB $text keyword search
│       │   ├── hybrid_retriever.py          ← RRF fusion (k=60), asyncio.gather
│       │   └── reranker.py                  ← CrossEncoder MiniLM-L6, top 10 → top 4
│       └── rag_service.py                   ← Orchestrates both pipelines + Redis cache
│
├── frontend/                                ← Next.js 14 frontend
│   │
│   ├── package.json                         ← All dependencies
│   ├── next.config.js
│   ├── tailwind.config.ts                   ← Custom: navy, teal, clinical-rose/amber/green
│   ├── tsconfig.json
│   ├── postcss.config.js
│   ├── .env.local                           ← NEXT_PUBLIC_API_URL=http://localhost:8000/api
│   │
│   └── src/
│       ├── middleware.ts                    ← SSR route guard → /login if no token
│       │
│       ├── types/
│       │   └── index.ts                     ← TypeScript interfaces (mirrors Pydantic models)
│       │       ├── User, AuthToken
│       │       ├── PatientListItem, PatientResponse
│       │       ├── VisitDocument, VisitCreateRequest
│       │       ├── Medication
│       │       ├── RAGQueryResponse, PreVisitBriefResponse
│       │       └── EmbedQueueStatus, EmbedBatchResult
│       │
│       ├── store/
│       │   └── auth.ts                      ← Zustand store, localStorage persist (token + user)
│       │
│       ├── lib/
│       │   ├── api.ts                       ← Axios client, JWT interceptor, 401 auto-logout
│       │   │   ├── authApi.login()
│       │   │   ├── patientsApi.list/get/create/search()
│       │   │   ├── visitsApi.list/create()
│       │   │   ├── ragApi.query/previsitBrief()
│       │   │   └── adminApi.queue/embedBatch/retryFailed()
│       │   └── utils.ts                     ← fmtDate, relativeDate, initials, avatarColor, cn
│       │
│       ├── hooks/
│       │   └── index.ts                     ← All React Query hooks
│       │       ├── useAuthGuard()           ← redirect to /login if no token
│       │       ├── usePatients()
│       │       ├── usePatient(id)
│       │       ├── useVisits(patientId)
│       │       ├── useCreatePatient()
│       │       ├── useAddVisit(patientId)
│       │       ├── useRagQuery()
│       │       ├── usePrevisitBrief(patientId, enabled)
│       │       ├── useAdminQueue()
│       │       ├── useEmbedBatch()
│       │       └── useRetryFailed()
│       │
│       ├── app/                             ← Next.js App Router pages
│       │   ├── globals.css                  ← Tailwind + all .card .btn .badge .input etc.
│       │   ├── layout.tsx                   ← Root layout, Sonner toaster
│       │   ├── page.tsx                     ← / → redirect to /dashboard or /login
│       │   │
│       │   ├── login/
│       │   │   └── page.tsx                 ← Split layout, quick-fill creds, show/hide pw
│       │   │
│       │   ├── dashboard/
│       │   │   └── page.tsx                 ← 4 stat cards, recent patients, follow-ups sidebar
│       │   │
│       │   ├── patients/
│       │   │   ├── page.tsx                 ← Searchable table, New Patient modal
│       │   │   └── [id]/
│       │   │       └── page.tsx             ← Full profile, RAG panels, visit timeline
│       │   │
│       │   ├── rag/
│       │   │   └── page.tsx                 ← Cross-patient clinical assistant
│       │   │
│       │   └── admin/
│       │       └── page.tsx                 ← Embedding pipeline management (admin only)
│       │
│       └── components/
│           ├── layout/
│           │   ├── index.tsx                ← Sidebar, Topbar, AppShell
│           │   └── QueryProvider.tsx        ← React Query client wrapper
│           │
│           ├── ui/
│           │   └── index.tsx                ← Spinner, Modal, Avatar, Badge, TagInput,
│           │                                   ProgressBar, EmptyState, SectionHeader
│           │
│           ├── patients/
│           │   ├── PatientTable.tsx         ← Live search, full table, allergy/condition badges
│           │   ├── PatientHeader.tsx        ← Profile card, stats grid, allergy chips
│           │   └── NewPatientModal.tsx      ← Registration form (React Hook Form + Zod)
│           │
│           ├── visits/
│           │   ├── VisitTimeline.tsx        ← Expandable cards, embedding status badges
│           │   └── AddVisitModal.tsx        ← Full clinical form, medication array, tag inputs
│           │
│           ├── rag/
│           │   └── index.tsx                ← PrevisitBriefPanel, RagQueryPanel, RagPageContent
│           │
│           └── admin/
│               └── AdminPanel.tsx          ← Queue stats, progress bar, embed trigger, retry
│
├── chroma_data/                             ← [Phase 2] ChromaDB persistent vector storage
│                                               (auto-created at backend startup)
│
├── scripts/
│   └── seed_database.py                     ← Seeds MongoDB: 43 patients, 156 visits
│
├── clinic_synthetic_data.json               ← Seed data: 43 patients, 156 visits, 2 doctors
├── requirements.txt                         ← All Python dependencies
├── .env                                     ← Backend environment variables
├── .gitignore
└── ARCHITECTURE.md                          ← This file
```

---

## 3. How to Arrange the Files

### Starting from scratch (recommended layout)

```bash
# Create the monorepo root
mkdir cliniccare && cd cliniccare

# Backend goes in /backend
mkdir backend
# Copy all Python files (.py) into backend/
# Copy requirements.txt, .env, seed_database.py, clinic_synthetic_data.json here

# Frontend goes in /frontend
mkdir frontend
# Unzip cliniccare-nextjs.zip contents here

# Shared files at root
touch .gitignore
touch ARCHITECTURE.md
```

### File placement cheat-sheet

| File | Goes in |
|---|---|
| `main.py` | `backend/` |
| `config.py` | `backend/core/` |
| `patient.py` | `backend/models/` |
| `connection.py`, `indexes.py` | `backend/db/mongodb/` |
| `patient_service.py` | `backend/services/patient/` |
| `auth_service.py` | `backend/services/auth/` |
| `auth_middleware.py` | `backend/api/middleware/` |
| `auth.py`, `patients.py`, `admin.py`, `rag.py` | `backend/api/routes/` |
| `visit_chunker.py` | `backend/rag/chunking/` |
| `openai_embedder.py` | `backend/rag/embedding/` |
| `chroma_client.py`, `bm25_retriever.py`, `hybrid_retriever.py`, `reranker.py` | `backend/rag/retrieval/` |
| `rag_service.py` | `backend/rag/` |
| `seed_database.py` | `scripts/` |
| All Next.js files | `frontend/` |

### Required `__init__.py` files for Python packages

```
backend/__init__.py
backend/core/__init__.py
backend/models/__init__.py
backend/db/__init__.py
backend/db/mongodb/__init__.py
backend/services/__init__.py
backend/services/patient/__init__.py
backend/services/auth/__init__.py
backend/api/__init__.py
backend/api/middleware/__init__.py
backend/api/routes/__init__.py
backend/rag/__init__.py
backend/rag/chunking/__init__.py
backend/rag/embedding/__init__.py
backend/rag/retrieval/__init__.py
```

---

## 4. Backend Deep-Dive

### Tech Stack

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Framework | FastAPI | 0.111.0 | Async REST API, OpenAPI docs, dependency injection |
| ASGI server | Uvicorn | 0.29.0 | Production async server |
| DB driver | Motor | 3.4.0 | Async MongoDB — never blocks event loop |
| ORM/Validation | Pydantic v2 | 2.7.1 | 5× faster than v1, Rust core |
| Config | pydantic-settings | 2.2.1 | Type-safe .env loading, fails at startup not runtime |
| Auth | python-jose + passlib/bcrypt | 3.3.0 + 1.7.4 | JWT + secure password hashing |
| Vector DB | ChromaDB | 0.5.0 | Local persistent, cosine similarity |
| Embeddings | OpenAI text-embedding-3-small | via openai 1.30 | 1536-dim, $0.02/1M tokens |
| LLM | OpenAI GPT-4o-mini | via openai 1.30 | RAG synthesis, temp=0.1, top_p=0.3 |
| Reranker | sentence-transformers | 3.0.0 | CrossEncoder MiniLM-L6-v2, ~10ms/pair |
| Cache | Redis | 5.0.4 | RAG answer cache, TTL=1hr |
| Logging | structlog | 24.1.0 | JSON structured logs, context binding |
| Retry | tenacity | 8.3.0 | Atlas cold-start handling |
| Task queue | Celery | 5.4.0 | Phase 4 — nightly embedding digest |

### MongoDB Two-Collection Design

```
Collection 1: patients
{
  "_id": "PT92D3B32E",
  "personal": {
    "name": "Priya Sharma",
    "date_of_birth": "1970-09-10",
    "sex": "F",
    "blood_group": "B+",
    "phone": "+919812345601",
    "email": "priya.sharma@gmail.com",
    "known_allergies": ["Penicillin"],
    "chronic_conditions": ["Type 2 Diabetes"],
    "assigned_doctor_id": "doc_001"
  },
  "metadata": {
    "total_visits": 7,
    "last_visit_date": "2025-02-21",
    "embedding_pending_count": 1
  }
}

Collection 2: visits
{
  "_id": "VSE774B5C3",
  "patient_id": "PT92D3B32E",
  "diagnosis": "Type 2 Diabetes Mellitus — review",
  "medications": [{"name": "Metformin", "dose": "500mg", ...}],
  "medication_names": ["Metformin"],          ← denormalized for BM25 filter
  "embedding_status": "pending",              ← pending | embedded | failed
  "chroma_chunk_id": null                     ← set after embedding
}
```

### RAG Pipeline (Phase 2)

```
INGESTION (admin POST /admin/embed-batch)
─────────────────────────────────────────
MongoDB visits (pending)
    │
    ├── visit_chunker.py     → "Patient: Priya Sharma\nDiagnosis: ..."  (prose chunk)
    │                        → { patient_id, doctor_id, visit_date, ... } (metadata)
    │
    ├── openai_embedder.py   → [0.021, -0.044, ...] × 1536 dims
    │                           batch_size=100, tenacity retry on 429
    │
    ├── chroma_client.py     → upsert(chunk_id, vector, text, metadata)
    │                           same chunk_id = update not duplicate
    │
    └── MongoDB update       → embedding_status = "embedded"

RETRIEVAL (doctor POST /rag/query)
────────────────────────────────────────────────────────
Doctor query
    │
    ├── Redis cache check     → HIT: return <1ms  |  MISS: continue
    │
    ├── asyncio.gather ───────┬─────────────────────────────────────
    │                         │                                      │
    │              ChromaDB vector              MongoDB $text BM25
    │              cosine similarity            textScore normalized
    │              WHERE patient_id=X           patient_id filter
    │              top 20                       top 20
    │                         │                                      │
    │                         └───── RRF fusion (k=60) ─────────────┘
    │                                  score = Σ 1/(60+rank)
    │                                  top 10 candidates
    │
    ├── CrossEncoderReranker  → MiniLM-L6-v2 scores 10 pairs
    │                           run_in_executor (non-blocking)
    │                           top 4 chunks
    │
    ├── GPT-4o-mini synthesis → temperature=0.1, top_p=0.3, max_tokens=600
    │
    └── Redis cache (TTL=1hr) → { answer, sources, cached, retrieval_count }
```

### All Backend Indexes

| Collection | Index Name | Fields | Purpose |
|---|---|---|---|
| patients | idx_patient_name | personal.name ASC | Name search |
| patients | idx_doctor_patients | personal.assigned_doctor_id ASC | Doctor's list |
| patients | idx_patient_phone | personal.phone UNIQUE | Phone lookup |
| patients | idx_patient_email | personal.email | Email lookup |
| patients | idx_pending_followup | metadata.pending_followup_date | Scheduling |
| visits | idx_visit_patient | patient_id ASC | Patient history |
| visits | idx_visit_doctor | doctor_id ASC | Doctor's visits |
| visits | idx_visit_patient_date | patient_id + visit_date DESC | Timeline sorted |
| visits | idx_embedding_status | embedding_status ASC | Admin batch |
| visits | idx_medication_names | medication_names ASC | Drug lookup |
| visits | **idx_visits_text_bm25** | diagnosis(3) + medication_names(2) + chief_complaint(2) + symptoms(1) + notes(1) TEXT | **BM25 hybrid search** |

---

## 5. Frontend Deep-Dive

### Tech Stack

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Framework | Next.js | 14.2.5 | App Router, SSR, file-based routing, middleware |
| UI | React | 18.3 | Component model |
| Styling | Tailwind CSS | 3.4 | Utility-first, custom design tokens |
| State | Zustand + persist | 4.5 | Auth token in localStorage |
| Data fetching | React Query | 3.39 | Caching, staleTime, cache invalidation |
| Forms | React Hook Form + Zod | 7.52 + 3.23 | Type-safe validation |
| HTTP | Axios | 1.7 | JWT interceptor, 401 auto-logout |
| Icons | Lucide React | 0.408 | SVG icons |
| Toasts | Sonner | 1.5 | Notification system |
| Dates | date-fns | 3.6 | Date formatting |
| Types | TypeScript | 5.5 | Full type safety |

### Pages

| Route | Page | Auth | Description |
|---|---|---|---|
| `/login` | LoginPage | Public | Split layout, quick-fill creds |
| `/dashboard` | DashboardPage | Doctor/Admin | Stats, recent patients, follow-ups |
| `/patients` | PatientsPage | Doctor/Admin | Searchable list, New Patient modal |
| `/patients/[id]` | PatientDetailPage | Doctor/Admin | Profile, RAG, visit history |
| `/rag` | RagPage | Doctor/Admin | Cross-patient clinical assistant |
| `/admin` | AdminPage | Admin only | Embedding pipeline, queue stats |

### Design Tokens (Tailwind custom colors)

```
navy     #0D2137    ← Sidebar background
teal     #0B7A75    ← Primary action color
teal-mid #1AA09A    ← Hover state
teal-lt  #E0F2F1    ← Backgrounds, badges

clinical-rose    #E11D48    ← Allergy flags, errors
clinical-amber   #D97706    ← Follow-ups, warnings
clinical-green   #059669    ← Embedded status, success
```

---

## 6. API Reference

### Auth

```
POST /api/auth/login
  Content-Type: application/x-www-form-urlencoded
  Body: username=email@clinic.in&password=...
  Returns: { access_token, token_type, expires_in, user }

POST /api/auth/register  [Admin only]
  Body: { email, password, name, role, specialization? }
```

### Patients

```
POST   /api/patients/                     [Doctor/Receptionist]  Register patient
GET    /api/patients/?skip=0&limit=100    [Doctor]               List own patients
GET    /api/patients/search?q=...         [Any staff]            Search by name/phone
GET    /api/patients/{id}                 [Doctor/Admin]         Patient details
POST   /api/patients/{id}/visit           [Doctor]               Add visit
GET    /api/patients/{id}/visits          [Doctor/Admin]         List visits
```

### RAG (Phase 2)

```
POST /api/rag/query
  Body: { "query": "...", "patient_id": "PAT001" }  ← patient_id optional
  Returns: { answer, sources[], cached, retrieval_count }

GET /api/rag/previsit-brief/{patient_id}
  Returns: { brief, sources[], cached }
```

### Admin (Phase 2)

```
POST /api/admin/embed-batch?batch_size=100   [Admin]  Trigger ingestion
GET  /api/admin/queue                         [Admin]  { pending, embedded, failed, chroma_total }
POST /api/admin/retry-failed                  [Admin]  Reset failed → pending
```

### Health

```
GET /health
  Returns: { status, app, env, version, chroma_vectors }
```

---

## 7. Data Models

### PatientListItem (lightweight, list view)

```typescript
{
  id:                    string       // "PT92D3B32E"
  name:                  string
  age:                   number
  sex:                   "M"|"F"|"O"
  blood_group:           string
  phone:                 string
  known_allergies:       string[]
  chronic_conditions:    string[]
  total_visits:          number
  last_visit_date:       string|null  // ISO "2025-02-21"
  pending_followup_date: string|null
}
```

### VisitDocument (full visit record)

```typescript
{
  id:                        string
  patient_id:                string
  doctor_id:                 string
  visit_date:                string      // ISO date
  visit_type:                "New complaint"|"Follow-up"|"Routine checkup"|"Emergency"
  chief_complaint:           string
  symptoms:                  string
  diagnosis:                 string
  medications:               Medication[]
  new_allergies_discovered:  string[]
  new_conditions_discovered: string[]
  followup_required:         boolean
  followup_date:             string|null
  embedding_status:          "pending"|"embedded"|"failed"
  chroma_chunk_id:           string|null
}
```

### VisitCreateRequest (POST body)

```typescript
{
  visit_date:                string      // required
  visit_type:                string      // required
  chief_complaint:           string      // required, min 3 chars
  symptoms:                  string      // required
  diagnosis:                 string      // required
  bp?:                       string      // "120/80" format
  weight_kg?:                number
  diagnosis_code?:           string
  medications:               Medication[]
  notes?:                    string
  new_allergies_discovered:  string[]
  new_conditions_discovered: string[]
  followup_required:         boolean
  followup_date?:            string|null
  followup_reason?:          string|null
}
```

---

## 8. Full Setup Guide

### Prerequisites

- Python 3.11+
- Node.js 18+
- MongoDB Atlas account (free M0 tier works)
- OpenAI API key
- Redis (Upstash free tier or local)

---

### Step 1 — Create directory structure

```bash
mkdir cliniccare && cd cliniccare

# Backend
mkdir -p backend/core backend/models backend/db/mongodb \
         backend/services/patient backend/services/auth \
         backend/api/middleware backend/api/routes \
         backend/rag/chunking backend/rag/embedding backend/rag/retrieval

# Frontend (unzip the Next.js project here)
mkdir frontend

# Shared
mkdir scripts
```

### Step 2 — Place all backend files

```bash
# Place each file in its correct location (see Section 3 cheat-sheet)
# Create all __init__.py files:
touch backend/__init__.py \
      backend/core/__init__.py \
      backend/models/__init__.py \
      backend/db/__init__.py \
      backend/db/mongodb/__init__.py \
      backend/services/__init__.py \
      backend/services/patient/__init__.py \
      backend/services/auth/__init__.py \
      backend/api/__init__.py \
      backend/api/middleware/__init__.py \
      backend/api/routes/__init__.py \
      backend/rag/__init__.py \
      backend/rag/chunking/__init__.py \
      backend/rag/embedding/__init__.py \
      backend/rag/retrieval/__init__.py
```

### Step 3 — Backend environment

Create `backend/.env`:

```env
# ── Required ──────────────────────────────────────────────────
MONGODB_URL=mongodb+srv://user:pass@cluster.mongodb.net/
SECRET_KEY=<run: python -c "import secrets; print(secrets.token_hex(32))">
OPENAI_API_KEY=sk-...
REDIS_URL=redis://localhost:6379
SUPABASE_DB_URL=postgresql://...

# ── Email (Gmail app password) ─────────────────────────────────
SMTP_USERNAME=yourclinic@gmail.com
SMTP_PASSWORD=xxxx xxxx xxxx xxxx
SMTP_FROM_EMAIL=yourclinic@gmail.com

# ── CORS — allow the frontend ──────────────────────────────────
CORS_ORIGINS=http://localhost:3000,http://localhost:5173

# ── Defaults (no change needed) ───────────────────────────────
CHROMA_PERSIST_DIR=./chroma_data
CHROMA_COLLECTION_NAME=clinic_visits
OPENAI_EMBEDDING_MODEL=text-embedding-3-small
OPENAI_CHAT_MODEL=gpt-4o-mini
REDIS_TTL_RAG_QUERY=3600
```

### Step 4 — Install backend dependencies

```bash
cd cliniccare
pip install -r requirements.txt
```

### Step 5 — Seed the database

```bash
python scripts/seed_database.py
# Creates: 43 patients, 156 visits (all embedding_status: "pending"), 2 doctors, 1 admin
```

### Step 6 — Start the backend

```bash
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

**Verify:**
```bash
curl http://localhost:8000/health
# → {"status":"healthy","version":"2.0.0","chroma_vectors":0}
```

### Step 7 — Install frontend dependencies

```bash
cd frontend
npm install
```

### Step 8 — Frontend environment

`frontend/.env.local` is already configured:
```env
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

### Step 9 — Start the frontend

```bash
npm run dev
# → http://localhost:3000
```

### Step 10 — Login and embed

1. Open `http://localhost:3000`
2. Click **Admin** row in quick-fill → Sign In
3. Go to **Admin** page → click **Run Embedding Pipeline**
4. Wait ~25s for 156 visits to embed
5. Now all RAG features work

---

## 9. Environment Variables

### Backend (backend/.env)

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `MONGODB_URL` | ✅ | — | MongoDB Atlas connection string |
| `SECRET_KEY` | ✅ | — | JWT signing key (min 32 chars) |
| `OPENAI_API_KEY` | ✅ | — | OpenAI API key |
| `REDIS_URL` | ✅ | — | Redis connection URL |
| `SUPABASE_DB_URL` | ✅ | — | PostgreSQL for LangGraph (Phase 3) |
| `SMTP_USERNAME` | ✅ | — | Gmail address |
| `SMTP_PASSWORD` | ✅ | — | Gmail app password |
| `SMTP_FROM_EMAIL` | ✅ | — | Sender email |
| `CORS_ORIGINS` | ✅ | localhost:3000 | Allow frontend origin |
| `CHROMA_PERSIST_DIR` | ❌ | `./chroma_data` | ChromaDB storage path |
| `CHROMA_COLLECTION_NAME` | ❌ | `clinic_visits` | ChromaDB collection |
| `OPENAI_EMBEDDING_MODEL` | ❌ | `text-embedding-3-small` | Embedding model |
| `OPENAI_CHAT_MODEL` | ❌ | `gpt-4o-mini` | RAG synthesis model |
| `REDIS_TTL_RAG_QUERY` | ❌ | `3600` | RAG cache TTL (seconds) |
| `APP_ENV` | ❌ | `development` | `development|staging|production` |
| `DEBUG` | ❌ | `true` | Enables /docs, /redoc |

### Frontend (frontend/.env.local)

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `NEXT_PUBLIC_API_URL` | ✅ | `http://localhost:8000/api` | Backend API base URL |

---

## 10. How Everything Connects

### Authentication flow

```
1. User types email + password → LoginPage
2. Frontend: POST /api/auth/login (form-urlencoded)
3. Backend: bcrypt.verify(password, hashed) → create JWT
4. Frontend: stores { access_token, user } in localStorage via Zustand
5. Every subsequent request: axios interceptor adds Authorization: Bearer <token>
6. Backend: auth_middleware.py decodes JWT → returns TokenData { user_id, email, role }
7. 401 response: axios interceptor clears localStorage → redirect /login
```

### Patient data flow

```
Frontend usePatients() hook
    │  GET /api/patients/?limit=100
    ▼
FastAPI patients.py route
    │  Depends(require_doctor) → checks JWT role
    ▼
PatientService.get_patients_for_doctor(doctor_id)
    │  MongoDB: patients.find({ assigned_doctor_id: doctor_id })
    │  Projection: no visits data loaded
    ▼
List[PatientListItem] → JSON response
    │
    ▼
React Query caches result (staleTime: 30s)
PatientTable renders rows → click → router.push('/patients/PT92D3B32E')
```

### RAG query flow

```
Doctor types question → RagQueryPanel
    │  POST /api/rag/query { query, patient_id }
    ▼
FastAPI rag.py route
    │  _verify_doctor_patient_access(db, patient_id, doctor_id)
    ▼
RAGService.query(query, patient_id)
    │
    ├── Redis cache check (SHA256 key)
    │       HIT → return in <1ms
    │       MISS → continue
    │
    ├── asyncio.gather:
    │   ├── ChromaDB: embed query → cosine search → top 20
    │   └── MongoDB $text: BM25 search → top 20
    │
    ├── RRF fusion → top 10 candidates
    │
    ├── CrossEncoder.predict(10 pairs) → top 4 chunks
    │
    ├── GPT-4o-mini → clinical answer
    │
    └── Redis.setex(key, 3600, answer)
    │
    ▼
{ answer, sources, cached: false, retrieval_count: 10 }
    │
    ▼
RagQueryPanel renders answer + source chips
```

### Add visit → embedding pipeline

```
Doctor fills AddVisitModal → submits
    │  POST /api/patients/{id}/visit
    ▼
PatientService.save_visit() — MongoDB TRANSACTION:
    ├── visits.insert_one(visit_doc)              embedding_status: "pending"
    ├── patients.$addToSet(known_allergies)        atomic, no duplicates
    ├── patients.$addToSet(chronic_conditions)
    └── patients.$inc(total_visits, pending_count)
    │
    ▼ (visit sits as "pending" until admin embeds)

Admin clicks "Run Embedding"
    │  POST /api/admin/embed-batch
    ▼
RAGService.embed_pending_visits()
    ├── MongoDB: find({ embedding_status: "pending" })
    ├── VisitChunker: each visit → chunk_text + metadata
    ├── OpenAIEmbedder: batch 100 → 1536-dim vectors
    ├── ChromaDB: upsert_batch (idempotent)
    └── MongoDB: update_many → embedding_status: "embedded"
    │
    ▼
Next RAG query for this patient now returns the new visit
```

---

## 11. Phase Roadmap

| Phase | Status | What was built |
|---|---|---|
| **Phase 1** | ✅ Complete | MongoDB two-collection design, FastAPI, JWT auth, RBAC, patient/visit CRUD, 13 indexes, seed data |
| **Phase 2** | ✅ Complete | RAG pipeline — visit chunker, OpenAI embeddings, ChromaDB, BM25, hybrid search, RRF, CrossEncoder reranker, GPT-4o-mini synthesis, Redis cache |
| **Frontend** | ✅ Complete | Next.js 14, all pages, components, React Query, Zustand, Zod validation |
| **Phase 3** | ⏳ Next | LangGraph agents — receptionist, RAG agent, scheduling (interrupt nodes), notifications |
| **Phase 4** | ⏳ Future | Celery nightly embedding digest, audit trail, PDF export |
| **Phase 5** | ⏳ Future | Docker, RAGAS evaluation suite, Vercel/Render deployment |

### Phase 3 — LangGraph Agents (what to build next)

```
backend/
└── agents/
    ├── supervisor.py          ← StateGraph with route_to_agent()
    ├── receptionist_agent.py  ← New vs returning patient intake
    ├── rag_agent.py           ← ReAct loop, Phase 2 RAG as tools
    ├── scheduling_agent.py    ← interrupt() node, PostgresSaver, D-1 reminders
    └── notification_agent.py  ← aiosmtplib email dispatch

backend/api/routes/
└── agents.py                  ← POST /agents/chat, POST /agents/webhook

backend/tools/
├── patient_tools.py           ← get_patient(), search_patients() as tools
└── rag_tools.py               ← rag_query(), previsit_brief() as tools
```

---

## Quick Reference — Test Credentials

```
Doctor 1:  dr.anika.sharma@cliniccare.in  / Doctor@123  — 23 patients, 79 visits
Doctor 2:  dr.rohan.mehta@cliniccare.in   / Doctor@123  — 20 patients, 77 visits
Admin:     admin@cliniccare.in             / Admin@123   — full access + RAG pipeline
```

---

## Troubleshooting

| Problem | Likely Cause | Fix |
|---|---|---|
| Login 401 | Wrong credentials | Use quick-fill on login page |
| CORS error | Frontend origin not in CORS_ORIGINS | Add `http://localhost:3000` to backend `.env` |
| "Could not load patients" | Backend not running | `uvicorn backend.main:app --reload` |
| RAG returns "no records" | Visits not embedded yet | Admin → Run Embedding Pipeline |
| Admin page redirects | Not logged in as admin | Login with admin@cliniccare.in |
| Pre-visit brief slow | CrossEncoder model downloading | First call ~30s, cached after |
| ChromaDB error | chroma_data dir issue | Delete `./chroma_data` and re-embed |
| BM25 returns empty | Text index missing | Restart backend — indexes.py creates it |
| Reranker errors | sentence-transformers missing | `pip install sentence-transformers==3.0.0` |
