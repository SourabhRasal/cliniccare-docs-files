# Running ClinicCare V2 — Frontend & Backend

> Complete guide to running the full stack locally.

---

## Prerequisites

| Tool | Version | Required for |
|---|---|---|
| Python | 3.11+ | Backend |
| Node.js | 18+ | Frontend |
| npm | 9+ | Frontend |
| conda (optional) | any | Python env management |
| MongoDB Atlas | cloud | Database |
| Supabase | cloud | Agent state |
| Redis (Upstash) | cloud | Caching |
| ChromaDB Cloud | cloud | Vector store |

---

## Project Structure

```
ClinicCare_V2/
├── backend/          ← FastAPI Python backend
├── frontend/         ← Next.js 14 frontend
├── docs/             ← Documentation
├── requirements.txt  ← Python dependencies
├── run_windows.py    ← Windows backend launcher
├── seed_database.py  ← Demo data seeder
└── .env              ← Backend environment variables
```

---

## Backend Setup

### Step 1 — Create Python Environment

```bash
# Using conda (recommended)
conda create -n clinic python=3.11 -y
conda activate clinic

# Install dependencies
cd ClinicCare_V2
pip install -r requirements.txt
```

### Step 2 — Configure `.env`

Create `.env` in the project root (same level as `backend/`):

```env
# App
SECRET_KEY=your-minimum-32-character-secret-key-here
APP_ENV=development
DEBUG=true

# MongoDB Atlas
MONGODB_URL=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/
MONGODB_DB_NAME=cliniccare

# ChromaDB Cloud
CHROMA_HOST=api.trychroma.com
CHROMA_PORT=443
CHROMA_API_KEY=your-chroma-api-key
CHROMA_TENANT=your-tenant-name
CHROMA_DATABASE=cliniccare
CHROMA_COLLECTION_NAME=clinic_visits

# OpenAI (or EURI)
OPENAI_API_KEY=sk-...
OPENAI_CHAT_MODEL=gpt-4o-mini
OPENAI_EMBEDDING_MODEL=text-embedding-3-small

# For EURI instead of OpenAI:
# OPENAI_API_KEY=your-euri-key
# OPENAI_BASE_URL=https://api.euron.one/api/v1/euri

# Supabase PostgreSQL
# Supabase → Settings → Database → URI (Transaction pooler, port 5432)
SUPABASE_DB_URL=postgresql://postgres:<password>@<project>.supabase.co:5432/postgres

# Redis (Upstash)
REDIS_URL=rediss://default:<password>@<host>.upstash.io:6380

# Email (Gmail with App Password)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your-email@gmail.com
SMTP_PASSWORD=your-16-char-app-password
SMTP_FROM_EMAIL=your-email@gmail.com
SMTP_FROM_NAME=ClinicCare
```

### Step 3 — Seed Demo Data

```bash
# Make sure conda clinic env is active and .env is set
conda activate clinic
python seed_database.py
```

This creates demo users and sample patients. Note the credentials printed.

### Step 4 — Start the Backend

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

**Expected output:**
```
[info]  app_starting  env=development
[info]  mongodb_connected
[info]  chromadb_ready
[info]  redis_connected
[info]  agent_checkpointer  mode=postgres  host=52.74.x.x
[info]  agent_graph_ready
[info]  app_ready  host=0.0.0.0  port=8000
```

**Verify:**
```bash
curl http://localhost:8000/health
# → {"status":"healthy","version":"3.0.0","agents_ready":true,...}
```

