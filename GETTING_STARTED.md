# ClinicCare V2 — Getting Started

ClinicCare V2 is an enterprise clinic management system where staff interact with an AI agent through natural language instead of navigating complex forms. It handles patient check-in, clinical history search, appointment scheduling, and automated email notifications — all driven by AI.

---

## What's Inside

- **Patient Management** — register patients, record visits, track allergies and conditions
- **AI Clinical Assistant** — doctors ask natural language questions about patient history; answers synthesized from visit records using RAG (vector + keyword hybrid retrieval)
- **AI Agent Chat** — receptionists type messages like "check in Priya Sharma" or "book an appointment for Monday 3pm"; a multi-agent LangGraph system handles the workflow
- **Automated Emails** — professionally composed and delivered via SMTP with retry logic
- **Admin Pipeline** — embedding pipeline that indexes visit records into ChromaDB for RAG queries

---

## Project Structure

```
ClinicCare_V2/
├── backend/          Python FastAPI backend
├── frontend/         Next.js 14 frontend
├── docs/             Documentation
├── requirements.txt  Python dependencies
├── .env              Backend environment variables (you create this)
├── run_windows.py    Windows-safe backend launcher
└── seed_database.py  Loads demo users and sample data
```

---

## Step 1 — Backend Setup

### 1.1 Create Python environment

```bash
conda create -n clinic python=3.11 -y
conda activate clinic
pip install -r requirements.txt
```

### 1.2 Create `.env` file

Create a file named `.env` in the project root (`ClinicCare_V2/.env`):

```env
SECRET_KEY=your-minimum-32-character-secret-key-here

MONGODB_URL=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/
MONGODB_DB_NAME=cliniccare

CHROMA_HOST=api.trychroma.com
CHROMA_PORT=443
CHROMA_API_KEY=your-chroma-api-key
CHROMA_TENANT=your-tenant-name
CHROMA_DATABASE=cliniccare
CHROMA_COLLECTION_NAME=clinic_visits

OPENAI_API_KEY=your-openai-or-euri-api-key
OPENAI_CHAT_MODEL=gpt-4o-mini
OPENAI_EMBEDDING_MODEL=text-embedding-3-small

# If using EURI instead of OpenAI, also add:
# OPENAI_BASE_URL=https://api.euron.one/api/v1/euri

SUPABASE_DB_URL=postgresql://postgres:<password>@<project>.supabase.co:5432/postgres

REDIS_URL=rediss://default:<password>@<host>.upstash.io:6380

SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your-email@gmail.com
SMTP_PASSWORD=your-gmail-app-password
SMTP_FROM_EMAIL=your-email@gmail.com
SMTP_FROM_NAME=ClinicCare
```

### 1.3 Seed demo data

```bash
conda activate clinic
python seed_database.py
```

Creates demo users (doctor, receptionist, admin) and sample patients.

### 1.4 Start the backend

**Windows:**
```bash
conda activate clinic
python run_windows.py
```

**Linux / Mac:**
```bash
conda activate clinic
uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload
```

Backend runs at: `http://localhost:8000`
Swagger UI: `http://localhost:8000/docs`

---

## Step 2 — Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at: `http://localhost:3000`

---

## Running Both Together

Open two terminal windows simultaneously:

**Terminal 1 — Backend:**
```bash
conda activate clinic
python run_windows.py
```

**Terminal 2 — Frontend:**
```bash
cd frontend
npm run dev
```

Open `http://localhost:3000` in your browser.

---

## Login Credentials

On the login page, use the **quick-fill buttons** or enter manually:

| Role | Email | Password | What they can do |
|---|---|---|---|
| **Doctor** | `doctor@cliniccare.com` | `doctor123` | View own patients, add visits, use AI Clinical Assistant |
| **Receptionist** | `receptionist@cliniccare.com` | `recept123` | Search all patients, register patients, use AI Agent chat |
| **Admin** | `admin@cliniccare.com` | `admin123` | Everything above + embedding pipeline control |

---

## Navigating the Application

### Login Page — `http://localhost:3000/login`

Split screen: branding panel on the left, login form on the right. Three quick-fill buttons (Doctor Demo, Receptionist Demo, Admin Demo) fill in credentials automatically.

After login, you are redirected based on your role.

---

### Dashboard — `/dashboard`

**Doctor view:**
- 4 stat cards: Total Patients, Visits This Month, Pending Follow-ups, Avg Visits per Patient
- Recent patients table with name, age, last visit date
- Follow-up queue on the right: patients with upcoming follow-up dates

**Receptionist view:**
- Quick-action cards: Search Patients, Register Patient, Open AI Agent
- Summary of recent activity

---

### Patients — `/patients`

Available to all roles (doctors see own patients; receptionist/admin see all).

- **Search bar** — debounced live search by name or phone number
- **Filter pills** — All / Follow-up Pending / New Patients
- **Table columns** — Name, Age/Sex, Phone, Blood Group, Allergies (red badges), Conditions (yellow badges), Total Visits, Last Visit, Follow-up date
- **Register Patient button** — opens a form modal (all roles)
- **Click any row** — opens the patient detail page

