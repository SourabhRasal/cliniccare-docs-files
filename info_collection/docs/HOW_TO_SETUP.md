# ClinicCare Phase 3 — How to Set Up

> Complete step-by-step guide from zero to running agents.
> Assumes Phase 1 and Phase 2 are already working.

---

## Prerequisites Checklist

Before starting Phase 3, verify Phase 1 and 2 are running:

```bash
# Backend health check should show:
curl http://localhost:8000/health
# {
#   "status": "healthy",
#   "chroma_vectors": 156,   ← must be > 0
#   "agents_ready": false    ← will become true after Phase 3 setup
# }
```

You need:
- [ ] MongoDB Atlas connected and seeded
- [ ] ChromaDB with 156+ embeddings
- [ ] Redis (Upstash) connected
- [ ] OpenAI API key active

---

## Step 1 — Create Supabase Project

Supabase provides the PostgreSQL database for LangGraph's `PostgresSaver`.

1. Go to [supabase.com](https://supabase.com) → **New Project**
2. Choose a name (e.g., `cliniccare-agents`), region closest to you, generate a strong password
3. Wait ~2 minutes for project to provision
4. Go to **Project Settings → Database**
5. Under **Connection string → URI**, copy the connection string
   - It looks like: `postgresql://postgres:<password>@db.<project>.supabase.co:5432/postgres`
6. Save this as `SUPABASE_DB_URL` in your `.env`

> **Important:** Use the direct connection string (port 5432), not the pooler (port 6543).
> LangGraph's PostgresSaver needs a persistent connection.

---

## Step 2 — Create Gmail App Password

For the notification agent's email sending capability:

1. Go to [myaccount.google.com](https://myaccount.google.com)
2. **Security** → **2-Step Verification** → Enable if not already
3. **Security** → **App Passwords** (appears after 2-Step is enabled)
4. Select app: **Mail**, Select device: **Other** → name it "ClinicCare"
5. Google generates a 16-character password (e.g., `abcd efgh ijkl mnop`)
6. Copy it **immediately** — you can't view it again
7. Add to `.env`:
   ```
   SMTP_USERNAME=yourname@gmail.com
   SMTP_PASSWORD=abcdefghijklmnop     # No spaces
   SMTP_FROM_EMAIL=yourname@gmail.com
   ```

---

## Step 3 — Generate Webhook Secret

The webhook endpoint uses a shared secret for authentication (not JWT):

```bash
python -c "import secrets; print(secrets.token_hex(32))"
# Example output: a3f8b2c9d1e4f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1
```

Add to `.env`:
```
WEBHOOK_SECRET=<output from above>
```

---

## Step 4 — Install Phase 3 Dependencies

```bash
cd cliniccare/backend
pip install -r requirements_phase3.txt
```

Key packages being installed:
- `langgraph` — agent orchestration
- `langgraph-checkpoint-postgres` — PostgresSaver
- `psycopg[binary]` — async Postgres driver
- `aiosmtplib` — async email sending
- `celery[redis]` — background cron tasks
- `httpx` — OpenFDA API calls

Verify installations:
```bash
python -c "import langgraph; print('LangGraph:', langgraph.__version__)"
python -c "import psycopg; print('psycopg: ok')"
python -c "import aiosmtplib; print('aiosmtplib: ok')"
```

---

## Step 5 — Update .env File

Your complete `.env` should now look like this:

```env
# ── Phase 1 (already set) ─────────────────────────────────
MONGODB_URL=mongodb+srv://...
SECRET_KEY=<your-32-char-key>
MONGODB_DB_NAME=cliniccare

# ── Phase 2 (already set) ─────────────────────────────────
OPENAI_API_KEY=sk-...
REDIS_URL=redis://...
CHROMA_PERSIST_DIR=./chroma_data
CHROMA_COLLECTION_NAME=clinic_visits
OPENAI_EMBEDDING_MODEL=text-embedding-3-small
OPENAI_CHAT_MODEL=gpt-4o-mini

# ── Phase 3 (add these now) ───────────────────────────────
SUPABASE_DB_URL=postgresql://postgres:<password>@db.<ref>.supabase.co:5432/postgres
SMTP_USERNAME=yourname@gmail.com
SMTP_PASSWORD=<16-char-app-password>
SMTP_FROM_EMAIL=yourname@gmail.com
SMTP_FROM_NAME=ClinicCare
WEBHOOK_SECRET=<your-32-char-secret>

# ── Phase 3 optional ──────────────────────────────────────
OPENFDA_API_KEY=              # Leave blank — works without key
AGENT_MAX_TOOL_CALLS=5
AGENT_CONFIDENCE_THRESHOLD=0.70
CORS_ORIGINS=http://localhost:3000,http://localhost:5173
```

---

## Step 6 — Copy Phase 3 Files

Copy the new files into your existing backend:

```bash
# From the phase3/ directory provided:

# New packages
cp -r backend/agents/       cliniccare/backend/agents/
cp -r backend/tools/        cliniccare/backend/tools/

# New route
cp backend/api/routes/agents.py     cliniccare/backend/api/routes/agents.py

# Updated files (replace existing)
cp backend/main.py          cliniccare/backend/main.py
cp backend/core/config.py   cliniccare/backend/core/config.py
```

After copying, your `backend/` should have:
```
backend/
├── agents/         ← new
├── tools/          ← new
├── api/routes/agents.py  ← new
├── main.py         ← updated
└── core/config.py  ← updated
```

---

## Step 7 — Add appointments Collection Indexes

Add the following to `backend/db/mongodb/indexes.py` inside `create_all_indexes()`:

```python
await _create_appointment_indexes(db)
```

And add the function:

```python
async def _create_appointment_indexes(db: AsyncIOMotorDatabase) -> None:
    """Indexes for the appointments collection (Phase 3)."""
    collection = db["appointments"]
    indexes = [
        IndexModel([("patient_id", ASCENDING)], name="idx_apt_patient"),
        IndexModel([("doctor_id", ASCENDING)], name="idx_apt_doctor"),
        IndexModel([("appointment_date", ASCENDING)], name="idx_apt_date"),
        IndexModel([("status", ASCENDING)], name="idx_apt_status"),
        IndexModel(
            [("scheduling_thread_id", ASCENDING)],
            name="idx_apt_thread", unique=True, sparse=True,
        ),
        IndexModel(
            [("appointment_date", ASCENDING), ("status", ASCENDING)],
            name="idx_apt_date_status",
        ),
    ]
    await collection.create_indexes(indexes)
    logger.info("appointment_indexes_created", count=len(indexes))
```

---

## Step 8 — Run the Seed Script (add receptionist)

The receptionist account needs to be seeded if you haven't already:

```bash
cd cliniccare
python scripts/seed_database.py
```

Expected output should now show 4 users:
```
  created: Dr. Anika Sharma (doctor)
  created: Dr. Rohan Mehta (doctor)
  created: Sneha Agarwal (admin)
  created: Priya Desai (receptionist)   ← new

Login credentials:
  Doctor 1:      dr.anika.sharma@cliniccare.in  / Doctor@123
  Doctor 2:      dr.rohan.mehta@cliniccare.in   / Doctor@123
  Admin:         admin@cliniccare.in             / Admin@123
  Receptionist:  receptionist@cliniccare.in      / Recept@123
```

---

## Step 9 — Verify Supabase Connection

Test that PostgresSaver can connect before starting the server:

```bash
python -c "
import asyncio
import psycopg
import os
from dotenv import load_dotenv
load_dotenv()

async def test():
    conn = await psycopg.AsyncConnection.connect(os.getenv('SUPABASE_DB_URL'), autocommit=True)
    cur = await conn.execute('SELECT version()')
    row = await cur.fetchone()
    print('Supabase connected:', row[0][:50])
    await conn.close()

asyncio.run(test())
"
```

Expected: `Supabase connected: PostgreSQL 15.x ...`

---

## Step 10 — Start the Backend

```bash
cd cliniccare
uvicorn backend.main:app --reload --port 8000
```

Watch the startup logs — you should see:
```
INFO  app_starting env=development
INFO  chromadb_ready
INFO  redis_connected
INFO  agent_graph_compiled       ← LangGraph ready
INFO  app_ready host=0.0.0.0 port=8000
```

If you see `agent_graph_init_failed`, check:
1. `SUPABASE_DB_URL` is correct in `.env`
2. Supabase project is active (not paused — free tier pauses after 1 week of inactivity)
3. Run the Supabase connection test from Step 9

---

## Step 11 — Verify Agent Health

```bash
curl http://localhost:8000/health
```

Response should now include:
```json
{
  "status": "healthy",
  "version": "3.0.0",
  "chroma_vectors": 156,
  "agents_ready": true        ← this must be true
}
```

---

## Step 12 — Test Agent Chat

Get a JWT token (receptionist login):

```bash
TOKEN=$(curl -s -X POST http://localhost:8000/api/auth/login \
  -d "username=receptionist@cliniccare.in&password=Recept@123" \
  | python -c "import sys,json; print(json.load(sys.stdin)['access_token'])")
```

Send a message:
```bash
curl -X POST http://localhost:8000/api/agents/chat \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"message": "I need to check in Priya Sharma"}'
```

Expected response:
```json
{
  "thread_id": "550e8400-e29b-41d4-a716-446655440000",
  "response": "Found returning patient: Priya Sharma, last visit 2025-11-03...",
  "current_agent": "RECEPTIONIST",
  "patient_id": "PT92D3B32E"
}
```

---

## Step 13 — Test Webhook (Scheduling)

Test that the webhook endpoint accepts events:

```bash
# Get your WEBHOOK_SECRET from .env
curl -X POST http://localhost:8000/api/agents/webhook \
  -H "X-Webhook-Secret: <your-webhook-secret>" \
  -H "Content-Type: application/json" \
  -d '{
    "thread_id": "test-thread-id",
    "event_type": "patient_reply",
    "payload": "Yes, I confirm my appointment"
  }'
```

Response (404 is expected for a non-existent thread):
```json
{"detail": "Thread test-thread-id not found"}
```
This confirms the webhook auth is working (no 401 = secret is correct).

---

## Step 14 — Set Up Celery (D-1 Cron)

For the scheduling agent's reminder cron to work:

```bash
# Terminal 1 — Celery worker
cd cliniccare
celery -A backend.celery_app worker --loglevel=info

# Terminal 2 — Celery beat (scheduler)
celery -A backend.celery_app beat --loglevel=info
```

Create `backend/celery_app.py`:
```python
from celery import Celery
from backend.core.config import get_settings

settings = get_settings()

app = Celery("cliniccare", broker=settings.celery_broker_url)
app.config_from_object("django.conf:settings", namespace="CELERY")

app.conf.beat_schedule = {
    "d1-reminder-check": {
        "task": "backend.tasks.send_d1_reminders",
        "schedule": 3600.0,   # Every hour
    },
    "timeout-checker": {
        "task": "backend.tasks.check_scheduling_timeouts",
        "schedule": 21600.0,  # Every 6 hours
    },
}
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `agents_ready: false` in /health | Supabase connection failed | Check SUPABASE_DB_URL, test connection (Step 9) |
| `agent_graph_init_failed` at startup | Missing env var or Supabase paused | Add missing vars, wake Supabase from dashboard |
| `401` on /agents/chat | Wrong JWT or expired token | Re-login and get fresh token |
| `403` on /agents/chat | Logged in as doctor | Agents are for receptionist/admin only |
| `503` on /agents/chat | Graph not initialised | Restart backend, check startup logs |
| Email not sending | SMTP credentials wrong | Verify app password (not main password) |
| LangGraph `CheckpointerError` | Postgres connection dropped | Supabase free tier paused — wake it |
| `json.JSONDecodeError` in supervisor | LLM returned bad JSON | Transient — retry request |
| Scheduling thread not resuming | Cron not running | Start Celery worker and beat (Step 14) |

---

## What's Next — Phase 4

- Celery nightly embedding digest (auto-embed all pending every night at 8am)
- Audit trail (log all agent actions to MongoDB)
- PDF export (discharge summaries, pre-visit briefs)
- Docker Compose for all services
- RAGAS evaluation suite for RAG quality monitoring
