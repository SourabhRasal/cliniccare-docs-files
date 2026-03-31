# ClinicCare V2 — Quickstart

> Get the server running locally in under 10 minutes.

---

## Prerequisites

- Python 3.11+
- A MongoDB Atlas account (free tier works)
- An OpenAI API key (or EURI API key)
- A Supabase project (free tier) — required for agents
- A Redis instance (Upstash free tier recommended)
- Gmail account for SMTP (or any SMTP provider)

---

## Step 1 — Clone and Create Environment

```bash
# Clone the repo
git clone <your-repo-url>
cd ClinicCare_V2

# Create conda environment (recommended)
conda create -n clinic python=3.11 -y
conda activate clinic

# Install dependencies
pip install -r requirements.txt
```

---

## Step 2 — Configure Environment Variables

Copy the template and fill in your credentials:

```bash
cp .env.example .env   # if available, otherwise create .env manually
```

Open `.env` and set the following:

```env
# ── APP ──────────────────────────────────────────────────────
SECRET_KEY=your-random-32-char-string-here-change-this
APP_ENV=development

# ── MONGODB ──────────────────────────────────────────────────
MONGODB_URL=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/
MONGODB_DB_NAME=cliniccare

# ── CHROMADB CLOUD ───────────────────────────────────────────
CHROMA_HOST=api.trychroma.com
CHROMA_PORT=443
CHROMA_API_KEY=your-chroma-api-key
CHROMA_TENANT=your-tenant-name
CHROMA_DATABASE=cliniccare
CHROMA_COLLECTION_NAME=clinic_visits

# ── OPENAI (or EURI) ─────────────────────────────────────────
OPENAI_API_KEY=sk-...
OPENAI_CHAT_MODEL=gpt-4o-mini
OPENAI_EMBEDDING_MODEL=text-embedding-3-small

# To use EURI instead of OpenAI, set:
# OPENAI_API_KEY=your-euri-key
# OPENAI_BASE_URL=https://api.euron.one/api/v1/euri

# ── SUPABASE ─────────────────────────────────────────────────
# Get this from: Supabase dashboard → Settings → Database → Connection string → URI
# Use the "Transaction" pooler URI (port 5432)
SUPABASE_DB_URL=postgresql://postgres:<password>@<project>.supabase.co:5432/postgres

# ── REDIS ────────────────────────────────────────────────────
# Upstash: dashboard → Redis → Connect → .env (copy the UPSTASH_REDIS_URL)
REDIS_URL=rediss://default:<password>@<host>.upstash.io:6380

# ── EMAIL (SMTP) ──────────────────────────────────────────────
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your-email@gmail.com
SMTP_PASSWORD=your-gmail-app-password   # NOT your account password
SMTP_FROM_EMAIL=your-email@gmail.com
SMTP_FROM_NAME=ClinicCare
```

### Gmail App Password Setup
1. Enable 2-factor authentication on your Google account
2. Go to Google Account → Security → 2-Step Verification → App passwords
3. Generate an app password for "Mail"
4. Use that 16-character password as `SMTP_PASSWORD`

---

## Step 3 — Create an Admin User

The first user must be seeded directly — the register endpoint requires admin role:

```bash
python seed_database.py
```

This creates sample patients, visits, and a default admin user. Check the script output for the default credentials.

Or create manually via MongoDB shell / Compass — insert a user document with bcrypt-hashed password into the `users` collection.

---

## Step 4 — Start the Server

**Windows:**
```bash
python run_windows.py
```

**Linux / Mac:**
```bash
uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload
```

Expected startup output:
```
[info]  app_starting  env=development
[info]  mongodb_connected
[info]  chromadb_ready
[info]  redis_connected
[info]  supabase_dns_resolved  hostname=... ipv4=...
[info]  agent_checkpointer  mode=postgres  host=52.74.x.x
[info]  agent_graph_ready
[info]  app_ready  host=0.0.0.0  port=8000
```