**Swagger UI:** [http://localhost:8000/docs](http://localhost:8000/docs)

---

## Frontend Setup

### Step 1 — Install Dependencies

```bash
cd ClinicCare_V2/frontend
npm install
```

### Step 2 — Configure Environment (optional)

The frontend connects to `http://localhost:8000` by default. If your backend runs on a different host/port, create `frontend/.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

Then update `frontend/src/lib/api.ts` to use `process.env.NEXT_PUBLIC_API_URL` as the `baseURL`.

### Step 3 — Start the Frontend

```bash
cd frontend
npm run dev
```

Frontend runs at: [http://localhost:3000](http://localhost:3000)

---

## Running Both Together

Open **two terminal windows**:

**Terminal 1 — Backend:**
```bash
cd ClinicCare_V2
conda activate clinic
python run_windows.py      # Windows
# OR
uvicorn backend.main:app --reload  # Linux/Mac
```

**Terminal 2 — Frontend:**
```bash
cd ClinicCare_V2/frontend
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Demo Login Credentials

After running `seed_database.py`, use these credentials on the login page:

| Role | Email | Password |
|---|---|---|
| Doctor | `doctor@cliniccare.in` | `doctor123` |
| Receptionist | `receptionist@cliniccare.in` | `recept123` |
| Admin | `admin@cliniccare.in` | `admin123` |

The login page has quick-fill buttons for each demo account.

---

## What Each Role Can Do

### Doctor
- View own patient list at `/patients`
- Open patient records at `/patients/{id}`
- Add visit records
- Use AI Clinical Assistant at `/rag` to query patient history
- Get pre-visit brief for any patient

### Receptionist
- Search all patients at `/patients`
- Register new patients
- Use AI Agent at `/agent` for natural language workflows:
  - "Check in Priya Sharma"
  - "Book appointment for patient PAT-001 with Dr. Sharma on Monday at 2pm"
  - "Send a reminder email to patient PAT-002"

### Admin
- Everything above
- Access Admin Panel at `/admin`
- Trigger embedding pipeline (embeds visit records into ChromaDB for RAG)
- Retry failed embeddings
- Monitor embedding queue

---

## Embedding Pipeline (Required for RAG)

For the RAG Clinical Assistant to work, visit records must be embedded into ChromaDB:

1. Add visit records via the Patients page (as doctor)
2. Go to `/admin` (as admin)
3. Click "Run Embedding Pipeline"
4. Wait for completion (shows total embedded, failed, duration)
5. Now try RAG queries at `/rag`

**Or via API:**
```bash
curl -X POST http://localhost:8000/api/admin/embed-batch \
  -H "Authorization: Bearer <admin-token>"
```

---

## Troubleshooting

### Frontend shows blank page or crashes
```bash
# Check for build errors
npm run build

# Clear Next.js cache
rm -rf .next
npm run dev
```

### "Agents unavailable" error on Agent page
Backend agent graph didn't initialize. Check backend logs for Supabase connection errors. Ensure `SUPABASE_DB_URL` in `.env` is a valid PostgreSQL connection string (not a placeholder).

### CORS errors in browser
The backend allows `http://localhost:3000` by default. If frontend runs on a different port, add it to `CORS_ORIGINS` in `.env`:
```env
CORS_ORIGINS=http://localhost:3000,http://localhost:3001
```

### RAG returns "No relevant visit records found"
The embedding pipeline hasn't run yet. Go to `/admin` and click "Run Embedding Pipeline".

### Backend crashes on Windows with event loop error
Use `python run_windows.py` instead of direct `uvicorn` command. The launcher sets `WindowsSelectorEventLoopPolicy` which is required for psycopg on Windows.

### Login says "Invalid credentials"
Seed data not loaded. Run `python seed_database.py` from the project root with the conda env active.

### Backend starts but MongoDB fails
- Whitelist your IP in MongoDB Atlas → Network Access → Add IP Address
- Verify `MONGODB_URL` format: `mongodb+srv://user:pass@cluster.mongodb.net/`

---

## Production Build

### Backend
```bash
# Set APP_ENV=production in .env
# Use gunicorn with uvicorn workers
pip install gunicorn
gunicorn backend.main:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

### Frontend
```bash
cd frontend
npm run build
npm start
# Runs on port 3000
```

Or deploy to Vercel:
```bash
npm install -g vercel
vercel --prod
# Set NEXT_PUBLIC_API_URL to your backend URL in Vercel env vars
```

---

## Architecture Reference

- [ARCHITECTURE.md](ARCHITECTURE.md) — System design and data flow
- [QUICKSTART.md](QUICKSTART.md) — Backend-only quickstart
- [agents/AGENTS.md](../backend/agents/AGENTS.md) — Agent system documentation