---

### Patient Detail — `/patients/{id}`

Two-column layout:

**Left panel:**
- Patient header: name, age, sex, blood group, phone, email, allergies and conditions as colored badges
- Visit timeline: chronological list of all visits, each expandable to show diagnosis, symptoms, medications, notes, follow-up details
- "Add Visit" button (doctor only) — opens a form to record a new visit

**Right panel (doctor / admin only):**
- "Ask About This Patient" — type a clinical question, get an AI-synthesized answer based on their visit history
- "Pre-visit Brief" button — generates a structured summary (chronic conditions, current medications, pending follow-ups, alerts)
- Source citations shown below each answer with visit date and rerank scores

---

### AI Assistant — `/rag`

Doctor and admin only.

- Optional patient selector — scope the query to one patient or leave blank to search across all patients
- Multiline query input — ask any clinical question in natural language
- Answer is displayed in a glass card with bullet points and clinical details
- Source grid below: cards showing visit date, diagnosis, doctor name, relevance score (Azeret Mono font)
- Cached badge shown when result is served from Redis (< 1ms)

**Example queries:**
- "What antibiotics has this patient been prescribed in the last year?"
- "Has there been any pattern of recurring respiratory infections?"
- "What was the last recorded blood pressure reading?"

---

### AI Agent — `/agent`

Receptionist and admin only.

- Chat interface with message bubbles
- Human messages appear on the right (sky-blue)
- AI responses appear on the left (glass card) with a small badge showing which agent handled it (Receptionist, RAG, Scheduling, Notification)
- Thread ID shown at the top — same thread remembers context across messages
- "New Conversation" button starts a fresh thread

**Example messages:**
- `"Check in Priya Sharma"` — agent searches the database, confirms the patient, shows their record
- `"Register a new patient — Rahul Mehta, phone 9876543210, DOB 15 June 1990"` — agent collects missing info and registers
- `"Book an appointment for patient PAT-001 with Dr. Sharma on Friday at 2pm"` — agent checks availability, sends confirmation email
- `"Send a follow-up reminder to patient PAT-002"` — notification agent composes and sends email

---

### Admin Panel — `/admin`

Admin only.

**Embedding Pipeline section:**
- 4 stat cards: Pending (visits not yet embedded), Embedded (in ChromaDB), Failed, ChromaDB Total
- **"Run Embedding Pipeline"** button — triggers the ingestion pipeline that takes all pending visit records, embeds them with OpenAI, and stores them in ChromaDB so doctors can query them via RAG
- **"Retry Failed"** button — resets failed embeddings back to pending and re-queues them
- Last run result displayed: total processed, embedded count, failed count, duration in seconds

> **Important:** RAG queries will return "No records found" until the embedding pipeline has been run at least once after visits are added.

---

## Typical Workflow

### First time setup

1. Run `seed_database.py` to create demo users and sample patients
2. Log in as **Admin**
3. Go to `/admin` → click **Run Embedding Pipeline** (embeds the seeded visits)
4. Log out, log back in as **Doctor**
5. Go to `/patients` → click a patient → try the RAG panel on the right

### Day-to-day clinic flow

**Morning — Receptionist:**
1. Log in → go to `/agent`
2. Type: `"Check in [patient name]"`
3. Agent confirms or prompts for registration

**Before appointment — Doctor:**
1. Log in → go to `/patients/{id}`
2. Click "Pre-visit Brief" on the right panel
3. Review AI-generated summary of the patient's history

**During/after appointment — Doctor:**
1. Stay on `/patients/{id}`
2. Click "Add Visit" → fill in diagnosis, symptoms, medications, follow-up date

**After visit — Receptionist (via Agent):**
1. Go to `/agent`
2. Type: `"Book follow-up appointment for [patient] in 2 weeks"`
3. Agent handles booking and sends email confirmation

---

## Common Commands Reference

```bash
# Activate Python environment
conda activate clinic

# Start backend (Windows)
python run_windows.py

# Start backend (Linux/Mac)
uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload

# Seed demo data
python seed_database.py

# Install frontend dependencies
cd frontend && npm install

# Start frontend
cd frontend && npm run dev

# Build frontend for production
cd frontend && npm run build && npm start

# Check backend health
curl http://localhost:8000/health

# View API docs
open http://localhost:8000/docs
```

---

## Troubleshooting Quick Reference

| Problem | Fix |
|---|---|
| Backend won't start | Check `.env` exists and `MONGODB_URL` is correct. Whitelist your IP in MongoDB Atlas. |
| "Agents unavailable" | `SUPABASE_DB_URL` is missing or a placeholder. Set a real PostgreSQL connection string. |
| RAG returns no results | Run the embedding pipeline from `/admin` first. |
| Login fails | Run `seed_database.py` to create demo users. |
| CORS error in browser | Add `http://localhost:3000` to `CORS_ORIGINS` in `.env`. |
| Frontend blank page | Run `npm install` in the `frontend/` folder, then `npm run dev`. |
| Redis not connecting | Use `rediss://` (with SSL) for Upstash. Copy the full URL from Upstash dashboard. |