If Supabase or Redis fail, you'll see warnings instead — the server still starts.

---

## Step 5 — Verify

Open Swagger UI: [http://localhost:8000/docs](http://localhost:8000/docs)

Check system health:
```bash
curl http://localhost:8000/health
```

Expected response:
```json
{
  "status": "healthy",
  "version": "3.0.0",
  "chroma_vectors": 0,
  "redis_connected": true,
  "agents_ready": true
}
```

---

## Step 6 — Get an Auth Token

```bash
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "your-admin-password"}'
```

Response:
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
  "token_type": "bearer"
}
```

Use this token in all subsequent requests:
```
Authorization: Bearer <access_token>
```

---

## Step 7 — Try the Key Endpoints

### Register a patient
```bash
curl -X POST http://localhost:8000/api/patients/ \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "full_name": "Priya Sharma",
    "phone": "+91-9876543210",
    "date_of_birth": "1985-06-15",
    "gender": "female",
    "address": "Mumbai, MH"
  }'
```

### Add a visit
```bash
curl -X POST http://localhost:8000/api/patients/PAT-XXXXXXXX/visit \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "visit_date": "2024-01-15",
    "visit_type": "consultation",
    "chief_complaint": "Persistent cough",
    "diagnosis": "Upper respiratory infection",
    "symptoms": ["cough", "fever", "fatigue"],
    "medications": [{"name": "Azithromycin", "dosage": "500mg", "frequency": "once daily", "duration": "5 days"}]
  }'
```

### Trigger embedding pipeline (admin only)
```bash
curl -X POST http://localhost:8000/api/admin/embed-batch \
  -H "Authorization: Bearer <token>"
```

### RAG clinical query (doctor only)
```bash
curl -X POST http://localhost:8000/api/rag/query \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What medications has this patient been on in the past year?",
    "patient_id": "PAT-XXXXXXXX"
  }'
```

### Agent chat (receptionist)
```bash
curl -X POST http://localhost:8000/api/agents/chat \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Check in Priya Sharma",
    "thread_id": "thread-001"
  }'
```

---

## Troubleshooting

### Server won't start — MongoDB error
Check `MONGODB_URL` is correct. Whitelist your IP in MongoDB Atlas → Network Access.

### `agents_ready: false` in health check
Check `SUPABASE_DB_URL`. Common issues:
- Placeholder value still in `.env`
- Wrong port (use 5432, not 6543 — that's the pooler)
- IPv6 issue on Windows → the code auto-fixes this, but check firewall

### Agent chat returns `503 Agents unavailable`
`app.state.agent_graph` is `None`. Fix `SUPABASE_DB_URL` and restart.

### Redis not connecting
Upstash requires `rediss://` (with SSL). Check you're using the full connection string from the Upstash dashboard.

### EURI errors (`max_tokens too large: 100000`)
Set `OPENAI_BASE_URL=https://api.euron.one/api/v1/euri` in `.env`. The `_EURIFixTransport` in `backend/core/llm.py` handles the `max_completion_tokens` → `max_tokens` rewrite automatically.

### `ChromaDB` connection fails
Check `CHROMA_HOST`, `CHROMA_API_KEY`, `CHROMA_TENANT`, `CHROMA_DATABASE` match exactly what's shown in your Chroma Cloud dashboard. The tenant name is case-sensitive.

---

## Running Without All Services

The server starts and serves Phase 1 + 2 endpoints even without Redis, Supabase, or ChromaDB:

| Service | If missing | Impact |
|---|---|---|
| MongoDB | Fatal | Server won't start |
| ChromaDB | Warning | Embedding and RAG unavailable |
| Redis | Warning | RAG cache disabled; Celery disabled |
| Supabase | Warning | Agent chat returns 503 |
| SMTP | None at startup | Email-sending nodes fail at runtime |

Set placeholder values for services you haven't configured yet and they'll be skipped cleanly.
