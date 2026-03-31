# ClinicCare V2 — Quickstart Guide

---

## Prerequisites

- Python 3.11+
- Node.js 20+
- Git

**Cloud accounts needed (all have free tiers):**
- [MongoDB Atlas](https://mongodb.com) — main database
- [ChromaDB Cloud](https://trychroma.com) — vector store
- [Supabase](https://supabase.com) — LangGraph state (Postgres)
- [Upstash Redis](https://upstash.com) — caching
- [OpenAI](https://platform.openai.com) — embeddings + LLM (or EURI as alternative)

---

## 1. Clone the Repo

```bash
git clone https://github.com/YOUR_USERNAME/cliniccare-v2.git
cd cliniccare-v2
```

---

## 2. Backend Setup

```bash
# Create virtual environment
python -m venv venv

# Activate it
source venv/bin/activate          # Mac/Linux
venv\Scripts\activate             # Windows

# Install dependencies
pip install -r requirements.txt
```

---

## 3. Configure Environment Variables

```bash
cp .env.example .env
```

Open `.env` and fill in the values. Below is what each section needs:

### App
```
APP_ENV=development
APP_HOST=0.0.0.0
APP_PORT=8000
DEBUG=true
```

### Security
```
SECRET_KEY=any-random-32-char-string-here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=480
```

### MongoDB Atlas
1. Create a free cluster at mongodb.com
2. Create a database user with read/write access
3. Get the connection string from "Connect → Drivers"
```
MONGODB_URL=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/
MONGODB_DB_NAME=cliniccare
```

### ChromaDB Cloud
1. Create account at trychroma.com
2. Create a tenant and database named `cliniccare`
3. Get your API key from settings
```
CHROMA_HOST=api.trychroma.com
CHROMA_PORT=443
CHROMA_API_KEY=your-key
CHROMA_TENANT=your-tenant
CHROMA_DATABASE=cliniccare
CHROMA_COLLECTION_NAME=clinic_visits
```

### OpenAI
```
OPENAI_API_KEY=sk-...
OPENAI_CHAT_MODEL=gpt-4o-mini
OPENAI_EMBEDDING_MODEL=text-embedding-3-small
```

### Redis (Upstash)
1. Create a Redis database at upstash.com
2. Copy the REST URL or Redis URL
```
REDIS_URL=rediss://:password@host.upstash.io:6379
```

### Supabase
1. Create a project at supabase.com
2. Go to Project Settings → Database for the connection string
```
SUPABASE_DB_URL=postgresql://postgres:password@db.your-project.supabase.co:5432/postgres
```

### SMTP (Gmail)
1. Enable 2FA on your Gmail account
2. Generate an App Password at myaccount.google.com → Security → App Passwords
```
SMTP_HOST=smtp.gmail.com
SMTP_PORT=465
SMTP_USERNAME=your@gmail.com
SMTP_PASSWORD=your-app-password
SMTP_FROM_EMAIL=your@gmail.com
SMTP_FROM_NAME=ClinicCare
```

---

## 4. Start the Backend

```bash
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

Check it's running: open `http://localhost:8000/health`

You should see:
```json
{"status": "ok", "mongodb": "connected", "redis": "connected"}
```

---

## 5. Frontend Setup

```bash
cd frontend
npm install
```

Create `frontend/.env.local`:
```
NEXT_PUBLIC_API_URL=http://localhost:8000
```

```bash
npm run dev
```

Visit `http://localhost:3000`

---

## 6. Seed Demo Data

The project includes demo accounts already seeded. Log in with:

| Role | Email | Password |
|---|---|---|
| Doctor | `dr.anika.sharma@cliniccare.in` | `Doctor@123` |
| Doctor | `dr.rohan.mehta@cliniccare.in` | `Doctor@123` |
| Receptionist | `receptionist@cliniccare.in` | `Recept@123` |
| Admin | `admin@cliniccare.in` | `Admin@123` |

---

## 7. Trigger Embedding Pipeline

After logging in as Admin:
1. Go to **Admin → Pipeline tab**
2. Click **Run Embedding Pipeline**
3. This embeds all pending visits into ChromaDB so RAG queries work

Or via API:
```bash
curl -X POST http://localhost:8000/api/admin/embed-batch \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

---

## 8. Run Tests

```bash
# Run all tests (requires TEST_MONGODB_URL in .env)
pytest tests/ -v

# Quick unit tests only (no DB needed)
pytest tests/ -m unit -v
```

Add to your `.env` for tests:
```
TEST_MONGODB_URL=mongodb+srv://...
TEST_MONGODB_DB_NAME=cliniccare_test
```

---

## Common Issues

**Backend won't start — ModuleNotFoundError**
Run from the project root, not from inside `backend/`:
```bash
cd cliniccare-v2
uvicorn backend.main:app --reload
```

**ChromaDB connection error**
Check your `CHROMA_TENANT` and `CHROMA_DATABASE` values match exactly what's in your ChromaDB cloud dashboard.

**RAG returns no results**
Visits need to be embedded first. Run the embedding pipeline from the Admin panel.

**Login fails with 401**
The JWT `SECRET_KEY` must stay the same between restarts. Check it's not regenerating each time.

**Frontend shows CORS error**
Make sure `NEXT_PUBLIC_API_URL` in `frontend/.env.local` matches the exact host:port your backend is running on.
